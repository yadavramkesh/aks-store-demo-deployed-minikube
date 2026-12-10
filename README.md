

## 3. Architecture Diagram Explanation

**User Query:**
> Can you explain the current architecture diagram?

**Input / Explanation:**
- Based on `assets/demo-arch-with-openai.png` (and the non-AI variant `assets/demo-arch.png`):
  1. **Users & Web Frontends (Left):**
     - **Customers → `store-front` (Vue.js):** Calls `product-service` (catalog) and `order-service` (submit orders).
     - **Employees → `store-admin` (Vue.js):** Calls `product-service` (manage products), `makeline-service` (view/complete orders), and optionally `ai-service` (generate descriptions/images).
  2. **Backend Microservices (Middle):**
     - **`order-service` (Node.js):** Publishes incoming orders to the Order Queue.
     - **`product-service` (Rust):** Product catalog CRUD REST API.
     - **`makeline-service` (Go):** Consumes orders from the queue, stores/updates them in the Order Database, and serves `store-admin`.
     - **`ai-service` (Python, optional):** Calls OpenAI / Azure OpenAI Chat Completion.
  3. **Messaging, Storage & External AI (Right):**
     - **Order Queue:** RabbitMQ by default (or Azure Service Bus when enabled in Terraform).
     - **Order Database:** MongoDB / DocumentDB by default (or Azure Cosmos DB when enabled in Terraform).
     - **Chat Completion:** OpenAI or Azure OpenAI endpoint.
  4. **Background Simulators (not drawn in the diagram):** `virtual-customer` (Rust) and `virtual-worker` (Rust) simulate order creation and completion when enabled.

---

## 4. Purpose of `azd-hooks/`

**User Query:**
> What is the use of `azd-hooks`?

**Input / Explanation:**
- `azd-hooks/` contained cross-platform lifecycle scripts (`.sh` for Linux/macOS, `.ps1` for Windows) executed automatically by `azd` as defined in `azure.yaml`:
  - `preprovision`: Enabled `azd` alpha AKS Helm/Kustomize flags, registered Azure resource providers and `AzureMonitorMetricsControlPlanePreview`, installed `aks-preview` & `amg` CLI extensions, and set `DEPLOY_AZURE_CONTAINER_REGISTRY=true` if `BUILD_CONTAINERS=true`.
  - `postprovision`: When ACR was enabled, either built all 8 service images from `src/*` (`az acr build`) or imported prebuilt images from `ghcr.io` (`az acr import`).
  - `predeploy`: Ensured `kubelogin` was installed and generated `custom-values.yaml` from Terraform outputs to configure Helm (`namespace`, `SOURCE_REGISTRY`, Workload Identity, OpenAI, Service Bus, Cosmos DB).
  - `postdeploy`: Deleted the temporary `custom-values.yaml`.
- In a standalone Terraform + Helm workflow (without `azd`), these hooks do not run automatically.

---

## 5. Cleaning the Repository for Standalone Terraform + Helm

**User Query:**
> Remove unnecessary files and create a clean repo required for AKS deployment via Terraform and deployment via Helm.
> *(Clarified preferences: standalone Terraform + Helm without `azd`, keep both `src/` and `tests/`, keep all Terraform `.tf` modules, keep local `charts/aks-store-demo/`.)*

**Actions & Input:**
- **Removed:** `azure.yaml`, `azure-bicep.yaml`, `azure-build-from-source.yaml`, `azd-hooks/`, `docs/`, `infra/bicep/`, `kustomize/`, `fleet/`, `sample-manifests/`, `ai-service.yaml`, `aks-store-all-in-one.yaml`, `aks-store-ingress-quickstart.yaml`, `aks-store-quickstart.yaml`, `Makefile`, `docker-compose.yml`, `docker-compose-quickstart.yml`, and unused CI workflows (`audit-bicep.yml`, `package-oci-artifact.yaml`, `test-e2e*.yaml`).
- **Updated Terraform & repo files:**
  - Replaced `azd`-templated `infra/terraform/main.tfvars.json` with `infra/terraform/terraform.tfvars.example`.
  - Added a `helm_sa` federated identity credential in `infra/terraform/workloadidentity.tf` matching the single ServiceAccount (`mi-<name>`) created by `charts/aks-store-demo/`.
  - Updated `.gitignore` to ignore `*.tfstate*`, `crash.log`, and `terraform.tfvars`.
  - Verified `terraform -chdir=infra/terraform fmt -check -diff` exited `0`.

