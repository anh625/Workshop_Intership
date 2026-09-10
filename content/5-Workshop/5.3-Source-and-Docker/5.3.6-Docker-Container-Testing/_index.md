---
title : "Docker Container Testing"
date : 2026-08-30
weight : 6
chapter : false
pre : " <b> 5.3.6. </b> "
---

## 1. Testing Purpose

After completing the configuration of the three microservices, build and run their Docker Containers in the local environment.

The objectives are to verify:

- Whether the Docker Image of each service builds successfully.
- Whether the containers start correctly.
- Whether the ports are mapped correctly.
- Whether the Health Check Endpoint of each service returns HTTP `200`.
- Whether the main APIs of Gateway, Worker, and Order are working correctly.

Amazon RDS MySQL connectivity will be tested after RDS and AWS Networking have been configured.

---

## 2. Remove Existing Test Containers

Check the existing containers:

```powershell
docker ps -a
```

If previous test containers exist, remove them:

```powershell
docker rm -f test-gw test-wk test-order
```

If Docker reports that a container does not exist, the message can be ignored.

---

## 3. Build Docker Images

From the project root directory:

```powershell
docker build -t gateway:local ./gateway
```

Build Worker:

```powershell
docker build -t worker:local ./worker
```

Build Order:

```powershell
docker build -t order:local ./order
```

Verify the Docker Images:

```powershell
docker images
```

The following three images should be available:

| Service | Docker Image | Port |
|---|---|---:|
| Gateway | `gateway:local` | `3000` |
| Worker | `worker:local` | `3001` |
| Order | `order:local` | `3002` |

---

## 4. Run the Docker Containers

### 4.1. Gateway

```powershell
docker run -d -p 3000:3000 --name test-gw gateway:local
```

### 4.2. Worker

```powershell
docker run -d -p 3001:3001 --name test-wk worker:local
```

### 4.3. Order

```powershell
docker run -d -p 3002:3002 --name test-order order:local
```

Check the container status:

```powershell
docker ps
```

All three containers should have an `Up` status.

---

## 5. Test Gateway

### 5.1. Health Check

```powershell
curl.exe http://localhost:3000/api/auth/health
```

Expected response:

```json
{
  "status": "OK",
  "service": "gateway-auth"
}
```

### 5.2. Gateway API

```powershell
curl.exe http://localhost:3000/api/auth
```

Expected response:

```json
{
  "message": "gateway Service is operational"
}
```

### 5.3. Root Endpoint

```powershell
curl.exe http://localhost:3000/
```

Expected response:

```text
Gateway Auth Service is running!
```

---

## 6. Test Worker

### 6.1. Health Check

```powershell
curl.exe http://localhost:3001/api/products/health
```

Expected response:

```json
{
  "status": "OK",
  "service": "worker-product"
}
```

### 6.2. Products API

```powershell
curl.exe http://localhost:3001/api/products
```

The Worker should return its message together with a timestamp.

### 6.3. RDS MySQL Connection Test

```powershell
curl.exe http://localhost:3001/api/products/db-test
```

This endpoint can verify RDS connectivity only when the container is provided with:

```text
DB_HOST
DB_USER
DB_PASSWORD
DB_NAME
DB_PORT
```

Since RDS has not been deployed at this stage, the endpoint is not required to return `Connected successfully`.

---

## 7. Test Order

### 7.1. Health Check

```powershell
curl.exe http://localhost:3002/api/orders/health
```

Expected response:

```json
{
  "status": "OK",
  "service": "order-service"
}
```

### 7.2. Order API

```powershell
curl.exe http://localhost:3002/api/orders
```

The API should return the simulated Order list.

### 7.3. RDS MySQL Connection Test

```powershell
curl.exe http://localhost:3002/api/orders/db-test
```

This endpoint is used to test connectivity to Amazon RDS MySQL after the database and networking infrastructure have been configured.

At the current local testing stage, it is sufficient to verify that the container starts correctly and that the Health Check works.

---

## 8. Check Container Logs

View the logs of each container:

### Gateway

```powershell
docker logs test-gw
```

### Worker

```powershell
docker logs test-wk
```

### Order

```powershell
docker logs test-order
```

Follow logs in real time:

```powershell
docker logs -f test-gw
```

Press `Ctrl + C` to stop following the logs.

---

## 9. Check Container Status

Use:

```powershell
docker ps
```

Or inspect the containers in detail:

```powershell
docker inspect test-gw
docker inspect test-wk
docker inspect test-order
```

Check port mappings:

```powershell
docker port test-gw
docker port test-wk
docker port test-order
```

The mappings should correspond to:

```text
3000 -> Gateway
3001 -> Worker
3002 -> Order
```

---

## 10. Clean Up After Testing

After completing all tests:

```powershell
docker rm -f test-gw test-wk test-order
```

Verify again:

```powershell
docker ps -a
```

The test containers should no longer appear in the container list.

The Docker Images can be kept for subsequent testing.

---

## 11. Expected Results

After completing Docker Container Testing:

- The `gateway:local` Docker Image builds successfully.
- The `worker:local` Docker Image builds successfully.
- The `order:local` Docker Image builds successfully.
- All three containers start successfully.
- Gateway runs on port `3000`.
- Worker runs on port `3001`.
- Order runs on port `3002`.
- `/api/auth/health` returns HTTP `200`.
- `/api/products/health` returns HTTP `200`.
- `/api/orders/health` returns HTTP `200`.
- The Gateway API works correctly.
- The Worker Products API works correctly.
- The Order API works correctly.
- Worker and Order are ready for Amazon RDS MySQL connectivity testing in the subsequent AWS deployment steps.