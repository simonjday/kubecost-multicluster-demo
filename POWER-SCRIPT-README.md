# kubecost-multicluster-power.sh

Ordered startup and shutdown script for the kubecost multi-cluster demo
environment. Manages both the Kubernetes workloads inside the clusters and
the underlying kind Docker containers.

---

## Usage

```bash
./kubecost-multicluster-power.sh start    # start Docker containers then scale up all components
./kubecost-multicluster-power.sh stop     # scale down all components then stop Docker containers
./kubecost-multicluster-power.sh status   # show pod status across both clusters
```

---

## What it manages

### Clusters

| Cluster | Context |
|---------|---------|
| Primary | `kind-kubecost-primary` |
| Secondary | `kind-kubecost-secondary` |

### Docker containers (6 total)

| Container | Cluster |
|-----------|---------|
| `kubecost-primary-control-plane` | Primary |
| `kubecost-primary-worker` | Primary |
| `kubecost-primary-worker2` | Primary |
| `kubecost-secondary-control-plane` | Secondary |
| `kubecost-secondary-worker` | Secondary |
| `kubecost-secondary-worker2` | Secondary |

### Shutdown order

1. Secondary workloads (team-alpha, team-gamma, team-delta)
2. Secondary Kubecost agent (finopsagent, aggregator)
3. Primary workloads (team-alpha, team-beta)
4. Primary Kubecost (frontend, aggregator, finopsagent)
5. MinIO
6. Gitea
7. Docker containers (all 6)

### Startup order

1. Docker containers (all 6)
2. Wait for nodes ready
3. Gitea → MinIO → Kubecost primary → Primary workloads
4. Kubecost secondary agent → Secondary workloads

---

## Port-forward commands

Printed automatically on `start`. For reference:

```bash
# Kubecost UI
kubectl port-forward -n kubecost svc/kubecost-frontend 9003:9090 --context kind-kubecost-primary

# Prometheus
kubectl port-forward -n monitoring svc/prometheus-operated 9090:9090 --context kind-kubecost-primary

# Gitea
kubectl port-forward -n gitea \
  pod/$(kubectl get pod -n gitea -l app=gitea -o jsonpath='{.items[0].metadata.name}') \
  3002:3000 --context kind-kubecost-primary

# MinIO (only needed for mc CLI — not required for normal demo operation)
kubectl port-forward -n minio \
  pod/$(kubectl get pod -n minio -l app=minio -o jsonpath='{.items[0].metadata.name}') \
  9000:9000 --context kind-kubecost-primary
```

> **Note:** MinIO port-forward is only needed when using the `mc` CLI to inspect
> the federated bucket. Kubecost talks to MinIO via in-cluster DNS and does not
> require the port-forward for normal operation.

---

## Docker Desktop — preventing auto-start on macOS

Docker Desktop automatically restarts all containers that were running when it
last shut down. This means kind cluster VMs start on every login even when you
don't want them to.

### Fix — disable auto-restart (recommended, run once)

```bash
for container in \
  kubecost-primary-control-plane \
  kubecost-primary-worker \
  kubecost-primary-worker2 \
  kubecost-secondary-control-plane \
  kubecost-secondary-worker \
  kubecost-secondary-worker2; do
  docker update --restart=no $container
done
```

After this, clusters only start when you explicitly run `./kubecost-multicluster-power.sh start`.

### Alternative — run stop before shutdown

```bash
./kubecost-multicluster-power.sh stop
```

Scales everything down and stops the Docker containers cleanly before Docker
Desktop shuts down, so there is nothing to restart on next login.

---

## Troubleshooting

**Contexts not found on start:**
The kind clusters don't exist yet. Create them first:
```bash
kind create cluster --config bootstrap/kind-config-cluster1.yaml
kind create cluster --config bootstrap/kind-config-cluster2.yaml
```

**Nodes not ready after Docker start:**
The 10-second wait may not be enough on slower machines. Wait a further 30
seconds and re-run `start`, or check node status manually:
```bash
kubectl get nodes --context kind-kubecost-primary
kubectl get nodes --context kind-kubecost-secondary
```

**Kubecost UI not showing data after start:**
The aggregator needs a full scrape window after restart. Wait ~10 minutes
then refresh the UI. If teams still show as Unallocated, restart the aggregator:
```bash
kubectl rollout restart statefulset/kubecost-aggregator -n kubecost --context kind-kubecost-primary
```
