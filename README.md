# Kubernetes 3-Tier Web Architecture

This repository contains the Kubernetes deployment manifests for a scalable, 3-tier microservices architecture. The infrastructure is decoupled into three distinct layers: a web frontend, a backend API, and a Redis caching/database layer.

## Architecture Overview

The deployment utilizes Kubernetes internal DNS for service discovery, ensuring reliable communication between tiers without relying on static IP addresses.

*   **Frontend (`frontend-web`):** Nginx-based web UI. Communicates with the backend via the `BACKEND_URL` environment variable.
*   **Backend API (`backend-api`):** Application logic layer. Connects to the database using the `DATABASE_HOST` and `DATABASE_PORT` environment variables.
*   **Database (`my-database`):** Redis instance utilized for data persistence and caching.

## Prerequisites

To deploy this infrastructure locally, ensure the following tools are installed:
*   [Docker](https://docs.docker.com/get-docker/) (or equivalent container runtime)
*   [Minikube](https://minikube.sigs.k8s.io/docs/start/)
*   [kubectl](https://kubernetes.io/docs/tasks/tools/)

## Deployment Instructions

1. **Initialize the Kubernetes Cluster:**
   ```bash
   minikube start
