# Microservices Task

Node.js microservices containerized with Docker and orchestrated via Docker Compose.

## Services

| Service         | Port | Description                          |
|-----------------|------|--------------------------------------|
| user-service    | 3000 | Returns list of users                |
| product-service | 3001 | Returns list of products             |
| order-service   | 3002 | Manages orders (in-memory)           |
| gateway-service | 3003 | API gateway — proxies to all services|

---

## Setup & Running

**Prerequisites:** Docker and Docker Compose installed.

```bash
# Clone the repo
git clone <your-fork-url>
cd Microservices-Task

# Build and start all services
docker-compose up --build
```

All 4 services start and attach to a shared `microservices-network` bridge network. The gateway-service waits for the other 3 before starting.

To run in the background:
```bash
docker-compose up --build -d
```

To stop:
```bash
docker-compose down
```

---

## Testing Each Service

### User Service (port 3000)
```bash
curl http://localhost:3000/health
curl http://localhost:3000/users
```

Expected `/users` response:
```json
[{"id":1,"name":"John Doe"},{"id":2,"name":"Jane Smith"}]
```

### Product Service (port 3001)
```bash
curl http://localhost:3001/health
curl http://localhost:3001/products
```

Expected `/products` response:
```json
[{"id":1,"name":"Laptop","price":999},{"id":2,"name":"Phone","price":699}]
```

### Order Service (port 3002)
```bash
curl http://localhost:3002/health
curl http://localhost:3002/orders

# Create an order
curl -X POST http://localhost:3002/orders \
  -H "Content-Type: application/json" \
  -d '{"userId": 1, "productId": 2}'
```

### Gateway Service (port 3003)
All requests routed through the gateway:
```bash
curl http://localhost:3003/health
curl http://localhost:3003/api/users
curl http://localhost:3003/api/products
curl http://localhost:3003/api/orders

# Create order via gateway
curl -X POST http://localhost:3003/api/orders \
  -H "Content-Type: application/json" \
  -d '{"userId": 1, "productId": 1}'
```

---

## Troubleshooting

**Gateway returns `{"error":"Error fetching users"}` (or similar)**
- Other services not yet ready. Wait a few seconds and retry — `depends_on` delays start but not readiness.
- Check all containers are up: `docker-compose ps`
- Check logs: `docker-compose logs gateway-service`

**Port already in use**
- Another process is using 3000/3001/3002/3003.
- Find and stop it: `lsof -i :<port>` then `kill <PID>`

**Build fails / module not found**
- Ensure `package.json` exists in each service directory.
- Run `docker-compose build --no-cache` to force clean rebuild.

**Container exits immediately**
- Check logs: `docker-compose logs <service-name>`

---

## Screenshots

### All services running in Docker Desktop

![Docker Desktop - All containers running](screenshots/docker-desktop-containers.png)

### Service Endpoints in Browser

**User Service** — `http://localhost:3000/users`
![User Service Response](screenshots/user-service-response.png)

**Product Service** — `http://localhost:3001/products`
![Product Service Response](screenshots/product-service-response.png)

**Order Service** — `http://localhost:3002/orders`
![Order Service Response](screenshots/order-service-response.png)

**Gateway Service** — `http://localhost:3003/api/users` (proxied through gateway)
![Gateway Service Response](screenshots/gateway-service-response.png)

---

All 4 services up with correct port mappings:
- `user-service` → 3000:3000
- `product-service` → 3001:3001
- `order-service` → 3002:3002
- `gateway-service` → 3003:3003

### `docker-compose up --build` terminal output

![docker-compose build and startup](screenshots/docker-compose-build-output.png)

All 4 images built successfully and containers started. Services log startup confirmation:
- `product-service-1` → Product service running on port 3001
- `order-service-1` → Order service running on port 3002
- `user-service-1` → User service running on port 3000
- `gateway-service-1` → Gateway service running on port 3003

---

## Repository Structure

```
Microservices-Task/
├── docker-compose.yml
├── README.md
└── Microservices/
    ├── user-service/
    │   ├── app.js
    │   ├── package.json
    │   └── Dockerfile
    ├── product-service/
    │   ├── app.js
    │   ├── package.json
    │   └── Dockerfile
    ├── order-service/
    │   ├── app.js
    │   ├── package.json
    │   └── Dockerfile
    └── gateway-service/
        ├── app.js
        ├── package.json
        └── Dockerfile
```
