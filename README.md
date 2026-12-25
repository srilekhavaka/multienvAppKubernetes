# MultiEnv Ticket Management System — Kubernetes & AWS EKS Deployment

A multi-environment ticket management application built with **React**, **Python Flask** (Gunicorn for production), and **MongoDB**, containerized with Docker and deployed to **Kubernetes** (Docker Desktop locally and **Amazon EKS** in the cloud).

## Architecture Overview

- **Frontend (`frontend`)**: React UI running on container port `3000` (exposed via port `80` on AWS LoadBalancer), routing Dev and Prod requests independently via `REACT_APP_DEV_BACKEND_URL` and `REACT_APP_PROD_BACKEND_URL`.
- **Dev Backend (`backend-dev`)**: Flask development server (`FLASK_DEBUG=1`) on port `3001` connected to `travelmemory_dev`.
- **Prod Backend (`backend-prod`)**: Non-root Gunicorn production server (`FLASK_DEBUG=0`) on port `3002` connected to `travelmemory_prod`.
- **Database (`mongo`)**: MongoDB (`mongo:7`) on port `27017` inside the `multienv-app` namespace.

## Environment Variables (`.env.example`)

| Service | Variable | Description | Example / Placeholder |
| :--- | :--- | :--- | :--- |
| `frontend` | `REACT_APP_DEV_BACKEND_URL` | Dev API base URL | `http://<DEV_ELB_HOSTNAME>:3001` |
| `frontend` | `REACT_APP_PROD_BACKEND_URL` | Prod API base URL | `http://<PROD_ELB_HOSTNAME>:3002` |
| `frontend` | `DISABLE_ESLINT_PLUGIN` | Prevents ESLint plugin build conflicts | `true` |
| `backend-dev` | `MONGO_URI` | Dev MongoDB connection string | `mongodb://mongo:27017/travelmemory_dev` |
| `backend-prod` | `MONGO_URI` | Prod MongoDB connection string | `mongodb://mongo:27017/travelmemory_prod` |

---
## Project Structure

```
multienvAppKubernetes/
├── backend/
│   ├── dev/
│   │   ├── app.py
│   │   ├── Dockerfile
│   │   └── requirements.txt
│   └── prod/
│       ├── app.py
│       ├── Dockerfile
│       └── requirements.txt
├── frontend/
│   ├── src/
│   ├── Dockerfile
│   └── package.json
├── k8s/
│   ├── namespace.yaml
│   ├── configmap.yaml
│   ├── mongo.yaml
│   ├── backend-dev.yaml
│   ├── backend-prod.yaml
│   └── frontend.yaml
└── README.md
```



## Deployment Steps (Amazon ECR + Amazon EKS)


Step 1: Build and Push linux/amd64 Images to Amazon ECR

From your local project root (C:\multienvAppKubernetes), authenticate Docker with Amazon ECR, create the three private repositories, and build/push linux/amd64 images (required for standard t3.medium EKS worker nodes):
powershell
$REGION = "<AWS_REGION>"
$ACCOUNT_ID = "<ACCOUNT_ID>"
$REGISTRY = "${ACCOUNT_ID}.dkr.ecr.${REGION}.amazonaws.com"

# 1. Authenticate Docker to Amazon ECR
aws ecr get-login-password --region $REGION | docker login --username AWS --password-stdin $REGISTRY

# 2. Create private ECR repositories
aws ecr create-repository --repository-name multienv-backend-dev --region $REGION
aws ecr create-repository --repository-name multienv-backend-prod --region $REGION
aws ecr create-repository --repository-name multienv-frontend --region $REGION

# 3. Build images for linux/amd64
docker build --platform linux/amd64 -t "$REGISTRY/multienv-backend-dev:latest" -f backend/dev/Dockerfile ./backend/dev
docker build --platform linux/amd64 -t "$REGISTRY/multienv-backend-prod:latest" -f backend/prod/Dockerfile ./backend/prod
docker build --platform linux/amd64 -t "$REGISTRY/multienv-frontend:latest" -f frontend/Dockerfile ./frontend

# 4. Push images to ECR
docker push "$REGISTRY/multienv-backend-dev:latest"
docker push "$REGISTRY/multienv-backend-prod:latest"
docker push "$REGISTRY/multienv-frontend:latest"
Use code with caution.

Step 2: Provision the EKS Cluster in AWS CloudShell

Open AWS CloudShell in the AWS Management Console, install eksctl, and provision the cluster with two managed t3.medium worker nodes:
bash
# 1. Install eksctl in CloudShell
ARCH=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')
URL=$(printf "https://%s/%s/releases/latest/download/eksctl_%s_%s.tar.gz" "github.com" "eksctl-io/eksctl" "$(uname -s)" "$ARCH")
curl -sL "$URL" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
eksctl version

# 2. Create the EKS cluster (~15–20 minutes)
eksctl create cluster \
  --name multienv-cluster \
  --region <AWS_REGION> \
  --nodegroup-name multienv-nodes \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 1 \
  --nodes-max 3 \
  --managed

# 3. Verify worker nodes are Ready
kubectl get nodes
Use code with caution.

