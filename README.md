# Microservices Application – Docker Containerization

## Overview

This project contains a microservices-based application consisting of four independent services: User, Product, Order, and API Gateway.

The application is containerized using Docker and orchestrated using Docker Compose. All services communicate through a dedicated Docker bridge network.

## Architecture

| Service | Port | Responsibility |
|---|---:|---|
| User Service | 3000 | User management |
| Product Service | 3001 | Product management |
| Order Service | 3002 | Order management |
| Gateway Service | 3003 | Central API gateway |

## Technologies Used

- Node.js
- Express.js
- Docker
- Docker Compose
- Docker bridge networking
- Axios

## Project Structure

```text
Microservices-Task/
├── Microservices/
│   ├── user-service/
│   │   ├── Dockerfile
│   │   ├── app.js
│   │   └── package.json
│   ├── product-service/
│   │   ├── Dockerfile
│   │   ├── app.js
│   │   └── package.json
│   ├── order-service/
│   │   ├── Dockerfile
│   │   ├── app.js
│   │   └── package.json
│   └── gateway-service/
│       ├── Dockerfile
│       ├── app.js
│       └── package.json
├── docker-compose.yml
├── README.md
└── LICENSE
```

## Prerequisites

- Docker Desktop installed and running
- Docker Compose
- Git

## Running the Application

Clone the repository:

```bash
git clone https://github.com/Nikhilshetty1/Microservices-Task.git
cd Microservices-Task
```

Build and start all services:

```bash
docker compose up --build -d
```

Check running containers:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs -f
```

Stop and remove the containers:

```bash
docker compose down
```

## API Endpoints

### User Service
- Health check: `http://localhost:3000/health`
- Users: `http://localhost:3000/users`

### Product Service
- Health check: `http://localhost:3001/health`
- Products: `http://localhost:3001/products`

### Order Service
- Health check: `http://localhost:3002/health`
- Orders: `http://localhost:3002/orders`

### Gateway Service
- Health check: `http://localhost:3003/health`
- Users: `http://localhost:3003/api/users`
- Products: `http://localhost:3003/api/products`
- Orders: `http://localhost:3003/api/orders`

## Testing

Test the services using curl:

```bash
curl http://localhost:3000/health
curl http://localhost:3001/health
curl http://localhost:3002/health
curl http://localhost:3003/health

curl http://localhost:3003/api/users
curl http://localhost:3003/api/products
curl http://localhost:3003/api/orders
```

To create an order through the API Gateway:

```bash
curl -X POST http://localhost:3003/api/orders \
-H "Content-Type: application/json" \
-d '{"userId":1,"productId":1}'
```

## Docker Networking

All four services are connected through a custom Docker bridge network named `microservices-network`.

The Gateway Service communicates with the User, Product, and Order services using their Docker Compose service names.

This allows internal service-to-service communication without relying on container IP addresses.

## Troubleshooting

Check container status:

```bash
docker compose ps
```

Check logs for a specific service:

```bash
docker compose logs user-service
docker compose logs product-service
docker compose logs order-service
docker compose logs gateway-service
```

Rebuild the containers:

```bash
docker compose up --build -d
```

## Repository

GitHub: https://github.com/Nikhilshetty1/Microservices-Task
