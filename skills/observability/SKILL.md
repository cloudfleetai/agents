---
name: observability
description: This skill should be used when the user asks about metrics, logs, Kubernetes events, audit logs, Grafana, Prometheus, Loki, OpenTelemetry, or monitoring on Cloudfleet, mentions "Cloudfleet Observability" or "CFOB", asks "who deleted this" or "who changed this", needs logs of a pod that no longer exists, or wants to reduce observability costs.
user-invocable: true
argument-hint: "[what to look up or collect]"
---

# Cloudfleet Observability (CFOB)

CFOB is a managed store for metrics and logs, queried with PromQL and LogQL through the CLI, hosted Grafana, or an API. Every CFKE cluster sends data to it with nothing to install. It also accepts data from outside CFKE.

## Important Notes

- The commands below need CLI **1.17 or newer** (`cloudfleet --version`). If `cloudfleet logs` or `cloudfleet metrics` is an unknown command, ask the user to upgrade (see the `setup` skill).
- **Data belongs to the organization, not to a cluster.** A query without a cluster label covers every cluster. Add `k8s_cluster_uid="<cluster-id>"` to look at one.
- Pass `-o json`, and `--profile` if the user named one. `-q` is a JMESPath projection of the output, not the PromQL or LogQL query, which is a positional argument.
- The Cloudfleet MCP server has no metrics or logs tools. Use the CLI.
- Queries are billed by the data they read. Select a namespace or service, and keep time ranges short.
- Every member of the organization can read all of its metrics and logs. Kubernetes RBAC does not apply.

## What a cluster collects

| Data | Default | Setting under `features` |
| --- | --- | --- |
| Metrics of nodes, pods, containers, Kubernetes objects, API server, Cilium, CoreDNS | Always on | none |
| Node service logs (kubelet, containerd, kernel warnings) and Kubernetes events | Always on | none |
| Pod logs, all namespaces | **Off** | `cfob_workload_logs_enabled: true` |
| Kubernetes audit log and API server log | **Off** | `cfob_audit_logs_enabled: true` |
| Application metrics from `ServiceMonitor` and `PodMonitor` | On for labelled monitors | `cfob_workload_metrics_label_required` (default `true`) |

All three settings are available on **every tier**, Basic included. All collected data counts toward usage, with a free tier that covers the typical volume of the defaults. Send the user to https://cloudfleet.ai/pricing for prices.

**An empty log result often means collection is off.** Before concluding that there are no Pod or audit logs, check the settings:

```bash
cloudfleet clusters describe <cluster-id> -o json -q features
```

### Change a setting

This needs the Administrator role. Collecting more data can add cost, so confirm with the user first. An update replaces the whole cluster configuration, so edit the current one and send all of it back:

```bash
cloudfleet clusters describe <cluster-id> -o json \
  | jq '.features.cfob_audit_logs_enabled = true' \
  | cloudfleet clusters update <cluster-id> -f -
```

It takes effect within a few minutes and does not restart workloads. Turning audit logs on or off replaces the API server, which can close open connections such as `kubectl logs --follow`. The audit log has no entries from before it was turned on. For HCL, see the `terraform` skill.

## Query logs

```bash
cloudfleet logs query '{k8s_cluster_uid="<cluster-id>", k8s_namespace_name="production"} |= "error"' --since 1h --limit 200 -o json
```

The default is the last hour and 100 lines, newest first. The maximum is 5,000 lines and 30 days per query. `--follow` streams new lines until interrupted, so avoid it in unattended runs. `cloudfleet logs label-values service_name --since 24h` lists what exists.

| Source | Selector |
| --- | --- |
| Pod logs | `k8s_namespace_name`, `k8s_pod_name`, `k8s_container_name`, or `service_name` (application name) |
| Kubernetes events | `service_name="kubernetes-events"` |
| Node services | `service_name="kubelet"`, `"containerd"`, `"kernel"`, `"tailscaled"` |
| Audit log | `service_name="kube-apiserver-audit"` |
| API server log | `service_name="kube-apiserver"` |

The labels above go inside the braces. Other fields are structured metadata and go **after** the selector: `k8s_node_name`, `k8s_event_reason`, `k8s_object_kind`, `k8s_object_name`, `detected_level`. The spelling of `detected_level` varies by source, so match it with `(?i)`.

```bash
# Events of one pod, even after it was deleted
cloudfleet logs query '{service_name="kubernetes-events", k8s_namespace_name="<namespace>"} | k8s_object_name="<pod>"' --since 24h -o json

# Kubelet errors on one node
cloudfleet logs query '{service_name="kubelet"} | k8s_node_name="<node>" | detected_level=~"(?i)error"' --since 1h -o json
```