Step 3: Deploy Database & Backends to Generate ELB Endpoints

1. Update k8s/backend-dev.yaml, k8s/backend-prod.yaml, and k8s/frontend.yaml to reference your private ECR image URIs (imagePullPolicy: Always) and set all three Kubernetes Service types to LoadBalancer.
2. Apply the namespace, ConfigMap, MongoDB, and both backend deployments first so AWS provisions their external LoadBalancer hostnames:
bash
kubectl apply -f k8s/namespace.yaml -f k8s/configmap.yaml -f k8s/mongo.yaml -f k8s/backend-dev.yaml -f k8s/backend-prod.yaml

# Wait until EXTERNAL-IP changes from <pending> to ...elb.amazonaws.com
kubectl get svc -n multienv-app -w
Use code with caution.

Step 4: Wire Live Backend ELB URLs & Deploy Frontend

Capture the generated backend-dev and backend-prod LoadBalancer hostnames into k8s/configmap.yaml, apply the updated ConfigMap, and launch the React frontend:
bash
DEV_ELB=$(kubectl get svc backend-dev -n multienv-app -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
PROD_ELB=$(kubectl get svc backend-prod -n multienv-app -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')

# Update k8s/configmap.yaml with:
# REACT_APP_DEV_BACKEND_URL: "http://${DEV_ELB}:3001"
# REACT_APP_PROD_BACKEND_URL: "http://${PROD_ELB}:3002"

kubectl apply -f k8s/configmap.yaml -f k8s/frontend.yaml
kubectl get pods,svc -n multienv-app
Use code with caution.
Open http://<FRONTEND_ELB_HOSTNAME> in your browser to create and verify tickets independently across both Dev and Prod environments.

Issues Encountered & Resolutions

1. Windows Application Control Blocked eksctl.exe:
	• Issue: Local execution of eksctl in Windows PowerShell was blocked by Windows Application Control policy.
	• Resolution: Installed and executed eksctl inside AWS CloudShell (Amazon Linux) in the browser to create, manage, and delete the EKS cluster cleanly.
2. PowerShell Variable Parsing Error on ECR Registry URL (no such host):
	• Issue: Writing $ACCOUNT_ID.dkr.ecr.$amazonaws.com in PowerShell caused $REGION. to be parsed as an empty object property, breaking docker login.
	• Resolution: Wrapped variables in curly braces (${ACCOUNT_ID}.dkr.ecr.${REGION}.amazonaws.com) and verified the complete string before authenticating.
3. ARM64 Laptop vs. x86_64 EKS Worker Node Architecture Mismatch:
	• Issue: Building Docker images natively on an ARM64 Windows laptop causes exec format error / manifest mismatches on standard t3.medium (linux/amd64) EKS nodes.
	• Resolution: Cross-compiled all three images using --platform linux/amd64 with explicit Dockerfile paths (backend/dev/Dockerfile, backend/prod/Dockerfile, and frontend/Dockerfile).
4. React Frontend Container Exiting Immediately in Kubernetes:
	• Issue: The React container (npm start) exited immediately when scheduled in Kubernetes without an attached terminal.
	• Resolution: Added stdin: true, tty: true, BROWSER: "none", and CI: "true" to the frontend Deployment spec.
5. Database Isolation Between dev and prod Environments:
	• Issue: Sharing a single MONGO_URI in ConfigMap caused dev and prod backends to read and write to the same MongoDB database.
	• Resolution: Split database settings into MONGO_URI_DEV (travelmemory_dev) and MONGO_URI_PROD (travelmemory_prod) in ConfigMap and mapped each key via configMapKeyRef to MONGO_URI in its respective Deployment.
6. Frontend Dev Tickets Not Appearing (REACT_APP_DEV_BACKEND_URL Mismatch):
	• Issue: Tickets.js read process.env.REACT_APP_DEV_BACKEND_URL, whereas the initial Kubernetes ConfigMap defined REACT_APP_BACKEND_URL, causing Dev API calls to fall back to http://localhost:3001.
	• Resolution: Updated configmap.yaml with REACT_APP_DEV_BACKEND_URL pointing to the live backend-dev LoadBalancer URL (:3001) and ran kubectl rollout restart deployment/frontend -n multienv-app.
7. Browsers Auto-Upgrading LoadBalancer Links to https://:
	• Issue: Opening Classic Load Balancer hostnames directly in mobile browsers timed out because browsers defaulted to https:// on an HTTP-only ELB without SSL.
	• Resolution: Explicitly accessed endpoints using http:// with their target ports (:3001/api/tickets, :3002/api/tickets, and :80 for frontend).

Teardown & Cleanup

Delete the Kubernetes manifests first so AWS removes all three Classic Load Balancers cleanly before tearing down the EKS cluster and VPC:
bash
# 1. Remove Kubernetes services and deployments (deletes AWS LoadBalancers)
kubectl delete -f k8s/

# 2. Delete the EKS cluster, node group, and VPC (~10 minutes)
eksctl delete cluster --name multienv-cluster --region <AWS_REGION>