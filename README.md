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

## Repository layout

```
manifests/
  keda/
    values.yaml                        # Helm values for the KEDA chart
  scaledobject/
    cloudcart-backend-scaledobject.yaml # KEDA ScaledObject (Prometheus trigger)
  load-test/
    load-generator-job.yaml            # Job that drives traffic to trigger scale-out
docs/
  architecture.md                      # Architecture diagram and explanation
evidence/
  scaling-demo.md                      # Captured output from a live scaling run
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

2. **Create the ScaledObject**

   ```bash
   kubectl apply -f manifests/scaledobject/cloudcart-backend-scaledobject.yaml
   ```

   This scales `cloudcart-backend` (in the `cloudcart` namespace) between
   1 and 4 replicas based on:

   ```
   sum(rate(cloudcart_http_requests_total{endpoint!="metrics.prometheus_metrics"}[2m]))
   ```

3. **Generate load and observe scaling**

   ```bash
   kubectl apply -f manifests/load-test/load-generator-job.yaml
   kubectl get hpa -n cloudcart -w
   ```

   See [`evidence/scaling-demo.md`](evidence/scaling-demo.md) for a
   captured run showing the scale-out and scale-in.

## Cleanup

```bash
kubectl delete -f manifests/load-test/load-generator-job.yaml
kubectl delete -f manifests/scaledobject/cloudcart-backend-scaledobject.yaml
helm uninstall keda -n keda
kubectl delete namespace keda
```