### Audit log: who changed what

The audit log records create, update, patch and delete requests, and reads of Secrets. It does not record other reads or the content of requests, so Secret values never appear. Entries are JSON, so parse them with `| json`:

```bash
# Who deleted something in a namespace
cloudfleet logs query '{service_name="kube-apiserver-audit", k8s_cluster_uid="<cluster-id>"} | json | verb="delete" | objectRef_namespace="<namespace>"' --since 24h -o json
```

Useful fields: `user_username`, `verb`, `objectRef_resource`, `objectRef_namespace`, `objectRef_name`, `responseStatus_code`. Entries contain user names and IP addresses, so do not paste them into tickets or feedback without the user's approval.

## Query metrics

```bash
# Current value
cloudfleet metrics query 'topk(10, sum by (namespace, pod) (container_memory_working_set_bytes{k8s_cluster_uid="<cluster-id>"}))' -o json

# Over time: query, start, end, step
cloudfleet metrics query-range 'sum by (node) (rate(container_cpu_usage_seconds_total[5m]))' 2026-12-29T08:00:00Z 2026-12-29T09:00:00Z 5m -o json
```

Metrics use Prometheus label names, which differ from the log labels: `namespace`, `pod`, `container`, `node`, `job`. Only `k8s_cluster_uid` is the same in both. Samples arrive every 30 seconds, so use at least `[2m]` in `rate()`.

| Question | Query |
| --- | --- |
| Restarts in the last hour | `sum by (namespace, pod) (increase(kube_pod_container_status_restarts_total[1h])) > 0` |
| Why containers last terminated | `kube_pod_container_status_last_terminated_reason` |
| CPU cores per namespace | `sum by (namespace) (rate(container_cpu_usage_seconds_total[5m]))` |
| Requested CPU per namespace | `sum by (namespace) (kube_pod_container_resource_requests{resource="cpu"})` |

`cloudfleet metrics label-values __name__ -o json` lists every metric name.

## Collect application metrics

Create a `ServiceMonitor` (or a `PodMonitor` for pods without a Service). No Prometheus or operator is needed. **The label is required by default; without it the monitor is ignored:**

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app
  labels:
    observability.cfke.io/scrape: "true"
spec:
  selector:
    matchLabels:
      app: my-app
  endpoints:
    - port: metrics # name of the Service port, not its number
```

`no matches for kind "ServiceMonitor"` means the cluster has had no nodes yet: CFKE installs the resource definitions once the first node runs.

After about two minutes, check `up{namespace="<namespace>"}`: `1` is collected, `0` means the target was found but not readable (check port and path), and no result means nothing matched (check the label, selector and port name).

`prometheus.io/scrape` annotations, `ScrapeConfig` and `PrometheusRule` are not supported. For data from outside CFKE, or from applications that push OpenTelemetry, see https://cloudfleet.ai/docs/observability/send-data/opentelemetry/ and https://cloudfleet.ai/docs/observability/send-data/prometheus-remote-write/.

## Grafana

Open it through https://console.cloudfleet.ai/grafana, which signs the user in to the right organization. It has built-in, read-only dashboards; save a copy to change one. The data sources are **Cloudfleet Metrics** and **Cloudfleet Logs**.

## Reduce costs

Find the cause first, for example the metrics with the most series:

```bash
cloudfleet metrics query 'topk(10, count by (__name__) ({__name__=~".+"}))' -o json
```

Then drop what nobody uses with a filter. **A filter applies to every cluster of the organization, and dropped data cannot be recovered.** Run the selector as a query, show the user what it matches, and create the filter only after they agree. Add `k8s_cluster_uid` to limit it to one cluster.

```bash
cloudfleet logs filters create --selector '{k8s_container_name="istio-proxy"}' --description "Service mesh sidecar"
cloudfleet metrics filters create --selector '{__name__=~"go_gc_.+"}' --description "Go GC metrics"
```

Metrics filters accept only `=` and `=~`. Log filters match labels, not structured metadata or line text.

## Limits

- Logs are kept for 31 days, and this cannot be changed. To keep them longer, export them.
- Traces, alerting rules and recording rules are not supported. Do not write a `PrometheusRule` or Grafana alert for CFOB.

Full documentation: https://cloudfleet.ai/docs/kubernetes/observability/overview/ for CFKE clusters and https://cloudfleet.ai/docs/observability/introduction/overview/ for the product.
