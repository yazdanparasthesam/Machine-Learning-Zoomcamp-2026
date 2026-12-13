# Homework 10 — step by step

Your layout:

```
.../10-Kubernetes/hw10/homework-files/
├── 05-deployment/         <- the API (Dockerfile, pipeline.bin, q6_test.py, ...)
├── deployment.yaml
├── service.yaml
├── hpa.yaml
└── homework10.ipynb
```

Set two variables once, in the terminal you keep for Kubernetes:

```bash
BASE="/media/yazadanparast/09128281811/learning/MLZoomcamp2026/10-Kubernetes/hw10/homework-files"
DEPLOY="$BASE/05-deployment"
K8S="$BASE"
CTX="--context kind-mlzoomcamp-2026"
```

> Every `kubectl` command below carries `$CTX`. That is deliberate — it guarantees you never touch
> another local cluster by accident.

---

## Setup — shell variables (before Stage 0)

![Setting BASE, DEPLOY, CTX and K8S](images/stage-00-setup.png)

Four variables, set once:

```bash
BASE="/media/yazadanparast/09128281811/learning/MLZoomcamp2026/10-Kubernetes/hw10/homework-files"
DEPLOY="$BASE/05-deployment"
CTX="--context kind-mlzoomcamp-2026"
K8S="$BASE"
```

**Checkpoint.** `echo "$BASE"` must print one uninterrupted path — the terminal wraps the long line
onto two display lines, which is cosmetic and harmless, but a real newline inside the quotes would
truncate it.

```bash
echo "$BASE"
ls "$DEPLOY"
```

> ⚠️ **These variables exist only in that one terminal window.** You will use at least three of
> them (build/run, `q6_test.py`, `port-forward`), and a new tab starts empty — `$CTX` would expand
> to nothing and `kubectl` would silently target whatever cluster is current.
>
> Either paste the four lines into each new terminal, or set them permanently once:
>
> ```bash
> cat >> ~/.bashrc <<'EOF'
> BASE="/media/yazadanparast/09128281811/learning/MLZoomcamp2026/10-Kubernetes/hw10/homework-files"
> DEPLOY="$BASE/05-deployment"
> CTX="--context kind-mlzoomcamp-2026"
> K8S="$BASE"
> EOF
> source ~/.bashrc
> ```

---

## Stage 0 — Prerequisites (5 min)

![Docker client check and the 05-deployment contents](images/stage-00-prerequisites.png)

```bash
docker info --format 'server {{.ServerVersion}}'
ls -a "$DEPLOY"
```

**Checkpoint 1 — the daemon, not just the client.**

`docker info | head -5` only prints the **Client** block, so a daemon failure appears further down
and `head` hides it. Ask for the server version directly:

```bash
docker info --format 'server {{.ServerVersion}}'
# 29.2.1        <- daemon reachable
# (or: "Cannot connect to the Docker daemon ...")
```

Docker version 29.2.1 is fine for this homework — `kind` only needs a working daemon.

**Checkpoint 2 — the build inputs.**

`ls -a` (the `-a` matters, `.python-version` is hidden) must show:

```
Dockerfile  pyproject.toml  uv.lock  .python-version
model.py  predict.py  pipeline.bin  feature_defaults.json  q6_test.py
```

> ⚠️ **`uv.lock` and `.python-version` are required.** The Dockerfile starts with
> `COPY pyproject.toml uv.lock .python-version ./`, so if either file is absent the build stops
> before it installs anything. The error names whichever file it could not find:
>
> ```
> ERROR: failed to compute cache key: failed to calculate checksum of ref ...: "/uv.lock": not found
> ERROR: failed to compute cache key: failed to calculate checksum of ref ...: "/.python-version": not found
> ```
>
> `.python-version` is a **dotfile** — a plain `ls`, or copying files with a file manager that
> hides dotfiles, will silently miss it. `uv` reads it to pick the interpreter for `uv sync`.
>
> If they are missing from your copy, fetch them — with an **explicit** `-o`, so the file cannot
> land in whatever directory you happen to be in:
>
> ```bash
> cd "$DEPLOY"
> BASE_REPO="https://raw.githubusercontent.com/DataTalksClub/machine-learning-zoomcamp/main/cohorts/2026/homework/05-deployment"
> curl -fsSL -o uv.lock        "$BASE_REPO/uv.lock"
> curl -fsSL -o .python-version "$BASE_REPO/.python-version"
> ```
>
> **Check all three inputs exist before every build.** Docker reports only *one* missing file per
> attempt, so fixing one error can reveal another:
>
> ```bash
> for f in pyproject.toml uv.lock .python-version; do
>   [ -f "$f" ] && echo "OK   $f" || echo "MISS $f"
> done
> ```
>
> If you already downloaded them but they are not here, they probably landed where you ran `curl`:
>
> ```bash
> find "$BASE" -maxdepth 2 -name 'uv.lock' -o -maxdepth 2 -name '.python-version'
> ```
>
> Expected contents: `uv.lock` is 32,279 bytes and pins `requires-python = "==3.11.*"`;
> `.python-version` contains `3.11.15`.

