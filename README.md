# ⎈ Task 16: Kubernetes Deployment + Scaling + Rollout

> **DevOps Internship** | ElevateLabs × MSME  
> Deploy scalable Kubernetes workloads and manage rollouts like real production deployments.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Tools & Technologies](#-tools--technologies)
- [Project Structure](#-project-structure)
- [Prerequisites & Installation](#-prerequisites--installation)
- [Step 1 — Create the Deployment YAML](#-step-1--create-the-deployment-yaml)
- [Step 2 — Apply & Verify the Deployment](#-step-2--apply--verify-the-deployment)
- [Step 3 — Inspect Pods & Load Distribution](#-step-3--inspect-pods--load-distribution)
- [Step 4 — Horizontal Scaling](#-step-4--horizontal-scaling)
- [Step 5 — Rolling Update](#-step-5--rolling-update)
- [Step 6 — Rollout History](#-step-6--rollout-history)
- [Step 7 — Rollback to Previous Version](#-step-7--rollback-to-previous-version)
- [Step 8 — Readiness & Liveness Probes](#-step-8--readiness--liveness-probes)
- [Quick Reference Cheatsheet](#-quick-reference-cheatsheet)
- [Interview Questions & Answers](#-interview-questions--answers)
- [Deliverables Checklist](#-deliverables-checklist)

---

## 🎯 Overview

This task covers the full lifecycle of a Kubernetes workload — from writing a `deployment.yml`, applying it to a local cluster, scaling it horizontally, performing a zero-downtime rolling update, viewing rollout history, and rolling back. Health checks (liveness, readiness, and startup probes) are configured to simulate production-grade behavior.

| Attribute            | Value                        |
|----------------------|------------------------------|
| **App**              | `nginx` (1.21 → 1.23)        |
| **Initial Replicas** | 3                            |
| **Scaled To**        | 5                            |
| **Update Type**      | Rolling Update               |
| **Probes**           | Liveness, Readiness, Startup |
| **Cluster**          | Minikube (local)             |

---

## 🛠️ Tools & Technologies

| Tool         | Purpose                            | Install Link |
|--------------|------------------------------------|--------------|
| **Minikube** | Run Kubernetes locally             | [minikube.sigs.k8s.io](https://minikube.sigs.k8s.io/docs/start/) |
| **kubectl**  | Kubernetes CLI to manage resources | [kubernetes.io/docs](https://kubernetes.io/docs/tasks/tools/) |
| **Docker**   | Container runtime for Minikube     | [docs.docker.com](https://docs.docker.com/get-docker/) |

---

## 📁 Project Structure

```
task16-k8s-deployment/
│
├── deployment.yml        # Main Deployment + Service YAML with probes
├── README.md             # This file
└── screenshots/
    ├── 01-cluster-ready.png
    ├── 02-deployment-created.png
    ├── 03-pods-wide.png
    ├── 04-scaled-to-5.png
    ├── 05-rollout-status.png
    ├── 06-rollout-history.png
    ├── 07-rollback.png
    └── 08-probe-events.png
```

---

## ⚙️ Prerequisites & Installation

### 1. Install Minikube

```bash
# Linux
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# macOS (Homebrew)
brew install minikube

# Windows (Chocolatey)
choco install minikube
```

### 2. Install kubectl

```bash
# Linux
curl -LO "https://dl.k8s.io/release/$(curl -sL https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# macOS (Homebrew)
brew install kubectl

# Windows (Chocolatey)
choco install kubernetes-cli
```

### 3. Start the Minikube Cluster

```bash
minikube start --driver=docker --memory=4096 --cpus=2
```

### 4. Verify the Cluster is Ready

```bash
minikube status
kubectl get nodes
```

**Expected output:**

```
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   30s   v1.27.0
```

> ✅ Once you see `Ready`, your cluster is up and all steps below can be executed.

---

## 📄 Step 1 — Create the Deployment YAML

Create a file named `deployment.yml` in your project folder with the following content:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
    environment: dev
  annotations:
    kubernetes.io/change-cause: "Initial deployment with nginx:1.21"
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx           # Must exactly match template labels below
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # Allow 1 extra pod above desired during update
      maxUnavailable: 1    # Allow 1 pod to be unavailable during update
  template:
    metadata:
      labels:
        app: nginx
        environment: dev
    spec:
      containers:
        - name: nginx
          image: nginx:1.21
          ports:
            - containerPort: 80
          resources:
            requests:
              memory: "64Mi"
              cpu: "100m"
            limits:
              memory: "128Mi"
              cpu: "200m"

          # ── LIVENESS PROBE ──────────────────────────────────────
          # Kubernetes RESTARTS the container if this probe fails.
          # Detects: deadlocks, frozen processes, crashed app.
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10   # Wait 10s after container starts
            periodSeconds: 15         # Check every 15 seconds
            failureThreshold: 3       # Restart after 3 consecutive failures
            timeoutSeconds: 5

          # ── READINESS PROBE ─────────────────────────────────────
          # Kubernetes REMOVES pod from Service load balancer if fails.
          # Detects: app warming up, overloaded, temporarily unavailable.
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5    # Check sooner than liveness
            periodSeconds: 10
            failureThreshold: 3
            timeoutSeconds: 3

          # ── STARTUP PROBE ───────────────────────────────────────
          # Disables liveness/readiness until app has finished starting.
          # Prevents false-positive restarts on slow-starting containers.
          startupProbe:
            httpGet:
              path: /
              port: 80
            failureThreshold: 30      # 30 * 10s = up to 5 min to start
            periodSeconds: 10

---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  labels:
    app: nginx
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```

> 💡 **Key concept — Labels & Selectors:**  
> The `spec.selector.matchLabels` must **exactly** match `spec.template.metadata.labels`.  
> This is how the Deployment identifies and owns its Pods.

---

## 🚀 Step 2 — Apply & Verify the Deployment

### Apply the YAML to the cluster

```bash
kubectl apply -f deployment.yml
```

### Verify the Deployment was created

```bash
kubectl get deployment nginx-deployment
```

```
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   3/3     3            3           30s
```

| Column | Meaning |
|--------|---------|
| `READY` | Running pods / desired pods |
| `UP-TO-DATE` | Pods updated to latest spec |
| `AVAILABLE` | Pods ready to serve traffic |

### Check the ReplicaSet (auto-created by Deployment)

```bash
kubectl get replicaset
```

```
NAME                          DESIRED   CURRENT   READY   AGE
nginx-deployment-7d4f8c9b6f   3         3         3       45s
```

> 💡 **Deployment → ReplicaSet → Pods** is the object hierarchy.  
> The RS name has a hash suffix generated from the Pod template — a new RS is created every time the template changes (e.g. new image version).

### Describe the Deployment for full details

```bash
kubectl describe deployment nginx-deployment
```

---

## 🔍 Step 3 — Inspect Pods & Load Distribution

### List all pods with IPs and node assignment

```bash
kubectl get pods -l app=nginx -o wide
```

```
NAME                                READY   STATUS    RESTARTS   AGE   IP            NODE
nginx-deployment-7d4f8c9b6f-abc12   1/1     Running   0          2m    172.17.0.4    minikube
nginx-deployment-7d4f8c9b6f-def34   1/1     Running   0          2m    172.17.0.5    minikube
nginx-deployment-7d4f8c9b6f-ghi56   1/1     Running   0          2m    172.17.0.6    minikube
```

> 📌 Each pod gets a **unique IP** from the cluster's pod CIDR range.  
> In a multi-node cluster, pods spread across different nodes automatically.  
> With Minikube (single node), all pods land on `minikube`.

### Describe a specific pod

```bash
kubectl describe pod <pod-name>
```

### View pod logs

```bash
# One-shot log dump
kubectl logs <pod-name>

# Follow logs in real time
kubectl logs <pod-name> -f
```

### Get all pod IPs in one command

```bash
kubectl get pods -l app=nginx \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.podIP}{"\n"}{end}'
```

---

## 📈 Step 4 — Horizontal Scaling

### Scale UP to 5 replicas

```bash
kubectl scale deployment nginx-deployment --replicas=5
```

### Watch new pods being created in real time

```bash
kubectl get pods -l app=nginx --watch
```

```
NAME                                READY   STATUS              AGE
nginx-deployment-7d4f8c9b6f-abc12   1/1     Running             5m
nginx-deployment-7d4f8c9b6f-def34   1/1     Running             5m
nginx-deployment-7d4f8c9b6f-ghi56   1/1     Running             5m
nginx-deployment-7d4f8c9b6f-jkl78   0/1     ContainerCreating   2s   ← NEW
nginx-deployment-7d4f8c9b6f-mno90   0/1     ContainerCreating   2s   ← NEW
nginx-deployment-7d4f8c9b6f-jkl78   1/1     Running             8s
nginx-deployment-7d4f8c9b6f-mno90   1/1     Running             9s
```

### Verify deployment shows 5/5

```bash
kubectl get deployment nginx-deployment
```

```
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   5/5     5            5           8m
```

### Scale back down to 3

```bash
kubectl scale deployment nginx-deployment --replicas=3
```

> 💡 **Alternative method** — edit the YAML and re-apply:
>
> ```bash
> # Edit deployment.yml: change replicas: 3 → replicas: 5
> kubectl apply -f deployment.yml
> ```

---

## 🔄 Step 5 — Rolling Update

### How a Rolling Update works

```
BEFORE:  [Pod v1.21] [Pod v1.21] [Pod v1.21]

STEP 1:  [Pod v1.21] [Pod v1.21] [Pod v1.23]   ← 1 new created
STEP 2:  [Pod v1.21] [Pod v1.23] [Pod v1.23]   ← 1 old removed
STEP 3:  [Pod v1.23] [Pod v1.23] [Pod v1.23]   ← complete

AFTER:   [Pod v1.23] [Pod v1.23] [Pod v1.23]
```

Traffic is **never fully interrupted** — at least `(replicas - maxUnavailable)` pods serve traffic throughout the entire process.

### Method 1 — Update via kubectl (quick, imperative)

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.23
```

### Method 2 — Update via YAML and re-apply (recommended for git tracking)

Edit `deployment.yml`:

```yaml
# Change:
image: nginx:1.21
# To:
image: nginx:1.23

# Also update the change-cause annotation for history:
kubernetes.io/change-cause: "Update to nginx:1.23"
```

Then apply:

```bash
kubectl apply -f deployment.yml
```

### Monitor rollout status (blocks until complete)

```bash
kubectl rollout status deployment/nginx-deployment
```

```
Waiting for deployment "nginx-deployment" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "nginx-deployment" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "nginx-deployment" rollout to finish: 1 old replicas are pending termination...
deployment "nginx-deployment" successfully rolled out
```

### Watch pods being replaced in another terminal

```bash
kubectl get pods -l app=nginx --watch
```

---

## 📜 Step 6 — Rollout History

### View all revisions

```bash
kubectl rollout history deployment/nginx-deployment
```

```
REVISION  CHANGE-CAUSE
1         Initial deployment with nginx:1.21
2         Update to nginx:1.23
```

### Inspect a specific revision in detail

```bash
kubectl rollout history deployment/nginx-deployment --revision=1
kubectl rollout history deployment/nginx-deployment --revision=2
```

**Example output for revision 2:**

```
deployment.apps/nginx-deployment with revision #2
Pod Template:
  Labels:       app=nginx
  Annotations:  kubernetes.io/change-cause: Update to nginx:1.23
  Containers:
   nginx:
    Image:   nginx:1.23
    Port:    80/TCP
    ...
```

### See both ReplicaSets (one per revision)

```bash
kubectl get replicaset
```

```
NAME                          DESIRED   CURRENT   READY   AGE
nginx-deployment-7d4f8c9b6f   0         0         0       15m  ← Old RS (v1.21)
nginx-deployment-9b6c7d4f5a   3         3         3       5m   ← Active RS (v1.23)
```

> 💡 Old ReplicaSets are **preserved at 0 replicas** — this is what enables instant rollbacks without needing to re-pull old images.

---

## ⏪ Step 7 — Rollback to Previous Version

### Rollback one step (to the immediately previous revision)

```bash
kubectl rollout undo deployment/nginx-deployment
```

### Rollback to a specific revision number

```bash
kubectl rollout undo deployment/nginx-deployment --to-revision=1
```

### Monitor the rollback

```bash
kubectl rollout status deployment/nginx-deployment
```

### Verify the image has reverted to nginx:1.21

```bash
kubectl describe deployment nginx-deployment | grep Image
```

```
    Image:          nginx:1.21    ← Successfully rolled back
```

### Check updated rollout history

```bash
kubectl rollout history deployment/nginx-deployment
```

```
REVISION  CHANGE-CAUSE
2         Update to nginx:1.23
3         Initial deployment with nginx:1.21   ← Rollback = new revision
```

> ⚠️ **Important:** After a rollback, the revision number **always increments** — it does not revert to 1.  
> The config from revision 1 is now listed as revision 3. Every change, including rollbacks, is fully auditable.

### How Rollback works internally

```
BEFORE ROLLBACK:
  RS-A  (nginx:1.21)   DESIRED=0  ← sitting idle, kept for rollback
  RS-B  (nginx:1.23)   DESIRED=3  ← currently active

AFTER ROLLBACK:
  RS-A  (nginx:1.21)   DESIRED=3  ← scaled back UP instantly ✓
  RS-B  (nginx:1.23)   DESIRED=0  ← scaled down to 0
```

No new image pull is required — the old container layers are cached on the node, making rollbacks near-instant.

---

## ❤️ Step 8 — Readiness & Liveness Probes

### Probe behavior comparison

| Probe         | Failure Action                          | Use Case                              |
|---------------|-----------------------------------------|---------------------------------------|
| **Liveness**  | **Restart** the container               | Deadlocks, frozen processes           |
| **Readiness** | **Remove from Service** endpoints       | App warming up, temporarily busy      |
| **Startup**   | Block other probes until it passes      | Slow-starting applications            |

### Probe execution flow

```
Container starts
      │
      ▼
[Startup Probe running]  ← liveness & readiness are DISABLED here
      │
      │ PASS (startup complete)
      ▼
[Readiness Probe] ──FAIL──► Remove pod from Service LB (no restart)
      │ PASS
      ▼
[Liveness Probe]  ──FAIL──► Restart the container
```

### Three probe method types

```yaml
# Method 1: HTTP GET (most common — 2xx/3xx = healthy)
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080

# Method 2: TCP Socket (checks if port is accepting connections)
livenessProbe:
  tcpSocket:
    port: 3306

# Method 3: Exec Command (exit code 0 = healthy, non-zero = unhealthy)
livenessProbe:
  exec:
    command:
      - cat
      - /tmp/healthy
```

### Verify probe configuration on a running pod

```bash
kubectl describe pod <pod-name>
```

Look for these lines in the output:

```
Liveness:   http-get http://:80/ delay=10s timeout=5s period=15s #success=1 #failure=3
Readiness:  http-get http://:80/ delay=5s timeout=3s period=10s #success=1 #failure=3
Startup:    http-get http://:80/ delay=0s timeout=1s period=10s #success=1 #failure=30
```

### Test: Simulate a liveness probe failure

```bash
# Break nginx by removing the default page (causes 404)
kubectl exec <pod-name> -- rm /usr/share/nginx/html/index.html

# Watch the RESTARTS column increment after ~45 seconds
kubectl get pods -w
```

```
NAME                              READY   STATUS    RESTARTS   AGE
nginx-deployment-xxx-yyy          1/1     Running   0          10m
nginx-deployment-xxx-yyy          0/1     Running   1          11m   ← restarted!
nginx-deployment-xxx-yyy          1/1     Running   1          11m
```

### Test: Simulate a readiness probe failure

```bash
# Stop nginx process (port 80 closes → readiness fails)
kubectl exec <pod-name> -- nginx -s stop

# Pod shows 0/1 READY — removed from load balancer
kubectl get pods

# Confirm endpoint is removed from the service
kubectl get endpoints nginx-service
```

```
NAME            ENDPOINTS                        AGE
nginx-service   172.17.0.4:80,172.17.0.5:80     5m
# (only 2 endpoints — the failing pod removed from rotation)
```

---

## ⚡ Quick Reference Cheatsheet

```bash
# ── CLUSTER ──────────────────────────────────────────────────────────────────
minikube start --driver=docker --memory=4096 --cpus=2  # Start cluster
minikube stop                                           # Stop cluster
kubectl get nodes                                       # Verify cluster ready

# ── DEPLOY ───────────────────────────────────────────────────────────────────
kubectl apply -f deployment.yml                         # Apply deployment
kubectl get deploy,rs,pods -l app=nginx                 # All resources at once
kubectl get pods -l app=nginx -o wide                   # Show pod IPs + nodes
kubectl describe deployment nginx-deployment            # Full deployment details

# ── SCALE ────────────────────────────────────────────────────────────────────
kubectl scale deployment nginx-deployment --replicas=5  # Scale up
kubectl scale deployment nginx-deployment --replicas=3  # Scale down

# ── ROLLOUT ──────────────────────────────────────────────────────────────────
kubectl set image deploy/nginx-deployment nginx=nginx:1.23        # Update image
kubectl rollout status deployment/nginx-deployment                 # Watch progress
kubectl rollout history deployment/nginx-deployment               # View history
kubectl rollout history deployment/nginx-deployment --revision=2  # Inspect revision

# ── ROLLBACK ─────────────────────────────────────────────────────────────────
kubectl rollout undo deployment/nginx-deployment                  # Undo last update
kubectl rollout undo deployment/nginx-deployment --to-revision=1  # Go to revision 1

# ── PROBES / DEBUG ───────────────────────────────────────────────────────────
kubectl describe pod <pod-name>                   # Full pod details + probe config
kubectl logs <pod-name>                           # Current container logs
kubectl logs <pod-name> --previous                # Logs from last crashed container
kubectl exec -it <pod-name> -- /bin/sh            # Interactive shell into pod
kubectl get endpoints nginx-service               # Check Service load balancer IPs

# ── CLEANUP ──────────────────────────────────────────────────────────────────
kubectl delete -f deployment.yml                  # Delete all resources in file
kubectl delete deployment nginx-deployment        # Delete deployment only
minikube delete                                   # Destroy entire cluster
```

---

## 🎤 Interview Questions & Answers

### Q1: What is the difference between a Pod and a Deployment?

A **Pod** is the smallest deployable unit in Kubernetes — it wraps one or more containers that share the same network namespace and storage volumes. If a Pod crashes or is deleted, it's gone permanently and won't be recreated on its own.

A **Deployment** is a higher-level controller that manages a ReplicaSet, which manages Pods. The Deployment:
- Ensures the desired number of Pod replicas are always running
- Handles zero-downtime rolling updates
- Maintains revision history for easy rollbacks
- Automatically replaces failed or evicted Pods

```
Deployment
  └── ReplicaSet (current — active)
        ├── Pod 1
        ├── Pod 2
        └── Pod 3
  └── ReplicaSet (old — 0 replicas, kept for rollback)
```

---

### Q2: What is a ReplicaSet?

A **ReplicaSet (RS)** is a controller that continuously ensures a specified number (`replicas`) of identical Pod instances are running in the cluster at all times. If a Pod crashes, the RS immediately creates a replacement. If too many Pods exist, it deletes the extras.

You typically don't create ReplicaSets directly — Deployments create and manage them automatically. During a rolling update, Kubernetes maintains two RSes simultaneously (old scaling down, new scaling up). Old RSes are retained at 0 replicas after updates to enable instant rollbacks without re-pulling images.

---

### Q3: What is a Rolling Update?

A **Rolling Update** is a deployment strategy that gradually replaces old Pod instances with new ones, ensuring zero application downtime. The update pace is controlled by two parameters:

- **`maxSurge`** — how many extra pods above `replicas` can exist during the update
- **`maxUnavailable`** — how many pods can be unavailable at any one time

Kubernetes creates new pods first, waits for their readiness probes to pass, then terminates old pods — repeating until all pods run the new version. If readiness probes fail on new pods, the rollout **pauses automatically**, preventing a bad update from fully deploying.

---

### Q4: How does Rollback work in Kubernetes?

When you run `kubectl rollout undo`, Kubernetes does not pull a new image or create new objects from scratch. Instead:

1. It locates the **old ReplicaSet** (preserved at 0 replicas after the update)
2. Scales the old RS **back up** to the desired replica count
3. Scales the current RS **down** to 0

This is why rollbacks are near-instant — old container image layers are cached on the node. Each rollback increments the revision number (does not go back to the old number), so the entire change history including rollbacks is always fully auditable in `kubectl rollout history`.

---

### Q5: What are Readiness and Liveness Probes?

**Liveness Probe** — *"Is this container still alive?"*
- Failure action: **Restart** the container
- Use for: deadlocks, frozen processes, infinite loops
- Example: HTTP GET `/health` must return 200

**Readiness Probe** — *"Is this container ready to serve traffic?"*
- Failure action: **Remove pod from Service endpoints** (no restart)
- Traffic resumes automatically once the probe passes again
- Use for: slow startup, loading caches, waiting for DB connections

**Startup Probe** — *"Has the app finished initializing?"*
- While running: **disables** both liveness and readiness probes
- Prevents premature restarts during slow container startup
- Once it passes, liveness and readiness take over normal operation

---

## ✅ Deliverables Checklist

- [x] `deployment.yml` — Kubernetes Deployment + Service with liveness, readiness & startup probes
- [x] Screenshot `01` — `kubectl get nodes` showing cluster ready
- [x] Screenshot `02` — `kubectl get deploy,rs,pods -o wide` showing initial 3 pods
- [x] Screenshot `03` — `kubectl get pods --watch` showing 5 replicas scaling up
- [x] Screenshot `04` — `kubectl rollout status` showing rolling update progress
- [x] Screenshot `05` — `kubectl rollout history` showing revisions 1 and 2
- [x] Screenshot `06` — `kubectl rollout undo` + `describe deployment | grep Image` confirming rollback
- [x] Screenshot `07` — `kubectl describe pod` showing probe configuration in Events

---

## 📚 References

- [Kubernetes Deployments — Official Docs](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Configure Liveness, Readiness & Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [kubectl Cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Minikube Getting Started](https://minikube.sigs.k8s.io/docs/start/)
- [ReplicaSet Docs](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)

---

<div align="center">
  <strong>⎈ ElevateLabs DevOps Internship — Task 16</strong><br/>
  Made with ☕ and kubectl
</div>
