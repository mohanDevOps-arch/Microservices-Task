# Microservices Task

Four Node.js services orchestrated with Docker Compose.

| Service         | Port |
|-----------------|------|
| user-service    | 3000 |
| product-service | 3001 |
| order-service   | 3002 |
| gateway-service | 3003 |

## Setup

```bash
docker compose up --build
```

## Testing

```bash
curl http://localhost:3000/users
curl http://localhost:3001/products
curl http://localhost:3002/orders
curl http://localhost:3003/api/users
curl http://localhost:3003/api/products
curl http://localhost:3003/api/orders

# Create an order
curl -X POST http://localhost:3003/api/orders \
  -H "Content-Type: application/json" \
  -d '{"userId": 1, "productId": 1}'
```

## Troubleshooting

- **Port in use:** change the host port in `docker-compose.yml` (e.g. `"3010:3000"`)
- **Gateway fails to start:** run `docker compose restart gateway-service`
- **View logs:** `docker compose logs -f <service-name>`
- **Rebuild after changes:** `docker compose up --build`

## Screenshots

> Add screenshots of `docker compose ps` and service responses here.
