# Architecture

```mermaid
flowchart LR
    subgraph cluster["Kubernetes cluster (any managed K8s: GKE / EKS / AKS)"]
        subgraph cloudcart["namespace: cloudcart (Istio STRICT mTLS)"]
            backend["cloudcart-backend\nDeployment"]
            frontend["cloudcart-frontend\n+ nginx-exporter sidecar"]
            hpaB["HPA (backend)\nmanaged by KEDA"]
            hpaF["HPA (frontend)\nmanaged by KEDA"]
            loadgen["load-generator\nJob"]
        end

        subgraph monitoring["namespace: monitoring"]
            prom["Prometheus\n(kube-prometheus-stack)"]
        end

        subgraph kedans["namespace: keda"]
            operator["KEDA Operator"]
            metrics["KEDA Metrics\nAPI Server"]
        end

        loadgen -- "HTTP traffic" --> backend
        loadgen -- "HTTP traffic" --> frontend
        backend -- "/metrics via Istio\n:15020/stats/prometheus\n(cloudcart_http_requests_total)" --> prom
        frontend -- "/metrics via Istio\n:15020/stats/prometheus\n(nginx_http_requests_total)" --> prom
        operator -- "PromQL query" --> prom
        operator -- "creates/manages" --> hpaB
        operator -- "creates/manages" --> hpaF
        hpaB -- "scales" --> backend
        hpaF -- "scales" --> frontend
        metrics -. "external.metrics.k8s.io" .- hpaB
        metrics -. "external.metrics.k8s.io" .- hpaF
    end
```

## How it works

1. `cloudcart-backend` already exposes a Prometheus counter, `cloudcart_http_requests_total`. `cloudcart-frontend` doesn't expose any metrics natively (it's a plain nginx static-file server), so an `nginx-prometheus-exporter` sidecar was added, scraping nginx's `stub_status` and re-exposing it as `nginx_http_requests_total`.
2. Both metrics are scraped every 15s and land in the cluster's Prometheus.
3. A KEDA `ScaledObject` per workload defines a `prometheus` trigger that queries the request rate directly from Prometheus - no cloud-provider metrics API is involved anywhere in this path.
4. KEDA translates each `ScaledObject` into a standard Kubernetes `HorizontalPodAutoscaler`, which scales the target Deployment based on the query result.
5. A `Job` generates HTTP load against both workloads to drive their metrics above threshold and trigger scale-out; once the Job finishes, traffic drops and KEDA scales back down to the configured minimum.

## A wrinkle: scraping through Istio STRICT mTLS

The `cloudcart` namespace runs Istio with a `PeerAuthentication` set to `STRICT`, meaning every pod only accepts mTLS-authenticated connections. Prometheus itself is not part of the mesh (no sidecar), so a plain `ServiceMonitor`/`PodMonitor` hitting an app port or the exporter port directly gets connection-reset by the pod's Envoy sidecar.

The working path instead relies on Istio's automatic Prometheus-annotation merge: pods carrying `prometheus.io/scrape`, `prometheus.io/path`, and `prometheus.io/port` annotations get those annotations transparently rewritten by Istio's sidecar injector to point scraping at Envoy's own `:15020/stats/prometheus` endpoint, which is explicitly exempt from mTLS enforcement. Envoy fetches the real target internally over localhost (unaffected by mTLS, since it's the same pod) and merges it into that endpoint. Both `cloudcart-backend` and `cloudcart-frontend` use this same annotation-based path - it's the mechanism the backend was already relying on, and the frontend patch (`manifests/frontend-metrics/frontend-deployment-patch.yaml`) replicates it rather than using a CRD-based ServiceMonitor/PodMonitor.

## Database autoscaling: intentionally out of scope

`postgres` runs as a single-replica `StatefulSet` with a `volumeClaimTemplate`. Adding replicas through KEDA (or any autoscaler) would provision each new replica its own **empty** PVC, not a copy of existing data - Postgres has no built-in replication, so a second replica is just an unrelated, unseeded database sharing a Service name with the real one. The `postgres` Service load-balances across all matching pods, so this would silently route some queries to an empty database. Real database autoscaling requires actual replication (e.g. Patroni, CloudNativePG) configured first; that's a separate project from this POC, so `postgres` is intentionally left out of the autoscaling scope here.

## Why this is cloud-agnostic

- KEDA is installed via its standard Helm chart - identical on any managed Kubernetes cluster.
- The metrics source is a self-hosted Prometheus (`kube-prometheus-stack`), not a managed/hosted monitoring product - it runs the same way on GKE, EKS, AKS, or bare-metal.
- The trigger is a plain PromQL query against an application-level metric, not a cloud provider's monitoring API.
- Nothing in this path (KEDA, Prometheus, the ScaledObject, the target Deployment) depends on GKE-specific APIs or node autoscaling.
