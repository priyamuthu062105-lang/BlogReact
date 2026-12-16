# BlogReact – Three-Tier Application CI/CD Deployment on Kubernetes

A three-tier blog application with a React frontend, Node.js/Express backend, and MySQL database. This project demonstrates CI/CD automation with Jenkins, containerization with Docker, vulnerability scanning with Trivy, and deployment to a local k3d Kubernetes cluster.

> **Deployment scope:** This project was deployed to a local k3d cluster (`habit-cluster`). It was not deployed to Amazon EKS.

## Architecture

```mermaid
flowchart TD
    A[GitHub repository] --> B[Jenkins pipeline]
    B --> C[Backend tests and lint]
    C --> D[Frontend lint and build]
    D --> E[Build frontend and backend Docker images]
    E --> F[Trivy image scan - CRITICAL severity]
    F --> G[Import images into k3d]
    G --> H[Update Kubernetes deployments]
    H --> I[Wait for rollout and verify resources]
    I --> J[Local k3d cluster: habit-cluster]
    J --> K[React frontend - 2 pods]
    J --> L[Node.js backend - 2 pods]
    J --> M[MySQL - 1 pod]
    M --> N[mysql-pvc - 1 GiB]
```

## Application architecture

| Tier | Technology | Kubernetes workload |
|---|---|---|
| Frontend | React | `frontend` Deployment |
| Backend | Node.js / Express | `backend` Deployment |
| Database | MySQL 8.4 | `mysql` Deployment with PVC |

## Technology stack

- **Application:** React, Node.js, Express, MySQL
- **CI/CD:** Jenkins
- **Containerization:** Docker
- **Security scanning:** Trivy
- **Orchestration:** Kubernetes on k3d
- **Source control:** Git and GitHub
- **Local development:** Docker Compose

## Jenkins CI/CD pipeline

The Jenkinsfile defines the following stages:

1. **Backend Tests and Lint** – runs `npm ci`, backend tests, and linting in a Node.js 22 Alpine container.
2. **Frontend Lint and Build** – installs dependencies, runs linting, and creates the frontend production build.
3. **Build Docker Images** – builds separate backend and frontend images tagged with `build-${BUILD_NUMBER}`.
4. **Trivy Security Scan** – scans both images for vulnerabilities with severity `CRITICAL`; the stage exits with an error when a critical vulnerability is found.
5. **Import Images into k3d** – imports the locally built images into the `habit-cluster` k3d cluster.
6. **Deploy BlogReact** – updates the backend and frontend Kubernetes Deployments in the `blogapp` namespace and waits for each rollout.
7. **Verify Deployment** – lists Deployments, Pods, and Services in the `blogapp` namespace.

The pipeline uses the Jenkins kubeconfig at `/var/lib/jenkins/.kube/config` and deploys to namespace `blogapp`.

## Kubernetes configuration

The repository contains Kubernetes manifests for the application components:

- `backend-k8s.yaml`
- `frontend-k8s.yaml`
- `mysql-deployment.yaml`
- `mysql-pvc.yaml`
- `mysql-service.yaml`

The Jenkins pipeline updates the existing `backend` and `frontend` Deployments. The MySQL workload is defined separately in its Kubernetes manifest.

### MySQL storage

The MySQL Deployment mounts the `mysql-pvc` claim at `/var/lib/mysql`.

| Setting | Configured value |
|---|---|
| Image | `mysql:8.4` |
| Namespace | `blogapp` |
| Replicas | 1 |
| Container port | 3306 |
| Database | `blogdb` |
| PVC | `mysql-pvc` |
| Storage class | `local-path` |
| Requested storage | 1Gi |
| Access mode | `ReadWriteOnce` |
| Health checks | Readiness and liveness probes |

## Deployment verification

The following results were observed from the local cluster using:

```bash
kubectl get pods -n blogapp
kubectl get pvc -n blogapp
kubectl get deployments -n blogapp
```

### Pod status observed