If Docker needs a start or your user lacks permission:

![Starting the Docker daemon and adding the user to the docker group](images/stage-00-docker-service.png)

```bash
sudo systemctl start docker
sudo systemctl enable docker        # optional: start at boot
sudo usermod -aG docker $USER
```

Both commands are silent on success — no output means it worked.

> ⚠️ **`usermod` does not affect the shell you are sitting in.** Group membership is read when a
> session starts, so the current terminal still lacks it and `docker ps` will say
> `permission denied while trying to connect to the Docker daemon socket`.
>
> Apply it without a full logout:
>
> ```bash
> newgrp docker
> ```
>
> That opens a subshell with the new group. **Your `BASE`/`DEPLOY`/`CTX`/`K8S` variables will not
> follow you into it** unless you put them in `~/.bashrc` (see the Setup section) — so re-check:
>
> ```bash
> echo "$DEPLOY"
> ```
>
> A full log out and back in works too, and is cleaner if you are unsure.

**Checkpoint — prove both at once:**

```bash
groups | grep docker                          # docker
docker info --format 'server {{.ServerVersion}}'
docker run --rm hello-world | head -3
```

The last one is the real end-to-end test: it exercises the daemon *and* your socket permission. If
`hello-world` runs, Stage 1 will work.

---

## Stage 1 — Build the image and answer Q1 (5 min)

```bash
cd "$DEPLOY"
docker build -t zoomcamp-model:2026-hw10 .
```

![Successful docker build](images/stage-01-build.png)

**Checkpoint.** The build ends with `=> => naming to docker.io/library/zoomcamp-model:2026-hw10`
and `[+] Building ... FINISHED`.

The slow step is `RUN uv sync --locked --no-dev` — **36.9 s** of a 40 s build in our run. The two
`FROM` layers are pinned by digest, so they stay cached across rebuilds.

Worth noting the `writing image sha256:...` line. It identifies the exact image, which is useful if
you later want to confirm the cluster is running what you built:

```bash
docker images zoomcamp-model:2026-hw10 --digests
```

```bash
docker run --rm -p 9696:9696 zoomcamp-model:2026-hw10
```

Leave that terminal running. In a **second terminal**:

![Container running uvicorn on port 9696](images/stage-01-run-container.png)

```bash
cd "$DEPLOY"
python q6_test.py
```

![q6_test.py result](images/stage-01-q1-result.png)

**Expected:**

```
{'conversion_probability': 0.769799, 'conversion': True}
```

Two `POST /predict 200 OK` lines in the container log confirm the request really travelled over
HTTP into the container — one per `q6_test.py` run.

**Q1 = 0.770** (round to three decimals; tolerance ±0.005).

> Record the **unrounded** `0.769799` as well. Stage 8 re-runs the same script through the cluster,
> and comparing the full values is a sharper check than comparing two numbers you both rounded.

### Optional health check — proves you are serving the right artifact

```bash
curl -s localhost:9696/health
```

![Health endpoint returning the model digests](images/stage-01-health.png)

![The same request visible in the container log](images/stage-01-health-log.png)

```
{"status":"ok",
 "model_sha256":"1646bbdcd38d4f044da6b630c5b332c93a314245a8c21929011c42de51f629f1",
 "feature_defaults_sha256":"1694f842b908fac9f53c0cc19be6d91f934befc63af23cc32fefafde69acd0cd"}
```

Check them against the files themselves — they must match:

```bash
sha256sum pipeline.bin feature_defaults.json
```

This is stronger evidence than the probability alone: it shows the container is serving the
checked-in `pipeline.bin` and not some retrained copy. The `GET /health` line in the container log
also confirms the request path the Kubernetes readiness probe will use later.

