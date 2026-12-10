# CI Test Selection

Label-driven test prerequisite system for the OpenTelemetry operator e2e tests.

Related: TRACING-6963 (OSSM grpc-go regression test that exposed the problem).

## Intent

Today every test with a cluster prerequisite (OSSM, Kafka, Loki, AWS credentials, specific OCP version features) requires a synchronized PR to `openshift/release` to add it to `SKIP_TESTS` on every CI job that lacks that prerequisite. The test code and its prerequisites live in the operator repo; the skip lists live in `openshift/release`. This coupling means adding a single test can touch 10+ jobs across three config files in a separate repository.

The goal is to let tests declare their own prerequisites in the operator repo, and let CI jobs declare what they provide, so the test runner matches them at runtime. Adding a test with new prerequisites becomes an operator-repo-only change.

## Goals

1. A new test with prerequisites requires no PR to `openshift/release` (unless it needs a new job profile that provisions something new).
2. Tests that run everywhere today continue to run everywhere with no label changes.
3. The system is auditable: `grep -r 'requires-' tests/` shows every prerequisite in the operator repo.
4. CI jobs in `openshift/release` shrink from per-test skip lists to a short capabilities declaration.
5. The migration is incremental: unlabeled tests keep running, labeled tests are opted in one at a time.

## Non-goals

- Automatically installing operators based on test labels. CI jobs still control what gets installed; labels only control which tests run.
- Replacing the `RUN_TESTS` mechanism for pre-merge smoke jobs. Those jobs deliberately run a small explicit set and don't use the full suite.
- Moving cluster-level config (OCP version, cloud, architecture, cluster claims, timeouts) out of `openshift/release`.

## Anti-goals

- Tests that silently skip themselves when a prerequisite is missing, with no record in the job output. Every skip must be logged.
- A complex DSL or config file that is harder to maintain than the current skip lists.

## Current State

### Where test selection config lives today

| Config | Location | Maintained by |
|---|---|---|
| `FULL_SUITE` (list of all test directories) | Step-registry script in `openshift/release` | Release repo PR |
| `SKIP_TESTS` (per-job exclusions) | CI config env vars in `openshift/release` | Release repo PR |
| `RUN_TESTS` (per-job explicit inclusions) | CI config env vars in `openshift/release` | Release repo PR |
| `OPERATORS` (prerequisite operators to install) | CI config env vars in `openshift/release` | Release repo PR |
| Sidecar label selector (`sidecar!=native\|legacy`) | Step-registry script in `openshift/release` | Release repo PR |
| Test code and fixtures | Operator repo | Operator repo PR |

### Why tests are skipped today

Tests appear in `SKIP_TESTS` for these reasons:

| Reason | Examples | Proposed label |
|---|---|---|
| Needs an operator not installed on this job | `ossm-grpc-tracing` (OSSM), `export-to-cluster-logging-lokistack` (Loki+CLO), `kafka` (AMQ Streams) | `requires-ossm`, `requires-lokistack`, `requires-kafka` |
| Needs cloud-specific credentials | `awscloudwatchlogs-rolearn*` (AWS STS), `google*` (GCP), `azuremonitorlogs` (Azure) | `requires-aws-sts`, `requires-gcp`, `requires-azure` |
| Not supported on this OCP version | `smoke-ip-families` (dual-stack), `httpRoute` (Gateway API), `golang-flags-cgroup-runtime` | `requires-dual-stack`, `requires-gateway-api`, `min-ocp-version: "4.16"` |
| Not supported on this architecture | Various instrumentation tests on arm64 | `arch: amd64` (existing pattern) |
| Needs specific cluster config | `oidcauthextension` (OIDC), `smoke-ports` | `requires-oidc` |
| Needs cluster-monitoring write access | `prometheusremotewritereceiver-cluster-monitoring`, `awsemfexporter-cluster-monitoring` | `requires-cluster-monitoring-write` |

### Existing label precedent

The operator repo already uses chainsaw test-level labels for filtering:

- `sidecar: native` / `sidecar: legacy` — the step-registry script builds a `--selector` from the OCP version to pick the right sidecar variant.
- `type: aws-sts` — on the `awscloudwatchlogs-rolearn*` tests.

The proposed system extends this pattern to all prerequisites.

## Design

### 1. Tests declare prerequisites via chainsaw labels

In the operator repo, tests that need specific cluster capabilities add `requires-<capability>: "true"` labels:

```yaml
# tests/e2e-openshift/ossm-grpc-tracing/chainsaw-test.yaml
apiVersion: chainsaw.kyverno.io/v1alpha1
kind: Test
metadata:
  name: ossm-grpc-tracing
  labels:
    requires-ossm: "true"
spec:
  ...
```

```yaml
# tests/e2e-openshift/export-to-cluster-logging-lokistack/chainsaw-test.yaml
metadata:
  labels:
    requires-lokistack: "true"
```

Tests without `requires-*` labels run on every job, as they do today.

### 2. CI jobs declare capabilities via a single env var

In `openshift/release`, each CI job replaces its `SKIP_TESTS` with a `CAPABILITIES` env var listing what the job provides:

```yaml
# A basic job (no extra operators)
env:
  CAPABILITIES: base

# A job that installs OSSM
env:
  CAPABILITIES: base,ossm

# A full job with many operators
env:
  CAPABILITIES: base,ossm,lokistack,kafka,aws-sts,cluster-monitoring-write
```

The `base` capability is implicit and means "standard OCP cluster with the OTel operator installed." It could be omitted, but listing it makes the contract explicit.

### 3. The step-registry script builds the selector

The test runner script (in `openshift/release` step registry) reads `CAPABILITIES` and builds a chainsaw `--selector` expression that excludes tests whose `requires-*` labels aren't satisfied:

```bash
# Parse CAPABILITIES into an array
IFS=',' read -ra caps <<< "${CAPABILITIES:-base}"

# Build selector: for each known requires-* label, if the capability
# is NOT in the caps array, exclude tests with that label.
selector_parts=()
for req in ossm lokistack kafka aws-sts gcp azure dual-stack gateway-api oidc cluster-monitoring-write; do
  if ! printf '%s\n' "${caps[@]}" | grep -qx "${req}"; then
    selector_parts+=("requires-${req}!=true")
  fi
done

# Combine with the existing sidecar selector
selector=$(IFS=','; echo "${selector_parts[*]}")
if [[ -n "${existing_sidecar_selector}" ]]; then
  selector="${existing_sidecar_selector},${selector}"
fi

chainsaw test --selector "${selector}" --test-dir "${main_dirs[@]}" ...
```

The known-capabilities list in the script is the registry of all `requires-*` labels. Adding a new capability means:
1. Add the label to the test(s) in the operator repo.
2. Add the capability name to the registry list in the step-registry script (one-line change in `openshift/release`).
3. Add `CAPABILITIES: base,<new>` to any job that provides it.

Step 2 is a one-time, one-line change per new capability kind, not a per-test change.

### 4. FULL_SUITE becomes auto-discovery

Replace the hardcoded `FULL_SUITE` list with directory auto-discovery:

```bash
# Discover all test suite directories
mapfile -t discovered < <(find tests/ -maxdepth 1 -type d -name 'e2e*' | sort)
```

The special-case ordering (metadata-filters runs after the main batch, tls-profile runs last) moves to a chainsaw label:

```yaml
metadata:
  labels:
    run-phase: post    # run after the main batch
```

### 5. Operator prerequisites config file (optional, future)

A config file in the operator repo maps capability names to operator install specs:

```yaml
# tests/ci-capabilities.yaml
capabilities:
  ossm:
    operators:
      - name: servicemeshoperator
        source: redhat-operators
        channel: stable
        install_namespace: openshift-operators
    setup: tests/ci-setup/ossm.sh   # creates SMCP etc.

  lokistack:
    operators:
      - name: loki-operator
        source: redhat-operators
        channel: stable-6.5
        install_namespace: openshift-operators-redhat
        operator_group: openshift-operators-redhat
      - name: cluster-logging
        source: redhat-operators
        channel: stable-6.5
        install_namespace: openshift-logging
        operator_group: openshift-logging
```

This is a future enhancement. It would let CI jobs say `CAPABILITIES: base,ossm` and have the step-registry script read the operator install specs from the operator repo. For now, `OPERATORS` remains in the CI config.

## Migration

The migration is incremental and backwards-compatible:

### Phase 1: Label tests, keep SKIP_TESTS (operator repo only)

1. Add `requires-*` labels to all tests that appear in any `SKIP_TESTS` list.
2. No changes to `openshift/release`. Both systems coexist: `SKIP_TESTS` still removes directories, labels are present but unused.
3. Validate: `grep -r 'requires-' tests/` matches the union of all `SKIP_TESTS` entries.

### Phase 2: Update step-registry script (release repo, one PR)

1. Add the capability-selector logic to the step-registry scripts (`premerge` and `upstream`).
2. The script reads `CAPABILITIES` if set, falls back to the existing `SKIP_TESTS` behavior if not.
3. Replace `FULL_SUITE` with auto-discovery.

### Phase 3: Migrate jobs from SKIP_TESTS to CAPABILITIES (release repo, one PR)

1. For each job, replace `SKIP_TESTS` with `CAPABILITIES` listing what the job installs.
2. Remove `SKIP_TESTS` env vars.
3. `RUN_TESTS` jobs (pre-merge smoke) stay as-is; they don't use the full suite.

### Phase 4: Capabilities config file (operator repo, future)

1. Add `tests/ci-capabilities.yaml` mapping capability names to operator install specs.
2. Update the step-registry script to read it.
3. Remove `OPERATORS` env vars from CI jobs; they say `CAPABILITIES: base,ossm` and the script does the rest.

## Constraints

1. The step-registry scripts are shared across branches (`rhosdt-0.158`, `rhosdt-0.163`, `main`). The fallback to `SKIP_TESTS` in Phase 2 ensures older branches with the old-style config still work.
2. Chainsaw `--selector` uses label selectors with the same syntax as Kubernetes label selectors. The `!=` operator works for excluding tests with a specific label value.
3. The `install-operators` step in the step registry is a generic shared step used by many repos. Changes to it require broader review. The capabilities config file (Phase 4) would use a wrapper step, not modify `install-operators` directly.
4. `RUN_TESTS` pre-merge jobs are unaffected. They name specific tests and bypass the full suite entirely.
