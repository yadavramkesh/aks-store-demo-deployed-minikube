# AKS Store Demo (Terraform + Helm)

This repository contains the AKS Store Demo microservices application packaged for **Azure Kubernetes Service (AKS)** provisioning with **Terraform** and Kubernetes deployment with **Helm**.

## Repository Layout

| Path | Purpose |
| :--- | :--- |
| `infra/terraform/` | Terraform configuration for AKS, optional ACR, Azure OpenAI, Service Bus, Cosmos DB, Observability, and Workload Identity |
| `charts/aks-store-demo/` | Helm chart to deploy the application microservices to AKS |
| `src/` | Microservice source code and Dockerfiles |
| `tests/` | Playwright end-to-end and traffic simulation tests |
| `assets/` | Architecture diagrams |

## Architecture

| Service | Description |
| :--- | :--- |
| `makeline-service` | Processes orders from the queue and persists them (Go) |
| `order-service` | Accepts customer orders and sends them to the queue (Node.js) |
| `product-service` | Product catalog CRUD API (Rust) |
| `store-front` | Customer web application (Vue.js) |
| `store-admin` | Store staff admin portal (Vue.js) |
| `virtual-customer` | Optional order-generation simulator (Rust) |
| `virtual-worker` | Optional order-completion simulator (Rust) |
| `ai-service` | Optional generative text/image service using OpenAI / Azure OpenAI (Python) |
| `documentdb` / `rabbitmq` | Default in-cluster DB and queue (replaced by Cosmos DB / Service Bus when enabled) |

![Logical Application Architecture Diagram](assets/demo-arch-with-openai.png)

## Prerequisites

- [Azure CLI (`az`)](https://learn.microsoft.com/cli/azure/install-azure-cli)
- [Terraform](https://developer.hashicorp.com/terraform/install) (`>= 1.9.2`)
- [kubectl](https://kubernetes.io/docs/tasks/tools/) and [kubelogin](https://azure.github.io/kubelogin/install.html)
- [Helm](https://helm.sh/docs/intro/install/)

Ensure you are logged into Azure (`az login`) and have sufficient permissions (such as `Owner` or `Contributor` + `User Access Administrator`) to create RBAC role assignments.

## 1. Provision Infrastructure with Terraform

```bash
cd infra/terraform
cp terraform.tfvars.example terraform.tfvars
# Edit terraform.tfvars to set environment, location, and optional Azure services
```

Initialize and apply:

```bash
terraform init
terraform plan
terraform apply
```

> **Note:** `infra/terraform/main.tf` sets `resource_provider_registrations = "none"`, so ensure required Azure resource providers (such as `Microsoft.ContainerService`, and optionally `Microsoft.CognitiveServices`, `Microsoft.ServiceBus`, `Microsoft.DocumentDB`, `Microsoft.OperationalInsights`, `Microsoft.AlertsManagement`) are registered in your subscription beforehand (`az provider register --namespace <provider>`).

## 2. Connect to the AKS Cluster

```bash
RG_NAME=$(terraform output -raw AZURE_RESOURCE_GROUP)
AKS_NAME=$(terraform output -raw AZURE_AKS_CLUSTER_NAME)
NAMESPACE=$(terraform output -raw AZURE_AKS_NAMESPACE)

az aks get-credentials --resource-group "$RG_NAME" --name "$AKS_NAME"
kubelogin convert-kubeconfig -l azurecli
```

*(Optional)* If you enabled `deploy_azure_container_registry = "true"`, import the prebuilt images into your ACR (or build from `src/` with `az acr build`):

```bash
ACR_NAME=$(terraform output -raw AZURE_CONTAINER_REGISTRY_NAME)
for svc in ai-service makeline-service order-service product-service store-admin store-front virtual-customer virtual-worker; do
  az acr import --name "$ACR_NAME" \
    --source "ghcr.io/azure-samples/aks-store-demo/${svc}:latest" \
    --image "aks-store-demo/${svc}:latest"
done
```

## 3. Deploy the Application with Helm

From the repository root, deploy using the local Helm chart:

### Option A: Default Deployment (In-Cluster RabbitMQ + DocumentDB, No AI)

```bash
helm upgrade --install aks-store-demo ./charts/aks-store-demo \
  --namespace "$NAMESPACE" \
  --create-namespace \
  --set namespace="$NAMESPACE"
```

### Option B: With Optional Azure Services Enabled in Terraform

Create a `custom-values.yaml` (ignored by git) using your `terraform output` values—for example, setting `useAzureAd: true`, `managedIdentityName`, `managedIdentityClientId`, and the endpoints for Azure OpenAI (`aiService.*`), Service Bus (`useRabbitMQ: false`, `orderService.queueHost`, `makelineService.orderQueueHost`), or Cosmos DB (`useDocumentDB: false`, `makelineService.orderDBApi`, `makelineService.orderDBUri`)—then run:

```bash
helm upgrade --install aks-store-demo ./charts/aks-store-demo \
  --namespace "$NAMESPACE" \
  --create-namespace \
  -f custom-values.yaml
```

## 4. Verify & Clean Up

Check pods and external service IPs:

```bash
kubectl get pods -n "$NAMESPACE"
kubectl get svc -n "$NAMESPACE" store-front store-admin
```

To destroy all Azure resources provisioned by Terraform:

```bash
cd infra/terraform
terraform destroy
```