---

### Stop the container before going further

![docker ps showing the container still up](images/stage-01-docker-ps.png)

```bash
docker ps                     # find the CONTAINER ID or NAMES
docker stop <container-id>    # e.g. docker stop 2c36791c9186  (or: docker stop practical_beaver)
docker ps                     # now empty
```

![docker ps after stopping — header only](images/stage-01-container-stopped.png)

An empty table (header only) is the correct result. Port 9696 is free again.

> ⚠️ Leaving it running costs you nothing until Stage 8 — then `kubectl port-forward
> service/subscription 9696:80` fails with `bind: address already in use`, because this container
> still owns 9696. The homework also asks for this explicitly: *"Stop the local container before
> creating the Kubernetes service."*

**Now stop the container** — `Ctrl-C` in the first terminal. The homework asks for this before you
create the Service, and it also frees port 9696 for the port-forward later.

---

## Stage 2 — Install kind and kubectl, answer Q2 (5 min)

Check whether they already exist:

```bash
kind --version
kubectl version --client
```

![kind and kubectl versions](images/stage-02-versions.png)

If both respond, **skip the install below** and go to Stage 3. Our run had:

```
kind version 0.22.0
Client Version: v1.28.4
Kustomize Version: v5.0.4-0.20230601165947-6ce0bf390ce3
```

If either is missing (Linux amd64):

```bash
# kind
curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind

# kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl
```

**Q2** — record the output of:

```bash
kind --version
kubectl version --client
```

```
kind version 0.22.0
Client Version: v1.28.4
```

Not graded. Just keep it in your notes; do **not** submit a version multiple-choice.

> `kind` 0.22.0 and `kubectl` v1.28.4 are older than the newest releases but perfectly usable here:
> `kind load docker-image`, `--context`, `autoscaling/v2` and `port-forward` all exist in these
> versions. Kubernetes supports a client up to one minor version older than the API server, so a
> v1.28 client against the cluster kind 0.22.0 creates (v1.29 by default) is within the supported
> skew. No upgrade needed for this homework.

---

## Stage 3 — Create the cluster (3–5 min)

```bash
kind create cluster --name mlzoomcamp-2026
kubectl cluster-info $CTX
```

![kind create cluster and kubectl cluster-info](images/stage-03-cluster.png)

**Checkpoint.** `kubectl cluster-info` must show a control plane URL on `127.0.0.1:<port>`.
Creating a cluster pulls a node image (~1 GB) the first time, so be patient.

Our run:

```
Set kubectl context to "kind-mlzoomcamp-2026"
Kubernetes control plane is running at https://127.0.0.1:37995
CoreDNS is running at https://127.0.0.1:37995/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

NAME                            STATUS   ROLES           AGE   VERSION
mlzoomcamp-2026-control-plane   Ready    control-plane   52s   v1.29.2
```

`Ready` is what you are waiting for. The node image is `kindest/node:v1.29.2` — which is why the
v1.28.4 `kubectl` from Stage 2 is fine: one minor version behind, inside the supported skew.

---

## Stage 4 — Q4: default service type

```bash
kubectl get services $CTX
```

![kubectl get services on the fresh cluster](images/stage-04-services.png)

**Expected:**

```
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   2m
```

**Q4 = ClusterIP.**

This is the API server's own Service, created with every cluster. ClusterIP means it is reachable
only from inside the cluster — no external IP, no NodePort — which is why the homework uses
`port-forward` later rather than expecting a LoadBalancer address.

---

## Stage 5 — Q5: load the image into the cluster

```bash
kind load docker-image zoomcamp-model:2026-hw10 --name mlzoomcamp-2026
```

![kind load docker-image](images/stage-05-load-image.png)

**Checkpoint.** Ends with:

```
Image: "zoomcamp-model:2026-hw10" with ID sha256:f0b05fc4... not yet present on node
"mlzoomcamp-2026-control-plane", loading...
```

The homework asks which command does this — **`kind load docker-image`**. Why it is needed: kind
nodes are containers with their own containerd, so they cannot see your host Docker daemon's images.

Verify inside the node — this is the proof, not a formality:

```bash
docker exec mlzoomcamp-2026-control-plane crictl images | grep zoomcamp
```

![crictl inside the kind node showing the loaded image](images/stage-05-crictl.png)

