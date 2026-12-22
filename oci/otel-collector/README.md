# OTel Collector

Deploys an OpenTelemetry Collector in the `monitoring` namespace, managed by the `otel-operator` running in `monitoring`. The collector receives OTLP telemetry from all Linkerd-meshed pods across the cluster, processes it, and exports traces/logs to Azure Application Insights and metrics to an Azure Monitor Workspace via Prometheus remote write.

## Architecture

```mermaid
flowchart TB
    subgraph ps["platform-system"]
        hr["HelmRelease\ndis-otel-operator"]
    end

    subgraph mon["monitoring namespace (Linkerd mesh)"]
        op["otel-operator pod\n(syspool)"]
        inst["Instrumentation\ncluster"]
        es["ExternalSecret\napp-insights-connstring"]
        subgraph col["otel-collector pod"]
            recv["Receivers\nOTLP gRPC :4317\nOTLP HTTP :4318"]
            proc_t["Traces pipeline\nmemory_limiter → transform/servicenamespace\n→ resourcedetection/aks → k8sattributes\n→ transform/* → tail_sampling → batch"]
            proc_l["Logs pipelines\nmemory_limiter → transform/servicenamespace\n→ routing/logs → application or Envoy processing\n→ resourcedetection/aks → k8sattributes\n→ transform/drop → batch"]
            proc_m["Metrics pipeline\nOTLP + pod scrape + own :8888\nmemory_limiter → transform/servicenamespace\n→ resourcedetection/aks → k8sattributes\n→ transform/* → batch"]
        end
    end

    subgraph apps["App namespaces"]
        app["Instrumented pods\n(OTLP SDK)"]
    end

    subgraph azure["Azure"]
        kv["Key Vault\n(KV_URI)"]
        ai["Application Insights\n(azuremonitor exporter)"]
        amw["Azure Monitor Workspace\n(prometheusremotewrite exporter)"]
    end

    hr -->|"Flux manages"| op
    op -->|"reconciles OpenTelemetryCollector CR"| col
    inst -.->|"read on pod CREATE"| op
    op -->|"injects OTEL_* env\n(annotated pods)"| app
    kv -->|"ExternalSecret pulls connection string"| es
    es -->|"mounts as k8s Secret"| col
    app -->|"OTLP over Linkerd mTLS"| recv
    recv --> proc_t & proc_l & proc_m
    proc_t -->|"sampled traces"| ai
    proc_l -->|"WARN+ logs"| ai
    proc_m -->|"Workload Identity auth"| amw
```

## Developer View

What an application developer needs to know: annotate your pod template so the operator points your SDK at the collector (or configure the endpoint yourself), optionally label your Deployment to control sampling, and your telemetry will appear in Application Insights (traces/logs) and Azure Monitor Workspace (metrics).

```mermaid
flowchart LR
    subgraph your_app["Your Deployment"]
        sdk["OTLP SDK\n(traces · logs · metrics)"]
        label["metadata.labels\ndis.otel/sampling: all"]
    end

    subgraph collector["otel-collector  ·  monitoring namespace"]
        direction TB
        ep["otel-collector:4317 gRPC\notel-collector:4318 HTTP"]

        subgraph sampling["Trace tail sampling"]
            s1["default routes → 1%"]
            s2["dis.otel/sampling=all → 100%"]
            s3["/health · /metrics · /kuberneteswrapper/* → 0.1%"]
            s4["ERROR status → 100%\nenvoy 4xx → 10%"]
            s5["latency ≥ 1s → 100%"]
        end

        enrich["k8sattributes enrichment\nadds: namespace · pod · deployment\nnode · service.name"]
        filter["filter/logs\ndrops below WARN severity"]
    end

    subgraph azure["Azure observability"]
        ai["Application Insights\nTraces & Logs"]
        amw["Azure Monitor Workspace\nMetrics (Prometheus)"]
    end

    sdk -->|"OTLP gRPC :4317 or HTTP :4318\nover Linkerd mTLS\n(transparent to SDK)"| ep
    label -.->|"read by k8sattributes\npromoted to span attribute"| enrich
    ep --> enrich
    enrich --> sampling
    enrich --> filter
    sampling -->|"sampled spans"| ai
    filter -->|"WARN+ log records"| ai
    enrich -->|"all metrics"| amw
```