| Pod | Ready | Status |
|---|---:|---|
| `backend-555b8cd76f-bwfgs` | 1/1 | Running |
| `backend-555b8cd76f-wscv9` | 1/1 | Running |
| `frontend-68d9b5889b-brb9c` | 1/1 | Running |
| `frontend-68d9b5889b-zxb8b` | 1/1 | Running |
| `mysql-74b8bb74d7-6j7ks` | 1/1 | Running |

### Deployment status observed

| Deployment | Ready | Up-to-date | Available |
|---|---:|---:|---:|
| `backend` | 2/2 | 2 | 2 |
| `frontend` | 2/2 | 2 | 2 |
| `mysql` | 1/1 | 0 | 1 |

### Persistent volume claim observed

| PVC | Status | Capacity | Access mode | Storage class |
|---|---|---:|---|---|
| `mysql-pvc` | Bound | 1Gi | RWO | `local-path` |

**Verification note:** The five listed Pods were `Running` and `1/1 Ready` when the commands were executed. The MySQL PVC was `Bound`. The MySQL Deployment reported `1/1` Ready and `1` Available, while its `UP-TO-DATE` count was `0`; investigate this rollout detail if you need to report a fully up-to-date Deployment.

## Useful Kubernetes commands

```bash
# View application Pods
kubectl get pods -n blogapp

# View Deployments
kubectl get deployments -n blogapp

# View Services
kubectl get services -n blogapp

# View persistent volume claims
kubectl get pvc -n blogapp

# Inspect MySQL Deployment
kubectl describe deployment mysql -n blogapp

# Inspect MySQL Pod logs
kubectl logs deployment/mysql -n blogapp

# Check the k3d cluster
kubectl get nodes
```

## Security and configuration notes

- Trivy is configured to fail the pipeline for **CRITICAL** image vulnerabilities. The shown Jenkinsfile does not configure a HIGH-severity failure threshold.
- The Jenkinsfile builds and imports images into the local k3d cluster. It does not push images to Docker Hub or Amazon ECR.
- SonarQube, Nexus, Prometheus, and Grafana are not stages in the supplied Jenkinsfile. Do not list them as integrated pipeline capabilities unless separately configured and verified.
- The supplied MySQL manifest contains credentials directly in the YAML. Replace them with Kubernetes Secret references before publishing the manifest. If the exposed values are real, rotate them. Do not commit real credentials to GitHub.
- The project uses local k3d Kubernetes, not Amazon EKS.

## Project outcome

This project demonstrates a practical three-tier application deployment workflow: testing and building frontend/backend code, creating Docker images, scanning images with Trivy, importing images into a local k3d cluster, updating Kubernetes Deployments, and verifying Pods, Services, and persistent storage.

## Repository

[BlogReact – GitHub](https://github.com/priyamuthu062105-lang/BlogReact)

## Project Screenshots

The following screenshots show the CI/CD pipeline, security scans, Kubernetes deployment, persistent storage, and running frontend application.

### 1. Frontend HTTP 200 Response
![Frontend HTTP 200](screenshots/01-frontend-http-200.png)

### 2. Jenkins Build #6 Console
![Jenkins Build Console](screenshots/02-jenkins-build-6-console.png)

### 3. Kubernetes Workloads, Pods and Services
![Kubernetes Workloads](screenshots/03-kubernetes-workloads-pods-services.png)

### 4. MySQL Persistent Volume Claim
![MySQL PVC](screenshots/04-mysql-pvc-bound.png)

### 5. Jenkins Dashboard
![Jenkins Dashboard](screenshots/05-jenkins-dashboard-build-6.png)

### 6. Jenkins Build Details
![Jenkins Build Details](screenshots/06-jenkins-build-6-details.png)

### 7. Trivy Backend Image Scan
![Trivy Backend Scan](screenshots/07-trivy-backend-image-scan-build-6.png)

### 8. Trivy Frontend Image Scan
![Trivy Frontend Scan](screenshots/08-trivy-frontend-image-scan-build-6.png)

### 9. BlogReact Frontend Application
![BlogReact Frontend](screenshots/09-blogreact-frontend-browser.png)

**Deployment note:** The screenshots document a local k3d Kubernetes deployment, not an Amazon EKS deployment.
