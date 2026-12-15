# Robot Shop Helm Chart (Kubernetes)

This chart deploys the sample Robot Shop microservices application to a Kubernetes cluster. It is intended for learning and demonstration.

## Requirements

- Kubernetes cluster with a compatible Kubernetes version.
- Helm 3.
- A StorageClass for the Redis StatefulSet. The default value is `standard`; change it to a class available in your cluster.
- Sufficient CPU and memory for all application workloads.

## Install

From the repository root:

```bash
helm upgrade --install robot-shop ./K8s/helm \
  --namespace robot-shop \
  --create-namespace \
  --set nodeport=true
```

For a local Minikube cluster:

```bash
minikube service web -n robot-shop --url
```

Check the rollout:

```bash
kubectl get pods,services,pvc -n robot-shop
kubectl get events -n robot-shop --sort-by=.lastTimestamp
```

## Configuration

Override chart values with `--set` or a separate values file. Do not put secrets in a committed values file.

| Value | Default | Purpose |
|---|---|---|
| `image.repo` | `robotshop` | Base Docker Hub image repository |
| `image.version` | `latest` | Image tag used by the chart |
| `image.pullPolicy` | `IfNotPresent` | Kubernetes image pull policy |
| `nodeport` | `false` | Use NodePort for the web Service when enabled |
| `redis.storageClassName` | `standard` | StorageClass for Redis persistent volume |
| `payment.gateway` | `null` | Optional external payment test endpoint |
| `eum.key` | `null` | Optional Instana EUM key |
| `eum.url` | Instana EU endpoint | Optional EUM reporting endpoint |

Example using a cluster-specific StorageClass:

```bash
helm upgrade --install robot-shop ./K8s/helm \
  --namespace robot-shop \
  --create-namespace \
  --set redis.storageClassName=YOUR_STORAGE_CLASS
```

If you enable Instana EUM, provide the key through a secure deployment mechanism. Do not commit it to Git or paste it into public issue comments.

## Scheduling controls

The chart supports per-workload `affinity`, `nodeSelector`, and `tolerations` values for workloads including `web`, `cart`, `catalogue`, `dispatch`, `mongodb`, `mysql`, `payment`, `rabbitmq`, `ratings`, `redis`, `shipping`, and `user`.

Example values file:

```yaml
web:
  nodeSelector:
    kubernetes.io/os: linux
  tolerations: []
  affinity: {}
```

Apply with:

```bash
helm upgrade --install robot-shop ./K8s/helm \
  --namespace robot-shop \
  --create-namespace \
  --values my-values.yaml
```

## Upgrade and uninstall

Upgrade after changing values or chart templates:

```bash
helm upgrade robot-shop ./K8s/helm -n robot-shop --values my-values.yaml
```

Uninstall:

```bash
helm uninstall robot-shop -n robot-shop
kubectl delete namespace robot-shop
```

Namespace deletion can remove PVCs. Check your StorageClass reclaim policy and back up any data you need before cleanup.

## Compatibility and security notes

- The chart is based on the upstream Robot Shop sample and retains legacy components and image versions. Review and update images before using it with a current cluster.
- PodSecurityPolicy was removed from Kubernetes in v1.25. Keep the legacy `psp.enabled` option disabled on modern Kubernetes clusters; use Pod Security Admission or an appropriate policy engine instead.
- The chart is not a production security baseline. Add suitable network policies, secrets management, TLS, resource sizing, monitoring, and ingress controls for any real deployment.
