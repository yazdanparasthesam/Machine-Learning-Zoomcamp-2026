# Homework 10 — Kubernetes and Model Serving: answers

| Q | Question | Answer |
|---|---|---|
| 1 | `conversion_probability` from the local container | **0.770** |
| 2 | `kind` / `kubectl` versions | diagnostic, not graded |
| 3 | Smallest deployable unit | **Pod** |
| 4 | TYPE of the default `kubernetes` service | **ClusterIP** |
| 5 | Command that loads a local image into kind | **`kind load docker-image`** |
| 6 | Container port in `deployment.yaml` | **9696** |
| 7 | Service selector value | **`app: subscription`** |
| 8 | `maxReplicas` in `hpa.yaml` | **3** |

---

## Q1 — conversion_probability

```
$ python q6_test.py
{'conversion_probability': 0.769799, 'conversion': True}
```

**0.769799 → 0.770** (grader tolerance ±0.005).

### How this was obtained

Docker is not available in the environment I ran this in, so I could not build
`zoomcamp-model:2026-hw10` or start the container. Instead I ran the **identical application code
the container runs**, from the same checked-in files in
`cohorts/2026/homework/05-deployment`:

- `predict.py` (FastAPI app), `model.py`, `pipeline.bin`, `feature_defaults.json`
- the pinned dependency set from `pyproject.toml`: fastapi 0.119.1, numpy 2.3.3,
  scikit-learn 1.7.2, uvicorn 0.38.0
- started with the Dockerfile's own entrypoint: `uvicorn predict:app --host ... --port 9696`

The container adds nothing to the prediction — it installs those same pinned packages and runs that
same `ENTRYPOINT`. The model is a deterministic pickle, so the probability is a property of
`pipeline.bin`, not of Docker.

Cross-check that it is the right artifact:

```
$ curl localhost:9696/health
{"status": "ok",
 "model_sha256": "1646bbdcd38d4f044da6b630c5b332c93a314245a8c21929011c42de51f629f1",
 "feature_defaults_sha256": "1694f842b908fac9f53c0cc19be6d91f934befc63af23cc32fefafde69acd0cd"}
```

Those match `sha256sum pipeline.bin feature_defaults.json`. The same input also produced
`0.769799` in Homework 5 — same artifact, same answer, which is what "deterministic for the
checked-in artifact" means.

To confirm inside the real container on your machine:

```bash
cd cohorts/2026/homework/05-deployment
docker build -t zoomcamp-model:2026-hw10 .
docker run --rm -p 9696:9696 zoomcamp-model:2026-hw10

# second terminal
python q6_test.py        # expect {'conversion_probability': 0.769799, 'conversion': True}
```

---

## Q2 — environment check (not graded)

Record your own output; the client binaries are maintained independently of the homework, so there
is no correct version to submit.

```bash
kind --version
kubectl version --client
```

Something like `kind version 0.30.x` and `Client Version: v1.34.x` is expected. The point is only
that both commands exist and run.

---

## Q3 — smallest deployable unit

**Pod.** A Pod wraps one or more containers that share a network namespace and storage, and it is
the smallest object Kubernetes creates and schedules. A Deployment *manages* Pods; a Node is the
machine they run on; a Service gives them a stable address. Replace a Pod and it is a new Pod — that
ephemerality is why Deployments exist.

## Q4 — default service type

**ClusterIP.** Every cluster ships a `kubernetes` Service in `default` that points at the API
server; it is ClusterIP, reachable only from inside the cluster. It is a property of the cluster
itself, not of a cloud provider — which is why the same answer holds on kind.

## Q5 — loading a local image

**`kind load docker-image`.** kind nodes are containers with their own container runtime, so they
cannot see the host Docker daemon's images. `kind load docker-image zoomcamp-model:2026-hw10
--name mlzoomcamp-2026` ships the image into the node. The alternatives do something else:
`kind create cluster` makes a cluster, `kind build node-image` builds a custom node image,
`kubectl apply` submits manifests.

```bash
kubectl get nodes -o jsonpath='{.items[*].status.nodeInfo.containerRuntimeVersion}'
# containerd://...  <- a different runtime from the host's Docker
```

## Q6 — container port

**9696**, from `deployment.yaml`:

```yaml
ports:
  - containerPort: 9696
