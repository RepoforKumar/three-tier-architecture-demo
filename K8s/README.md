# Kubernetes Deployment Guide

This directory contains Kubernetes examples for deploying Stan's Robot Shop, a sample microservices application. For the project overview and Docker Compose option, see the [repository README](../README.md).

## Prerequisites

- A reachable Kubernetes cluster and a working `kubectl` context.
- Helm 3.
- A StorageClass suitable for the Redis StatefulSet.
- Sufficient cluster CPU and memory for the application services.

Verify your context before applying resources:

```bash
kubectl config current-context
kubectl get nodes
```

## Deploy with Helm

Install the chart into a dedicated namespace:

```bash
helm upgrade --install robot-shop ./helm \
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
kubectl apply -n robot-shop -f resource-quota.yaml
kubectl describe resourcequota -n robot-shop
```

Review the limits in the manifest against the capacity of your cluster before applying it.

## Autoscaling example

The `autoscale.sh` script demonstrates Horizontal Pod Autoscaler configuration. Inspect the script before running it and ensure the cluster has the Metrics Server installed and the workloads have resource requests.

```bash
kubectl apply -f autoscale.sh
```

If the script is not executable or you prefer to inspect the commands, open it and apply the HPA resources individually. Do not assume autoscaling is active simply because the script exists.

## Istio example

The `Istio/` directory contains optional service-mesh examples. These are separate from the default Helm deployment and require an Istio installation compatible with your Kubernetes version.

Review the manifests before applying them:

```bash
kubectl apply --dry-run=client -f Istio/gateway.yaml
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
