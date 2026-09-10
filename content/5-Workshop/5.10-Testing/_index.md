---
title : "Testing"
date : 2026-09-01
weight : 10
chapter : false
pre : " <b> 5.10. </b> "
---

This section presents the complete testing process for the Web Microservices system deployed on AWS. The tests focus on the operation of the Gateway, Worker, and Order Services, Application Load Balancer, Amazon RDS MySQL, CI/CD, Auto Scaling, and Monitoring system.

---

# 1. Microservices Testing

## A. Gateway Service

Test the Gateway Service through the Application Load Balancer.

### Health Check

Access:

```text
http://<ALB-DNS>/api/auth/health
```

Expected result:

```json
{
  "status": "OK",
  "service": "gateway-auth"
}
```

![Gateway Health Check](/images/5-Workshop/5.10-Testing/gateway-health.png)

---

## B. Worker Service

Test the Worker Service through the ALB.

### Health Check

Access:

```text
http://<ALB-DNS>/api/products/health
```

Expected result:

```json
{
  "status": "OK",
  "service": "worker-product"
}
```

![Worker Health Check](/images/5-Workshop/5.10-Testing/worker-health.png)

### RDS Connection Test

Access:

```text
http://<ALB-DNS>/api/products/db-test
```

The expected result is a successful connection to Amazon RDS MySQL.

![Worker RDS Test](/images/5-Workshop/5.10-Testing/worker-db-test.png)

---

## C. Order Service

Test the Order Service through the ALB.

### Health Check

Access:

```text
http://<ALB-DNS>/api/orders/health
```

Expected result:

```json
{
  "status": "OK",
  "service": "order-service"
}
```

![Order Health Check](/images/5-Workshop/5.10-Testing/order-health.png)

### RDS Connection Test

Access:

```text
http://<ALB-DNS>/api/orders/db-test
```

The expected result is a successful connection to Amazon RDS MySQL.

![Order RDS Test](/images/5-Workshop/5.10-Testing/order-db-test.png)

---

# 2. Application Load Balancer Testing

Test the **Path-based Routing** functionality of the Application Load Balancer.

| Request Path | Service |
|---|---|
| ```/api/auth*``` | Gateway |
| ```/api/products*``` | Worker |
| ```/api/orders*``` | Order |
| ```/``` | Gateway |

Requests are sent to the ALB and must be forwarded to the corresponding ECS Service correctly.

![ALB Routing](/images/5-Workshop/5.10-Testing/alb-routing.png)

---

# 3. CI/CD Testing

Make a change to the source code and push a new commit to GitHub.

```text
GitHub

   ↓

GitHub Actions

   ↓

Docker Build

   ↓

Amazon ECR

   ↓

Amazon ECS
```

Check the corresponding workflow in **GitHub Actions** and confirm that ECS successfully deploys the new version.

![GitHub Actions](/images/5-Workshop/5.10-Testing/github-actions.png)

---

# 4. Auto Scaling Testing

Generate load by sending multiple requests to the Application Load Balancer.

Monitor **ECS Service Auto Scaling** and **CloudWatch**.

When CPU utilization increases, the number of ECS Tasks can automatically scale within the following range:

```text
Minimum = 1

Desired = 2

Maximum = 5
```

![Auto Scaling](/images/5-Workshop/5.10-Testing/auto-scaling.png)

---

# 5. Monitoring and Alerting Testing

Check the **CloudWatch Dashboard**:

```text
Microservices-Overview
```

The dashboard displays the following metric:

- CPUUtilization

Check the CloudWatch Alarm `gateway-cpu-high` with the following threshold:

```text
CPUUtilization >= 80%
```

When the Alarm changes to **In alarm**, a notification is sent through the SNS Topic:

```text
microservices-alerts-topic
```

![CloudWatch Dashboard](/images/5-Workshop/5.10-Testing/cloudwatch-dashboard.png)

---

# Testing Results

The main functions of the system were successfully tested:

- Gateway Service operates normally.
- Worker Service operates normally and successfully connects to Amazon RDS MySQL.
- Order Service operates normally and successfully connects to Amazon RDS MySQL.
- Application Load Balancer correctly routes requests to each Microservice.
- GitHub Actions performs CI/CD and deploys the new version.
- ECS performs Rolling Update.
- ECS Service Auto Scaling can adjust the number of Tasks.
- CloudWatch monitors the system metrics.
- SNS sends alerts when the CloudWatch Alarm is triggered.

The successful operation of these functions demonstrates that the Web Microservices system has been successfully deployed and operates according to the designed AWS architecture.