---
title : "Order Service"
date : 2026-08-30
weight : 5
chapter : false
pre : " <b> 5.3.5. </b> "
---

## 1. Configure Order Source Code

The **Order** service handles order-related operations and runs on port **3002**.

The Order service uses **Node.js + Express** and is configured with a MySQL Connection Pool using `mysql2/promise` to prepare connectivity to **Amazon RDS MySQL**.

Create or update:

```text
order/src/index.js
```

Content:

```javascript
'use strict';

const express = require('express');
const mysql = require('mysql2/promise');

const PORT = process.env.PORT || 3002;
const HOST = process.env.HOST || "0.0.0.0";

const app = express();

app.use(express.json());

// Initialize Connection Pool for Amazon RDS MySQL
const dbPool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME || 'microservices_db',
  port: process.env.DB_PORT || 3306,
  waitForConnections: true,
  connectionLimit: 5,
  connectTimeout: 5000,
  ssl: {
    rejectUnauthorized: false
  }
});

// 1. Health check endpoint for ALB Target Group
app.get('/api/orders/health', (req, res) => {
  res.status(200).json({
    status: 'OK',
    service: 'order-service'
  });
});

// 2. Simulated Order business API
app.get('/api/orders', (req, res) => {
  res.json({
    message: "Order Service is operational",
    orders: [
      { id: "ORD-001", item: "AWS Cloud Course", total: 91.0 },
      { id: "ORD-002", item: "Microservices Book", total: 41.0 }
    ]
  });
});

// 3. MySQL connectivity test endpoint
app.get('/api/orders/db-test', async (req, res) => {
  try {
    const [rows] = await dbPool.query(
      'SELECT 1 + 1 AS solution, NOW() AS currentTime'
    );

    res.json({
      database_status: "Connected successfully to RDS MySQL!",
      query_result: rows[0]
    });
  } catch (error) {
    res.status(500).json({
      database_status: "Connection failed",
      error_code: error.code,
      details: error.message
    });
  }
});

app.listen(PORT, HOST, () => {
  console.log(`Order service running on http://${HOST}:${PORT}`);
});
```

---

## 2. Configure the Connection Pool

The Order service uses `mysql2/promise` to create a Connection Pool:

```javascript
const dbPool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME || 'microservices_db',
  port: process.env.DB_PORT || 3306,
  waitForConnections: true,
  connectionLimit: 5,
  connectTimeout: 5000,
  ssl: {
    rejectUnauthorized: false
  }
});
```

Database connection information is provided through Environment Variables:

| Variable | Purpose | Default |
|---|---|---|
| `DB_HOST` | Amazon RDS MySQL host | None |
| `DB_USER` | MySQL username | None |
| `DB_PASSWORD` | MySQL password | None |
| `DB_NAME` | Database name | `microservices_db` |
| `DB_PORT` | MySQL port | `3306` |

This configuration keeps database connection information out of the source code. The actual values will be provided when the container is deployed on AWS.

---

## 3. Health Check Endpoint

The Order service provides:

```text
GET /api/orders/health
```

Implementation:

```javascript
app.get('/api/orders/health', (req, res) => {
  res.status(200).json({
    status: 'OK',
    service: 'order-service'
  });
});
```

Test:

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

This endpoint will be used as the Health Check Path for the **Order Target Group** on the Application Load Balancer.

---

## 4. Order Business API

The Order service provides:

```text
GET /api/orders
```

Implementation:

```javascript
app.get('/api/orders', (req, res) => {
  res.json({
    message: "Order Service is operational",
    orders: [
      { id: "ORD-001", item: "AWS Cloud Course", total: 91.0 },
      { id: "ORD-002", item: "Microservices Book", total: 41.0 }
    ]
  });
});
```

Test:

```powershell
curl.exe http://localhost:3002/api/orders
```

Expected response:

```json
{
  "message": "Order Service is operational",
  "orders": [
    {
      "id": "ORD-001",
      "item": "AWS Cloud Course",
      "total": 91.0
    },
    {
      "id": "ORD-002",
      "item": "Microservices Book",
      "total": 41.0
    }
  ]
}
```

The current API uses simulated Order data to verify that the service is working. Actual database storage and queries will be implemented during the subsequent database deployment steps.

---

## 5. Test Amazon RDS MySQL Connectivity

The Order service provides:

```text
GET /api/orders/db-test
```

Implementation:

```javascript
app.get('/api/orders/db-test', async (req, res) => {
  try {
    const [rows] = await dbPool.query(
      'SELECT 1 + 1 AS solution, NOW() AS currentTime'
    );

    res.json({
      database_status: "Connected successfully to RDS MySQL!",
      query_result: rows[0]
    });
  } catch (error) {
    res.status(500).json({
      database_status: "Connection failed",
      error_code: error.code,
      details: error.message
    });
  }
});
```

The endpoint executes:

```sql
SELECT 1 + 1 AS solution, NOW() AS currentTime
```

When the connection succeeds:

```json
{
  "database_status": "Connected successfully to RDS MySQL!",
  "query_result": {
    "solution": 2,
    "currentTime": "..."
  }
}
```

When the connection fails, the API returns HTTP `500` together with the error code and details.

This endpoint will be used to verify connectivity between the Order Container and Amazon RDS MySQL after RDS and networking have been configured.

---

## 6. Configure package.json

Because the Order service uses MySQL, the `mysql2` package must be added to:

```text
order/package.json
```

Required dependencies:

```json
{
  "dependencies": {
    "express": "^5.1.0",
    "mysql2": "^3.15.3"
  }
}
```

Install the dependencies:

```powershell
cd order
npm install
```

Verify:

```powershell
npm list --depth=0
```

The output should include:

- `express`
- `mysql2`

---

## 7. Configure Dockerfile

File:

```text
order/Dockerfile
```

Content:

```dockerfile
FROM node:22-slim

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm install --production

