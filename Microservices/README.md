# Microservices Containerization Assignment

## Overview

This project demonstrates containerization of Node.js microservices using Docker and Docker Compose.

Services:

* User Service (Port 3000)
* Product Service (Port 3001)
* Gateway Service (Port 3003)

---

## Prerequisites

* Docker Installed
* Docker Compose Installed

Verify Installation:

docker --version

docker-compose --version

---

## Project Structure

submission/
├── user-service/
│   └── Dockerfile
├── product-service/
│   └── Dockerfile
├── gateway-service/
│   └── Dockerfile
├── docker-compose.yml
└── README.md

---

## Build Services

docker-compose build

---

## Start Services

docker-compose up -d

---

## Verify Running Containers

docker ps

---

## Testing

### User Service

http://localhost:3000

### Product Service

http://localhost:3001

### Gateway Service

http://localhost:3003

---

## Stop Services

docker-compose down

---

## Troubleshooting

### Port Already In Use

Check running process:

netstat -ano | findstr 3000

Kill process or change port mapping.

### Docker Service Not Running

Start Docker Desktop and retry.

### Container Exits Immediately

Check logs:

docker logs <container-name>

### Rebuild Containers

docker-compose down

docker-compose build --no-cache

docker-compose up -d

---

## Screenshots

1. Docker Compose Up Output
2. Docker PS Output
3. User Service Browser Output
4. Product Service Browser Output
5. Gateway Service Browser Output

