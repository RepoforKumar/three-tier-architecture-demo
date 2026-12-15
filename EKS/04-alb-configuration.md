# 4. Install the AWS Load Balancer Controller

The AWS Load Balancer Controller provisions AWS load balancers for Kubernetes Ingress and Service resources. This guide configures an IAM role for the controller using IRSA.

Complete [the EKS OIDC setup](03-oidc-IAM.md) first. The commands below use Helm 3 and the controller's versioned IAM policy document.

## Set cluster variables

```bash
export CLUSTER_NAME=robot-shop-demo
export AWS_REGION=ap-south-1
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export VPC_ID=$(aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query 'cluster.resourcesVpcConfig.vpcId' \
  --output text)
```

Verify the values:

```bash
printf 'Cluster: %s\nRegion: %s\nAccount: %s\nVPC: %s\n' \
  "$CLUSTER_NAME" "$AWS_REGION" "$AWS_ACCOUNT_ID" "$VPC_ID"
```

## Download and create the controller IAM policy

This example pins the policy document to controller release v2.11.0. If you choose a different controller release, use the matching policy document from the official [AWS Load Balancer Controller installation guide](https://docs.aws.amazon.com/eks/latest/userguide/lbc-helm.html).

```bash
curl -fsSLo iam_policy.json \
  https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.11.0/docs/install/iam_policy.json

aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json
```

If the policy already exists, inspect and reuse its ARN rather than creating a duplicate. Set the policy ARN:

```bash
export LBC_POLICY_ARN="arn:aws:iam::$AWS_ACCOUNT_ID:policy/AWSLoadBalancerControllerIAMPolicy"
```

## Create the controller service account and IAM role

```bash
eksctl create iamserviceaccount \
  --cluster "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --namespace kube-system \
  --name aws-load-balancer-controller \
  --role-name AmazonEKSLoadBalancerControllerRole \
  --attach-policy-arn "$LBC_POLICY_ARN" \
  --approve \
  --override-existing-serviceaccounts
```

## Install the controller with Helm

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update eks

helm upgrade --install aws-load-balancer-controller \
  eks/aws-load-balancer-controller \
  --namespace kube-system \
  --set clusterName="$CLUSTER_NAME" \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region="$AWS_REGION" \
  --set vpcId="$VPC_ID"
```

Verify the deployment:

```bash
kubectl rollout status deployment/aws-load-balancer-controller -n kube-system
kubectl get deployment aws-load-balancer-controller -n kube-system
```

## Subnet discovery requirements

For automatic ALB subnet discovery, ensure the VPC subnets have the required Kubernetes role tags and that the controller can discover at least two suitable subnets in different Availability Zones. See the official [subnet tagging requirements](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html).

## Security note

The repository's Ingress example creates an **internet-facing** ALB. Review subnet routing, security groups, allowed client networks, TLS configuration, and DNS before exposing an application. Do not treat the sample Ingress as a production edge-security configuration.

## Next step

Continue to [5. Configure EBS CSI storage](05-ebs-csi-driver.md), then deploy the chart using [the EKS Helm guide](helm/README.md).