### Automatic SDK configuration

Add one annotation to your pod template and the `otel-operator` injects the SDK environment from `Instrumentation/cluster` (`base/instrumentation.yaml`) when each pod is created. Only environment variables are injected — no init containers, sidecars or volumes — so your application keeps shipping its own OpenTelemetry SDK.

```yaml
spec:
  template:
    metadata:
      annotations:
        instrumentation.opentelemetry.io/inject-sdk: "monitoring/cluster"
        # only for pods with more than one application container
        instrumentation.opentelemetry.io/container-names: "app"
      labels:
        app.kubernetes.io/name: access-management
        app.kubernetes.io/version: "1.4.2"
```

What each selected container gets:

| Variable | Value |
|----------|-------|
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://otel-collector.monitoring.svc.cluster.local:4317` |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | `grpc` |
| `OTEL_SERVICE_NAME` | Derived — see *Service name* below |
| `OTEL_RESOURCE_ATTRIBUTES` | `k8s.namespace.name`, `k8s.pod.name`, `k8s.pod.uid`, `k8s.container.name`, `k8s.node.name`, `service.instance.id`, `service.namespace`, `service.version` (the `app.kubernetes.io/version` label, else the image tag), plus the name and UID of the owning workload (`k8s.deployment.*`, `k8s.replicaset.*`, `k8s.statefulset.*`, `k8s.daemonset.*`, `k8s.job.*`, `k8s.cronjob.*`) |
| `OTEL_PROPAGATORS` | `tracecontext,baggage` |
| `OTEL_TRACES_SAMPLER` | `parentbased_always_on` — the sampling decision is made by the collector's tail sampling |
| `OTEL_RESOURCE_ATTRIBUTES_POD_NAME`, `OTEL_RESOURCE_ATTRIBUTES_POD_UID`, `OTEL_RESOURCE_ATTRIBUTES_NODE_NAME` | Downward API values that `OTEL_RESOURCE_ATTRIBUTES` refers to |
| `OTEL_POD_IP`, `OTEL_NODE_IP` | The pod and node IP, from the downward API |

Once your telemetry looks right, delete the hand-written equivalents: `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_PROTOCOL`, `OTEL_SERVICE_NAME`, `POD_UID` and `OTEL_RESOURCE_ATTRIBUTES`. If your `OTEL_RESOURCE_ATTRIBUTES` carries keys of its own, such as `deployment.environment`, first move them to `resource.opentelemetry.io/<key>: <value>` pod annotations; the operator turns those into resource attributes.

**Service name** — the first match wins:

1. `OTEL_SERVICE_NAME` already set on the container
2. The `resource.opentelemetry.io/service.name` pod annotation
3. The `app.kubernetes.io/instance` label, then the `app.kubernetes.io/name` label
4. The owning Deployment, ReplicaSet, StatefulSet, DaemonSet, CronJob or Job, then the pod or container name

Helm sets `app.kubernetes.io/instance` to the release name, and it is checked **before** `app.kubernetes.io/name`. If your release name is not your service name, pin it with `resource.opentelemetry.io/service.name: <name>`. Otherwise the service is renamed in Application Insights, and dashboards and alerts keyed on the old name stop matching.

**Service identity** — your service keeps its name: Application Insights `cloud_RoleName` and the Azure Monitor Workspace `job` label stay equal to the service name. (The operator also sets `service.namespace`, which the exporters would prefix to both; the collector drops it again — see *Service Identity* under How It Works.) One exception: if you already set `service.namespace` to your own namespace yourself, it is indistinguishable from the operator's value and is dropped too, so your role name loses its `<namespace>.` prefix. Use a different value to keep a namespaced name. What does change for everyone is the instance: the operator sets `service.instance.id` to `<namespace>.<pod>.<container>`, which becomes `cloud_RoleInstance` in Application Insights and the `instance` label in the Azure Monitor Workspace.