COPY . .

EXPOSE 3002

ENV PORT=3002

CMD ["node", "src/index.js"]
```

The Docker Image uses `node:22-slim` and exposes port `3002`.

---

## 8. Configure buildspec.yml

File:

```text
order/buildspec.yml
```

Content:

```yaml
version: 0.2

phases:
  pre_build:
    commands:
      - echo "Logging in to Amazon ECR..."
      - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com
      - REPOSITORY_URI=$AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com/$IMAGE_REPO_NAME
      - COMMIT_HASH=$(echo $CODEBUILD_RESOLVED_SOURCE_VERSION | cut -c 1-7)
      - IMAGE_TAG=${COMMIT_HASH:=latest}

  build:
    commands:
      - echo "Building Order image..."
      - docker build -t $REPOSITORY_URI:latest -f order/Dockerfile order/
      - docker tag $REPOSITORY_URI:latest $REPOSITORY_URI:$IMAGE_TAG

  post_build:
    commands:
      - echo "Pushing Order image to ECR..."
      - docker push $REPOSITORY_URI:latest
      - docker push $REPOSITORY_URI:$IMAGE_TAG
      - printf '[{"name":"order-container","imageUri":"%s"}]' $REPOSITORY_URI:$IMAGE_TAG > imagedefinitions.json

artifacts:
  files:
    - imagedefinitions.json
```

The buildspec performs the following operations:

- Logs in to Amazon ECR.
- Defines the ECR repository.
- Generates an image tag based on the commit hash.
- Builds the Order Docker Image.
- Pushes the image to ECR.
- Generates `imagedefinitions.json` for ECS deployment.

---

## 9. Build the Docker Image

From the project root:

```powershell
docker build -t order:local ./order
```

Verify:

```powershell
docker images order
```

---

## 10. Run the Order Container

Start the container:

```powershell
docker run -d -p 3002:3002 --name test-order order:local
```

Check:

```powershell
docker ps
```

The Order Container should be running.

---

## 11. Test the Health Check

Run:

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

---

## 12. Test the Order API

Run:

```powershell
curl.exe http://localhost:3002/api/orders
```

The API should return the simulated Order data.

---

## 13. Test RDS MySQL Connectivity

Run:

```powershell
curl.exe http://localhost:3002/api/orders/db-test
```

Note: `/api/orders/db-test` can only verify Amazon RDS MySQL connectivity when the container is provided with all required Environment Variables:

- `DB_HOST`
- `DB_USER`
- `DB_PASSWORD`
- `DB_NAME`
- `DB_PORT`

During local testing before RDS deployment, only the Health Check and Order API need to be tested. RDS connectivity will be tested after the database and AWS networking infrastructure have been configured.

---

## 14. Remove the Test Container

After testing:

```powershell
docker rm -f test-order
```

---

## 15. Expected Results

After completing the Order service configuration:

- The Order service runs on port `3002`.
- The Order service uses `mysql2/promise`.
- A Connection Pool is configured for Amazon RDS MySQL.
- `/api/orders/health` returns HTTP `200`.
- `/api/orders` returns simulated Order data.
- `/api/orders/db-test` can verify RDS MySQL connectivity when the required Environment Variables are provided.
- The `order:local` Docker Image builds successfully.
- The Order Container can start independently.
- `buildspec.yml` is ready to build and push the image to Amazon ECR.