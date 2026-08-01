# Microservices Kubernetes Deployment

## Objective

Deploy four Node.js microservices on Kubernetes using Minikube.

---

# Application

- User Service (3000)
- Product Service (3001)
- Order Service (3002)
- Gateway Service (3003)

---

# Prerequisites

- Docker Desktop
- Kubernetes
- kubectl
- Minikube

---

# Start Minikube

```bash
minikube start
```

Verify

```bash
kubectl get nodes
```

---

# Build Docker Images

Switch Docker to Minikube

```bash
eval $(minikube docker-env)
```

Build images

```bash
docker build -t user-service:v1 ./Microservices/user-service

docker build -t product-service:v1 ./Microservices/product-service

docker build -t order-service:v1 ./Microservices/order-service

docker build -t gateway-service:v1 ./Microservices/gateway-service
```

Verify

```bash
docker images
```

---

# Deploy

```bash
kubectl apply -f deployments/

kubectl apply -f services/
```

Verify

```bash
kubectl get deployments

kubectl get pods

kubectl get svc
```

---

# Test

Forward Gateway

```bash
kubectl port-forward service/gateway-service 3003:3003
```

Open browser

```
http://localhost:3003/api/users

http://localhost:3003/api/products

http://localhost:3003/api/orders
```

Health

```
http://localhost:3003/health
```

---

# Logs

```bash
kubectl logs deployment/gateway-service

kubectl logs deployment/user-service

kubectl logs deployment/product-service

kubectl logs deployment/order-service
```

---

# Bonus

Enable ingress

```bash
minikube addons enable ingress
```

Deploy ingress

```bash
kubectl apply -f ingress/ingress.yaml
```

---

# Troubleshooting

### ImagePullBackOff

Build images again

```bash
eval $(minikube docker-env)

docker build -t user-service:v1 ./Microservices/user-service
```

Ensure

```yaml
imagePullPolicy: Never
```

---

### CrashLoopBackOff

Check

```bash
kubectl logs <pod-name>
```

---

### Probe Failed

Verify

```
/health
```

endpoint exists.

---

# Screenshots Required

- kubectl get pods
- kubectl get svc
- kubectl logs deployment/gateway-service
- Browser showing /api/users
- Browser showing /api/products
- Browser showing /api/orders