```
docker.io/library/zoomcamp-model   2026-hw10   f0b051cf4c23a   700MB
```

`crictl` is containerd's CLI, running **inside the node**. The tag `2026-hw10` and the 700 MB size
are exactly what the Deployment will ask for. If this line is missing, the pod can never start —
no amount of `kubectl apply` will help, because the image simply is not there.

> The ID reported here can differ slightly from Docker's `writing image sha256:...` line: Docker
> shows the config digest, containerd may show another digest for the same image. Compare the
> **tag and size**, not the hash.

---

## Stage 6 — Deploy the API, answer Q6 (2 min)

```bash
kubectl apply -f "$K8S/deployment.yaml" $CTX
kubectl rollout status deployment/subscription $CTX
kubectl get pods $CTX
```

![Applying the deployment and watching the rollout](images/stage-06-deployment.png)

**Expected:**

```
deployment.apps/subscription created
deployment "subscription" successfully rolled out

NAME                            READY   STATUS    RESTARTS   AGE
subscription-5cf9778db6-jvwc2   1/1     Running   0          32s
```

`1/1` is the part that matters. The second number is readiness: the pod only reaches `1/1` once the
`GET /health` probe on port 9696 succeeds, which means the FastAPI app is actually serving — not
merely that the container started. `RESTARTS 0` tells you it never crashed and had to be replaced.

**Q6 = 9696** — from `deployment.yaml`:

```yaml
ports:
  - containerPort: 9696
```

If the Pod is not `Running`, see Troubleshooting at the bottom.

---

## Stage 7 — Expose it, answer Q7 (2 min)

```bash
kubectl apply -f "$K8S/service.yaml" $CTX
kubectl get service subscription $CTX
kubectl get endpoints subscription $CTX
```

![Service created and endpoints resolved](images/stage-07-service.png)

**Expected:**

```
service/subscription created

NAME           TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
subscription   ClusterIP   10.96.183.237   <none>        80/TCP    23s

NAME           ENDPOINTS         AGE
subscription   10.244.0.5:9696   36s
```

**Q7 = `app: subscription`** — the Service selector, which matches the pod template labels in
`deployment.yaml`.

Note the two different ports in that output: the Service listens on **80**, but the endpoint is
**9696**. That is the `port` → `targetPort` mapping, and it is why Stage 8 forwards `9696:80`.

The `ENDPOINTS` line is the real check. `<none>` here would mean the selector matched no pods — a
silent failure, since both `apply` commands succeed either way. Seeing `10.244.0.5:9696` proves the
label wiring works end to end.

---

## Stage 8 — Reach it and confirm the probability matches Q1

In one terminal:

```bash
kubectl port-forward service/subscription 9696:80 $CTX
# Forwarding from 127.0.0.1:9696 -> 9696
```

In a second terminal:

```bash
cd "$DEPLOY"
python q6_test.py
```

![kubectl port-forward holding the tunnel open](images/stage-08-port-forward.png)

![The same client returning the same probability through the cluster](images/stage-08-q6-match.png)

**Expected:** `{'conversion_probability': 0.769799, 'conversion': True}` — identical to Q1, which is
what the homework requires (within 0.005).

The chain is: local `9696` → Service port `80` → `targetPort 9696` → `containerPort 9696`. Three
different numbers, three different jobs.

This equality is the point of the whole exercise. Q1 reached the model through the local container on
localhost; this request travels Service → endpoint → pod → container, an entirely different network
path, and still lands on `0.769799`. Same `pipeline.bin`, same preprocessing, same CPU provider —
so the only thing that could change the number is a misconfiguration, and the number proves there
isn't one.

The port-forward lives only while that terminal command runs. Close it and the requests fail with
connection refused, even though the pod is still healthy.

---

## Stage 9 — Autoscaling, answer Q8 (2 min)

```bash
kubectl apply -f "$K8S/hpa.yaml" $CTX
kubectl get hpa subscription-hpa $CTX
```

![HPA applied and inspected](images/stage-09-hpa.png)

**Expected:**

```
horizontalpodautoscaler.autoscaling/subscription-hpa created

NAME               REFERENCE                 TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
subscription-hpa   Deployment/subscription   <unknown>/20%   1         3         1          27s
```

**Q8 = 3** — from `hpa.yaml`:

```yaml
minReplicas: 1
maxReplicas: 3
```

