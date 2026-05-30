# Microservices Docker Task

Containerized Node.js microservices orchestrated with Docker Compose.

## Architecture

| Service         | Port | Description                          |
|-----------------|------|--------------------------------------|
| User Service    | 3000 | Returns list of users                |
| Product Service | 3001 | Returns list of products             |
| Order Service   | 3002 | Manages orders (GET/POST)            |
| Gateway Service | 3003 | Routes requests to backend services  |

All services communicate over a shared Docker network (`microservices-network`).

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running
- Docker Compose v2+ (included with Docker Desktop)

## Setup Instructions

1. **Clone the repository**

   ```bash
   git clone <your-fork-url>
   cd Microservices-Task
   ```

2. **Build and start all services**

   From the project root:

   ```bash
   docker compose up --build
   ```

   To run in detached (background) mode:

   ```bash
   docker compose up --build -d
   ```

3. **Verify containers are running**

   ```bash
   docker compose ps
   ```

   All four services should show status `running`.

4. **Stop the services**

   ```bash
   docker compose down
   ```

## How to Test Each Service

### User Service (Port 3000)

```bash
curl http://localhost:3000/health
curl http://localhost:3000/users
```

Expected `/users` response:

```json
[{"id":1,"name":"John Doe"},{"id":2,"name":"Jane Smith"}]
```

### Product Service (Port 3001)

```bash
curl http://localhost:3001/health
curl http://localhost:3001/products
```

Expected `/products` response:

```json
[{"id":1,"name":"Laptop","price":999},{"id":2,"name":"Phone","price":699}]
```

### Order Service (Port 3002)

```bash
curl http://localhost:3002/health
curl http://localhost:3002/orders
```

Create an order:

```bash
curl -X POST http://localhost:3002/orders \
  -H "Content-Type: application/json" \
  -d '{"userId": 1, "productId": 1}'
```

### Gateway Service (Port 3003)

The gateway proxies requests to the backend services via the Docker network.

```bash
curl http://localhost:3003/health
curl http://localhost:3003/api/users
curl http://localhost:3003/api/products
curl http://localhost:3003/api/orders
```

Create an order via gateway:

```bash
curl -X POST http://localhost:3003/api/orders \
  -H "Content-Type: application/json" \
  -d '{"userId": 1, "productId": 2}'
```

## Project Structure

```
Microservices-Task/
├── Microservices/
│   ├── user-service/       # Source + Dockerfile
│   ├── product-service/
│   ├── order-service/
│   └── gateway-service/
├── docker-compose.yml
└── README.md
```

## Dockerfile Details

Each Dockerfile:

- Uses `node:18-alpine` as the base image
- Sets `/app` as the working directory
- Installs dependencies from `package.json`
- Exposes the service-specific port
- Starts the service with `CMD ["node", "app.js"]`

## Troubleshooting

### Port already in use

If you see `Bind for 0.0.0.0:3000 failed: port is already allocated`:

```bash
# Find process using the port (macOS/Linux)
lsof -i :3000

# Stop existing containers
docker compose down
```

### Services fail to start

Check container logs:

```bash
docker compose logs user-service
docker compose logs gateway-service
```

Rebuild from scratch:

```bash
docker compose down
docker compose build --no-cache
docker compose up
```

### Gateway returns 500 errors

The gateway depends on backend services. Ensure all services are running:

```bash
docker compose ps
```

Wait a few seconds after startup for all services to be ready, then retry.

### Docker daemon not running

Ensure Docker Desktop is started before running `docker compose up`.

### Cannot connect to Docker

```bash
docker info
```

If this fails, restart Docker Desktop and try again.

## Screenshots

### Docker Desktop — containers running

![Docker Desktop showing all containers running](screenshots/docker-desktop.png)

### Build success — `docker compose up --build`

![Docker Compose build output](screenshots/docker-build.png)

### Containers running — `docker compose ps`

![docker compose ps output](screenshots/docker-ps.png)

### Service responses

**User Service** — `http://localhost:3000/users`

![User service response](screenshots/users.png)

**Gateway Service** — `http://localhost:3003/api/products`

![Gateway products API response](screenshots/api-product.png)