**Rules**

- The annotation and labels go on `spec.template.metadata`, **not** on the Deployment's own `metadata`. This is the most common mistake.
- Injection happens when a pod is **created**. Adding the annotation to a pod template rolls the workload out as usual, but a change to `Instrumentation/cluster` reaches running pods only once they are recreated, e.g. with `kubectl rollout restart`.
- The operator fills in only the variables your container does not set in `env`, one at a time. Values from `envFrom` (a ConfigMap or Secret) are not seen, and the injected `env` entries override them, so move `OTEL_*` settings into `env` before opting in. Set `OTEL_EXPORTER_OTLP_ENDPOINT` and `OTEL_EXPORTER_OTLP_PROTOCOL` together or not at all: set only `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf` and you still get the gRPC endpoint on port 4317.
- `OTEL_RESOURCE_ATTRIBUTES` is merged rather than skipped: the operator appends its attributes to yours, leaving out keys you already set — except `k8s.pod.name`, `k8s.pod.uid` and `k8s.node.name`, which are appended again with the same values. You can therefore add the annotation first and delete the hand-written variables in a later change.
- Without `instrumentation.opentelemetry.io/container-names`, only `.spec.containers[0]` is configured. In a Linkerd-meshed pod that is your application container: `linkerd-proxy` runs as a native sidecar in `.spec.initContainers`. If the pod has more than one application container, list them as comma-separated names from `.spec.containers` or `.spec.initContainers`, without spaces. A value that does not match `^[a-zA-Z0-9-,]+$` leaves the pod un-instrumented, and unknown names are skipped.
- Injection fails open. If the operator is unavailable when the pod is created, or the annotation names an `Instrumentation` that does not exist, the pod starts without the variables and no error reaches you. Check the running pod (`kubectl get pod <pod> -o yaml`) after the first rollout.

### Manual SDK configuration

For workloads that do not opt in, set the endpoint yourself. Choose one based on your SDK's transport:
```bash
# gRPC
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector.monitoring.svc.cluster.local:4317

# HTTP
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector.monitoring.svc.cluster.local:4318
```

### Trace sampling

**To increase trace sampling rate** for a noisy-but-important service, add this label to your `Deployment`:
```yaml
metadata:
  labels:
    dis.otel/sampling: all   # sample 100% of non-health/metrics traces
```

Without the label the default rate is **0.1%**. Errors and slow requests (≥ 1 s) are always sampled regardless of the label. Envoy 4xx do not count as errors: traces with one are kept at 10%.

## How It Works

### Operator → Collector

