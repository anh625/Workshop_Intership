---
title : "ECR and ECS Fargate"
date : 2026-08-30
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---

### Objective

Create Docker Image repositories using Amazon ECR and deploy a serverless container environment using Amazon ECS Fargate for the three microservices: Gateway, Worker, and Order.

---

## 1. Overview

In this step, the Docker Images of the three microservices are pushed to **Amazon Elastic Container Registry (ECR)** to be used as the image source for ECS deployment.

The system uses three independent ECR Repositories:

- `gateway-repo`
- `worker-repo`
- `order-repo`

An **Amazon ECS Cluster** is then created using **AWS Fargate** as the container runtime platform.

Each microservice is defined through an **ECS Task Definition**, which specifies:

- Docker Image from ECR.
- CPU and Memory.
- Container Port.
- Environment Variables.
- IAM Execution Role.
- Database connection settings for Worker and Order.
- Secrets from AWS Secrets Manager for the RDS password.

The IAM Role allows ECS Fargate to perform required operations such as pulling Docker Images from ECR, sending logs to CloudWatch, and retrieving Secrets from AWS Secrets Manager. :contentReference[oaicite:1]{index=1}

---

## 2. Practical Implementation

Complete the following sections in order:

- **5.6.1 Create Amazon ECR Repositories**
- **5.6.2 Push Docker Images to Amazon ECR**
- **5.6.3 Configure IAM Roles for ECS**
- **5.6.4 Create Amazon ECS Cluster with Fargate**
- **5.6.5 Create ECS Task Definitions**

---

## 3. Resource Information

| Component | Name / Value |
|---|---|
| ECR Gateway | `gateway-repo` |
| ECR Worker | `worker-repo` |
| ECR Order | `order-repo` |
| ECS Cluster | `project-ecs-cluster` |
| Gateway Task Definition | `gateway-task` |
| Worker Task Definition | `worker-task` |
| Order Task Definition | `order-task` |
| Gateway Port | `3000` |
| Worker Port | `3001` |
| Order Port | `3002` |
| Launch Type | AWS Fargate |
| CPU | `0.25 vCPU` |
| Memory | `0.5 GB` |

---

## 4. Expected Results

After completing this step, the system will have:

- Three Amazon ECR Repositories for Gateway, Worker, and Order.
- The `latest` Docker Image for all three services successfully pushed to ECR.
- An IAM Execution Role configured to allow ECS to pull images from ECR, write logs, and retrieve Secrets.
- An Amazon ECS Cluster named `project-ecs-cluster` running in Fargate mode.
- Three ECS Task Definitions:
  - `gateway-task`
  - `worker-task`
  - `order-task`
- Containers configured with the correct images and ports `3000`, `3001`, and `3002`.
- Worker and Order configured with RDS MySQL connection information.
- Database passwords retrieved from AWS Secrets Manager instead of being hardcoded.
- Container definitions ready for the next step: configuring ALB, Target Groups, and ECS Services.