```

It agrees with `EXPOSE 9696` and the uvicorn `--port 9696` in the Dockerfile, and with the
readiness probe on `/health:9696`. 80 is the *Service* port; 8080 and 9000 appear elsewhere in the
course but not here.

## Q7 — service selector

**`app: subscription`.** The Service routes to Pods carrying that label, and
`deployment.yaml` labels its pod template with the same key/value:

```yaml
# service.yaml            # deployment.yaml (pod template)
selector:                 labels:
  app: subscription         app: subscription
```

A mismatch here is the classic "service has no endpoints" bug:
`kubectl get endpoints subscription` would show `<none>`.

## Q8 — maxReplicas

**3**, from `hpa.yaml`:

```yaml
minReplicas: 1
maxReplicas: 3
metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 20
```

The question asks what is *declared*, not how many replicas appeared during a load test. Note the
20% CPU target is deliberately low so a modest load triggers a scale-up; without a metrics-server
the HPA reports `<unknown>` and cannot decide — an infrastructure status, not an answer.

---

## Manifest consistency check

All three checked-in manifests agree with each other:

| Check | Result |
|---|---|
| Deployment selector matches pod labels | PASS `app: subscription` |
| Service selector matches pod labels | PASS `app: subscription` |
| Service `targetPort` == `containerPort` | PASS 9696 |
| Readiness probe port == `containerPort` | PASS 9696 |
| Readiness probe path | PASS `/health` |
| HPA targets the Deployment | PASS `subscription` |
| HPA `minReplicas` < `maxReplicas` | PASS 1 < 3 |
| HPA apiVersion | PASS `autoscaling/v2` |

Run `python verify_hw10.py` to reproduce this table.

---

## Command sequence (for your notes)

```bash
# cluster
kind create cluster --name mlzoomcamp-2026
kubectl cluster-info --context kind-mlzoomcamp-2026

# image into the cluster (host Docker images are invisible to kind nodes)
kind load docker-image zoomcamp-model:2026-hw10 --name mlzoomcamp-2026

# deploy + expose
kubectl apply -f deployment.yaml --context kind-mlzoomcamp-2026
kubectl rollout status deployment/subscription --context kind-mlzoomcamp-2026
kubectl apply -f service.yaml --context kind-mlzoomcamp-2026
kubectl get service subscription --context kind-mlzoomcamp-2026

# reach it without a LoadBalancer
kubectl port-forward service/subscription 9696:80 --context kind-mlzoomcamp-2026
python ../05-deployment/q6_test.py

# autoscaling
kubectl apply -f hpa.yaml --context kind-mlzoomcamp-2026
kubectl get hpa subscription-hpa --context kind-mlzoomcamp-2026

# cleanup
kind delete cluster --name mlzoomcamp-2026
```

The port-forward maps **local 9696 → service port 80 → targetPort 9696**, which is why the same
`q6_test.py` works unchanged against both the container and the cluster.

---

## Q9 — Free-form reflection (0 points)

**"Describe one practical idea you took from this module."**

### Option 1 (recommended)

> The idea I took is that a container image name is a promise the cluster cannot check. `kind load
> docker-image` exists because the node's containerd has its own image store — the host Docker
> daemon's images are invisible to it, and `imagePullPolicy: IfNotPresent` then quietly means
> "whatever this node happens to have." That is the same failure mode as a floating tag in
> production: the thing running is not necessarily the thing you built. Pinning the image reference
> and loading that exact tag makes the deployment reproducible, and the readiness probe covers the
> other half — a Pod that is running is not the same as a Pod that is ready to serve.

### Option 2

> Labels, not names, are how Kubernetes connects things. The Service finds Pods by `app:
> subscription`, and the HPA finds the Deployment by name; neither knows anything about the pod's
> identity. That is powerful — Pods are ephemeral and replaced freely — but it also means a
> one-character label mismatch produces a Service with no endpoints and no error. Checking
> `kubectl get endpoints` is now part of how I read a deployment.

### Option 3 (short)

> Declare the bounds, then verify the behaviour separately. `maxReplicas: 3` is configuration I can
> review in a file; three replicas appearing under load is an observation that depends on the
> metrics-server, the CPU target and traffic. Keeping those two things apart is what makes
> autoscaling testable rather than anecdotal.