---

## 6. Missing `backend.tf` & Source Dockerfiles

**User Query:**
> In the `infra/terraform` folder some files seem missing like `backend.tf`, and I am unable to see the Dockerfile of the source code.

**Input / Explanation:**
- **`backend.tf`:** Was never part of the original repository. Because `infra/terraform/main.tf` has no `backend` block, Terraform defaults to local state (`terraform.tfstate`). A `backend "azurerm"` block in a `backend.tf` file can be added if remote Azure Storage state is desired.
- **Dockerfiles:** There is no root `Dockerfile` because each microservice builds independently. All 8 Dockerfiles exist inside `src/<service>/Dockerfile` (`ai-service`, `makeline-service`, `order-service`, `product-service`, `store-admin`, `store-front`, `virtual-customer`, `virtual-worker`).

**User Follow-up:**
> OK, so each microservice has its own Dockerfile.

**Input:**
- Confirmed each microservice uses its own multi-stage `Dockerfile` (e.g., `src/makeline-service/Dockerfile`).
- Noted that when building custom images into ACR with `az acr build`, `charts/aks-store-demo/Chart.yaml` defaults `image.tag` to `appVersion` (`2.2.0`) when `image.tag` is empty in `values.yaml`—so builds should either be tagged `:2.2.0` or passed via `--set <service>.image.tag=<tag>`.

---

## 7. Per-Service Tests vs. Root `tests/` & Local Verification

**User Query:**
> I can also see each microservice has its own `src` tests and one root-level `tests` folder is also present. How to verify the microservices are working fine locally before deploying to AKS?

**Input / Explanation:**
- **Per-service tests & `docker-compose.yml` (`src/<service>/`):** Used for isolated local development of a single microservice (unit/component tests, `.http` files like `test-product-service.http`, and service-specific `docker-compose.yml` files that launch only local dependencies).
- **Root `tests/` folder:** Full-stack Playwright E2E (`tests/e2e/`) and traffic simulation (`tests/traffic/`) tests run against the deployed `store-front` and `store-admin` URLs.
- **Three ways to verify locally:**
  1. Per-service unit tests/builds (`npm test`, `npm run test:unit`, `cargo test`, `go test ./...`, `pytest`).
  2. Individual service run with its local `docker-compose.yml` and `.http` / `curl` checks.
  3. Full-stack test (via Minikube + Helm or restored Compose) followed by the root Playwright `tests/` suite.

---


---

## 9. Testing on Local Minikube, Docker, `npm`, and Helm Setup

**User Queries:**
1. *In my system I have Minikube, Docker, `npm`, and Angular CLI installed—can I test it there?*
2. *Does Helm need to be installed on my Ubuntu system or inside the Dockerized Minikube?*
3. *Got `current-context is not set`, `minikube` `Stopped`, and `The connection to the server localhost:8080 was refused`.*
4. *Now Minikube is running, `kubectl` is configured, and the control plane node is ready.*

**Inputs & Steps:**
- Confirmed Minikube + Docker can run the full Helm chart locally with **no Azure resources** (`values.yaml` defaults to `useRabbitMQ: true`, `useDocumentDB: true`, `useAzureAd: false`, `aiService.create: false`).
- Noted Angular CLI is not used (both UIs are Vue.js + Vite) and **Helm must be installed on the Ubuntu host** (as a client-side CLI reading `~/.kube/config`).
- Explained that `localhost:8080` refused occurs because Minikube was stopped; started Minikube (`minikube start --cpus=2 --memory=4096`), verified `kubectl config current-context` (`minikube`) and `kubectl get nodes`.
- Verified `helm v4.3.0` was installed and `helm lint ./charts/aks-store-demo` passed (`0` failures), then deployed:
  ```bash
  helm upgrade --install aks-store-demo ./charts/aks-store-demo \
    --namespace pets \
    --create-namespace \
    --set namespace=pets
  ```

---

## 10. Minikube Pod Failures Diagnosis & Fix

**User Query:**
> Ran the Helm deploy command, but pods are not coming up (`documentdb-0`, `makeline-service`, `order-service`, `product-service`, `virtual-worker` unready or restarting).
> *(User then confirmed applying the proposed fix.)*

