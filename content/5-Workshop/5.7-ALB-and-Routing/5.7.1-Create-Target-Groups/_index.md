---
title : "Create Target Groups"
date : 2026-09-01
weight : 1
chapter : false
pre : " <b> 5.7.1. </b> "
---

## 1. Overview

In this step, create three **Target Groups** so that the ALB can route traffic to the three microservices running on Amazon ECS Fargate.

Because ECS Fargate uses the `awsvpc` network mode, the Target Type must be configured as **IP addresses** instead of **Instances**.

The three Target Groups correspond to:

| Target Group | Service | Protocol | Port | Health Check |
|---|---|---|---:|---|
| `tg-gateway` | Gateway | HTTP | `3000` | `/api/auth/health` |
| `tg-worker` | Worker | HTTP | `3001` | `/api/products/health` |
| `tg-order` | Order | HTTP | `3002` | `/api/orders/health` |

Do not manually register IP addresses at this stage. After the ECS Services are created and the Tasks are running, ECS will automatically register the Task IP addresses in the corresponding Target Groups.

---

## 2. Create the Gateway Target Group

Go to:

**AWS Console → EC2 → Load Balancing → Target Groups → Create target group**

### 2.1. Basic configuration

Configure:

- **Choose a target type:** `IP addresses`
- **Target group name:** `tg-gateway`
- **Protocol:** `HTTP`
- **Port:** `3000`
- **IP address type:** `IPv4`
- **VPC:** `project-vpc`

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg1.png)

### 2.2. Health checks

Configure:

- **Health check protocol:** `HTTP`
- **Health check path:** `/api/auth/health`

The remaining Health Check settings can be left at their default values.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg2.png)

### 2.3. Register targets

At the **Register targets** step:

- Do not enter an IP address.
- Do not manually register any target.
- Click **Next** or **Create target group**, depending on the AWS Console interface.

After the ECS Service is created, the Gateway Task will automatically be registered in `tg-gateway`.

---

## 3. Create the Worker Target Group

Repeat:

**EC2 → Load Balancing → Target Groups → Create target group**

Configure:

- **Choose a target type:** `IP addresses`
- **Target group name:** `tg-worker`
- **Protocol:** `HTTP`
- **Port:** `3001`
- **IP address type:** `IPv4`
- **VPC:** `project-vpc`

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg3.png)

### Health Check

- **Health check protocol:** `HTTP`
- **Health check path:** `/api/products/health`

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg4.png)

Do not manually register any IP address at the **Register targets** step.

Click **Create target group**.

---

## 4. Create the Order Target Group

Repeat:

**EC2 → Load Balancing → Target Groups → Create target group**

Configure:

- **Choose a target type:** `IP addresses`
- **Target group name:** `tg-order`
- **Protocol:** `HTTP`
- **Port:** `3002`
- **IP address type:** `IPv4`
- **VPC:** `project-vpc`

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg5.png)

### Health Check

- **Health check protocol:** `HTTP`
- **Health check path:** `/api/orders/health`

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg6.png)

Do not manually register any IP address at the **Register targets** step.

Click **Create target group**.

---

## 5. Verify the Target Groups

After creating all three Target Groups, go to:

**EC2 → Load Balancing → Target Groups**

Verify that the following Target Groups exist:

| Target Group | Port | Target Type | Health Check |
|---|---:|---|---|
| `tg-gateway` | `3000` | IP | `/api/auth/health` |
| `tg-worker` | `3001` | IP | `/api/products/health` |
| `tg-order` | `3002` | IP | `/api/orders/health` |

At this stage, the **Targets** section may be empty or may not show any `Healthy` targets yet. This is normal because the ECS Services have not been created.

After completing **5.7.4 Create ECS Services**, the ECS Tasks will be automatically registered in the Target Groups.

---

## 6. Traffic Flow

After completing the entire Step 5, traffic will follow this architecture:

```text
Internet
   |
   v
Application Load Balancer
project-alb : 80
   |
   +---- /api/auth* ------> tg-gateway ------> Gateway : 3000
   |
   +---- /api/products* --> tg-worker  ------> Worker  : 3001
   |
   +---- /api/orders* ----> tg-order   ------> Order   : 3002
```

The ECS Tasks run inside **Private Subnets**, and the Target Groups use the IP addresses of the Tasks.

---

## 7. Expected Results

After completing this step:

- `tg-gateway` has been created successfully.
- `tg-worker` has been created successfully.
- `tg-order` has been created successfully.
- All three Target Groups use the **IP addresses** Target Type.
- Gateway uses port `3000`.
- Worker uses port `3001`.
- Order uses port `3002`.
- The Health Check endpoint for each service is configured correctly.
- No IP addresses have been manually registered.
- The Target Groups are ready to be associated with the ALB and ECS Services in the following steps.