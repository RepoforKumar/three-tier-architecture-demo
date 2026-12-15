# Kubernetes Deployment Guide

This directory contains Kubernetes examples for deploying Stan's Robot Shop, a sample microservices application. For the project overview and Docker Compose option, see the [repository README](../README.md).

## Prerequisites

- A reachable Kubernetes cluster and a working `kubectl` context.
- Helm 3.
- A StorageClass suitable for the Redis StatefulSet.
- Sufficient cluster CPU and memory for the application services.

Run the following commands from the repository root and verify your context before applying resources:

```bash
kubectl config current-context
kubectl get nodes
```

## Deploy with Helm

Install the chart into a dedicated namespace:

```bash
helm upgrade --install robot-shop ./K8s/helm \
  --namespace robot-shop \
  --create-namespace \
  --set nodeport=true
```

The NodePort setting is useful for local clusters such as Minikube. For a cloud cluster, review the Service type and ingress/load-balancer design before exposing the application.

Check rollout and resources:

```bash
kubectl get deployments,statefulsets,pods,services,pvc -n robot-shop
kubectl get events -n robot-shop --sort-by=.lastTimestamp
```

For Minikube, retrieve the frontend URL:

```bash
minikube service web -n robot-shop --url
```

See [Helm chart configuration](helm/README.md) for supported values.

## Resource quota

The sample quota can be applied after installation:

```bash
kubectl apply -n robot-shop -f K8s/resource-quota.yaml
kubectl describe resourcequota -n robot-shop
```

Review the limits in the manifest against the capacity of your cluster before applying it.

## Autoscaling example

The `autoscale.sh` script creates Horizontal Pod Autoscalers for selected deployments. Inspect it before running, ensure the Metrics Server is installed, and confirm that workloads have resource requests.

Run it from the repository root:

```bash
bash K8s/autoscale.sh
kubectl get hpa -n robot-shop
```

## Istio example

The `K8s/Istio/` directory contains optional service-mesh examples. These are separate from the default Helm deployment and require an Istio installation compatible with your Kubernetes version.

Review the manifest before applying it:

```bash
kubectl apply --dry-run=client -f K8s/Istio/gateway.yaml
```

Follow the official [Istio installation guide](https://istio.io/latest/docs/setup/) for cluster preparation.

## Remove the application

```bash
helm uninstall robot-shop -n robot-shop
kubectl delete namespace robot-shop
```

Deleting the namespace also removes namespaced resources and may delete persistent volume claims. Review your storage reclaim policy and data-retention needs first.

## Important limitations

This is a learning/demo application, not a hardened production deployment. Review image versions, resource sizing, secrets handling, network policies, ingress exposure, persistence, and application-level security before adapting it for real workloads.
