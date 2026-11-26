# Log-based metrics COO proof of concept

These manifests demonstrate Loki recording rules remote-writing log-based
metrics to a dedicated Cluster Observability Operator (COO) Prometheus, then
displaying them in a Perses dashboard.

```text
RecordingRule -> Loki Ruler -> COO Prometheus -> Perses dashboard
```
## Prerequisites

- COO is installed.
- A LokiStack named `lokistack-dev` exists in `openshift-logging` with rules
  enabled and configured to select the `RecordingRule` in `loki-rules.yaml`.
- The cluster has a `gp3-csi` StorageClass, or `coo.yaml` is adjusted to use
  an available StorageClass.

## Apply

Apply the resources in this order:

```bash
oc apply -f hack/log-based-metrics/coo.yaml
oc apply -f hack/log-based-metrics/loki-rules.yaml
oc apply -f hack/log-based-metrics/perses.yaml
```

- `coo.yaml` creates the dedicated `loki-log-metrics` namespace and
MonitoringStack.
- `loki-rules.yaml` configures the Loki Ruler and recording
rules.
- `perses.yaml` creates the datasource and dashboard in the same
namespace.