The `otel-operator` is installed via Helm by Flux. Its `HelmRelease` and `HelmRepository` live in `platform-system` (Flux's management namespace) but target the `monitoring` namespace. The operator watches `OpenTelemetryCollector` custom resources and reconciles the collector deployment defined in `base/collector.yaml`. It also serves the admission webhook that injects the SDK configuration from `Instrumentation/cluster` (`base/instrumentation.yaml`) into annotated pods; see `oci/otel-operator/README.md` for the webhooks and their failure modes.

### Identity and Secrets

The `otel-collector` ServiceAccount carries Azure Workload Identity annotations (`CLIENT_ID`, `TENANT_ID`). This identity is used for two things:

- **Key Vault access** — an `ExternalSecret` pulls the Application Insights connection string from Key Vault and mounts it as a Kubernetes Secret consumed by the collector.
- **Azure Monitor Workspace** — the `azureauth` extension uses the federated token to authenticate Prometheus remote write requests.
- **Azure Monitor metrics** (`adminservices` only) — the `azure_monitor` receiver uses the same extension to read the metrics of the DIS DB servers (see *DIS DB Server Metrics*).

### Linkerd Integration

The `monitoring` namespace has `linkerd.io/inject: enabled`, so collector pods are automatically meshed. Pods skip outbound port 443 (Azure Monitor endpoint) to avoid proxy interference with TLS. The `policies/` layer defines two Linkerd `Server` resources that open the OTLP ports (`4317`, `4318`) to all cluster traffic (`cluster-unauthenticated`), allowing any meshed pod across namespaces to send telemetry.

### Pipelines

| Pipeline | Key processors | Exporter |
|----------|---------------|----------|
| Traces | `transform/servicenamespace` (drop operator-set `service.namespace`), `k8sattributes`, `transform/envoy` (legacy Envoy tags → OTel attrs), `transform/azuremonitor` (OTel → legacy attrs), `transform/envoy-dedupe` (drop the legacy duplicates again on Envoy spans), `transform/dis` (sampling hint), `tail_sampling` | `azuremonitor` |
| Logs input | `memory_limiter`, `transform/servicenamespace` before routing to either log pipeline | `routing/logs` connector |
| Logs | `filter/logs` (drop below WARN), `transform/empty-body` (message from `error` or a placeholder, App Insights drops empty ones), `k8sattributes`, `transform/drop` (strip noisy attrs) | `azuremonitor` |
| Envoy access logs | Routed by the `routing/logs` connector on `dis.otel.logtype=envoy-access`. `transform/envoy-accesslog` (severity, `trace_id` attribute → record TraceID so App Insights sets `operation_Id`), `probabilistic_sampler/logs` (4xx kept at 10%), `k8sattributes` | `azuremonitor` |
| Metrics | Receives OTLP and `prometheus/pods` (opted-in pods, Valkey caches and the collector itself). `transform/servicenamespace`, `k8sattributes`, `transform/metrics` (merge resource attrs into datapoint), `transform/drop` | `prometheusremotewrite` |

### Scraping Pods

The collector also pulls Prometheus metrics from pods that opt in. A pod is scraped when it has the label `dis.otel/scrape: "true"` and a container port named `metrics`. The collector reads `/metrics` on that port every 30 seconds and adds the labels `namespace`, `pod` and `container`. Pods without the label, pods without a port named `metrics`, and init containers are not scraped.

The port name makes the target explicit. Port names are unique inside a pod, so a pod has at most one metrics target and no metric is scraped twice.

### Collector Metrics

The collector's own telemetry is served on `:8888` at `level: normal`. The `otelcol` job in `prometheus/pods` scrapes it and sends it to the Azure Monitor Workspace with everything else, labelled `job="otelcol"`, `namespace` and `pod`. The operator's `ServiceMonitor` is turned off (`enableMetrics: false`): it is a `monitoring.coreos.com` resource, which AKS managed Prometheus never reads. Because the metrics leave through the collector itself, they stop when the collector or its remote write is down.

The series that show lost data (Azure Monitor Workspace names: counters end in `_total`):

| Metric | Means |
|--------|-------|
| `otelcol_processor_tail_sampling_sampling_trace_dropped_too_early_total` | Traces evicted before a sampling decision; `num_traces` is too small |
| `otelcol_processor_tail_sampling_sampling_traces_on_memory` | Traces waiting for a decision; compare with `num_traces` |
| `otelcol_receiver_refused_spans_total`, `otelcol_receiver_refused_metric_points_total`, `otelcol_receiver_refused_log_records_total` | Data refused by `memory_limiter` |
| `otelcol_exporter_send_failed_spans_total`, `otelcol_exporter_send_failed_metric_points_total`, `otelcol_exporter_send_failed_log_records_total` | Data the exporters gave up on |
| `otelcol_exporter_queue_size` / `otelcol_exporter_queue_capacity` | Exporter backlog |

A second job, `caches`, scrapes the Valkey pods of every dis-cache-operator `Cache` the same way, selected by the label `valkey.io/cluster`, and adds the Cache name as the label `cache`. The valkey-operator sets the pod labels itself and passes no label through from the Cache, so these pods cannot opt in with `dis.otel/scrape`. The job goes away once it can.

### Envoy Spans

Envoy — and therefore every `envoy-proxy` fronting a Gateway — still tags spans with the pre-1.0 OpenTracing names (`http.method`, `http.url`, `http.status_code`) and sends every one of them as a string ([envoyproxy/envoy#30821](https://github.com/envoyproxy/envoy/issues/30821)). The `azuremonitor` exporter reads only the stable semantic conventions, and needs `http.request.method` before it will treat a span as HTTP at all, so untranslated Envoy spans land in Application Insights as a request literally named `ingress`, with no URL, no client IP and a `resultCode` taken from the span status instead of the HTTP status.

`transform/envoy` translates the tags on any span carrying `component=proxy` — including the `Int()` conversion the status code needs — so Envoy requests render like the Traefik ones. It pairs with `telemetry.tracing.tags` on the `eg` EnvoyProxy in `oci/envoy-gateway`, which supplies the few attributes that are not recoverable here because Envoy never puts them on the upstream (egress) span.

### Service Identity

Workloads that opt into the operator's SDK injection get `service.namespace` set to their Kubernetes namespace. Both exporters build the service's identity from it: `azuremonitor` would report `cloud_RoleName` as `<namespace>.<service>`, and `prometheusremotewrite` would label series `job="<namespace>/<service>"`. Opting in would then rename the service in Application Insights and the Azure Monitor Workspace, breaking dashboards and alerts keyed on the old name.

`transform/servicenamespace` drops `service.namespace` when it equals `k8s.namespace.name`. It runs before `k8sattributes`, so that `k8s.namespace.name` can only have come from the SDK itself — in practice from the operator. Services that set their own `service.namespace` keep it, unless the value is their own namespace and the SDK also sends `k8s.namespace.name`, as every opted-in workload's does.

### Studio Traefik Forwarding

Only in the `apps` overlay. Altinn Studio's runtime sends its telemetry to its own collector (`otel-router` in `runtime-obs`), so without Traefik's spans its traces stop at the gateway. The `traces/studio` and `metrics/studio` pipelines receive the same OTLP traffic as `traces` and `metrics`, keep only spans and metrics with `service.name=traefik` (`filter/studio-traefik`) and export them to `otel-router.runtime-obs.svc.cluster.local:4317` (`otlp/studio`). `metrics/studio` does not read `prometheus/pods`.

| Step | Why |
|------|-----|
| Before `tail_sampling` and `transform/*` | Studio samples whole traces itself and needs the original attributes and metric names |
| `resourcedetection/aks`, `k8sattributes` | `k8s.cluster.name` and `k8s.pod.uid`; `otel-router` receives the spans through Linkerd and cannot tell which pod they came from |
| `batch`, then `otlp/studio` with a 20 000-item queue | A slow or unavailable `otel-router` does not hold up the `otlp` receiver or the Application Insights and Prometheus pipelines. Failed exports are retried for up to 60 s; once the queue (spans and data points) is full, new data for Studio is dropped |

Studio allows the `monitoring` namespace through the NetworkPolicy on `otel-router`. Dropped and failed data shows up as `otelcol_exporter_enqueue_failed_{spans,metric_points}_total` and `otelcol_exporter_send_failed_{spans,metric_points}_total` with `exporter="otlp/studio"`.

### Tail Sampling Strategy

| Policy | Condition | Rate |
|--------|-----------|------|
| `default` | Normal routes, no `dis.otel/sampling: all` label | 0.1% |
| `sample-all` | Deployment has label `dis.otel/sampling: all` | 100% |
| `heavy-sampling` | Routes `/metrics`, `/health` (and their sub-paths), `/kuberneteswrapper/*` | 0.01% |
| `always-sample-errors` | Span status is ERROR, except Envoy spans with a 4xx | 100% |
| `sample-envoy-4xx` | Envoy span with a 4xx (Envoy marks them ERROR) | 10% |
| `always-sample-slow-requests` | Span duration ≥ 1000 ms | 100% |

Spans are held for `decision_wait` (10 s) and a decision is made for the whole trace. At most `num_traces` (50 000) traces are held at once. When the buffer is full, the oldest trace is dropped before any policy runs, errors included, so the buffer must exceed new traces per second × 10 s. Memory limit and `GOMEMLIMIT` are sized for it. Sampled decisions are cached, so late spans of a sampled trace are kept. Unsampled decisions are not cached: a late span, such as the root of a request slower than 10 s, is judged on its own by the error and latency policies.

The collector runs as one replica because every span of a trace must reach the same instance. Scaling out needs a trace-ID-routing tier in front.

The sampling hint is propagated via the `dis.otel/sampling` label on the Deployment, read by the `k8sattributes` processor and promoted to a span attribute by `transform/dis`.

### DIS DB Server Metrics

The `adminservices` overlay adds the `azure_monitor` receiver. Every 60 seconds it reads Azure Monitor metrics of the DIS DB servers (Azure Database for PostgreSQL flexible servers) and sends them through the metrics pipeline to the Azure Monitor Workspace. Azure cannot export these metrics to a workspace itself.

| Azure metric | Aggregations | Series in the workspace start with |
|--------------|--------------|-----------------------------------|
| `active_connections` | Average, Maximum | `azure_active_connections_average`, `azure_active_connections_maximum` |
| `cpu_percent` | Average | `azure_cpu_percent_average` |
| `is_db_alive` | Maximum | `azure_is_db_alive_maximum` |
| `memory_percent` | Average | `azure_memory_percent_average` |
| `storage_percent` | Maximum | `azure_storage_percent_maximum` |

The remote write exporter can add a unit suffix to a name. The labels `name` and `resource_group` identify the server.

The receiver has no subscription or resource group in its configuration. It finds each server that the collector identity can read, so the role assignment of the identity is the switch. The identity needs these actions on the resource group of the servers:

- `Microsoft.DBforPostgreSQL/flexibleServers/read`
- `Microsoft.Insights/metricDefinitions/read`
- `Microsoft.Insights/metrics/read`

Without the role assignment, the receiver finds no server and sends nothing. The receiver reads the list of servers again every 30 minutes, so a new server or a new role assignment can take that long to show.

`max_connections` is not collected. Azure reports it every 30 minutes and the receiver keeps the Azure timestamp, so the workspace can reject the sample as too old.

## Variables

| Variable | Default | Required | Description |
|----------|---------|----------|-------------|
| `CLIENT_ID` | — | Yes | Azure Workload Identity client ID for the `otel-collector` ServiceAccount |
| `TENANT_ID` | — | Yes | Azure tenant ID for the `otel-collector` ServiceAccount |
| `KV_URI` | — | Yes | Azure Key Vault URI used by ExternalSecret to fetch the App Insights connection string |
| `AMW_WRITE_ENDPOINT` | — | Yes | Azure Monitor Workspace Prometheus remote write endpoint |

## Layers

| Path | Description |
|------|-------------|
| `base` | Core resources: namespace, `OpenTelemetryCollector` CR, `Instrumentation` CR, ServiceAccount, ClusterRole/Binding, ExternalSecret |
| `multitenancy` | Includes `base` + `policies`; entry point for Flux multitenancy deployments |
| `apps` | Extends `base` with the `traces/studio` and `metrics/studio` pipelines forwarding Traefik spans and metrics to Altinn Studio (see *Studio Traefik Forwarding*), and syncs the App Insights connection string into `flux-system` |
| `policies` | Linkerd `Server` resources opening OTLP ports 4317 and 4318 to cluster-wide traffic |
| `adminservices` | Overlay that extends the collector with a `prometheus/headscale` receiver scraping Headscale metrics and an `azure_monitor` receiver reading the metrics of the DIS DB servers |
