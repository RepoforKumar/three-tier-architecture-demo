# 2. Create an Amazon EKS cluster

Complete [the prerequisites](01-prerequisites.md) first. The example below creates an EKS cluster with a managed EC2 node group. It is not a Fargate-only cluster.

## Set the lab variables

Use the same Region and cluster name in the remaining EKS guides:

```bash
export CLUSTER_NAME=robot-shop-demo
export AWS_REGION=ap-south-1
```

Change the Region if needed. Confirm your AWS identity:

```bash
aws sts get-caller-identity
```

## Create the cluster

This example uses two `t3.medium` managed worker nodes. Adjust capacity and instance type to suit your workload and budget:

```bash
eksctl create cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --managed \
  --nodes 2 \
  --node-type t3.medium
```

Cluster creation can take several minutes and creates billable AWS resources.

## Configure and verify kubectl

```bash
aws eks update-kubeconfig --name "$CLUSTER_NAME" --region "$AWS_REGION"
kubectl config current-context
kubectl get nodes -o wide
kubectl get namespaces
```

Wait until the nodes report `Ready` before continuing.

## Record your VPC ID

The AWS Load Balancer Controller installation later needs the VPC ID:

```bash
export VPC_ID=$(aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query 'cluster.resourcesVpcConfig.vpcId' \
  --output text)
echo "$VPC_ID"
```

## Optional: use a different cluster design

The command above is a straightforward managed-node-group lab. Production EKS designs require deliberate choices for private/public subnets, NAT, endpoint access, node capacity, autoscaling, encryption, logging, and security controls. Review the [EKS best practices guide](https://docs.aws.amazon.com/eks/latest/best-practices/introduction.html) before adapting this example.

## Next steps

1. [Configure the EKS OIDC provider](03-oidc-IAM.md).
2. [Install the AWS Load Balancer Controller](04-alb-configuration.md).
3. [Configure EBS CSI storage](05-ebs-csi-driver.md).
4. [Deploy Robot Shop with Helm](helm/README.md).

## Delete the cluster

When finished with the lab, remove the cluster using the exact name and Region you created:

```bash
eksctl delete cluster --name "$CLUSTER_NAME" --region "$AWS_REGION"
```

Check the AWS console and billing dashboard afterwards for resources that may have been created separately.
