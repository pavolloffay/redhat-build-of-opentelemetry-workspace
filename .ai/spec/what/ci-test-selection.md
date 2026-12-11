# CI Test Selection

Label-driven test prerequisite system for the OpenTelemetry operator e2e tests.

## Intent

Today every test with a cluster prerequisite (OSSM, Kafka, Loki, AWS credentials, specific OCP version features) requires a synchronized PR to `openshift/release` to add it to `SKIP_TESTS` on every CI job that lacks that prerequisite. The test code lives in the operator repo, but the prerequisite operator installations and the skip lists both live in `openshift/release`. This coupling means adding a single test can touch 10+ jobs across three config files in a separate repository.

The goal is to let tests declare their own prerequisites in the operator repo, and let CI jobs declare what they provide, so the test runner matches them at runtime. Adding a test with new prerequisites becomes an operator-repo-only change.

## Goals

1. A new test with prerequisites requires no PR to `openshift/release` to update skip lists (a new job profile that provisions something new, like OSSM, still needs a release repo PR for the job definition and step scripts — the saving is eliminating per-job `SKIP_TESTS` edits).
2. Tests that run everywhere today continue to run everywhere with no label changes.
3. The system is auditable: `grep -r 'requires-' tests/` shows every prerequisite in the operator repo.
4. CI jobs in `openshift/release` shrink from per-test skip lists to a short capabilities declaration. Note: not all skip entries can be replaced by labels — OCP version-gated tests, branch skips, and FIPS-incompatible tests remain in per-job `SKIP_TESTS`. See the skip reasons table for the full breakdown.

## Non-goals

- Replacing the `RUN_TESTS` mechanism for pre-merge smoke jobs. Those jobs deliberately run a small explicit set and don't use the full suite.
- Moving cluster-level config (OCP version, cloud, architecture, cluster claims, timeouts) out of `openshift/release`.
- Modifying the shared `install-operators` step in the step registry (used by 37+ repos). Operator auto-installation uses a wrapper step that calls `install-operators` internally.

## Anti-goals

- Tests that silently skip themselves when a prerequisite is missing, with no record in the job output. Every skip must be logged. Note: chainsaw's `--selector` silently drops non-matching tests during discovery without naming them. The step-registry script must log which tests are excluded and why (e.g. by scanning test labels before invoking chainsaw and printing the excluded test names).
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

| Reason | Examples | Count (rhosdt-0.163) | Proposed label |
|---|---|---|---|
| Needs an operator not installed on this job | `ossm-grpc-tracing` (OSSM), `export-to-cluster-logging-lokistack` (Loki+CLO), `kafka` (AMQ Streams) | 19 | `requires-operator-servicemeshoperator`, `requires-operator-loki-operator`, `requires-operator-cluster-logging`, `requires-operator-amq-streams` |
| Needs cloud-specific credentials | `awscloudwatchlogs-rolearn*` (AWS STS), `google*` (GCP), `azuremonitorlogs` (Azure) | (included above) | `requires-aws-sts`, `requires-gcp`, `requires-azure` |
| Not supported on this branch | `instrumentation-go`, `instrumentation-ruby*`, `instrumentation-php*`, `golang-flags-cgroup-runtime` — skipped on every job of a branch | 16 | `not-supported: "true"` (set on the `rhosdt-*` branch, not on `main`) |
| Not supported on this OCP version | `httpRoute` (Gateway API, ≥4.16), `targetallocator-prometheuscr` (≥4.18), `*-cluster-monitoring` (≥5.0), `kafka` (≥4.14) | 11 | Remains in per-job `SKIP_TESTS` (no existing mechanism for version-gated test selection via labels) |
| Not supported on this architecture | `targetallocator-features`, `instrumentation-multi-multicontainer`, `instrumentation-nginx*`, `instrumentation-dotnet*`, `instrumentation-apache*`, `must-gather` | 6 | `arch: amd64` — script reads node architecture and adds `arch!=amd64` on arm64 clusters |
| Incompatible with FIPS | `oidcauthextension`, `smoke-ports` — skipped only on `e2e-ocp-4-20-fips` | 2 | `skip-fips: "true"` — script detects cluster FIPS mode and excludes these tests |
| Needs cluster-monitoring write access | `prometheusremotewritereceiver-cluster-monitoring`, `awsemfexporter-cluster-monitoring` | (included in OCP version) | `requires-cluster-monitoring-write` |

