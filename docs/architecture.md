# Architecture

```mermaid
flowchart LR
    subgraph cluster["Kubernetes cluster (any managed K8s: GKE / EKS / AKS)"]
        subgraph cloudcart["namespace: cloudcart"]
            backend["cloudcart-backend\nDeployment"]
            hpa["HPA\n(managed by KEDA)"]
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
        backend -- "/metrics\n(cloudcart_http_requests_total)" --> prom
        operator -- "PromQL query" --> prom
        operator -- "creates/manages" --> hpa
        hpa -- "scales" --> backend
        metrics -. "external.metrics.k8s.io" .- hpa
    end
```

## How it works

1. `cloudcart-backend` already exposes a Prometheus counter, `cloudcart_http_requests_total`, scraped every 15s by the cluster's Prometheus.
2. A KEDA `ScaledObject` defines a `prometheus` trigger that queries the request rate directly from Prometheus - no cloud-provider metrics API is involved anywhere in this path.
3. KEDA translates the `ScaledObject` into a standard Kubernetes `HorizontalPodAutoscaler`, which scales the `cloudcart-backend` Deployment based on the query result.
4. A `Job` generates HTTP load against the backend to drive the metric above threshold and trigger scale-out; once the Job finishes, traffic drops and KEDA scales back down to the configured minimum.

## Why this is cloud-agnostic

- KEDA is installed via its standard Helm chart - identical on any managed Kubernetes cluster.
- The metrics source is a self-hosted Prometheus (`kube-prometheus-stack`), not a managed/hosted monitoring product - it runs the same way on GKE, EKS, AKS, or bare-metal.
- The trigger is a plain PromQL query against an application-level metric, not a cloud provider's monitoring API.
- Nothing in this path (KEDA, Prometheus, the ScaledObject, the target Deployment) depends on GKE-specific APIs or node autoscaling.
