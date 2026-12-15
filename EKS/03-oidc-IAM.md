# 3. Associate the EKS OIDC provider

Amazon EKS uses an OpenID Connect (OIDC) provider to support IAM Roles for Service Accounts (IRSA). The following step prepares the cluster for service-account roles used by add-ons such as the AWS Load Balancer Controller and EBS CSI driver.

Complete [cluster creation](02-eks-cluster-setup.md) first.

## Set the cluster variables

Use the same values as the cluster setup:

```bash
export CLUSTER_NAME=robot-shop-demo
export AWS_REGION=ap-south-1
```

## Check the cluster's OIDC issuer

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query 'cluster.identity.oidc.issuer' \
  --output text
```

## Associate the IAM OIDC provider

```bash
eksctl utils associate-iam-oidc-provider \
  --cluster "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --approve
```

Verify that an IAM OIDC provider is listed:

```bash
aws iam list-open-id-connect-providers
```

The provider ARN should contain the OIDC issuer identifier for your cluster.

## Why this is needed

IRSA lets a Kubernetes service account assume a specific IAM role without placing AWS access keys in a pod. Create separate roles with only the permissions required by each add-on; do not attach broad administrator policies.

## Next step

Continue to [4. Install the AWS Load Balancer Controller](04-alb-configuration.md).