### Existing label precedent

The operator repo already uses chainsaw test-level labels for filtering:

- `sidecar: native` / `sidecar: legacy` — the step-registry script builds a `--selector` from the OCP version to pick the right sidecar variant.
- `type: aws-sts` — on the `awscloudwatchlogs-rolearn*` tests.

The proposed system extends this pattern to all prerequisites.

### Label naming conventions

All labels are chainsaw test-level labels in `metadata.labels` of `chainsaw-test.yaml` files.

| Prefix / Name | Format | Value | Matched by | Prior art | Example tests |
|---|---|---|---|---|---|
| `requires-operator-<subscription>` | `requires-operator-` + OLM subscription name | `"true"` | `CAPABILITIES` env var + `ci-capabilities.yaml` | None. Today operators are listed in `OPERATORS` JSON env var per job, and tests that need them are excluded via per-job `SKIP_TESTS`. | `ossm-grpc-tracing` → `requires-operator-servicemeshoperator`, `export-to-cluster-logging-lokistack` → `requires-operator-loki-operator` + `requires-operator-cluster-logging`, `kafka` → `requires-operator-amq-streams` |
| `requires-<capability>` | lowercase, hyphenated | `"true"` | `CAPABILITIES` env var | `type: aws-sts` label exists on `awscloudwatchlogs-rolearn*` tests but is not used for selection today. | `awscloudwatchlogs-rolearn*` → `requires-aws-sts`, `google*` → `requires-gcp`, `azuremonitorlogs` → `requires-azure`, `*-cluster-monitoring` → `requires-cluster-monitoring-write` |
| `arch` | fixed key | architecture name (e.g. `amd64`) | Script reads node architecture | None. Today arm64 exclusions are via per-job `SKIP_TESTS` on `e2e-ocp-4-18-arm64`. | `targetallocator-features`, `instrumentation-multi-multicontainer`, `instrumentation-nginx*`, `instrumentation-dotnet*`, `instrumentation-apache*`, `must-gather` |
| `skip-fips` | fixed key | `"true"` | Script detects FIPS mode | None. Today FIPS exclusions are via `SKIP_TESTS` on `e2e-ocp-4-20-fips`. | `oidcauthextension`, `smoke-ports` |
| `not-supported` | fixed key | `"true"` | Always excluded | None. Today these are per-job `SKIP_TESTS` entries duplicated across all jobs on a branch. | `instrumentation-go`, `instrumentation-ruby*`, `instrumentation-php*`, `golang-flags-cgroup-runtime` (on `rhosdt-*` branches) |
| `sidecar` | fixed key | `native` or `legacy` | Existing sidecar selector | **Existing.** Step-registry script compares OCP version (≥4.16 → `sidecar!=legacy`, <4.16 → `sidecar!=native`). | `smoke-sidecar`, `smoke-sidecar-other-namespace`, `create-pm-prometheus-exporters` |
| `run-phase` | fixed key | `post` | Script ordering logic | Partially existing. Today `FULL_SUITE` ordering and special-case code in the script handles metadata-filters and tls-profile ordering. | `metadata-filters`, `tls-profile` |

**Rules**:
- `requires-operator-*` uses the OLM subscription name (e.g. `servicemeshoperator`, not `ossm`). This maps directly to what `ci-capabilities.yaml` installs.
- `requires-<capability>` (without `-operator-`) is for non-operator prerequisites like cloud credentials or cluster config.
- One label per prerequisite. A test needing both Loki and CLO gets both `requires-operator-loki-operator: "true"` and `requires-operator-cluster-logging: "true"`.
- Tests without any `requires-*`, `arch`, `skip-fips`, or `not-supported` labels run on every job.

## Design

### 1. Tests declare prerequisites via chainsaw labels

In the operator repo, tests declare their prerequisites via labels:

```yaml
# tests/e2e-openshift/ossm-grpc-tracing/chainsaw-test.yaml
apiVersion: chainsaw.kyverno.io/v1alpha1
kind: Test
metadata:
  name: ossm-grpc-tracing
  labels:
    requires-operator-servicemeshoperator: "true"
spec:
  ...
```

