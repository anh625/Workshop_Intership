---
title : "ALB and Path-based Routing"
date : 2026-09-01
weight : 7
chapter : false
pre : " <b> 5.7. </b> "
---

### Objective

Configure the **Application Load Balancer (ALB)** to receive traffic from the Internet and route requests to the three **Amazon ECS Fargate** microservices running in Private Subnets.

The system uses **Path-based Routing** to distribute requests to the appropriate service based on the URL path.

---

## 1. Overview

In this step, the system is configured so that Internet traffic passes through the **Application Load Balancer (ALB)** before reaching the ECS Tasks running in Private Subnets.

The system uses three **Target Groups** corresponding to the three microservices:

- `tg-gateway` — Gateway Service, port `3000`.
- `tg-worker` — Worker / Product Service, port `3001`.
- `tg-order` — Order Service, port `3002`.

Because ECS Fargate uses the `awsvpc` network mode, the Target Type of the Target Groups must be configured as **IP addresses** instead of Instances.

The `project-alb` ALB is deployed across two Public Subnets and uses `alb-sg`. The ALB listens for HTTP traffic on port `80` and performs request routing based on the URL path.

The ECS Services are deployed across two Private Subnets, use `ecs-tasks-sg`, and have **Auto-assign public IP** disabled. Each service is associated with its corresponding Target Group.

---

## 2. Practical Implementation

Complete the following sections in order:

- **5.7.1 Create Target Groups**
- **5.7.2 Create the Application Load Balancer**
- **5.7.3 Configure Path-based Routing**
- **5.7.4 Create ECS Services**
- **5.7.5 ALB Verification and Acceptance Testing**

---

## 3. Routing Configuration

| Request Path | Target Group | Service | Port |
|---|---|---|---:|
| `/api/auth*` | `tg-gateway` | Gateway | `3000` |
| `/api/products*` | `tg-worker` | Worker | `3001` |
| `/api/orders*` | `tg-order` | Order | `3002` |
| `/` | `tg-gateway` | Gateway | `3000` |

Requests are distributed according to the URL path:

- `/api/auth*` → `tg-gateway` → Gateway Service.
- `/api/products*` → `tg-worker` → Worker Service.
- `/api/orders*` → `tg-order` → Order Service.
- Requests to `/` use the default rule and are forwarded to `tg-gateway`.

---

## 4. Resource Information

| Component | Name / Value |
|---|---|
| Application Load Balancer | `project-alb` |
| Scheme | Internet-facing |
| Listener | HTTP : `80` |
| Security Group | `alb-sg` |
| Gateway Target Group | `tg-gateway` |
| Worker Target Group | `tg-worker` |
| Order Target Group | `tg-order` |
| Gateway Port | `3000` |
| Worker Port | `3001` |
| Order Port | `3002` |
| ECS Cluster | `project-ecs-cluster` |
| Gateway Service | `gateway-service` |
| Worker Service | `worker-service` |
| Order Service | `order-service` |

---

## 5. Expected Results

After completing this step, the system will have:

- Three Target Groups using Target Type `IP addresses`.
- `tg-gateway` configured with the `/api/auth/health` Health Check.
- `tg-worker` configured with the `/api/products/health` Health Check.
- `tg-order` configured with the `/api/orders/health` Health Check.
- The `project-alb` Application Load Balancer running in the Public Subnets.
- An HTTP listener on port `80`.
- Path-based Routing forwarding requests to the correct microservice.
- Three ECS Services running on Fargate in the Private Subnets.
- ECS Tasks using `ecs-tasks-sg` without Public IP addresses.
- All three Target Groups showing **Healthy** targets.
- The `/api/auth/health`, `/api/products/health`, and `/api/orders/health` endpoints returning HTTP `200 OK` through the ALB DNS name.