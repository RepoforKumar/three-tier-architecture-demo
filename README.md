# Three-Tier Architecture Demo on AWS EKS

A hands-on deployment guide for **Stan's Robot Shop**, a sample microservices application used to explore containerization, Kubernetes orchestration, Helm, and AWS EKS.

> **Project scope:** Despite the repository's historical name, Stan's Robot Shop is a microservices demonstration, not a textbook three-layer application. This repository focuses on deploying and operating that sample application across local Docker Compose and Kubernetes environments, with AWS EKS as the primary cloud deployment path.

## What you'll learn

- Run a multi-service application locally with Docker Compose.
- Understand service-to-service communication in a microservices application.
- Deploy workloads to Kubernetes using Helm.
- Provision and connect to an Amazon EKS cluster.
- Configure IAM Roles for Service Accounts (IRSA) using the EKS OIDC provider.
- Install the AWS Load Balancer Controller and expose the web frontend through an Application Load Balancer.
- Configure persistent storage for Redis using the Amazon EBS CSI driver.
- Explore optional load generation, autoscaling, quotas, and service-mesh examples.

## Architecture overview

The sample application contains a web frontend and supporting services for catalogue, user, cart, payment, shipping, dispatch, ratings, and data stores/message brokers. The exact components and versions are defined in the Docker Compose file and Helm chart.

```mermaid
flowchart TB
    Client[Browser / Client] --> Entry[Ingress / AWS Application Load Balancer]
    Entry --> Web[Web frontend]
    Web --> User[User service]
    Web --> Catalogue[Catalogue service]
    Web --> Cart[Cart service]
    Web --> Payment[Payment service]
    Web --> Shipping[Shipping service]
    Web --> Ratings[Ratings service]
    Cart --> Redis[(Redis)]
    User --> Mongo[(MongoDB)]
    Catalogue --> Mongo
    Payment --> Rabbit[(RabbitMQ)]
    Shipping --> MySQL[(MySQL)]
    Dispatch[Dispatch service] --> Rabbit
```

This is a learning architecture. It is not a production-ready reference design: the upstream sample itself documents limited error handling and application-level security.

## Repository guide

| Path | Purpose |
|---|---|
| `docker-compose.yaml` | Run the sample application locally |
| `docker-compose-load.yaml` | Optional Locust load-generation service |
| `K8s/helm/` | General-purpose Kubernetes Helm chart |
| `K8s/` | Kubernetes examples, quotas, autoscaling, and Istio resources |
| `EKS/` | AWS EKS setup, IAM, ALB controller, EBS CSI, and EKS Helm chart |
| `DCOS/`, `Swarm/`, `OpenShift/` | Additional platform examples retained from the upstream project |
| `.github/workflows/` | Configuration validation CI; it does not deploy to a cluster |

## Prerequisites

### Local Docker Compose

- Docker Engine with the Docker Compose v2 plugin, or Docker Desktop.
- Git.

### Kubernetes / AWS EKS

- An AWS account and an IAM identity with permissions to create the resources described in the EKS guides.
- AWS CLI v2, configured with a named profile or environment credentials.
- `kubectl`, `eksctl`, and Helm 3.
- An EKS-supported AWS Region.
- Familiarity with AWS IAM, Kubernetes namespaces, and basic shell commands.

See [EKS prerequisites](EKS/01-prerequisites.md) before creating cloud resources.

## Option 1 — Run locally with Docker Compose

Clone the repository:

```bash
git clone https://github.com/RepoforKumar/three-tier-architecture-demo.git
cd three-tier-architecture-demo
```

The checked-in `.env` file selects the published Robot Shop image repository and tag. Review it before running:

```dotenv
REPO=robotshop
TAG=latest
```

Pull the published images and start the application:

```bash
docker compose pull
docker compose up -d
docker compose ps
```

