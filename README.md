# Microservices on Docker

## Project Overview

This project containerizes a Node.js microservices application using Docker and Docker Compose.

## Services Included

* User Service — Port 3000
* Product Service — Port 3001
* Order Service — Port 3002
* Gateway Service — Port 3003

## Folder Structure

```text
submission/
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
├── gateway-service/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml
└── README.md
```

---

# Prerequisites

Install the following on your local machine or EC2 instance:

* Docker
* Docker Compose
* Git (optional)

## Verify Installation

```bash
docker --version
docker-compose --version
```

---

# Setup Instructions

## 1. Extract the ZIP file

```bash
unzip submission_ready.zip
cd submission
```

## 2. Build and Start Containers

```bash
docker-compose up --build
```

## 3. Run in Background (Optional)

```bash
docker-compose up -d --build
```

---

# Access the Services

Open in browser or test with curl:

## User Service

```bash
http://localhost:3000/users
```

## Product Service

```bash
http://localhost:3001/products
```

## Order Service

```bash
http://localhost:3002/orders
```

## Gateway Service

```bash
http://localhost:3003
```

---

# API Testing Commands

## Test User Service

```bash
curl http://localhost:3000/users
```

## Test Product Service

```bash
curl http://localhost:3001/products
```

## Test Order Service

```bash
curl http://localhost:3002/orders
```

## Test Through Gateway

```bash
curl http://localhost:3003/api/users
curl http://localhost:3003/api/products
curl http://localhost:3003/api/orders
```

---

# Docker Commands

## Check Running Containers

```bash
docker ps
```

## Check Images

```bash
docker images
```

## View Logs

```bash
docker logs user-service
docker logs product-service
docker logs order-service
docker logs gateway-service
```

## Stop Containers

```bash
docker-compose down
```

## Rebuild Without Cache

```bash
docker-compose build --no-cache
```

---

# Deployment Commands

## Install Docker

```bash
sudo apt update -y
sudo apt install docker.io docker-compose -y
sudo systemctl start docker
sudo systemctl enable docker
```

## Upload Project and Run

```bash

cd containeraization
docker-compose up --build
```

---

# Troubleshooting

## Port Already in Use

Edit `docker-compose.yml` and change the port mapping.

Example:

```yaml
ports:
  - "4000:3000"
```

## Permission Denied

```bash
sudo usermod -aG docker $USER
newgrp docker
```

## Container Exited

Check logs:

```bash
docker logs container-name
```

## Build Error

```bash
docker-compose build --no-cache
```

---

# Screenshots Included

Use these screenshots for submission:

1. docker-compose up output
   <img width="1272" height="524" alt="screenshot_1" src="https://github.com/user-attachments/assets/91ecfb6a-e8fe-4b24-b8b0-392a0e603bd4" />

2. docker ps output
   <img width="1272" height="524" alt="screenshot_2" src="https://github.com/user-attachments/assets/f560b530-1533-451e-87e4-da16f118fa16" />

<img width="1272" height="524" alt="screenshot_1" src="https://github.com/user-attachments/assets/6bcfff85-0ef9-406e-bae0-62b1c7dc177c" />

---

# Deliverables Included

* Dockerfiles for all services
* docker-compose.yml
* README.md

---

