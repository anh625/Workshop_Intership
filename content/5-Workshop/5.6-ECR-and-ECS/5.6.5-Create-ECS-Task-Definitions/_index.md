---
title : "Create ECS Task Definitions"
date : 2026-08-30
weight : 5
chapter : false
pre : " <b> 5.6.5. </b> "
---

## 1. Overview

ECS Task Definitions are used to define how each microservice runs on Amazon ECS Fargate.

The system uses three Task Definitions:

| Microservice | Task Definition | Container | Port |
|---|---|---|---:|
| Gateway | `gateway-task` | `gateway-container` | `3000` |
| Worker | `worker-task` | `worker-container` | `3001` |
| Order | `order-task` | `order-container` | `3002` |

The Task Definitions use Docker Images that were pushed to Amazon ECR in **5.6.2 Push Docker Images to Amazon ECR**.

---

## 2. Create the Gateway Task Definition

Navigate to:

```text
Amazon ECS
→ Task definitions
→ Create new task definition
```

Select:

```text
Create new task definition
```

### Step 1: Configure the Task Definition

Configure:

| Property | Value |
|---|---|
| Task definition family | `gateway-task` |
| Launch type | AWS Fargate |
| Operating system | Linux |
| Architecture | X86_64 |
| CPU | `0.25 vCPU` |
| Memory | `0.5 GB` |
| Task execution role | `ecsTaskExecutionRole-custom` |
| Task role | Leave empty |

The Task Execution Role is the Role created in **5.6.3 Configure IAM Roles for ECS**.

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task1.png)

---

### Step 2: Configure the Gateway Container

Add a Container:

```text
Container name:
gateway-container
```

Image URI:

```text
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/gateway-repo:latest
```

Container Port:

```text
3000
```

Protocol:

```text
TCP
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task2.png)

Configure the Environment Variable:

| Name | Value |
|---|---|
| `PORT` | `3000` |

If the Gateway needs to communicate with the Worker Service, an additional variable can be configured:

| Name | Value |
|---|---|
| `SERVICE_URL` | Worker Service URL |

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task3.png)

---

### Step 3: Configure CloudWatch Logs

Configure the log driver:

```text
awslogs
```

Log group:

```text
/ecs/gateway-task
```

AWS Region:

```text
ap-southeast-1
```

Log stream prefix:

```text
ecs
```

CloudWatch Logs is used to monitor the status and errors of the Gateway Container.

Then select:

```text
Create
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task4.png)

---

## 3. Create the Worker Task Definition

Create a new Task Definition:

```text
Amazon ECS
→ Task definitions
→ Create new task definition
```

### Step 1: Configure the Task Definition

| Property | Value |
|---|---|
| Task definition family | `worker-task` |
| Launch type | AWS Fargate |
| Operating system | Linux |
| Architecture | X86_64 |
| CPU | `0.25 vCPU` |
| Memory | `0.5 GB` |
| Task execution role | `ecsTaskExecutionRole-custom` |
| Task role | Leave empty |

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task5.png)

---

### Step 2: Configure the Worker Container

Container name:

```text
worker-container
```

Image URI:

```text
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/worker-repo:latest
```

Container Port:

```text
3001
```

Protocol:

```text
TCP
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task6.png)

---

### Step 3: Configure Environment Variables

The Worker Service requires environment variables to connect to Amazon RDS MySQL:

| Name | Value |
|---|---|
| `PORT` | `3001` |
| `DB_HOST` | RDS Endpoint |
| `DB_USER` | `admin` |
| `DB_NAME` | `microservices_db` |
| `DB_PORT` | `3306` |
| `DB_PASSWORD` | `Secret ARN (ex: arn:aws:secretsmanager:ap-southeast-1:xxxx:secret:project/mysql/credentials-xxxx:password::)` |

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task7.png)

---

### Step 4: Configure CloudWatch Logs

Use the log driver:

```text
awslogs
```

Log group:

```text
/ecs/worker-task
```

Region:

```text
ap-southeast-1
```

Log stream prefix:

```text
ecs
```

Then select:

```text
Create
```
![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task8.png)

---

## 4. Create the Order Task Definition

Create a new Task Definition:

```text
Amazon ECS
→ Task definitions
→ Create new task definition
```

### Step 1: Configure the Task Definition

| Property | Value |
|---|---|
| Task definition family | `order-task` |
| Launch type | AWS Fargate |
| Operating system | Linux |
| Architecture | X86_64 |
| CPU | `0.25 vCPU` |
| Memory | `0.5 GB` |
| Task execution role | `ecsTaskExecutionRole-custom` |
| Task role | Leave empty |

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task9.png)

---

### Step 2: Configure the Order Container

Container name:

```text
order-container
```

Image URI:

```text
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/order-repo:latest
```

Container Port:

```text
3002
```

Protocol:

```text
TCP
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task10.png)

