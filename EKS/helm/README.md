# Deploy Robot Shop to Amazon EKS with Helm

This chart deploys the Robot Shop sample microservices application to an Amazon EKS cluster. It is a learning/demo deployment, not a production-ready application platform.

Complete these guides first:

1. [EKS prerequisites](../01-prerequisites.md)
2. [Create the EKS cluster](../02-eks-cluster-setup.md)
3. [Configure the OIDC provider](../03-oidc-IAM.md)
4. [Install the AWS Load Balancer Controller](../04-alb-configuration.md)
5. [Configure the EBS CSI driver and gp3 StorageClass](../05-ebs-csi-driver.md)

## Verify cluster access and prerequisites

From the repository root:

```bash
kubectl config current-context
kubectl get nodes
kubectl get deployment aws-load-balancer-controller -n kube-system
kubectl get storageclass gp3
```

Do not proceed until the worker nodes and controller are ready and the `gp3` StorageClass exists.

## Install the Helm chart

The EKS chart configures Redis to use the `gp3` StorageClass by default:

```bash
helm upgrade --install robot-shop ./EKS/helm \
  --namespace robot-shop \
  --create-namespace
```

Watch the rollout:

```bash
kubectl get pods,deployments,statefulsets,services,pvc -n robot-shop
kubectl get events -n robot-shop --sort-by=.lastTimestamp
```

Wait for the workloads and Redis PVC to become ready before creating the Ingress.

## Create the Application Load Balancer Ingress

The manifest [ingress.yaml](ingress.yaml) routes HTTP traffic from an internet-facing ALB to the `web` ClusterIP Service.

```bash
kubectl apply -f EKS/helm/ingress.yaml
kubectl get ingress -n robot-shop
kubectl describe ingress robot-shop -n robot-shop
```

Wait for the ALB hostname:

```bash
kubectl get ingress robot-shop -n robot-shop \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

Open the hostname in a browser after the Ingress status is populated. Provisioning can take several minutes.

## Configuration

The chart's main configurable values are in [values.yaml](values.yaml):

| Value | Default | Description |
|---|---|---|
| `image.repo` | `robotshop` | Container image repository |
| `image.version` | `latest` | Container image tag |
| `image.pullPolicy` | `IfNotPresent` | Kubernetes image pull policy |
| `redis.storageClassName` | `gp3` | StorageClass used by Redis PVC |
| `payment.gateway` | `null` | Optional payment test endpoint |
| `eum.key` | `null` | Optional Instana EUM key |
| `eum.url` | Instana EU endpoint | Optional Instana EUM reporting URL |

Use a values file for repeatable configuration. Keep credentials and monitoring keys outside Git and inject them through a secure secret-management mechanism.

Example:

```bash
helm upgrade --install robot-shop ./EKS/helm \
  --namespace robot-shop \
  --create-namespace \
  --set image.version=YOUR_TESTED_IMAGE_TAG
```

## Troubleshooting

| Symptom | Useful checks |
|---|---|
| Pods remain Pending | `kubectl describe pod -n robot-shop POD_NAME`; check node capacity and PVC status. |
| Redis PVC remains Pending | Check EBS CSI controller/node pods, IAM role association, and `gp3` StorageClass. |
| ALB is not provisioned | Check controller logs, Ingress events, subnet role tags, VPC discovery, and IAM permissions. |
| Frontend returns an error | Check `kubectl logs -n robot-shop deploy/web` and the dependent service pods. |

Controller logs:

```bash
kubectl logs -n kube-system deployment/aws-load-balancer-controller
```

## Remove the application

Delete the Ingress first so the AWS Load Balancer Controller can clean up the ALB:

```bash
kubectl delete -f EKS/helm/ingress.yaml
helm uninstall robot-shop -n robot-shop
kubectl delete namespace robot-shop
```

Deleting the namespace removes the Redis PVC. Whether its EBS volume is retained depends on the StorageClass reclaim policy.

To remove the entire EKS cluster after the application is removed:

```bash
eksctl delete cluster --name robot-shop-demo --region ap-south-1
```

Review AWS for separately created IAM policies/roles, EBS volumes, load balancers, and other resources. Continue monitoring billing until cleanup is complete.

## Limitations and security

- The chart and application are inherited from the upstream Robot Shop sample and include legacy image versions. Review and update them before use.
- The Ingress is internet-facing and uses HTTP in this demo. Add TLS, DNS, appropriate security groups, and access restrictions before any real exposure.
- The sample application has limited error handling and does not provide a production security baseline.
- The Helm chart does not provide a full production observability, backup, disaster recovery, or secrets-management design.
