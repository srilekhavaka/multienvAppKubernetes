# MultiEnv Ticket Management System — Local Kubernetes Deployment

A containerized multi-environment **Ticket Management System** (`MultienvApp`) deployed on a local **Kubernetes** cluster via **Docker Desktop on Windows**. The stack separates `dev` and `prod` Python/Flask backends, a React frontend, and a MongoDB database inside an isolated `multienv-app` namespace.

---

## Architecture Overview

All workloads run inside the **`multienv-app`** Kubernetes namespace:

* **Frontend (`frontend`)**: React single-page application exposed on `localhost:3000` (via `NodePort` or `LoadBalancer`), routing ticket requests dynamically to either the `dev` or `prod` backend URL.
* **Dev Backend (`backend-dev`)**: Python Flask API running in debug mode (`FLASK_DEBUG=1`) on port `3001`, connected to the `travelmemory_dev` database.
* **Prod Backend (`backend-prod`)**: Python Flask API served via **Gunicorn** (`FLASK_DEBUG=0`) as a non-root user (`appuser`) on port `3002`, connected to the `travelmemory_prod` database.
* **Database (`mongo`)**: MongoDB instance exposed internally via a Kubernetes `ClusterIP` Service at `mongodb://mongo:27017/`.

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


## Prerequisites
1. Docker Desktop for Windows installed and running with Kubernetes enabled:
	• Open Docker Desktop -> Settings -> Kubernetes
	• Check Enable Kubernetes and click Apply & Restart (wait until both the Docker and Kubernetes status indicators in the bottom-left corner turn green).
2. kubectl CLI installed and connected to the docker-desktop context. Run these commands in PowerShell to verify your cluster, all nodes, and system pods before deploying:

powershell
# Verify Docker engine is running
docker version

# Verify kubectl CLI is installed
kubectl version --client

# Check available contexts and switch to Docker Desktop
kubectl config get-contexts
kubectl config use-context docker-desktop

# Verify cluster endpoints and all node details (status, roles, version, OS)
kubectl cluster-info
kubectl get nodes -o wide

# Confirm all core Kubernetes system pods are running
kubectl get pods -n kube-system

## Environment Configuration
Real .env files are excluded from Git via .gitignore and .dockerignore. For local builds, copy .env.example to .env inside backend/dev/, backend/prod/, and frontend/. In Kubernetes, runtime environment variables are injected via k8s/configmap.yaml.

### Backend Development Environment (.env)
```
FLASK_APP=app.py
FLASK_DEBUG=1
PORT=3001
MONGO_URI=mongodb://mongo:27017/tickets_dev
TRUST_PROXY=0
```

### Backend Production Environment (.env)
```
FLASK_APP=app.py
FLASK_DEBUG=0
PORT=3002
MONGO_URI=mongodb://mongo:27017/tickets_prod
TRUST_PROXY=0
```

### Frontend Environment (.env)
```
FLASK_APP=app.py
PORT=3000
REACT_APP_DEV_BACKEND_URL=http://backend-dev:3001
REACT_APP_PROD_BACKEND_URL=http://backend-prod:3002
DISABLE_ESLINT_PLUGIN=true
BROWSER=none
CI=true
```
(Note: Because React runs in the user's browser, REACT_APP_BACKEND_URL and REACT_APP_PROD_BACKEND_URL point to localhost rather than internal cluster DNS names like backend-dev.)

### Requirements

### Backend Development & Frontend (`requirements.txt`)
```
flask
flask-cors
python-dotenv
pymongo
requests
```

### Backend Production (`requirements.txt`)
```
flask
flask-cors
python-dotenv
pymongo
requests
gunicorn
```


### Step-by-Step Deployment Guide


1. Build Local Docker Images

From the C:\multienvAppKubernetes root directory, build the container images locally so Docker Desktop's Kubernetes node can use them (imagePullPolicy: IfNotPresent or Never):

powershell
docker build -t multienv-backend-dev:latest ./backend/dev
docker build -t multienv-backend-prod:latest ./backend/prod
docker build -t multienv-frontend:latest ./frontend


2. Apply Kubernetes Manifests

Create the namespace first, then apply the ConfigMap, database, backends, and frontend manifests:
powershell
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/mongo.yaml
kubectl apply -f k8s/backend-dev.yaml
kubectl apply -f k8s/backend-prod.yaml
kubectl apply -f k8s/frontend.yaml


3. Verify Pods & Services

Confirm all pods reach Running status and inspect the exposed service ports:
powershell
kubectl get all -n multienv-app


4. Access the Application

• Frontend UI: http://localhost:3000
• Dev Backend API: http://localhost:3001/api/tickets
• Prod Backend API: http://localhost:3002/api/tickets
(If services use ClusterIP, forward ports locally with kubectl port-forward -n multienv-app svc/frontend 3000:3000.)


Issues Encountered & Resolutions

1. React Frontend Pod Exiting Immediately (CrashLoopBackOff)
	• Cause: react-scripts start exits immediately in Kubernetes pods when no interactive TTY is attached.
	• Fix: Added stdin: true and tty: true to the container spec in k8s/frontend.yaml, and set BROWSER: "none" and CI: "true" in k8s/configmap.yaml.
2. YAML Manifest Indentation & Parsing Errors
	• Cause: Misaligned envFrom, ports, and selector blocks caused kubectl apply validation failures.
	• Fix: Standardized 2-space indentation across all files in k8s/ and validated resources against the multienv-app namespace.
3. Separate Dev & Prod API Routing
	• Cause: Switching environments in the UI initially pointed both modes to a single backend URL.
	• Fix: Updated Ticket.js to read REACT_APP_BACKEND_URL for dev and REACT_APP_PROD_BACKEND_URL for prod, backed by separate Kubernetes Deployments and Services (backend-dev on 3001, backend-prod on 3002).


Cleanup

To remove all deployed Kubernetes resources while keeping Docker Desktop running:
powershell
kubectl delete namespace multienv-app