---

### Step 3: Configure Environment Variables

The Order Service uses the following environment variables:

| Name | Value |
|---|---|
| `PORT` | `3002` |
| `DB_HOST` | RDS Endpoint |
| `DB_USER` | `admin` |
| `DB_NAME` | `microservices_db` |
| `DB_PORT` | `3306` |
| `DB_PASSWORD` | `Secret ARN (ex: arn:aws:secretsmanager:ap-southeast-1:xxxx:secret:project/mysql/credentials-xxxx:password::)` |

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task11.png)

---

### Step 4: Configure CloudWatch Logs

Log driver:

```text
awslogs
```

Log group:

```text
/ecs/order-task
```

Region:

```text
ap-southeast-1
```

Log stream prefix:

```text
ecs
```

Then select:

```text
Create
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task12.png)

---

## 5. Verify the ECS Task Definitions

After creating all Task Definitions, navigate to:

```text
Amazon ECS
→ Task definitions
```

Verify the three Task Definitions:

| Task Definition | Image | Port | Database |
|---|---|---:|---|
| `gateway-task` | `gateway-repo:latest` | `3000` | No |
| `worker-task` | `worker-repo:latest` | `3001` | RDS MySQL |
| `order-task` | `order-repo:latest` | `3002` | RDS MySQL |

Verify the Execution Role:

```text
ecsTaskExecutionRole-custom
```

Verify that Worker and Order contain:

```text
DB_HOST
DB_USER
DB_PASSWORD
DB_NAME
DB_PORT
DB_PASSWORD
```

The `DB_PASSWORD` value must be retrieved from AWS Secrets Manager.

---

## 6. Verify Using AWS CLI

List the Task Definitions:

```bash
aws ecs list-task-definitions \
  --region ap-southeast-1
```

Check the Gateway Task Definition:

```bash
aws ecs describe-task-definition \
  --task-definition gateway-task \
  --region ap-southeast-1
```

Check the Worker Task Definition:

```bash
aws ecs describe-task-definition \
  --task-definition worker-task \
  --region ap-southeast-1
```

Check the Order Task Definition:

```bash
aws ecs describe-task-definition \
  --task-definition order-task \
  --region ap-southeast-1
```

---

## 7. Verify Connectivity Between Components

The Task deployment architecture is prepared as follows:

```text
                    Amazon ECS Cluster
                           │
                     AWS Fargate
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
     Gateway Task     Worker Task      Order Task
       :3000             :3001            :3002
                          │                │
                          └───────┬────────┘
                                  │
                                  ▼
                         Amazon RDS MySQL
                              :3306
                                  ▲
                                  │
                       AWS Secrets Manager
```

Gateway, Worker, and Order use Docker Images stored in Amazon ECR.

Worker and Order use RDS MySQL as the database backend and retrieve the database password from AWS Secrets Manager.

---

## 8. Expected Results

After completing this section:

- The `gateway-task` ECS Task Definition is created successfully.
- The `worker-task` ECS Task Definition is created successfully.
- The `order-task` ECS Task Definition is created successfully.
- All three Task Definitions use AWS Fargate.
- Gateway uses the Docker Image from `gateway-repo:latest`.
- Worker uses the Docker Image from `worker-repo:latest`.
- Order uses the Docker Image from `order-repo:latest`.
- Gateway uses port `3000`.
- Worker uses port `3001`.
- Order uses port `3002`.
- Worker and Order are configured to connect to Amazon RDS MySQL.
- The database password is retrieved from AWS Secrets Manager.
- The Task Definitions use `ecsTaskExecutionRole-custom`.
- CloudWatch Logs are configured for the Containers.
- The Task Definitions are ready for creating ECS Services and connecting them to the Application Load Balancer in the next step.