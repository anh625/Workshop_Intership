---
title : "Networking"
date : 2026-08-30
weight : 4
chapter : false
pre : " <b> 5.4. </b> "
---

### Objective

Build the Networking layer for the Web Microservices system on AWS, including VPC creation and Security Group configuration to control traffic between the Internet, Application Load Balancer (ALB), ECS Fargate Tasks, and Amazon RDS.

## 1. Overview

In this step, the system is deployed inside a dedicated Amazon VPC using the IPv4 CIDR `10.0.0.0/16`.

The VPC is configured with:

- 2 Availability Zones.
- 2 Public Subnets.
- 2 Private Subnets.
- A NAT Gateway in 1 AZ or created later depending on the deployment approach.
- No VPC Endpoints.

The system uses three Security Groups following a layered security model:

```text
Internet
    ↓
ALB Security Group
    ↓
ECS Tasks Security Group
    ↓
RDS Security Group
```

Traffic is restricted according to the principles of **Defense in Depth** and **Least Privilege**:

- Internet → ALB: Ports `80/443`.
- ALB → ECS Tasks: Ports `3000/3001/3002`.
- ECS Tasks → RDS: Port `3306`.

## 2. Practical Implementation

Complete the following sections in order:

- **5.4.1 Create VPC**
- **5.4.2 Configure Security Groups**

## 3. Expected Results

After completing this step:

- The `project-vpc` VPC is successfully created with CIDR `10.0.0.0/16`.
- The VPC contains 2 Availability Zones, 2 Public Subnets, and 2 Private Subnets.
- The `alb-sg`, `ecs-tasks-sg`, and `rds-sg` Security Groups are created and configured.
- The ALB can receive HTTP/HTTPS traffic from the Internet.
- ECS Tasks only accept traffic from the ALB on ports `3000`, `3001`, and `3002`.
- RDS MySQL only allows connections from ECS Tasks on port `3306`.
- The Networking layer is ready for the next Amazon RDS deployment step.