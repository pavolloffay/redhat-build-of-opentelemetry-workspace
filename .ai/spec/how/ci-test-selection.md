# CI Test Selection — Implementation

Navigation guide for the label-driven test prerequisite system. See `what/ci-test-selection.md` for the design.

## Files That Change

### Operator repo (`open-telemetry-opentelemetry-operator`)

| File | Change |
|---|---|
| `tests/e2e-openshift/ossm-grpc-tracing/chainsaw-test.yaml` | Add `requires-ossm: "true"` label |
| `tests/e2e-openshift/export-to-cluster-logging-lokistack/chainsaw-test.yaml` | Add `requires-lokistack: "true"` label |
| `tests/e2e-openshift/kafka/chainsaw-test.yaml` | Add `requires-kafka: "true"` label |
| `tests/e2e-otel/awscloudwatchlogs-rolearn*/chainsaw-test.yaml` | Add `requires-aws-sts: "true"` label |
| `tests/e2e-otel/google*/chainsaw-test.yaml` | Add `requires-gcp: "true"` label |
| `tests/e2e-otel/azuremonitorlogs/chainsaw-test.yaml` | Add `requires-azure: "true"` label |
| `tests/e2e-otel/oidcauthextension/chainsaw-test.yaml` | Add `requires-oidc: "true"` label |
| `tests/e2e-otel/prometheusremotewritereceiver-cluster-monitoring/chainsaw-test.yaml` | Add `requires-cluster-monitoring-write: "true"` label |
| `tests/e2e-otel/awsemfexporter-cluster-monitoring/chainsaw-test.yaml` | Add `requires-cluster-monitoring-write: "true"` label |
| `tests/e2e/smoke-ip-families/chainsaw-test.yaml` | Add `requires-dual-stack: "true"` label |
| `tests/e2e/httpRoute/chainsaw-test.yaml` | Add `requires-gateway-api: "true"` label |
| `tests/e2e-openshift/must-gather/chainsaw-test.yaml` | Add `arch: amd64` label (skipped on arm64) |
| Various instrumentation tests | Add `arch: amd64` label where skipped on arm64 |

### Release repo (`openshift/release`)

| File | Change |
|---|---|
| `ci-operator/step-registry/distributed-tracing/tests/opentelemetry/premerge/distributed-tracing-tests-opentelemetry-premerge-commands.sh` | Add capability-selector logic, auto-discovery, `SKIP_TESTS` fallback |
| `ci-operator/step-registry/distributed-tracing/tests/opentelemetry/upstream/distributed-tracing-tests-opentelemetry-upstream-commands.sh` | Same changes (the two scripts are near-identical) |
| `ci-operator/config/openshift/open-telemetry-opentelemetry-operator/*__art-build.yaml` | Replace `SKIP_TESTS` with `CAPABILITIES` per job |
| `ci-operator/config/openshift/open-telemetry-opentelemetry-operator/*__upstream.yaml` | Replace `SKIP_TESTS` with `CAPABILITIES` per job |

## Capability Registry

The step-registry script maintains the list of known capability names. Each name maps to a `requires-<name>` chainsaw label.

```
ossm lokistack kafka aws-sts gcp azure dual-stack gateway-api oidc cluster-monitoring-write
```

Adding a new capability: add the name to the list in the script, label the test(s), and set `CAPABILITIES` on any job that provides it.

## Job-to-Capabilities Mapping

Current jobs and what they would declare:

| Job | Current OPERATORS | CAPABILITIES |
|---|---|---|
| `e2e-pre-merge` | (none, uses RUN_TESTS) | N/A — keeps `RUN_TESTS` |
| `e2e-ocp-4-12` | tempo, amq-streams, cert-manager | `base,kafka` |
| `e2e-ocp-4-18-arm64` | tempo, amq-streams, cert-manager | `base,kafka` |
| `e2e-ocp-4-20-fips` | tempo, amq-streams, COO, loki, cluster-logging, cert-manager | `base,kafka,lokistack,cluster-monitoring-write` |
| `e2e-ocp-5-0` | tempo, amq-streams, cert-manager | `base,kafka` |
| `e2e-ocp-4-22` (upstream) | tempo, amq-streams, COO, cluster-logging, loki, cert-manager | `base,kafka,lokistack,cluster-monitoring-write` |
| `e2e-ossm` | servicemeshoperator | `base,ossm` |
