# Microservices Task

4 Node.js services running via Docker Compose — user, product, order, and a gateway that routes to all three.

## Run

```bash
docker compose up --build
```

## Endpoints

```bash
# direct
curl http://localhost:3000/users
curl http://localhost:3001/products
curl http://localhost:3002/orders

# via gateway
curl http://localhost:3003/api/users
curl http://localhost:3003/api/products
curl http://localhost:3003/api/orders

# create order
curl -X POST http://localhost:3003/api/orders \
  -H "Content-Type: application/json" \
  -d '{"userId": 1, "productId": 1}'
```

## Troubleshooting

- Port conflict: update the host port in `docker-compose.yml`
- Gateway not starting: `docker compose restart gateway-service`
- Check logs: `docker compose logs -f <service-name>`
