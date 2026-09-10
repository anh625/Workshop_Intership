---
title : "CI/CD and Monitoring"
date : 2026-09-01
weight : 9
chapter : false
pre : " <b> 5.9. </b> "
---

### Objective

Set up an automated **CI/CD pipeline** using GitHub Actions to automatically build Docker Images, push them to Amazon ECR, and deploy new application versions to Amazon ECS Fargate.

At the same time, configure **Amazon CloudWatch** and **Amazon SNS** to monitor system performance, track important metrics, and send alerts when abnormal conditions are detected.

---

## 1. Overview

In this step, the application deployment process is automated using **GitHub Actions**.

When a Developer pushes a new commit to the GitHub Repository, the corresponding workflow is triggered to perform the following steps:

- Checkout source code from GitHub.
- Configure AWS Credentials.
- Log in to Amazon ECR.
- Build the Docker Image.
- Tag the Docker Image using the Git Commit.
- Push the Docker Image to Amazon ECR.
- Trigger ECS Service Deployment.
- Deploy the new container version using a **Rolling Update**.

Each microservice has its own GitHub Actions workflow:

- **Gateway Service** → `deploy-gateway.yml`
- **Worker Service** → `deploy-worker.yml`
- **Order Service** → `deploy-order.yml`

The workflows are configured to run only when the source code of the corresponding microservice is changed.

In addition to CI/CD, **Amazon CloudWatch** is used to monitor ECS and Application Load Balancer activities.

The main monitored metrics include:

- `CPUUtilization`
- `MemoryUtilization`
- `RequestCount`
- `TargetResponseTime`
- `HTTPCode_Target_5XX_Count`

An **Amazon CloudWatch Dashboard** is used to display important system metrics in a centralized monitoring interface.

In addition, **Amazon SNS** is used to send Email notifications when a CloudWatch Alarm detects an alert condition.

---

## 2. Practical Implementation

Complete the following sections in order:

- **5.9.1 Configure IAM and GitHub Secrets for CI/CD**
- **5.9.2 Configure GitHub Actions CI/CD**
- **5.9.3 Configure Amazon CloudWatch and SNS**

---

## 3. CI/CD Workflow

The CI/CD workflow follows this process:

```text
Developer
    ↓
GitHub Repository
    ↓
GitHub Actions
    ↓
Build Docker Image
    ↓
Amazon ECR
    ↓
Amazon ECS Fargate
    ↓
Rolling Update
    ↓
New ECS Tasks
```

Each microservice uses an independent workflow.

### Gateway Service

Workflow:

```text
gateway/**
    ↓
deploy-gateway.yml
    ↓
gateway-repo
    ↓
gateway-service
```

### Worker Service

Workflow:

```text
worker/**
    ↓
deploy-worker.yml
    ↓
worker-repo
    ↓
worker-service
```

### Order Service

Workflow:

```text
order/**
    ↓
deploy-order.yml
    ↓
order-repo
    ↓
order-service
```

After the new Docker Image is pushed to Amazon ECR, GitHub Actions updates the ECS Service to deploy the new application version.

---

## 4. Monitoring and Alerting

The system uses **Amazon CloudWatch** to monitor ECS Services and Application Load Balancer activity.

The dashboard is named:

```text
Microservices-Overview
```

The ECS metrics being monitored are:

```text
CPUUtilization
MemoryUtilization
```

The Application Load Balancer metrics being monitored are:

```text
RequestCount
TargetResponseTime
HTTPCode_Target_5XX_Count
```

Amazon SNS is used to deliver alerts.

SNS Topic:

```text
microservices-alerts-topic
```

For example, a CloudWatch Alarm can be configured to detect when the Gateway Service CPU reaches or exceeds:

```text
CPUUtilization >= 80%
```

When the Alarm condition is triggered, CloudWatch sends a notification to the SNS Topic, and SNS sends an Email Notification to the subscribed recipient.

---

## 5. Relationship Between CI/CD, Auto Scaling, and Monitoring

The components configured in the previous steps and this step work together according to the following architecture:

```text
GitHub
   ↓
GitHub Actions
   ↓
Amazon ECR
   ↓
Amazon ECS Fargate
   ↓
ECS Services
   ↓
Application Load Balancer
   ↓
Users

ECS / ALB
   ↓
Amazon CloudWatch
   ↓
CloudWatch Alarm
   ↓
Amazon SNS
   ↓
Email Notification
```

The responsibilities are:

- **GitHub Actions** automates the build and deployment process.
- **Amazon ECR** stores Docker Images.
- **Amazon ECS Fargate** runs the containers.
- **Application Load Balancer** distributes traffic to the microservices.
- **ECS Service Auto Scaling** adjusts the number of Tasks based on system load.
- **Amazon CloudWatch** collects and displays system metrics.
- **Amazon SNS** sends alerts when abnormal conditions occur.

Testing of these components will be performed separately in **5.10 - Testing**.

---

## 6. Expected Results

After completing this step:

- Required IAM permissions for the CI/CD process are configured.
- GitHub Secrets are configured so GitHub Actions can authenticate with AWS.
- Three GitHub Actions workflows are available for Gateway, Worker, and Order.
- The workflows automatically build Docker Images when the corresponding source code is updated.
- Docker Images are tagged using the Git Commit and pushed to Amazon ECR.
- ECS Services can be automatically triggered for deployment by GitHub Actions.
- ECS performs a Rolling Update when a new version is deployed.
- The `Microservices-Overview` Amazon CloudWatch Dashboard is created.
- ECS CPU and Memory metrics are monitored.
- ALB Request Count, Response Time, and HTTP 5XX metrics are monitored.
- CloudWatch Alarms are configured for alert conditions.
- The `microservices-alerts-topic` SNS Topic is created.
- Email notifications are configured through Amazon SNS.
- The **CI/CD and Monitoring** components are completed.
- The system is ready to proceed to **5.10 - System Testing & Stress Test**.