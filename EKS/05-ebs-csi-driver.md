# 5. Configure the Amazon EBS CSI driver

The Robot Shop EKS Helm chart uses a PersistentVolumeClaim for Redis. On EKS, the Amazon EBS CSI driver provisions EBS volumes for that claim.

Complete the EKS cluster and OIDC setup first.

## Set the cluster variables

```bash
export CLUSTER_NAME=robot-shop-demo
export AWS_REGION=ap-south-1
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

## Create an IAM role for the EBS CSI controller

```bash
eksctl create iamserviceaccount \
  --cluster "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --namespace kube-system \
  --name ebs-csi-controller-sa \
  --role-name AmazonEKS_EBS_CSI_DriverRole \
  --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy \
  --approve \
  --role-only
```

## Install the EBS CSI add-on

```bash
eksctl create addon \
  --name aws-ebs-csi-driver \
  --cluster "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --service-account-role-arn "arn:aws:iam::$AWS_ACCOUNT_ID:role/AmazonEKS_EBS_CSI_DriverRole" \
  --force
```

If the add-on is already installed, inspect its status and update its configuration rather than creating a second add-on.

Verify the controller and node pods:

```bash
kubectl get pods -n kube-system -l app=ebs-csi-controller
kubectl get pods -n kube-system -l app=ebs-csi-node
kubectl get csidriver ebs.csi.aws.com
```

## Create a gp3 StorageClass

The EKS Helm chart expects a StorageClass named `gp3`. Create it if your cluster does not already have one:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
parameters:
  type: gp3
  encrypted: "true"
```

Save the manifest as `gp3-storageclass.yaml` and apply it:

```bash
kubectl apply -f gp3-storageclass.yaml
kubectl get storageclass
```

If a StorageClass named `gp3` already exists, inspect it before changing anything.

## Verify dynamic provisioning

After deploying the Helm chart, check the Redis PVC:

```bash
kubectl get pvc -n robot-shop
kubectl describe pvc -n robot-shop
```

The claim should become `Bound` after the Redis pod is scheduled and the EBS volume is provisioned.

## Cost and cleanup note

EBS volumes are billable resources. Deleting a PVC may delete its backing volume depending on the StorageClass reclaim policy. Check the policy and retain any data you need before cleanup.

## Next step

Deploy the application using [the EKS Helm guide](helm/README.md).
