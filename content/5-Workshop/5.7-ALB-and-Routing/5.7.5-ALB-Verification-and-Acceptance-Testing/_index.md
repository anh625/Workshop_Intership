---
title : "ALB Verification and Acceptance Testing"
date : 2026-09-01
weight : 5
chapter : false
pre : " <b> 5.7.5. </b> "
---

## 1. Verify the Application Load Balancer

Navigate to:

**AWS Console → EC2 → Load Balancing → Load Balancers**

Select:

```text
project-alb
```

Check the following information:

| Configuration | Expected Value |
|---|---|
| Load Balancer Type | Application Load Balancer |
| Scheme | Internet-facing |
| IP Address Type | IPv4 |
| VPC | `project-vpc` |
| Availability Zones | 2 AZs |
| Subnets | Public Subnet 1, Public Subnet 2 |
| Security Group | `alb-sg` |
| Listener | HTTP : 80 |
| State | Active |

The ALB must be in the **Active** state before continuing with the verification.

---

## 2. Verify ALB DNS Name

In the `project-alb` details, locate:

**DNS name**

For example:

```text
project-alb-123456789.ap-southeast-1.elb.amazonaws.com
```

Save this DNS name because it will be used to test the microservices.

Set the DNS name as a PowerShell variable:

```powershell
$ALB_DNS = "<ALB-DNS-NAME>"
```

Example:

```powershell
$ALB_DNS = "project-alb-123456789.ap-southeast-1.elb.amazonaws.com"
```

---

## 3. Verify ALB Listener

Navigate to:

**EC2 → Load Balancers → project-alb → Listeners and rules**

The ALB should have:

```text
HTTP : 80
```

The Listener must contain the following routing rules:

| Priority | Condition | Action |
|---:|---|---|
| `10` | `/api/products*` | Forward → `tg-worker` |
| `20` | `/api/orders*` | Forward → `tg-order` |
| Default | Default | Forward → `tg-gateway` |

Verify that:

- `/api/products*` is forwarded to `tg-worker`.
- `/api/orders*` is forwarded to `tg-order`.
- The Default Rule is forwarded to `tg-gateway`.

---

## 4. Verify Target Groups

Navigate to:

**EC2 → Target Groups**

Check the following Target Groups:

### 4.1. Gateway Target Group

```text
tg-gateway
```

Expected configuration:

| Configuration | Value |
|---|---|
| Target Type | IP addresses |
| Protocol | HTTP |
| Port | `3000` |
| Health Check Path | `/api/auth/health` |
| Target Status | Healthy |

### 4.2. Worker Target Group

```text
tg-worker
```

Expected configuration:

| Configuration | Value |
|---|---|
| Target Type | IP addresses |
| Protocol | HTTP |
| Port | `3001` |
| Health Check Path | `/api/products/health` |
| Target Status | Healthy |

### 4.3. Order Target Group

```text
tg-order
```

Expected configuration:

| Configuration | Value |
|---|---|
| Target Type | IP addresses |
| Protocol | HTTP |
| Port | `3002` |
| Health Check Path | `/api/orders/health` |
| Target Status | Healthy |

All registered ECS Task IPs should eventually show:

```text
Healthy
```

---

## 5. Verify Gateway Service

Use the ALB DNS name to access the Gateway Health Check:

```powershell
curl.exe "http://$ALB_DNS/api/auth/health"
```

Expected response:

```json
{
  "status": "OK",
  "service": "gateway-auth"
}
```

The HTTP response should be:

```text
HTTP 200 OK
```

This confirms that:

```text
Internet
   |
   v
ALB : 80
   |
   v
Default Rule
   |
   v
tg-gateway
   |
   v
Gateway Container : 3000
```

---

## 6. Verify Worker Service

Test the Worker Health Check:

```powershell
curl.exe "http://$ALB_DNS/api/products/health"
```

Expected response:

```json
{
  "status": "OK",
  "service": "worker-product"
}
```

The HTTP response should be:

```text
HTTP 200 OK
```

This confirms that the Path-based Routing Rule is working:

```text
/api/products/health
          |
          v
Priority 10
          |
          v
tg-worker
          |
          v
Worker Container : 3001
```

---

## 7. Verify Order Service

Test the Order Health Check:

```powershell
curl.exe "http://$ALB_DNS/api/orders/health"
```

