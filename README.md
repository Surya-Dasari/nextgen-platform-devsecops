# NextGen Platform

A cloud-native microservices application (Node.js frontend, Spring Boot services, PostgreSQL) with a secure CI pipeline and GitOps delivery. It is deployed to **OpenShift**, **Amazon EKS** and a local **kind** cluster.

The application is deliberately small. The focus is the platform around it: quality and security gates in CI, versioned images, GitOps delivery, encrypted secrets, observability, and operational documentation.

## What's in this repository

- **CI quality and security gates:** Maven unit tests, SonarQube quality gate, and Trivy image scanning that fails the build on critical vulnerabilities
- **GitOps delivery:** Jenkins commits new image versions to the Kubernetes manifests, and Argo CD syncs them to the cluster
- **Declarative deployments:** Kustomize base with `dev` and `qa` overlays (OpenShift) and a Helm chart (Amazon EKS)
- **Secrets in Git as Sealed Secrets:** the `dev` overlay stores PostgreSQL and auth-service secrets in encrypted form
- **Observability:** Prometheus and Loki Helm values (`platform/observability/`), plus Alertmanager configuration and alert rules for crash loops and pod failures (kind branch)
- **Secret scanning:** gitleaks configuration (EKS branch)
- **Release tooling:** release-tag validation and automated version management
- **Event streaming:** a Kafka setup and a producer in the API service (kind branch)
- **Operational documentation:** architecture, design evolution, OpenShift troubleshooting, and runbooks (see [Documentation](#documentation))

## Components

| Component | Responsibility |
|---|---|
| `frontend` | Node.js + Express UI |
| `authservice` | Credential verification and JWT issuance |
| `userservice` | User creation, validation, and ownership of user data |
| `apiservice` | Spring Boot API service |
| PostgreSQL | Persistent store, run as a StatefulSet |

Request and authentication flows are documented in [`docs/architecture`](docs/architecture).

## CI/CD Pipeline

The Jenkins pipeline (`Jenkinsfile` on `main`) runs these stages:

1. **Checkout**
2. **Validate release tag:** `scripts/validate_release.py`
3. **Set version:** `scripts/set_version.sh`
4. **Read version and Git SHA** for image tagging
5. **Build and unit test:** `mvn clean verify`
6. **SonarQube scan** and **quality gate** (aborts the pipeline on failure)
7. **Publish artifacts to Nexus**
8. **Build Docker images** for all four services, tagged with the application version and the short Git SHA
9. **Trivy image scan:** fails the pipeline on CRITICAL vulnerabilities
10. **Push images to Docker Hub**
11. **GitOps update (dev branch):** write the new image version into `deploy/base` and commit it; Argo CD syncs the change to the cluster

Images are scanned before they are pushed, and nothing is deployed unless the quality gate and the scan pass.

## Deployment Targets

Each target has its own branch with its platform-specific deployment configuration.

| Target | Branch | Deployment approach |
|---|---|---|
| OpenShift (Developer Sandbox) | `openshift` | Kustomize base with `dev` and `qa` overlays |
| Amazon EKS | `eks-env` | Helm chart (`nextgen-platform/`) |
| Local development (kind) | `kind-cluster-dev` | Kubernetes manifests, Kafka, alerting rules |

`main` is the default branch.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Node.js, Express |
| Backend | Spring Boot (Java 17), Maven |
| Authentication | JWT (HMAC), BCrypt password hashing |
| Database | PostgreSQL |
| CI | Jenkins, SonarQube, Nexus, Trivy, Docker, Docker Hub |
| Delivery | Argo CD (GitOps), Kustomize, Helm |
| Platforms | OpenShift, Amazon EKS, kind |
| Secrets | Sealed Secrets, gitleaks |
| Observability | Prometheus, Loki, Alertmanager |
| Messaging | Kafka (kind branch) |
| Scripting | Python, Bash |

## Design Decisions

**Versioned, traceable images.** Every image is tagged with the application version and the short Git SHA, so each running pod maps back to one specific build and commit. A rollback means pointing the manifests at a known tag.

**GitOps delivery.** CI does not touch the cluster. It commits the new image version to Git, and Argo CD reconciles the cluster to what Git declares. The repository stays the single source of truth, and every change is reviewable and reversible.

**Gates before artifacts.** Unit tests and the SonarQube quality gate run before anything is published. Trivy scans the images before they are pushed to the registry.

**Encrypted secrets in Git.** Sealed Secrets lets encrypted secrets live next to the manifests; only the controller in the target cluster can decrypt them.

**Stateful database.** PostgreSQL runs as a StatefulSet for stable pod identity and persistent volume support.

**Separated responsibilities.** The auth service does not own user data. It verifies credentials through the user service and only issues tokens, so password handling and storage stay in one place.

## Documentation

| Topic | Location |
|---|---|
| Architecture and request flow | `docs/architecture/` |
| How the design evolved (H2 without JWT, PostgreSQL migration, JWT authentication) | `docs/evolution/` |
| OpenShift services, routes, quotas, and rollout debugging | `docs/openshift/` |
| Runbooks (Node.js crash loops, UI 503 errors) | `docs/runbooks/` |

## Roadmap

- Unit tests for the remaining services
- Additional overlays for further environments

## Author

**Surya Dasari**, DevOps & Platform Engineer
[LinkedIn](https://linkedin.com/in/suryanarayana-dasari)
