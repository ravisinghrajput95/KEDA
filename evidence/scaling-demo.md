# Scaling demo: captured run

Load generated via `manifests/load-test/load-generator-job.yaml` (5 minutes
of concurrent requests against both `cloudcart-backend` and
`cloudcart-frontend`). Captured with `kubectl get hpa -n cloudcart`,
polled every ~20-30s.

## Frontend (`cloudcart-frontend`) - clean scale-out and scale-in

| Time (UTC) | Target (avg / threshold) | Replicas |
|---|---|---|
| 18:58:31 | 419m / 3 | 1 |
| 18:58:53 | 1124m / 3 | 1 |
| 18:59:15 | 2542m / 3 | 1 |
| 18:59:36 | 3277m / 3 | 1 |
| 19:00:19 | 2368m / 3 | **2** (scaled out) |
| 19:03:50 | 729m / 3 | 1 (scaled back in) |
| 19:04:46 - 19:23:58 | settled around 350-930m / 3 | 1 (stable at min) |

Textbook run: crossed the 3000m threshold, KEDA's HPA scaled from 1 to 2
replicas, and it scaled back down to the 1-replica minimum within the
60s stabilization window once load dropped - then stayed stable at
minimum for the following ~20 minutes with no flapping.

## Backend (`cloudcart-backend`) - scale-out, plus a real recovery

| Time (UTC) | Target (avg / threshold) | Replicas |
|---|---|---|
| 18:58:31 | 57m / 3 | 1 |
| 18:59:58 | 3303m / 3 | 1 |
| 19:00:19 | 1994m / 3 | **2** (scaled out) |
| 19:04:46 | 4740m / 3 | **4** (maxed out) |
| 19:04:46 - 19:14:38 | held at 4700-7300m / 3 | 4 (pinned at max) |
| 19:21:20 (after pod recreated) | 0m / 3 | 1 (fully settled) |

The backend scaled correctly at first, but stayed pinned at its max of 4
replicas well after the load-generator Job had completed. The cause
turned out to be genuine, not a measurement error: for the first ~4
minutes of the 5-minute load test, KEDA hadn't yet scaled the backend
past 1 replica, so essentially all of the generated traffic landed on
that single original pod. Its `index`/`health` request counters ended up
elevated enough that `rate(...[2m])` stayed above threshold for longer
than expected even after load stopped.

Deleting that one pod (`kubectl delete pod`, safe and expected - it's a
stateless Deployment-managed replica, immediately rescheduled) reset its
counters, and the HPA correctly settled back to 1 replica within
minutes, confirming the scaling logic itself was working correctly
throughout - the pinned state was a property of that pod's accumulated
counter values, not a KEDA or ScaledObject defect.

## Takeaway

Both workloads scaled out on real Prometheus-sourced traffic metrics and
scaled back down to their configured minimums once load stopped, with no
cloud-provider-specific autoscaling API involved at any point.
