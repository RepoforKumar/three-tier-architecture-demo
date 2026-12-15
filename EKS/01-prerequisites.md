# 1. EKS prerequisites

This walkthrough deploys the Robot Shop sample application to Amazon EKS. Complete these steps before creating AWS resources.

## Required tools

Install the following tools for your operating system:

- **AWS CLI v2:** [Installation guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- **kubectl:** [Installation guide](https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html)
- **eksctl:** [Installation guide](https://eksctl.io/installation/)
- **Helm 3:** [Installation guide](https://helm.sh/docs/intro/install/)

Verify the tools:

```bash
aws --version
kubectl version --client
eksctl version
helm version
```

## Configure AWS credentials

Use an IAM Identity Center profile, an assumed role, or another approved credential provider. Avoid long-lived access keys where possible.

For a profile-based setup:

```bash
aws configure --profile devops-lab
aws sts get-caller-identity --profile devops-lab
```

Select the profile for the remaining commands:

```bash
export AWS_PROFILE=devops-lab
export AWS_REGION=ap-south-1
```

PowerShell users can set the same variables with:

```powershell
$env:AWS_PROFILE = "devops-lab"
$env:AWS_REGION = "ap-south-1"
```

Confirm that the identity and Region are correct before creating resources:

```bash
aws sts get-caller-identity
aws configure get region
```

## IAM permissions

The identity used for this lab needs permission to create and manage the EKS cluster, EC2 networking/worker resources, IAM roles and policies, EKS add-ons, and related resources. Follow your organization's least-privilege and approval process; do not use the AWS root user.

## Cost and safety

EKS, EC2 worker nodes, NAT gateways (if created), load balancers, and EBS volumes can incur charges. This guide is not a free-tier guarantee. Choose a Region and instance size deliberately, monitor costs, and delete lab resources when finished.

The sample application is not hardened for production. Do not use production data or credentials in this lab.

## Next step

Continue to [2. Create the EKS cluster](02-eks-cluster-setup.md).
