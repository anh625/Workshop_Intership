---
title : "Create ECS Services"
date : 2026-09-01
weight : 4
chapter : false
pre : " <b> 5.7.4. </b> "
---

## 1. Create the Gateway ECS Service

Navigate to:

**AWS Console → ECS → Clusters**

Select:

```text
project-ecs-cluster
```

Select:

**Services → Create**

### 1.1. Configure Environment

Under **Compute options**, select:

- Launch type: `Fargate`
- Platform version: `LATEST`

Under **Application type**, select:

```text
Service
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs1.png)

### 1.2. Configure Service

Select the Task Definition:

```text
gateway-task
```

Service name:

```text
gateway-service
```

Desired tasks:

```text
1
```

You can use `2` tasks if you want to test traffic distribution and High Availability.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs2.png)

### 1.3. Configure Networking

Under **Networking**, configure:

VPC:

```text
project-vpc
```

Subnets:

```text
Private Subnet 1
Private Subnet 2
```

Security Group:

```text
ecs-tasks-sg
```

Public IP:

```text
OFF
```

The ECS Task does not receive a Public IP because Internet traffic is handled through the Application Load Balancer.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs3.png)

### 1.4. Configure Load Balancing

Select:

**Use load balancing**

Load Balancer:

```text
project-alb
```

Container:

```text
gateway-container : 3000
```

Target Group:

```text
tg-gateway
```

Listener:

```text
HTTP : 80
```

The Service will register the IP address of the ECS Task with `tg-gateway`.

Traffic flow:

```text
Internet
    |
    v
project-alb : 80
    |
    v
tg-gateway
    |
    v
gateway-service
    |
    v
Gateway Container : 3000
```

Then select:

**Create**

Wait for ECS to create the Service and start the Task.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs4.png)

---

## 2. Create the Worker ECS Service

Navigate to:

**ECS → Clusters → project-ecs-cluster → Services → Create**

### 2.1. Configure Service

Launch type:

```text
Fargate
```

Task Definition:

```text
worker-task
```

Service name:

```text
worker-service
```

Desired tasks:

```text
1
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs5.png)

### 2.2. Configure Networking

VPC:

```text
project-vpc
```

Subnets:

```text
Private Subnet 1
Private Subnet 2
```

Security Group:

```text
ecs-tasks-sg
```

Public IP:

```text
OFF
```

The Worker Container only receives traffic from the Application Load Balancer through `ecs-tasks-sg`.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs6.png)

### 2.3. Configure Load Balancing

Load Balancer:

```text
project-alb
```

Container:

```text
worker-container : 3001
```

Target Group:

```text
tg-worker
```

Listener:

```text
HTTP : 80
```

The Service will automatically register the ECS Task with the `tg-worker` Target Group.

Traffic flow:

```text
Internet
    |
    v
project-alb : 80
    |
    v
/api/products*
    |
    v
tg-worker
    |
    v
worker-service
    |
    v
Worker Container : 3001
```

Select:

**Create**

Wait until the Worker Task changes to:

```text
RUNNING
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs7.png)

---

## 3. Create the Order ECS Service

Navigate to:

**ECS → Clusters → project-ecs-cluster → Services → Create**

### 3.1. Configure Service

Launch type:

```text
Fargate
```

Task Definition:

```text
order-task
```

Service name:

```text
order-service
```

Desired tasks:

```text
1
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs8.png)

### 3.2. Configure Networking

VPC:

```text
project-vpc
```

Subnets:

```text
Private Subnet 1
Private Subnet 2
```

Security Group:

```text
ecs-tasks-sg
```

Public IP:

```text
OFF
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs9.png)

### 3.3. Configure Load Balancing

Load Balancer:

```text
project-alb
```

Container:

```text
order-container : 3002
```

Target Group:

```text
tg-order
```

Listener:

```text
HTTP : 80
```

The Service will register the ECS Task with the `tg-order` Target Group.

Traffic flow:

```text
Internet
    |
    v
project-alb : 80
    |
    v
/api/orders*
    |
    v
tg-order
    |
    v
order-service
    |
    v
Order Container : 3002
```

Select:

**Create**

Wait until the Order Task changes to:

```text
RUNNING
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs10.png)

---

## 4. Verify ECS Services

