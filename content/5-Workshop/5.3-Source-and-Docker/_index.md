---
title : "Source Code and Docker"
date : 2026-08-30
weight : 3
chapter : false
pre : " <b> 5.3. </b> "
---

### Objective

Prepare the source code for the Web Microservices system, standardize the three microservices, and Dockerize each service for deployment on AWS.

---

## 1. Overview

In this step, the source code is prepared and organized into three independent microservices:

- **Gateway Service** — runs on port `3000`.
- **Worker Service** — runs on port `3001`.
- **Order Service** — runs on port `3002`.

The services are built with **Node.js + Express** and Dockerized using the `node:22-slim` base image.

Each service includes a **Health Check Endpoint** to verify the container status and provide the Health Check configuration for the **Application Load Balancer (ALB)**.

In addition, the **Worker** and **Order** services are prepared to connect to **Amazon RDS MySQL** through Environment Variables. Both services use `mysql2/promise` and a Connection Pool for database connectivity.

After the source code has been prepared and tested locally, it will be pushed to a GitHub Repository for use in the subsequent AWS deployment and CI/CD steps.

---

## 2. Microservice Configuration

Complete the following sections in order:

- **5.3.1 Environment Preparation**
- **5.3.2 Project Structure**
- **5.3.3 Gateway Service**
- **5.3.4 Worker Service**
- **5.3.5 Order Service**
- **5.3.6 Docker Container Testing**
- **5.3.7 Push Source Code to GitHub**

---

## 3. Service Information

| Service | Port | Health Check | Database |
|---|---:|---|---|
| Gateway | `3000` | `/api/auth/health` | - |
| Worker | `3001` | `/api/products/health` | Amazon RDS MySQL |
| Order | `3002` | `/api/orders/health` | Amazon RDS MySQL |

---

## 4. Expected Results

After completing this step, the system will have:

- Source code for three independently organized microservices.
- A Dockerfile for each microservice.
- A Health Check Endpoint for each service.
- Worker and Order prepared for Amazon RDS MySQL connectivity.
- Docker Images for Gateway, Worker, and Order that can be built locally.
- Containers that can be run and tested independently.
- A `buildspec.yml` prepared for building and pushing Docker Images to Amazon ECR.
- Source code prepared to be pushed to GitHub.
- The system ready for the subsequent AWS infrastructure deployment steps.