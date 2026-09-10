---
title : "Configure Security Groups"
date : 2026-08-30
weight : 2
chapter : false
pre : " <b> 5.4.2. </b> "
---

## 1. Preparation

Open the **AWS Management Console**, search for and access the **VPC** service.

From the left navigation pane, select:

**Security → Security groups**

Make sure the correct AWS Region is selected:

```text
ap-southeast-1 (Singapore)
```

The system uses three Security Groups in the following order:

```text
alb-sg → ecs-tasks-sg → rds-sg
```

This order should be maintained because `ecs-tasks-sg` uses `alb-sg` as the source of its Inbound Rules, while `rds-sg` uses `ecs-tasks-sg` as its source.

---

## 2. Create Security Group for ALB

The `alb-sg` Security Group protects the **Application Load Balancer**, which acts as the public entry point of the system and receives traffic from the Internet.

### 2.1. Basic Details

Click **Create security group** and configure:

| Parameter | Value |
|---|---|
| Security group name | `alb-sg` |
| Description | `Security group for Application Load Balancer` |
| VPC | `project-vpc` |

### 2.2. Inbound Rules

Add two Inbound Rules:

| Type | Port | Source | Description |
|---|---:|---|---|
| HTTP | `80` | `0.0.0.0/0` | Allow HTTP from internet |
| HTTPS | `443` | `0.0.0.0/0` | Allow HTTPS from internet |

### 2.3. Outbound Rules

Keep the default configuration:

```text
All traffic → 0.0.0.0/0
```

Click **Create security group**.

Save the Security Group ID:

```text
sg-xxxxxx
```


![Create Secret](/images/5-Workshop/5.4-Networking/sg-alb.png)

---

## 3. Create Security Group for ECS Tasks

The `ecs-tasks-sg` Security Group protects the **ECS Fargate Tasks** running inside the Private Subnets.

It only allows traffic from the ALB to the three microservices:

- Gateway: port `3000`.
- Worker: port `3001`.
- Order: port `3002`.

### 3.1. Basic Details

Click **Create security group** and configure:

| Parameter | Value |
|---|---|
| Security group name | `ecs-tasks-sg` |
| Description | `Security group for ECS Fargate microservices tasks` |
| VPC | `project-vpc` |

### 3.2. Inbound Rules

Add three Inbound Rules:

| Service | Type | Port | Source | Description |
|---|---|---:|---|---|
| Gateway | Custom TCP | `3000` | `alb-sg` | Allow traffic from ALB to Gateway |
| Worker | Custom TCP | `3001` | `alb-sg` | Allow traffic from ALB to Worker |
| Order | Custom TCP | `3002` | `alb-sg` | Allow traffic from ALB to Order |

For **Source**, select **Custom** and use the `alb-sg` Security Group.

Do not use `0.0.0.0/0` for these rules because ECS Tasks should only receive traffic from the ALB.

### 3.3. Outbound Rules

Keep the default configuration:

```text
All traffic → 0.0.0.0/0
```

This allows ECS Tasks to establish the required outbound connections, such as pulling container images or calling external APIs.

Click **Create security group**.

Save the Security Group ID:

```text
sg-yyyyyy
```

![Create Secret](/images/5-Workshop/5.4-Networking/sg-ecs.png)

---

## 4. Create Security Group for RDS

The `rds-sg` Security Group protects the database and only allows ECS Tasks to connect to the RDS MySQL instance.

### 4.1. Basic Details

Click **Create security group** and configure:

| Parameter | Value |
|---|---|
| Security group name | `rds-sg` |
| Description | `Security group for RDS database instance` |
| VPC | `project-vpc` |

### 4.2. Inbound Rules

For Amazon RDS MySQL, add the following rule:

| Type | Port | Source | Description |
|---|---:|---|---|
| MySQL/Aurora | `3306` | `ecs-tasks-sg` | Allow MySQL access only from ECS tasks |

For **Source**, select **Custom** and use:

```text
ecs-tasks-sg
```

This ensures that the database does not accept direct connections from the Internet.

### 4.3. Outbound Rules

Keep the default configuration.

Click **Create security group**.

![Create Secret](/images/5-Workshop/5.4-Networking/sg-rds.png)

---

## 5. Verify Security Group Configuration

After creating the three Security Groups, verify the configuration:

| Security Group | Inbound | Source | Outbound |
|---|---|---|---|
| `alb-sg` | HTTP `80`, HTTPS `443` | `0.0.0.0/0` | All Traffic |
| `ecs-tasks-sg` | TCP `3000`, `3001`, `3002` | `alb-sg` | All Traffic |
| `rds-sg` | MySQL `3306` | `ecs-tasks-sg` | All Traffic |

The final traffic flow is:

```text
Internet
    |
    | 80 / 443
    v
alb-sg
    |
    | 3000 / 3001 / 3002
    v
ecs-tasks-sg
    |
    | 3306
    v
rds-sg
```

The following traffic paths should not be configured:

```text
Internet → ECS Tasks
Internet → RDS
ALB → RDS
```

---

## 6. Expected Results

After completing this section:

- `alb-sg` is created in `project-vpc`.
- `ecs-tasks-sg` is created in `project-vpc`.
- `rds-sg` is created in `project-vpc`.
- The ALB accepts HTTP/HTTPS traffic from the Internet on ports `80/443`.
- ECS Tasks only accept traffic from `alb-sg` on ports `3000`, `3001`, and `3002`.
- RDS MySQL only accepts traffic from `ecs-tasks-sg` on port `3306`.
- Direct Internet access to ECS Tasks or RDS is not allowed.
- The Security Group configuration is complete and ready for the subsequent ECS and RDS deployment steps.