If the output shows `<unknown>/20%` for TARGETS, the cluster has no metrics-server. That is an
infrastructure status, not a wrong answer — the question asks what is *declared* in the file.

### Optional: making the HPA actually work on kind

Two separate problems stand between `<unknown>` and a real percentage, and on a machine behind a
proxy you will meet both.

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

![Installing metrics-server](images/stage-09-metrics-install.png)

The HPA still reports `<unknown>` at this point.

**Problem 1 — the certificate.** kind's kubelet serves a self-signed certificate, so metrics-server
refuses to scrape it:

```
x509: cannot validate certificate for 172.18.0.x because it doesn't contain any IP SANs
```

One flag fixes it:

```bash
kubectl patch deployment metrics-server -n kube-system --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

![Patching the metrics-server deployment](images/stage-09-metrics-patch.png)

**Problem 2 — the image never pulls.** Both pods sat in `ImagePullBackOff`:

![metrics-server pods in ImagePullBackOff](images/stage-09-metrics-imagepull.png)

`describe` is what reveals the cause:

```bash
kubectl describe pod -n kube-system -l k8s-app=metrics-server | grep -A5 Events
```

![Events showing a proxy connection failure](images/stage-09-metrics-proxy-error.png)

```
Failed to pull image "registry.k8s.io/metrics-server/metrics-server:v0.9.1":
failed to resolve reference ...: failed to do request ...:
proxyconnect tcp: dial tcp 127.0.0.1:10809: connect: connection refused
```

That is the whole story: the host runs a local proxy on `127.0.0.1:10809`, kind copied that proxy
setting into the node's containerd configuration — and **inside the node, `127.0.0.1` is the node
itself**, not your machine. Nothing listens on 10809 there, so every pull dies.

**The fix that worked** — pull on the host (where the proxy *is* reachable), then load the image into
the node:

```bash
IMG=$(kubectl get deployment metrics-server -n kube-system \
      -o jsonpath='{.spec.template.spec.containers[0].image}')
echo "$IMG"

docker pull "$IMG"
kind load docker-image "$IMG" --name mlzoomcamp-2026
kubectl rollout restart deployment/metrics-server -n kube-system
```

![Pulling on the host and loading into the node](images/stage-09-metrics-load.png)

The pods then reach `Running`, and after ~30 s the HPA computes a real percentage:

![HPA reporting 5%/20%](images/stage-09-hpa-working.png)

```
NAME               REFERENCE                 TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
subscription-hpa   Deployment/subscription   5%/20%    1         3         1          14m
```

5% is well below the 20% target, so one replica is correct. A scale-up needs CPU above 20% — the load
loop at the end of this stage drives it there.

> This is the Q5 lesson applied twice in one homework: `kind load docker-image` exists because kind
> nodes cannot see the host Docker daemon's images. With `zoomcamp-model` the cause was simply "not
> loaded yet"; here it was a proxy that only exists on the host — same symptom, same fix.

> None of this affects Q8. `maxReplicas: 3` is declared in the file and is correct regardless of
> whether the cluster can measure CPU.

> ⚠️ **This is where empty shell variables bite.** In a fresh terminal `$K8S` expands to nothing, so
> `kubectl apply -f "$K8S/hpa.yaml"` fails with:
>
> ```
> error: the path "hpa.yaml" does not exist
> ```
>
> The fix is either the relative path (you are already in `homework-files`) or re-setting the
> variables:
>
> ```bash
> echo "$K8S" "$CTX"        # both must be non-empty
> kubectl apply -f hpa.yaml $CTX
> ```
>
> Running without `$CTX` happened to work here only because `kind create cluster` made
> `kind-mlzoomcamp-2026` the current context. Had another cluster been current, that command would
> have silently applied the HPA to the wrong cluster — the exact reason the Setup section keeps
> `--context` explicit.

Optional load test (not graded). In one terminal:

```bash
kubectl get hpa subscription-hpa $CTX --watch
```

In another, with port-forward running:

```bash
for i in $(seq 1 300); do
  curl -s -XPOST localhost:9696/predict \
    -H 'Content-Type: application/json' \
    -d '{"lead_source":"organic_search","industry":"technology","employment_status":"employed","location":"europe","number_of_courses_viewed":4,"annual_income":80304.0,"interaction_count":7,"lead_score":0.74}' > /dev/null
