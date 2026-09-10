---
title : "Worker Service"
date : 2026-08-30
weight : 4
chapter : false
pre : " <b> 5.3.4. </b> "
---

## 1. Configure Worker Source Code

The **Worker** service handles Catalog/Product operations and runs on port **3001**.

The Worker uses **Node.js + Express** and is configured with a MySQL Connection Pool using `mysql2/promise` to prepare connectivity to **Amazon RDS MySQL**.

Create or update:

```text
worker/src/index.js
```

Content:

```javascript
'use strict';

const express = require('express');
const mysql = require('mysql2/promise');

const PORT = process.env.PORT || 3001;
const HOST = process.env.HOST || "0.0.0.0";

const app = express();

app.use(express.json());

// Configure Connection Pool for Amazon RDS MySQL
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
app.get('/api/products/health', (req, res) => {
  res.status(200).json({
    status: 'OK',
    service: 'worker-product'
  });
});

// 2. MySQL connection test endpoint
app.get('/api/products/db-test', async (req, res) => {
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

// 3. Business data endpoint
app.get('/api/products', (req, res) => {
  res.json({
    message: "Hello from Worker Service!",
    timestamp: new Date()
  });
});

app.listen(PORT, HOST, () => {
  console.log(`Worker service running on http://${HOST}:${PORT}`);
});
```

---

## 2. Main Components

### 2.1. Express and MySQL

The Worker uses:

```javascript
const express = require('express');
const mysql = require('mysql2/promise');
```

Where:

- `express` is used to build the HTTP API.
- `mysql2/promise` provides a Promise-based MySQL API.
- The Worker no longer depends on local MongoDB.
- A Connection Pool is prepared for Amazon RDS MySQL connectivity.

---

### 2.2. Connection Pool Configuration

The Connection Pool is configured as follows:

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
| `DB_HOST` | RDS MySQL host | None |
| `DB_USER` | MySQL username | None |
| `DB_PASSWORD` | MySQL password | None |
| `DB_NAME` | Database name | `microservices_db` |
| `DB_PORT` | MySQL port | `3306` |

These variables will be configured when the Worker Container is deployed on AWS.

---

## 3. Health Check Endpoint

The Worker provides:

```text
GET /api/products/health
```

Implementation:

```javascript
app.get('/api/products/health', (req, res) => {
  res.status(200).json({
    status: 'OK',
    service: 'worker-product'
  });
});
```

This endpoint does not query the database. It only verifies that the Worker service is running.

It will later be used as the Health Check Path for the **ALB Target Group**.

Test:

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

---

## 4. Test Amazon RDS MySQL Connectivity

The Worker provides:

```text
GET /api/products/db-test
```

Implementation:

```javascript
app.get('/api/products/db-test', async (req, res) => {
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

This endpoint will be used to verify connectivity between the Worker Container and Amazon RDS MySQL after the AWS infrastructure has been configured.

---

## 5. Products Business API

The Worker provides:

```text
GET /api/products
```

Implementation:

```javascript
app.get('/api/products', (req, res) => {
  res.json({
    message: "Hello from Worker Service!",
    timestamp: new Date()
  });
});
```

Test:

```powershell
curl.exe http://localhost:3001/api/products
```

Expected response:

```json
{
  "message": "Hello from Worker Service!",
  "timestamp": "..."
}
```

---

## 6. Configure package.json

Because the Worker uses MySQL, the `mysql2` package must be included in `worker/package.json`.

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
cd worker
npm install
```

Verify:

```powershell
npm list --depth=0
```

The output should include both `express` and `mysql2`.

---

## 7. Configure Dockerfile

File:

```text
worker/Dockerfile
```

Content:

```dockerfile
FROM node:22-slim

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm install --production

COPY . .

EXPOSE 3001

ENV PORT=3001

CMD ["node", "src/index.js"]
```

The Docker Image uses `node:22-slim` and exposes port `3001`.

The build process:

1. Uses Node.js 22 Slim.
2. Sets the working directory.
3. Copies package files.
4. Installs production dependencies.
5. Copies the source code.
6. Exposes port `3001`.
7. Starts `src/index.js`.

---

## 8. Configure buildspec.yml

File:

```text
worker/buildspec.yml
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
      - echo "Building Worker image..."
      - docker build -t $REPOSITORY_URI:latest -f worker/Dockerfile worker/
      - docker tag $REPOSITORY_URI:latest $REPOSITORY_URI:$IMAGE_TAG

  post_build:
    commands:
      - echo "Pushing Worker image to ECR..."
      - docker push $REPOSITORY_URI:latest
      - docker push $REPOSITORY_URI:$IMAGE_TAG
      - printf '[{"name":"worker-container","imageUri":"%s"}]' $REPOSITORY_URI:$IMAGE_TAG > imagedefinitions.json

artifacts:
  files:
    - imagedefinitions.json
```

The buildspec performs the following operations:

- Logs in to Amazon ECR.
- Defines the ECR repository.
- Generates an image tag from the commit hash.
- Builds the Worker Docker Image.
- Pushes the image to Amazon ECR.
- Generates `imagedefinitions.json` for ECS deployment.

---

## 9. Build the Docker Image

From the project root:

```powershell
docker build -t worker:local ./worker
```

Verify:

```powershell
docker images worker
```

---

## 10. Run the Worker Container

Start the container:

```powershell
docker run -d -p 3001:3001 --name test-wk worker:local
```

Check:

```powershell
docker ps
```

The Worker Container should be running.

---

## 11. Test the Health Check

Run:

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

---

## 12. Test the Products API

Run:

```powershell
curl.exe http://localhost:3001/api/products
```

The API should return the Worker message together with a timestamp.

---

## 13. Test RDS MySQL Connectivity

Endpoint:

```powershell
curl.exe http://localhost:3001/api/products/db-test
```

Note: `/api/products/db-test` can successfully test RDS connectivity only when the container is provided with the required `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, and `DB_PORT` environment variables.

During the local testing stage, the Health Check and Products API can be tested independently. RDS connectivity will be tested after the RDS and AWS networking infrastructure have been configured.

---

## 14. Remove the Test Container

After testing:

```powershell
docker rm -f test-wk
```

---

## 15. Expected Results

After completing the Worker service configuration:

- The Worker runs on port `3001`.
- The Worker uses `mysql2/promise`.
- A Connection Pool is configured for Amazon RDS MySQL.
- `/api/products/health` returns HTTP `200`.
- `/api/products` returns the business response.
- `/api/products/db-test` can verify RDS MySQL connectivity when the required Environment Variables are provided.
- The `worker:local` Docker Image builds successfully.
- The Worker Container can start independently without a local MongoDB dependency.
- `buildspec.yml` is ready to build and push the image to Amazon ECR.