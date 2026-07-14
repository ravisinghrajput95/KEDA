# KEDA + Prometheus Autoscaling POC

A cloud-agnostic proof of concept for event-driven pod autoscaling with
[KEDA](https://keda.sh), using a Prometheus application metric as the
scaling trigger instead of a cloud provider's native metrics API.

The goal: demonstrate that KEDA can scale a real workload based on a
real application-level metric (HTTP request rate) using only components
that run identically on any managed Kubernetes cluster - no GKE, EKS,
or AKS-specific APIs anywhere in the scaling path.

## Architecture

See [`docs/architecture.md`](docs/architecture.md) for the full diagram
and data flow. In short:

```
load-generator Job --> cloudcart-backend --> Prometheus --> KEDA Operator --> HPA --> cloudcart-backend replicas
```

## Why this is cloud-agnostic

| Component | What it uses | Portable? |
|---|---|---|
| Autoscaler | KEDA, installed via its standard Helm chart | Yes - same install on any K8s cluster |
| Metrics source | Self-hosted Prometheus (`kube-prometheus-stack`) | Yes - not a managed/hosted monitoring product |
| Trigger | PromQL query against an app-level counter | Yes - no cloud provider metrics API involved |
| Target workload | A standard Kubernetes `Deployment` | Yes - no provider-specific scaling primitives |

## Scope

| Workload | Autoscaled? | Trigger |
|---|---|---|
| `cloudcart-backend` | Yes | PromQL on `cloudcart_http_requests_total` (metric it already exposed) |
| `cloudcart-frontend` | Yes | PromQL on `nginx_http_requests_total` (added via an nginx-prometheus-exporter sidecar) |
| `postgres` | No, by design | See [`docs/architecture.md`](docs/architecture.md#database-autoscaling-intentionally-out-of-scope) - a single-instance Postgres StatefulSet can't be horizontally scaled safely without real replication, which is out of scope for this POC |

## Repository layout

```
manifests/
  keda/
    values.yaml                          # Helm values for the KEDA chart
  scaledobject/
    cloudcart-backend-scaledobject.yaml  # KEDA ScaledObject for the backend (Prometheus trigger)
    cloudcart-frontend-scaledobject.yaml # KEDA ScaledObject for the frontend (Prometheus trigger)
  frontend-metrics/
    nginx-configmap.yaml                 # nginx config template adding a stub_status endpoint
    frontend-deployment-patch.yaml       # Adds the nginx-prometheus-exporter sidecar + scrape annotations
  load-test/
    load-generator-job.yaml              # Job that drives traffic to trigger scale-out
docs/
  architecture.md                        # Architecture diagram and explanation
evidence/
  scaling-demo.md                        # Captured output from a live scaling run
```

## Prerequisites

- A Kubernetes cluster with `kubectl` access
- Helm 3
- A running Prometheus instance in-cluster (this POC uses
  `kube-prometheus-stack`) scraping the target workload
- The target workload exposing a Prometheus metric to scale on
  (here, `cloudcart-backend` already exposes
  `cloudcart_http_requests_total`)

## Deploying

1. **Install KEDA**

   ```bash
   helm repo add kedacore https://kedacore.github.io/charts
   helm install keda kedacore/keda \
     --namespace keda --create-namespace \
     -f manifests/keda/values.yaml
   ```

2. **Add frontend metrics, then create both ScaledObjects**

   The frontend has no metrics of its own, so this adds an
   nginx-prometheus-exporter sidecar and the scrape config it needs first
   (see [`docs/architecture.md`](docs/architecture.md) for why this uses
   annotation-based scraping rather than a ServiceMonitor/PodMonitor):

   ```bash
   kubectl apply -f manifests/frontend-metrics/nginx-configmap.yaml
   kubectl patch deployment cloudcart-frontend -n cloudcart \
     --patch-file manifests/frontend-metrics/frontend-deployment-patch.yaml

   kubectl apply -f manifests/scaledobject/cloudcart-backend-scaledobject.yaml
   kubectl apply -f manifests/scaledobject/cloudcart-frontend-scaledobject.yaml
   ```

   This scales `cloudcart-backend` between 1 and 4 replicas based on:

   ```
   sum(rate(cloudcart_http_requests_total{endpoint!="metrics.prometheus_metrics"}[2m]))
   ```

   and `cloudcart-frontend` between 1 and 3 replicas based on:

   ```
   sum(rate(nginx_http_requests_total[2m]))
   ```

3. **Generate load and observe scaling**

   ```bash
   kubectl apply -f manifests/load-test/load-generator-job.yaml
   kubectl get hpa -n cloudcart -w
   ```

   See [`evidence/scaling-demo.md`](evidence/scaling-demo.md) for a
   captured run showing the scale-out and scale-in.

   **Note:** the frontend patch is layered on top of the Helm-managed
   `cloudcart-frontend` Deployment (the chart has no sidecar hook). If the
   app's own CI/CD pipeline redeploys the frontend later, this patch is
   reverted and needs reapplying.

## Cleanup

```bash
kubectl delete -f manifests/load-test/load-generator-job.yaml
kubectl delete -f manifests/scaledobject/cloudcart-backend-scaledobject.yaml
kubectl delete -f manifests/scaledobject/cloudcart-frontend-scaledobject.yaml
helm uninstall keda -n keda
kubectl delete namespace keda
```

Reverting the frontend sidecar/config changes (optional - safe to leave in place):

```bash
kubectl patch deployment cloudcart-frontend -n cloudcart --type=json -p '[
  {"op":"remove","path":"/spec/template/spec/containers/1"},
  {"op":"remove","path":"/spec/template/spec/volumes/0"}
]'
kubectl delete -f manifests/frontend-metrics/nginx-configmap.yaml
```
