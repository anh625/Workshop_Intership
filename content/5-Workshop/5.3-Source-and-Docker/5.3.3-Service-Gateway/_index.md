---
title : "Gateway Service"
date : 2026-08-30
weight : 3
chapter : false
pre : " <b> 5.3.3. </b> "
---

## 1. Gateway Service Overview

The **Gateway** service is the entry point of the system and runs on port **3000**.

The Gateway is built with **Node.js + Express** and includes:

- A Health Check Endpoint for the Application Load Balancer (ALB).
- A root route for service verification.
- The `/api/auth` endpoint representing the Auth business service.
- Environment variables such as `PORT`, `HOST`, and `SERVICE_URL` for container configuration.

Configuration:

| Component | Value |
|---|---|
| Service | Gateway |
| Port | `3000` |
| Health Check | `/api/auth/health` |
| API | `/api/auth` |
| Base Image | `node:22-slim` |

---

## 2. Configure Gateway Source Code

Create the following file:

```text
gateway/src/index.js
```

Use the following content:

```javascript
'use strict';

const express = require('express');
const axios = require('axios');

const PORT = process.env.PORT || 3000;
const HOST = process.env.HOST || "0.0.0.0";
const SERVICE_URL = process.env.SERVICE_URL || "http://worker:3001";

const app = express();

// 1. Health check endpoint for ALB Target Group
app.get('/api/auth/health', (req, res) => {
  res.status(200).json({
    status: 'OK',
    service: 'gateway-auth'
  });
});

// 2. Root route
app.get("/", (req, res) => {
  res.send('Gateway Auth Service is running!\n');
});

// 3. Simulated business endpoint
app.get("/api/auth", async (req, res) => {
  res.json({
    message: "gateway Service is operational",
  });
});

app.listen(PORT, HOST, () => {
  console.log(`Gateway service running on http://${HOST}:${PORT}`);
});

// Trigger CI/CD test
```

The configuration works as follows:

- `PORT` defines the port used by the Gateway, with `3000` as the default.
- `HOST` defaults to `0.0.0.0` so that the service can receive requests from outside the container.
- `/api/auth/health` returns HTTP `200` when the service is running correctly.
- `/api/auth` is the simulated business endpoint of the Gateway.
- `SERVICE_URL` is prepared for configuring the Worker service address in the container environment.

---

## 3. Configure package.json

File:

```text
gateway/package.json
```

The Gateway uses two main packages:

```json
{
  "dependencies": {
    "axios": "^1.13.2",
    "express": "^5.1.0"
  }
}
```

After updating `package.json`, install the dependencies:

```powershell
cd gateway
npm install
```

Verify the installed dependencies:

```powershell
npm list --depth=0
```

---

## 4. Configure Dockerfile

Create or update:

```text
gateway/Dockerfile
```

Content:

```dockerfile
FROM node:22-slim

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm install --production

COPY . .

EXPOSE 3000

ENV PORT=3000

CMD ["node", "src/index.js"]
```

The Dockerfile uses `node:22-slim` as the base image.

The build process consists of:

1. Selecting Node.js 22 Slim.
2. Setting `/usr/src/app` as the working directory.
3. Copying `package.json` and `package-lock.json`.
4. Installing production dependencies.
5. Copying the source code into the container.
6. Exposing port `3000`.
7. Starting `src/index.js`.

---

## 5. Configure buildspec.yml

Create:

```text
gateway/buildspec.yml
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
      - echo "Building Gateway image..."
      - docker build -t $REPOSITORY_URI:latest -f gateway/Dockerfile gateway/
      - docker tag $REPOSITORY_URI:latest $REPOSITORY_URI:$IMAGE_TAG

  post_build:
    commands:
      - echo "Pushing Gateway image to ECR..."
      - docker push $REPOSITORY_URI:latest
      - docker push $REPOSITORY_URI:$IMAGE_TAG
      - printf '[{"name":"gateway-container","imageUri":"%s"}]' $REPOSITORY_URI:$IMAGE_TAG > imagedefinitions.json

artifacts:
  files:
    - imagedefinitions.json
```

The `buildspec.yml` performs the following operations:

- Logs in to Amazon ECR.
- Defines the Docker image repository.
- Uses the first 7 characters of the commit hash as the image tag.
- Builds the Gateway Docker Image.
- Tags the image with `latest` and the commit hash.
- Pushes the image to Amazon ECR.
- Generates `imagedefinitions.json` for ECS deployment.

---

## 6. Build the Docker Image

From the project root directory:

```powershell
docker build -t gateway:local ./gateway
```

Verify the image:

```powershell
docker images gateway
```

The `gateway` image with the `local` tag should appear in the Docker image list.

---

## 7. Run the Gateway Container

Start the container:

```powershell
docker run -d -p 3000:3000 --name test-gw gateway:local
```

Check the container:

```powershell
docker ps
```

The Gateway container should be running with port `3000` mapped from the host machine to the container.

---

## 8. Test the Health Check

Send a request to the Health Check Endpoint:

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

This endpoint will later be configured as the **Health Check Path** for the Gateway Target Group on the Application Load Balancer.

---

## 9. Test the Gateway API

Test the root route:

```powershell
curl.exe http://localhost:3000/
```

Expected response:

```text
Gateway Auth Service is running!
```

Then test the Gateway API:

```powershell
curl.exe http://localhost:3000/api/auth
```

Expected response:

```json
{
  "message": "gateway Service is operational"
}
```

---

## 10. Remove the Test Container

After testing is complete:

```powershell
docker rm -f test-gw
```

---

## 11. Expected Results

After completing the Gateway service configuration:

- The Gateway runs on port `3000`.
- The `gateway:local` Docker Image is built successfully.
- The Gateway container starts successfully.
- `/api/auth/health` returns HTTP `200`.
- `/` returns the Gateway running message.
- `/api/auth` returns the simulated business response.
- The Dockerfile is ready for AWS image builds.
- `buildspec.yml` is ready to build and push the image to Amazon ECR.