```yaml
# tests/e2e-openshift/export-to-cluster-logging-lokistack/chainsaw-test.yaml
metadata:
  labels:
    requires-operator-loki-operator: "true"
    requires-operator-cluster-logging: "true"
```

```yaml
# tests/e2e-otel/awscloudwatchlogs-rolearn-stsauth/chainsaw-test.yaml
metadata:
  labels:
    requires-aws-sts: "true"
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
  CAPABILITIES: base,servicemeshoperator

# A full job with many operators
env:
  CAPABILITIES: base,servicemeshoperator,loki-operator,cluster-logging,amq-streams,aws-sts,cluster-monitoring-write
```

The `base` capability is implicit and means "standard OCP cluster with the OTel operator installed." It could be omitted, but listing it makes the contract explicit.

### 3. The step-registry script builds the selector

The test runner script (in `openshift/release` step registry) reads `CAPABILITIES` and dynamically discovers `requires-*` labels from the test files, then builds a chainsaw `--selector` expression that excludes tests whose prerequisites aren't satisfied:

```bash
# Parse CAPABILITIES into an array
IFS=',' read -ra caps <<< "${CAPABILITIES:-base}"

# Discover requires-operator-* labels (operator dependencies).
mapfile -t operator_reqs < <(
  find tests/ -name 'chainsaw-test.yaml' -exec \
    yq -r '.metadata.labels // {} | keys[] | select(startswith("requires-operator-"))' {} + \
  | sed 's/^requires-operator-//' | sort -u
)

# Discover requires-* labels (non-operator capabilities), excluding requires-operator-*.
mapfile -t capability_reqs < <(
  find tests/ -name 'chainsaw-test.yaml' -exec \
    yq -r '.metadata.labels // {} | keys[] | select(startswith("requires-"))
      | select(startswith("requires-operator-") | not)' {} + \
  | sed 's/^requires-//' | sort -u
)

# Build selector: exclude tests whose operator or capability prerequisites
# are not in the job's CAPABILITIES.
selector_parts=()
excluded_tests=()
for op in "${operator_reqs[@]}"; do
  if ! printf '%s\n' "${caps[@]}" | grep -qx "${op}"; then
    selector_parts+=("requires-operator-${op}!=true")
    while IFS= read -r test_file; do
      excluded_tests+=("SKIP $(dirname "${test_file}"): requires-operator-${op} not in CAPABILITIES")
    done < <(grep -rl "requires-operator-${op}" tests/ --include='chainsaw-test.yaml')
  fi
done
for req in "${capability_reqs[@]}"; do
  if ! printf '%s\n' "${caps[@]}" | grep -qx "${req}"; then
    selector_parts+=("requires-${req}!=true")
    while IFS= read -r test_file; do
      excluded_tests+=("SKIP $(dirname "${test_file}"): requires-${req} not in CAPABILITIES")
    done < <(grep -rl "requires-${req}" tests/ --include='chainsaw-test.yaml')
  fi
done

# Detect cluster architecture and exclude arch-specific tests
node_arch=$(oc get nodes -o jsonpath='{.items[0].status.nodeInfo.architecture}' 2>/dev/null || echo "amd64")
if [[ "${node_arch}" != "amd64" ]]; then
  selector_parts+=("arch!=amd64")
fi

# Detect FIPS mode and exclude FIPS-incompatible tests
if [[ "$(oc get infrastructure cluster -o jsonpath='{.status.controlPlaneTopology}' 2>/dev/null)" ]] && \
   oc get nodes -o jsonpath='{.items[0].status.nodeInfo.operatingSystem}' 2>/dev/null | grep -q fips; then
  selector_parts+=("skip-fips!=true")
fi

# Log all excluded tests
printf '%s\n' "${excluded_tests[@]}"

# Combine with the existing sidecar selector
selector=$(IFS=','; echo "${selector_parts[*]}")
if [[ -n "${existing_sidecar_selector}" ]]; then
  selector="${existing_sidecar_selector},${selector}"
fi

chainsaw test --selector "${selector}" --test-dir "${main_dirs[@]}" ...
```