Open [http://localhost:8080](http://localhost:8080).

Follow logs:

```bash
docker compose logs -f
```

Stop the application:

```bash
docker compose down
```

To also remove volumes created by Compose, use `docker compose down --volumes`. **This deletes persisted local application data.**

### Build the images from source (optional)

The web image build downloads Instana tracing components and requires a valid Instana agent key. Do not commit the key to Git:

```bash
export INSTANA_AGENT_KEY="YOUR_INSTANA_AGENT_KEY"
docker compose build
```

Use your operating system's secure secret-management approach instead of putting real keys in a committed `.env` file.

### Optional load generation

The repository includes a separate Locust-based load generator. Start it with the Compose override:

```bash
docker compose -f docker-compose.yaml -f docker-compose-load.yaml up -d
```

Use load generation cautiously; it can increase local resource consumption and request volume. Stop it with the same file arguments and `down`.

## Option 2 — Deploy to a local or existing Kubernetes cluster

The general Kubernetes chart is under [K8s/helm](K8s/helm/README.md). For a local cluster such as Minikube, first create/start the cluster and verify your context:

```bash
kubectl config current-context
kubectl get nodes
```

Install the chart with a NodePort service:

```bash
helm upgrade --install robot-shop ./K8s/helm \
  --namespace robot-shop \
  --create-namespace \
  --set nodeport=true
```

Check the deployment:

```bash
kubectl get pods,services -n robot-shop
```

For Minikube, retrieve the web service URL with:

```bash
minikube service web -n robot-shop --url
```

The chart uses a storage class for Redis. Confirm that your cluster provides the configured class or override `redis.storageClassName` with one available in your cluster.

## Option 3 — Deploy to AWS EKS (primary cloud walkthrough)

The EKS guides are designed to be followed in order:

1. [Prerequisites](EKS/01-prerequisites.md) — install tools and configure AWS access.
2. [Create the EKS cluster](EKS/02-eks-cluster-setup.md) — create a managed node group and configure kubectl.
3. [Configure the OIDC provider](EKS/03-oidc-IAM.md) — prepare IRSA for cluster add-ons.
4. [Install the AWS Load Balancer Controller](EKS/04-alb-configuration.md) — grant scoped IAM permissions and install the controller.
5. [Configure EBS CSI storage](EKS/05-ebs-csi-driver.md) — enable persistent volumes for Redis.
6. [Install the Robot Shop Helm chart](EKS/helm/README.md) — deploy services and expose the frontend through an ALB Ingress.

The walkthrough creates billable AWS resources, including EKS control-plane capacity, EC2 worker nodes, load balancers, and EBS volumes. Review the cost notes in the EKS guides and delete the resources when finished.

## Validation and CI

GitHub Actions validates the Docker Compose configuration and both Helm charts. These checks are intended to catch configuration and templating errors without requiring AWS credentials or a running Kubernetes cluster.

The workflows **do not** build/push application images, connect to a self-hosted runner, deploy to AWS, or run production integration tests.

## Troubleshooting

| Symptom | Checks |
|---|---|
| Docker command not found | Install/start Docker Desktop or Docker Engine and verify `docker --version` and `docker compose version`. |
| Frontend is not reachable locally | Run `docker compose ps` and `docker compose logs`; confirm port 8080 is available. |
| Pods are pending | Check `kubectl describe pod`, node capacity, PVC status, and the cluster's storage classes. |
| Redis PVC remains pending on EKS | Confirm the EBS CSI add-on and IAM role are configured, and that the `gp3` StorageClass exists. |
| ALB is not created | Check the AWS Load Balancer Controller deployment and logs, Ingress events, subnet tags, and controller IAM permissions. |

## Security and operational notes

- This repository contains a third-party sample application. Its upstream maintainers explicitly describe it as a demo with limited error handling and no built-in application security.
- Do not expose it to the public internet with real customer data or credentials.
- Use dedicated least-privilege IAM roles; do not paste AWS access keys, Instana keys, registry tokens, or kubeconfig credentials into source files.
- The EKS Ingress example creates an internet-facing ALB. Restrict access with appropriate network controls if you use it.
- Review container image tags and age before deploying. The upstream sample contains legacy components; do not assume every image is suitable for a current production environment.
- The included platform manifests are learning examples and may need version-specific updates for your cluster.
- AWS resources can continue to incur charges after you close your terminal.

## Cleanup

For local Docker Compose:

```bash
docker compose down
```

For Kubernetes:

```bash
helm uninstall robot-shop --namespace robot-shop
kubectl delete namespace robot-shop
```

For EKS, first remove the application/Ingress and add-ons created for the lab, then delete the cluster using the exact cluster name and Region from your setup:

```bash
eksctl delete cluster --name robot-shop-demo --region ap-south-1
```

Review the AWS console and billing dashboard afterwards for any separately created resources, such as IAM policies/roles, load balancers, EBS volumes, or CloudFormation stacks.

## Credits and license

This repository is a fork of [iam-veeramalla/three-tier-architecture-demo](https://github.com/iam-veeramalla/three-tier-architecture-demo), which uses [Instana's Robot Shop sample application](https://github.com/instana/robot-shop). The upstream application, service code, and much of the deployment material are retained and remain attributable to their respective authors.

The upstream repository declares the **Apache-2.0** license. See [LICENSE](LICENSE) in this repository for the applicable license text and notices.

---

Maintained as a hands-on DevOps/cloud learning portfolio project. Deployment to AWS or another cluster is not implied by the presence of these manifests; follow the guides and validate in your own environment.