**Diagnosis, Changes & Verification:**
- **Root Cause (from `kubectl get events` and `kubectl logs`):** Hardcoded `limits.cpu` values in `charts/aks-store-demo/templates/` severely CPU-throttled pods and caused probe timeouts (`documentdb-0` starved during PostgreSQL init at `25m` CPU and missed port `10260`; `makeline-service` returned `503` on `/health` waiting on `documentdb:10260`; `product-service` / `virtual-customer` / `virtual-worker` probes timed out at `2m` CPU; `order-service` failed startup probe at `75m` CPU).
- **Applied Resource Limit Fixes in `charts/aks-store-demo/templates/`:**
  - `documentdb.yaml`: `cpu` `5m`/`25m` → `50m`/`500m`
  - `order-service.yaml`: `cpu` `1m`/`75m` → `25m`/`250m`
  - `makeline-service.yaml`: `cpu` `1m`/`5m` → `10m`/`150m`, `memory` `6Mi`/`20Mi` → `16Mi`/`64Mi`
  - `product-service.yaml`: `cpu` `1m`/`2m` → `10m`/`150m`, `memory` `1Mi`/`20Mi` → `16Mi`/`64Mi`
  - `virtual-customer.yaml` & `virtual-worker.yaml`: `cpu` `1m`/`2m` → `10m`/`100m`, `memory` `1Mi`/`20Mi` → `16Mi`/`64Mi`
- **Verification:** Ran `helm lint`, upgraded release `aks-store-demo` (revision 2), deleted the stale `documentdb-0` pod so the StatefulSet recreated it with `500m` CPU (`Ready` in 24s), and confirmed all **9 pods** in `pets` reached **`1/1 Running` with `0` restarts**.
- **User Confirmation:** Verified both `store-front` (`http://localhost:8080`) and `store-admin` (`http://localhost:8081`) worked in the browser via `kubectl port-forward`.

---

## 11. DevOps & Kubernetes Learning Roadmap

**User Query:**
> Since I am doing this to understand DevOps and Kubernetes concepts, what do you recommend doing next in this setup for learning?

**Input / Recommendations:**
1. **Kubernetes Core Concepts (on Minikube):** Compare `Deployment` vs. `StatefulSet`, test `startup`/`readiness`/`liveness` probes, inspect `initContainers` + `ConfigMap`/`Secret` (`wait-for-rabbitmq`), practice scaling & `HorizontalPodAutoscaler` with `metrics-server`.
2. **Helm Engineering:** Parameterize hardcoded `resources` into `values.yaml`, add a `PersistentVolumeClaim` (`volumeClaimTemplates`) to `documentdb.yaml`, replace dual `LoadBalancer` services with an `Ingress`, and practice `helm history` / `helm rollback`.
3. **Containers, Security & Testing:** Practice the inner code → Docker → Helm loop in `src/`, wire `podSecurityContext`/`securityContext` (`runAsNonRoot: true`), and run Playwright smoke tests in `tests/`.
4. **Azure IaC & DevSecOps:** Study Terraform AVM modules and Cilium in `infra/terraform/`, add remote state (`backend "azurerm"`), study OIDC Workload Identity in `workloadidentity.tf`, and explore Trivy IaC scanning in `.github/workflows/audit-terraform.yml`.

---

## 12. Pushing to GitHub Repository

**User Query:**
> I want to push this to my git repo `https://github.com/yadavramkesh/ramkesh.git`.
> *(Confirmed adding a separate `ramkesh` remote and force-pushing `main` over existing remote commit `81beccbc`.)*

**Actions & Status:**
- Added remote `ramkesh` (`https://github.com/yadavramkesh/ramkesh.git`) while keeping `origin` (`https://github.com/yadavramkesh/aks-store-demo.git`).
- Committed all staged changes to `main` (`f4ec968`, message: `"Clean repo for standalone Terraform + Helm AKS deployment"`).
- `git push` failed due to an invalid/expired GitHub keyring token (`gh auth status` showed invalid token for `yadavramkesh`).
- **Remaining steps to push:**
  ```bash
  gh auth login -h github.com
  git push --force-with-lease=refs/heads/main:81beccbc6dfb65e4a3e8f88beedcc541585c87d9 ramkesh main
  ```
