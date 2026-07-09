Kubernetes 3-Tier Web Architecture
This repository contains the Kubernetes deployment manifests for a scalable, 3-tier microservices architecture. The infrastructure is decoupled into three distinct layers: a web frontend, a backend API, and a Redis caching/database layer.
Architecture Overview
The deployment utilizes Kubernetes internal DNS for service discovery, ensuring reliable communication between tiers without relying on static IP addresses.
Frontend (frontend-web): Nginx-based web UI. Communicates with the backend via the BACKEND_URL environment variable.
Backend API (backend-api): Application logic layer. Connects to the database using the DATABASE_HOST and DATABASE_PORT environment variables.
Database (my-database): Redis instance utilized for data persistence and caching.
Prerequisites
To deploy this infrastructure locally, ensure the following tools are installed:
Docker (or equivalent container runtime)
Minikube
kubectl
Deployment Instructions
Initialize the Kubernetes Cluster:
code
Bash
minikube start
Apply the Infrastructure Manifests:
Deploy the database, backend, and frontend services to the cluster:
code
Bash
kubectl apply -f database.yaml
kubectl apply -f backend.yaml
kubectl apply -f frontend.yaml
Verify the Deployment:
Ensure all pods and services are running successfully:
code
Bash
kubectl get pods
kubectl get svc
Access the Application:
Expose the frontend service to your local machine:
code
Bash
kubectl port-forward svc/frontend-service 8080:80
The application will now be accessible at http://localhost:8080.
Configuration Management
Service discovery is handled natively by Kubernetes. Environment variables are injected into the containers at runtime to establish connections:
Component	Environment Variable	Value
Frontend	BACKEND_URL	http://backend-service:8080
Backend	DATABASE_HOST	database-service
Backend	DATABASE_PORT	6379
Teardown
To remove the resources from your cluster, run:
code
Bash
kubectl delete -f frontend.yaml -f backend.yaml -f database.yaml