Expected response:

```json
{
  "status": "OK",
  "service": "order-service"
}
```

The HTTP response should be:

```text
HTTP 200 OK
```

This confirms that the Path-based Routing Rule is working:

```text
/api/orders/health
          |
          v
Priority 20
          |
          v
tg-order
          |
          v
Order Container : 3002
```

---

## 8. Verify API Endpoints

In addition to the Health Check endpoints, test the main API endpoints.

### Gateway

```powershell
curl.exe "http://$ALB_DNS/api/auth"
```

Expected:

```json
{
  "message": "gateway Service is operational"
}
```

### Worker

```powershell
curl.exe "http://$ALB_DNS/api/products"
```

Expected response contains:

```text
Hello from Worker Service!
```

### Order

```powershell
curl.exe "http://$ALB_DNS/api/orders"
```

Expected response contains the Order Service response and the sample order data.

---

## 9. Verify Root Path

The `/` path is handled by the Default Rule and forwarded to `tg-gateway`.

Run:

```powershell
curl.exe "http://$ALB_DNS/"
```

Expected:

```text
Gateway Auth Service is running!
```

Traffic flow:

```text
/
|
v
Default Rule
|
v
tg-gateway
|
v
Gateway Container : 3000
```

---

## 10. Verify Path-based Routing

Perform all three Health Check requests:

```powershell
curl.exe "http://$ALB_DNS/api/auth/health"
curl.exe "http://$ALB_DNS/api/products/health"
curl.exe "http://$ALB_DNS/api/orders/health"
```

Expected result:

| Request Path | Target Group | Service | Port | Status |
|---|---|---|---:|---:|
| `/api/auth/health` | `tg-gateway` | Gateway | `3000` | `200 OK` |
| `/api/products/health` | `tg-worker` | Worker | `3001` | `200 OK` |
| `/api/orders/health` | `tg-order` | Order | `3002` | `200 OK` |

This confirms that the ALB correctly distributes requests to the three microservices according to their URL paths.

---

## 11. Verify Security Groups

Verify the Security Groups configured for the ALB and ECS Tasks.

### ALB Security Group

```text
alb-sg
```

Expected inbound rules:

| Protocol | Port | Source |
|---|---:|---|
| HTTP | `80` | `0.0.0.0/0` |
| HTTPS | `443` | `0.0.0.0/0` |

### ECS Security Group

```text
ecs-tasks-sg
```

Expected inbound rules:

| Protocol | Port | Source |
|---|---:|---|
| Custom TCP | `3000` | `alb-sg` |
| Custom TCP | `3001` | `alb-sg` |
| Custom TCP | `3002` | `alb-sg` |

The ECS Tasks should not allow direct Internet access.

The expected traffic flow is:

```text
Internet
    |
    v
alb-sg
    |
    v
Application Load Balancer
    |
    v
ecs-tasks-sg
    |
    +---- Gateway : 3000
    |
    +---- Worker  : 3001
    |
    +---- Order   : 3002
```

---

## 12. Verify ECS Services

Navigate to:

**ECS → Clusters → project-ecs-cluster → Services**

Verify:

| Service | Desired | Running | Status |
|---|---:|---:|---|
| `gateway-service` | `1` | `1` | Active |
| `worker-service` | `1` | `1` | Active |
| `order-service` | `1` | `1` | Active |

All ECS Tasks should be in:

```text
RUNNING
```

No ECS Task should be repeatedly entering the `STOPPED` state.

---

## 13. Verify Target Health

For each Target Group, open:

**Targets → Registered targets**

The expected result is:

| Target Group | Expected Targets | Expected Status |
|---|---:|---|
| `tg-gateway` | `1` | Healthy |
| `tg-worker` | `1` | Healthy |
| `tg-order` | `1` | Healthy |

If all targets are healthy, the ALB is successfully communicating with the ECS Tasks.

---

## 14. Verify Using AWS CLI

### 14.1. Get the ALB ARN

```powershell
aws elbv2 describe-load-balancers `
  --names project-alb `
  --region ap-southeast-1
```

### 14.2. Check ALB State

The output should contain:

```text
"State": {
    "Code": "active"
}
```

### 14.3. Check Listener