done
```

Watch the REPLICAS column. If TARGETS stays `<unknown>`, install metrics-server first — otherwise
nothing will scale.

---

## Stage 10 — Clean up

```bash
kind delete cluster --name mlzoomcamp-2026
docker ps -a | grep zoomcamp                  # expect no output
kubectl config get-contexts                   # expect no kind-mlzoomcamp-2026
```

![Cluster deleted, no containers, context gone](images/stage-10-cleanup.png)

```
Deleting cluster "mlzoomcamp-2026" ...
Deleted nodes: ["mlzoomcamp-2026-control-plane"]
```

All three checks are clean: the cluster node is gone, no `zoomcamp` container remains, and the
`kind-mlzoomcamp-2026` context has disappeared from `kubectl config get-contexts`.

> ⚠️ Deleting the cluster leaves `current-context` pointing at a context that no longer exists. Check
> with `kubectl config current-context`. Because this kubeconfig also holds other clusters (here
> `cryptom`, `dev-new`, `prod-10g`, `prod-dc1`, `prod-dc2`), set it back **deliberately** rather than
> letting a later command guess: `kubectl config use-context <your-cluster>`.

You can remove the image too if you want the disk space back: `docker rmi zoomcamp-model:2026-hw10`.

---

## Answer sheet

| Q | Answer |
|---|---|
| 1 | **0.770** |
| 2 | your `kind --version` / `kubectl version --client` output (not graded) |
| 3 | **Pod** |
| 4 | **ClusterIP** |
| 5 | **`kind load docker-image`** |
| 6 | **9696** |
| 7 | **`app: subscription`** |
| 8 | **3** |

Submit: <https://datatalks.club/courses/ml-zoomcamp-2026/homework/hw10>

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Cannot connect to the Docker daemon` | daemon not running, or wrong user | `sudo systemctl start docker`, then `newgrp docker` |
| `permission denied ... docker.sock` | user not in `docker` group | `sudo usermod -aG docker $USER`, log out and in |
| Build fails at `uv sync --locked` | `uv.lock` missing in `05-deployment` | fetch it (Stage 0) |
| Build fails: `"/.python-version": not found` | the hidden dotfile `uv` uses to pick Python | `cd "$DEPLOY" && echo "3.11.15" > .python-version`, or `curl -fsSLO "$BASE_REPO/.python-version"` |
| Build fails: `"/uv.lock": not found` | lockfile missing from the build context | `curl -fsSLO "$BASE_REPO/uv.lock"` |
| Pod stuck `ImagePullBackOff` / `ErrImagePull` | image never reached the node | `kind load docker-image ... --name mlzoomcamp-2026`, then `kubectl rollout restart deployment/subscription $CTX` |
| `kubectl get endpoints subscription` → `<none>` | Service selector ≠ pod labels | `kubectl get pods $CTX --show-labels` and compare |
| Port-forward: `address already in use` | the local container still runs on 9696 | stop it: `docker ps` then `docker stop <id>` |
| `kind create cluster` fails, port in use | an older cluster is still running | `kind get clusters`, then `kind delete cluster --name <old>` |
| HPA TARGETS `<unknown>` | no metrics-server | infrastructure status, not graded; optional to install |
| `error: no context exists with the name` | cluster not created / wrong name | `kind get clusters`, recreate with `--name mlzoomcamp-2026` |
| `error: the path "hpa.yaml" does not exist` | `$K8S` is empty in a fresh terminal | `echo "$K8S"`, re-run the Setup lines, or use the relative path |
| `kubectl` acts on an unexpected cluster | `$CTX` empty, so no `--context` was passed | `echo "$CTX"`; always pass `$CTX` explicitly |
| `error: the server doesn't have a resource type "deployment"` | passed a **filename** to `kubectl get`, which expects a resource type | `cat deployment.yaml` to view it, `kubectl get deployment subscription $CTX` to see the workload |
| HPA TARGETS stays `<unknown>` after installing metrics-server | kind kubelet uses a self-signed cert | patch in `--kubelet-insecure-tls` (see Stage 9) |

---

## If something goes wrong: gather evidence first

```bash
kubectl describe pod -l app=subscription $CTX | tail -25
kubectl get events $CTX --sort-by=.lastTimestamp | tail -20
kubectl logs -l app=subscription $CTX
```

Those three commands answer almost every question in the table above — the Events section at the
bottom of `describe pod` is where `ErrImagePull`, probe failures and scheduling problems all surface.