Adding a new capability means:
1. Add the label to the test(s) in the operator repo.
2. Add `CAPABILITIES: base,<new>` to any job that provides it.

No fixed registry to maintain — the script discovers `requires-*` labels from the tests themselves. A test labeled with a capability that no job provides will be excluded everywhere (not silently run and fail).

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

### 5. Operator prerequisites config file

A config file in the operator repo maps OLM subscription names to their install specs. The step-registry script reads it and installs the operators that match the job's `CAPABILITIES`, replacing the per-job `OPERATORS` env var in `openshift/release`.

```yaml
# tests/ci-capabilities.yaml
operators:
  servicemeshoperator:
    source: redhat-operators
    channel: stable
    install_namespace: openshift-operators
    setup: tests/ci-setup/ossm.sh   # post-install setup (creates SMCP etc.)

  loki-operator:
    source: redhat-operators
    channel: stable-6.5
    install_namespace: openshift-operators-redhat
    operator_group: openshift-operators-redhat

  cluster-logging:
    source: redhat-operators
    channel: stable-6.5
    install_namespace: openshift-logging
    operator_group: openshift-logging

  amq-streams:
    source: redhat-operators
    channel: stable
    install_namespace: openshift-operators
```

The step-registry script reads `CAPABILITIES`, matches entries against `ci-capabilities.yaml`, collects the operator list, and passes it to the shared `install-operators` step (which remains unchanged — it already accepts a JSON `OPERATORS` input). The script acts as a wrapper: it translates capability/subscription names into the `install-operators` JSON format and invokes the shared step.

This means CI jobs declare only `CAPABILITIES: base,servicemeshoperator` — the operator repo owns both the test labels and the operator install specs. Adding a new test with a new prerequisite operator is an operator-repo-only change: add the `requires-operator-<subscription>` label, add the operator entry to `ci-capabilities.yaml`, done.

Non-operator capabilities (e.g. `cluster-monitoring-write`, `aws-sts`) appear in `CAPABILITIES` but not in `ci-capabilities.yaml` — they control test selection only, not operator installation.

The `base` capability is implicit and does not appear in `ci-capabilities.yaml` — the OTel operator itself is installed by a separate step.

## What stays in `SKIP_TESTS`

Not everything moves to labels. These remain as per-job `SKIP_TESTS` entries in `openshift/release`:

- **OCP version-gated tests** (`httpRoute`, `targetallocator-prometheuscr`, `*-cluster-monitoring`, `kafka`) — no existing mechanism for version-based label selection.
- **Stale entries** (e.g. `smoke-ip-families` has no test to label) — should be cleaned up.
- `RUN_TESTS` pre-merge jobs are unaffected. They name specific tests and bypass the full suite entirely.

## Scope: All Test Runners

The label system should be consumed by all runners of these tests, not just the `openshift/release` step-registry scripts:

- **Konflux e2e pipeline** (`distributed-tracing-qe`): has its own `skip_tests` list and LokiStack check for OCP ≤4.16. Should read `requires-*` labels instead.
- **IBM P/Z runs**: currently pick test directories by hand. Should read `arch` and `requires-*` labels.
- **Upstream step** (`openshift/release`): replaces `tests/e2e-otel` with the copy from `distributed-tracing-qe` main, so labels on `e2e-otel` tests must land in `distributed-tracing-qe` for the upstream jobs to pick them up.

Having every runner read the same labels is the biggest payoff of this design.

## Constraints

1. The step-registry scripts are shared across branches (`rhosdt-0.158`, `rhosdt-0.163`, `main`). The script falls back to `SKIP_TESTS` when `CAPABILITIES` is not set, so older branches with the old-style config still work.
2. Chainsaw `--selector` uses label selectors with the same syntax as Kubernetes label selectors. The `!=` operator works for excluding tests with a specific label value. Architecture and FIPS checks are done by the script reading cluster state, not the selector.
3. The `install-operators` step in the step registry is a generic shared step used by 37+ repos. It is not modified. The step-registry script reads `ci-capabilities.yaml`, translates capabilities into the JSON format `install-operators` expects, and invokes it.
4. `RUN_TESTS` pre-merge jobs are unaffected. They name specific tests and bypass the full suite entirely.