```powershell
aws elbv2 describe-listeners `
  --load-balancer-arn <ALB_ARN> `
  --region ap-southeast-1
```

Verify that the listener uses:

```text
HTTP : 80
```

### 14.4. Check Listener Rules

```powershell
aws elbv2 describe-rules `
  --listener-arn <LISTENER_ARN> `
  --region ap-southeast-1
```

Verify the paths:

```text
/api/products*
/api/orders*
```

and their corresponding Target Groups:

```text
tg-worker
tg-order
```

---

## 15. Verify Target Health Using AWS CLI

Get the Target Group ARN:

```powershell
aws elbv2 describe-target-groups `
  --names tg-gateway tg-worker tg-order `
  --region ap-southeast-1
```

Then check the health of each Target Group.

Gateway:

```powershell
aws elbv2 describe-target-health `
  --target-group-arn <TG_GATEWAY_ARN> `
  --region ap-southeast-1
```

Worker:

```powershell
aws elbv2 describe-target-health `
  --target-group-arn <TG_WORKER_ARN> `
  --region ap-southeast-1
```

Order:

```powershell
aws elbv2 describe-target-health `
  --target-group-arn <TG_ORDER_ARN> `
  --region ap-southeast-1
```

Expected state:

```text
"State": "healthy"
```

---

## 16. Acceptance Test Summary

The following acceptance test matrix can be used to record the final result:

| Test | Expected Result | Status |
|---|---|---|
| ALB state | `Active` | PASS |
| HTTP Listener | Port `80` | PASS |
| Gateway Target | `Healthy` | PASS |
| Worker Target | `Healthy` | PASS |
| Order Target | `Healthy` | PASS |
| `/api/auth/health` | HTTP `200` | PASS |
| `/api/products/health` | HTTP `200` | PASS |
| `/api/orders/health` | HTTP `200` | PASS |
| `/api/auth` | Gateway response | PASS |
| `/api/products` | Worker response | PASS |
| `/api/orders` | Order response | PASS |
| Gateway ECS Task | `RUNNING` | PASS |
| Worker ECS Task | `RUNNING` | PASS |
| Order ECS Task | `RUNNING` | PASS |
| ECS Tasks Public IP | None | PASS |
| Path-based Routing | Working correctly | PASS |

---

## 17. Final Architecture Verification

After completing the acceptance test, the expected architecture is:

```text
                              Internet
                                  |
                                  v
                       +---------------------+
                       |    project-alb       |
                       |      HTTP : 80       |
                       +---------------------+
                                  |
                    +-------------+-------------+
                    |             |             |
                    v             v             v
             /api/auth*   /api/products*  /api/orders*
                    |             |             |
                    v             v             v
              tg-gateway     tg-worker      tg-order
                    |             |             |
                    v             v             v
              Gateway :3000  Worker :3001  Order :3002
                                  |             |
                                  +------+------+
                                         |
                                         v
                                  RDS MySQL :3306
                                         ^
                                         |
                                  Secrets Manager
```

The final network architecture follows:

```text
Internet
    |
    v
Application Load Balancer
    |
    v
Public Subnets
    |
    v
Private Subnets
    |
    +---- Gateway ECS Service
    |
    +---- Worker ECS Service
    |
    +---- Order ECS Service
             |
             v
          RDS MySQL
```

No ECS Task or RDS instance is directly exposed to the Internet.

---

## 18. Expected Results

After completing the ALB verification and acceptance testing:

- `project-alb` is in the `Active` state.
- The ALB is deployed across two Public Subnets.
- The HTTP listener is available on port `80`.
- `tg-gateway`, `tg-worker`, and `tg-order` have healthy targets.
- `gateway-service`, `worker-service`, and `order-service` are running on ECS Fargate.
- All ECS Tasks run inside Private Subnets without Public IP addresses.
- `/api/auth*` requests are handled by the Gateway Service.
- `/api/products*` requests are routed to the Worker Service.
- `/api/orders*` requests are routed to the Order Service.
- All three Health Check endpoints return HTTP `200`.
- The main API endpoints respond successfully through the ALB DNS name.
- Security Groups correctly restrict traffic between the ALB and ECS Tasks.
- The ALB successfully provides a single entry point for the three microservices.
- The ALB and ECS Service configuration is ready for the next stage of the project: **ECS Service Auto Scaling and automated CI/CD**.