After creating all three Services, navigate to:

**ECS → Clusters → project-ecs-cluster → Services**

The following Services should be available:

| Service | Task Definition | Container Port | Target Group | Desired |
|---|---|---:|---|---:|
| `gateway-service` | `gateway-task` | `3000` | `tg-gateway` | `1` |
| `worker-service` | `worker-task` | `3001` | `tg-worker` | `1` |
| `order-service` | `order-task` | `3002` | `tg-order` | `1` |

Check the Service status:

```text
gateway-service → Active
worker-service  → Active
order-service   → Active
```

---

## 5. Verify ECS Tasks

Select each Service and open the:

**Tasks**

Expected result:

| Service | Task Status | Public IP |
|---|---|---|
| `gateway-service` | `RUNNING` | None |
| `worker-service` | `RUNNING` | None |
| `order-service` | `RUNNING` | None |

The absence of a Public IP is expected for this architecture.

Internet traffic should follow this flow:

```text
Internet
   |
   v
Application Load Balancer
   |
   v
Private Subnets
   |
   +---- Gateway Task
   |
   +---- Worker Task
   |
   +---- Order Task
```

---

## 6. Verify Target Groups

Navigate to:

**AWS Console → EC2 → Target Groups**

Check the three Target Groups.

### Gateway

```text
tg-gateway
```

Expected:

```text
Targets: 1
Status: Healthy
```

### Worker

```text
tg-worker
```

Expected:

```text
Targets: 1
Status: Healthy
```

### Order

```text
tg-order
```

Expected:

```text
Targets: 1
Status: Healthy
```

If a Target has an `Unhealthy` status, check:

- Whether the ECS Task is in the `RUNNING` state.
- Whether the container is listening on the correct port.
- Whether the Health Check Path is correct.
- Whether `ecs-tasks-sg` allows traffic from `alb-sg`.
- Whether the Container Port matches the Target Group port.

The Health Check Paths should be:

| Target Group | Health Check |
|---|---|
| `tg-gateway` | `/api/auth/health` |
| `tg-worker` | `/api/products/health` |
| `tg-order` | `/api/orders/health` |

---

## 7. Verify Service Events

Inside each ECS Service, open:

**Events**

Check the Task startup process.

The expected sequence is:

```text
Task started
      |
      v
Task RUNNING
      |
      v
Registered with Target Group
      |
      v
Target HEALTHY
```

If a Task is repeatedly entering the `STOPPED` state, check:

- ECS Task Definition.
- ECR Image URI.
- IAM Execution Role.
- CloudWatch Logs.
- Environment Variables.
- Secrets Manager.
- Security Groups.
- Network connectivity.

---

## 8. Verify CloudWatch Logs

Navigate to:

**AWS Console → CloudWatch → Logs → Log groups**

Check the following Log Groups:

```text
/ecs/gateway-task
/ecs/worker-task
/ecs/order-task
```

Open the Log Stream of each Task to inspect the application logs.

Expected Gateway log:

```text
Gateway service running on http://0.0.0.0:3000
```

Expected Worker log:

```text
Worker service running on http://0.0.0.0:3001
```

Expected Order log:

```text
Order service running on http://0.0.0.0:3002
```

---

## 9. Verify RDS Connectivity

The Worker and Order Services use the Environment Variables configured in their Task Definitions:

```text
DB_HOST
DB_USER
DB_PASSWORD
DB_NAME
DB_PORT
```

The values are:

```text
DB_HOST     = RDS Endpoint
DB_USER     = admin
DB_NAME     = microservices_db
DB_PORT     = 3306
DB_PASSWORD = AWS Secrets Manager
```

Connection flow:

```text
Worker / Order ECS Task
          |
          v
AWS Secrets Manager
          |
          v
Database Credentials
          |
          v
RDS MySQL :3306
```

The RDS password must not be stored directly in the source code or Docker Image.

---

## 10. Verify Using the ALB DNS Name

Navigate to:

**EC2 → Load Balancers → project-alb**

Copy the:

```text
DNS name
```

For example:

```text
project-alb-123456789.ap-southeast-1.elb.amazonaws.com
```

### Verify Gateway

Run:

```powershell
curl.exe http://<ALB-DNS-NAME>/api/auth/health
```

