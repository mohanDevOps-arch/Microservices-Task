# Microservices-Task

## Overview

This project contains four Node.js microservices: User Service, Product Service, Order Service, and Gateway Service.

Each service is containerized using Docker and all services are orchestrated using Docker Compose.

## Services and Ports

| Service | Port |
|---|---|
| User Service | 3000 |
| Product Service | 3001 |
| Order Service | 3002 |
| Gateway Service | 3003 |

## Technologies Used

- Node.js
- Docker
- Docker Compose
- Docker Bridge Network

## Dockerization

Each microservice has its own Dockerfile.

Docker images are built using Node.js 20 Alpine.

Each Dockerfile:
- Uses `/app` as the working directory
- Copies package.json
- Installs dependencies using `npm install`
- Copies application source code
- Exposes the service port
- Starts the application using `npm start`

## Docker Compose

Docker Compose is used to build and run all four microservices together.

All services are connected through a shared bridge network called `microservices-network`.

## Build and Start Services

Run the following command from the Microservices directory:

```bash
docker compose up --build
```

## Verify Running Containers

```bash
docker ps
```

## Services and Endpoints

### User Service

**Base URL:** http://localhost:3000

**List Users:**

```bash
curl http://localhost:3000/users
```

Or open in browser:

http://localhost:3000/users

### Product Service

**Base URL:** http://localhost:3001

**List Products:**

```bash
curl http://localhost:3001/products
```

Or open in browser:

http://localhost:3001/products

### Order Service

**Base URL:** http://localhost:3002

**List Orders:**

```bash
curl http://localhost:3002/orders
```

Or open in browser:

http://localhost:3002/orders

### Gateway Service

**Base URL:** http://localhost:3003/api

**Users:**

```bash
curl http://localhost:3003/api/users
```

**Products:**

```bash
curl http://localhost:3003/api/products
```

**Orders:**

```bash
curl http://localhost:3003/api/orders
```

## Stop Services

```bash
docker compose down
```

## Conclusion

All four microservices were successfully containerized using Docker and Docker Compose.

The services were started using Docker Compose, verified using `docker ps`, and tested through their respective endpoints, including the Gateway Service endpoints.