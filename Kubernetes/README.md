# Microservices Kubernetes Deployment Assessment

## Objective

The objective of this assignment is to deploy a Node.js microservices application on Kubernetes using Minikube. The deployment demonstrates Kubernetes Deployments, Services, service discovery, health checks, resource management, and inter-service communication.

---

# Application Architecture

The application consists of four microservices:

| Service         | Port | Description                                                     |
| --------------- | ---- | --------------------------------------------------------------- |
| User Service    | 3000 | Provides user information                                       |
| Product Service | 3001 | Provides product information                                    |
| Order Service   | 3002 | Provides order information                                      |
| Gateway Service | 3003 | Acts as the API Gateway and routes requests to backend services |

---

# Prerequisites

* Docker Desktop
* Minikube
* Kubernetes (kubectl)
* Git
* Node.js (optional, for local development)

---

# Project Structure

```text
submission/
│
├── deployments/
│   ├── user-service.yaml
│   ├── product-service.yaml
│   ├── order-service.yaml
│   └── gateway-service.yaml
│
├── services/
│   ├── user-service.yaml
│   ├── product-service.yaml
│   ├── order-service.yaml
│   └── gateway-service.yaml
│
├── ingress/
│   └── ingress.yaml
│
├── screenshots/
│   ├── 01-minikube-status.png
│   ├── 02-deployments.png
│   ├── 03-pods.png
│   ├── 04-services.png
│   ├── 05-gateway-logs.png
│   ├── 06-user-api.png
│   ├── 07-product-api.png
│   ├── 08-order-api.png
│   ├── 09-service-communication.png
│   └── 10-ingress.png
│
└── README.md
```

---

# Start Minikube

Start the Kubernetes cluster.

```bash
minikube start
```

Verify Minikube status.

```bash
minikube status
```

Check cluster nodes.

```bash
kubectl get nodes
```

---

# Build Docker Images

Configure Docker to use Minikube's Docker daemon.

```bash
eval $(minikube docker-env)
```

Build Docker images.

```bash
docker build -t user-service:v1 ./Microservices/user-service

docker build -t product-service:v1 ./Microservices/product-service

docker build -t order-service:v1 ./Microservices/order-service

docker build -t gateway-service:v1 ./Microservices/gateway-service
```

Verify images.

```bash
docker images
```

---

# Deploy the Application

Deploy Kubernetes Deployments.

```bash
kubectl apply -f Kubernetes/deployments/
```

Deploy Kubernetes Services.

```bash
kubectl apply -f Kubernetes/services/
```

Verify deployments.

```bash
kubectl get deployments
```

Verify Pods.

```bash
kubectl get pods
```

Verify Services.

```bash
kubectl get svc
```

---

# Verify Deployment

Expected output:

* All deployments should be **READY (1/1)**.
* All Pods should be in **Running** state.
* All Services should be of type **ClusterIP**.

---

# Test the Application

Forward the Gateway Service.

```bash
kubectl port-forward service/gateway-service 3003:3003
```

Open another terminal and verify the APIs.

### User Service

```bash
curl http://localhost:3003/api/users
```

Expected Response

```json
[
  {
    "id": 1,
    "name": "John Doe"
  },
  {
    "id": 2,
    "name": "Jane Smith"
  }
]
```

---

### Product Service

```bash
curl http://localhost:3003/api/products
```

Expected Response

```json
[
  {
    "id": 1,
    "name": "Laptop",
    "price": 999
  },
  {
    "id": 2,
    "name": "Phone",
    "price": 699
  }
]
```

---

### Order Service

```bash
curl http://localhost:3003/api/orders
```

Expected Response

```json
[]
```

---

# Verify Internal Service Communication

Access the Gateway Pod.

```bash
kubectl exec -it deployment/gateway-service -- sh
```

Verify communication with each service.

```bash
wget -qO- http://user-service:3000/users

wget -qO- http://product-service:3001/products

wget -qO- http://order-service:3002/orders
```

Successful responses confirm Kubernetes DNS-based service discovery and ClusterIP communication.

---

# View Application Logs

```bash
kubectl logs deployment/gateway-service

kubectl logs deployment/user-service

kubectl logs deployment/product-service

kubectl logs deployment/order-service
```

---

# Bonus Task – Ingress

Enable the NGINX Ingress Controller.

```bash
minikube addons enable ingress
```

Deploy the Ingress resource.

```bash
kubectl apply -f Kubernetes/ingress/ingress.yaml
```

Verify Ingress.

```bash
kubectl get ingress
```

---

# Troubleshooting

### ImagePullBackOff

Ensure Docker images are built inside Minikube.

```bash
eval $(minikube docker-env)
docker images
```

Verify that Deployment manifests use:

```yaml
imagePullPolicy: Never
```

---

### CrashLoopBackOff

Check container logs.

```bash
kubectl logs <pod-name>
```

Describe the Pod.

```bash
kubectl describe pod <pod-name>
```

---

### Service Communication Issues

Verify Services.

```bash
kubectl get svc
```

Verify Pods.

```bash
kubectl get pods
```

---

# Screenshots Included

* Minikube Status
* Deployments
* Running Pods
* Services
* Gateway Logs
* User API Response
* Product API Response
* Order API Response
* Inter-service Communication
* Ingress Configuration

---

# Technologies Used

* Docker
* Kubernetes
* Minikube
* Node.js
* Express.js
* kubectl
* Docker Desktop

---

# Outcome

Successfully deployed a four-service Node.js microservices application on Kubernetes using Minikube with:

* Kubernetes Deployments
* ClusterIP Services
* Kubernetes DNS-based Service Discovery
* Liveness and Readiness Probes
* Resource Requests and Limits
* API Gateway Routing
* Inter-service Communication
* NGINX Ingress (Bonus)
* End-to-End API Validation