Expected:

```json
{
  "status": "OK",
  "service": "gateway-auth"
}
```

### Verify Worker

Run:

```powershell
curl.exe http://<ALB-DNS-NAME>/api/products/health
```

Expected:

```json
{
  "status": "OK",
  "service": "worker-product"
}
```

### Verify Order

Run:

```powershell
curl.exe http://<ALB-DNS-NAME>/api/orders/health
```

Expected:

```json
{
  "status": "OK",
  "service": "order-service"
}
```

---

## 11. Verify Path-based Routing

Send requests to the following paths:

```text
/api/auth/health
        |
        v
tg-gateway
        |
        v
Gateway : 3000
```

```text
/api/products/health
        |
        v
tg-worker
        |
        v
Worker : 3001
```

```text
/api/orders/health
        |
        v
tg-order
        |
        v
Order : 3002
```

Expected results:

| URL Path | Service | HTTP Status |
|---|---|---:|
| `/api/auth/health` | Gateway | `200` |
| `/api/products/health` | Worker | `200` |
| `/api/orders/health` | Order | `200` |

---

## 12. Verify Using AWS CLI

List ECS Services:

```powershell
aws ecs list-services `
  --cluster project-ecs-cluster `
  --region ap-southeast-1
```

List running Tasks:

```powershell
aws ecs list-tasks `
  --cluster project-ecs-cluster `
  --region ap-southeast-1
```

Check Service status:

```powershell
aws ecs describe-services `
  --cluster project-ecs-cluster `
  --services gateway-service worker-service order-service `
  --region ap-southeast-1
```

Check a specific Task:

```powershell
aws ecs describe-tasks `
  --cluster project-ecs-cluster `
  --tasks <TASK_ARN> `
  --region ap-southeast-1
```

---

## 13. Overall Architecture After Creating ECS Services

```text
                         Internet
                            |
                            v
                   +----------------+
                   |   project-alb   |
                   |    HTTP : 80    |
                   +----------------+
                            |
              +-------------+-------------+
              |             |             |
              v             v             v
       /api/auth*    /api/products*  /api/orders*
              |             |             |
              v             v             v
        tg-gateway      tg-worker      tg-order
              |             |             |
              v             v             v
       Gateway :3000   Worker :3001   Order :3002
              |             |             |
              |             +------+------+
              |                    |
              |                    v
              |              RDS MySQL :3306
              |                    ^
              |                    |
              +--------------> Secrets Manager
```

The ECS Tasks are deployed in **Private Subnets** and do not receive traffic directly from the Internet.

---

## 14. Network Connectivity Considerations

ECS Fargate Tasks running in Private Subnets require appropriate outbound connectivity to:

- Pull Docker Images from Amazon ECR.
- Send logs to CloudWatch Logs.
- Access AWS Secrets Manager.
- Connect to other required AWS services.

If `project-vpc` was created with a **NAT Gateway**, the Private Subnets can use the NAT Gateway for outbound traffic.

If a NAT Gateway is not used, appropriate **VPC Endpoints** must be configured for the required AWS services.

If a Task enters the `STOPPED` state during startup and the logs indicate that the image cannot be pulled or the Secret cannot be retrieved, check the Network Connectivity configuration before troubleshooting the application code.

---

## 15. Expected Results

After completing this step:

- `gateway-service` is successfully created on ECS Fargate.
- `worker-service` is successfully created on ECS Fargate.
- `order-service` is successfully created on ECS Fargate.
- All three Services use the correct Task Definitions.
- ECS Tasks run in Private Subnets.
- ECS Tasks do not have Public IP addresses.
- `gateway-container` uses port `3000`.
- `worker-container` uses port `3001`.
- `order-container` uses port `3002`.
- `tg-gateway` has a `Healthy` Target.
- `tg-worker` has a `Healthy` Target.
- `tg-order` has a `Healthy` Target.
- The ALB can distribute requests to all three microservices.
- `/api/auth/health` returns HTTP `200`.
- `/api/products/health` returns HTTP `200`.
- `/api/orders/health` returns HTTP `200`.
- Worker and Order can use the database credentials from AWS Secrets Manager to connect to RDS.
- The ECS Services deployment is complete and the system is ready for final ALB verification.