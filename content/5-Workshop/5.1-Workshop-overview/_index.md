---
title : "Workshop Overview"
date : 2026-08-30
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

### Objectives

This workshop guides you through the end-to-end implementation of a **Microservices Web Platform with CI/CD and Auto Scaling** on AWS, leveraging Cloud-Native architectural principles, AWS Managed Services, serverless container orchestration, and automated DevOps CI/CD pipelines powered by GitHub Actions. Upon completion, you will be able to deploy a production-ready microservices system featuring dynamic load-based auto-scaling, multi-tier zero-trust security, high availability, and zero-downtime rolling updates.

---

## 1. Problem Statement and Proposed Solution

Modern web platforms face frequent traffic volatility alongside stringent demands for continuous operational availability. Traditional monolithic architectures introduce severe constraints in localized scalability, present critical single points of failure (SPOF), and enforce cumbersome manual deployment cycles that mandate service downtime.

To address these challenges, this workshop implements a decoupled, cloud-native microservices architecture on AWS. The application is divided into three independent services: **Gateway Service** (ingress and authentication), **Worker Service** (catalog and business logic), and **Order Service** (transaction and checkout workflows). Each service is containerized with **Docker** and executed as serverless containers on **Amazon ECS (AWS Fargate)**.

The networking layer is isolated within a Multi-AZ **Amazon VPC** governed by layered least-privilege Security Groups. An **Application Load Balancer (ALB)** manages external traffic ingress using Path-based Routing rules. The system automatically accommodates traffic spikes using **ECS Service Auto Scaling** based on real-time CPU utilization metrics.

Relational data is stored securely in an **Amazon RDS (MySQL)** instance situated in isolated Private Subnets, while database credentials are dynamically injected at runtime via **AWS Secrets Manager**. Continuous Integration and Continuous Deployment (CI/CD) pipelines are fully automated using **GitHub Actions**, building Docker images, publishing them to **Amazon ECR**, and executing zero-downtime rolling update deployments on ECS. Comprehensive system observability is achieved through **Amazon CloudWatch** metrics, logs, and dashboards, combined with incident notifications via **Amazon SNS**.

---

## 2. System Architecture

The architecture comprises the following key components:

- External Clients / Web Users
- Isolated Network Infrastructure (Multi-AZ Custom VPC, Public/Private Subnets, Internet Gateway, NAT Gateway)
- Traffic Ingress & Routing (Application Load Balancer with Path-based Routing)
- Containerized Microservices Layer (Amazon ECS Fargate Cluster: Gateway, Worker, Order Tasks)
- Dynamic Auto Scaling (ECS Service Target Tracking Scaling Policies)
- Data Persistence & Security (Amazon RDS MySQL, AWS Secrets Manager)
- Container Registries (Amazon Elastic Container Registry - ECR)
- Continuous Delivery Automation (GitHub Repository & GitHub Actions Workflows)
- Centralized Observability (Amazon CloudWatch Logs/Metrics/Alarms & Amazon SNS)

**Figure 1 – Architecture of the Microservices Web Platform with CI/CD and Auto Scaling on AWS**

![System Architecture](/images/5-Workshop/5.1-Workshop-overview/microservices_architecture.png)

---

## 3. End-to-End System Workflow

The primary operational flow of the system proceeds through the following stages:

1. Users initiate HTTP (Port 80) or HTTPS (Port 443) requests to the **Application Load Balancer (ALB)** DNS endpoint via the **Internet Gateway**.

2. The ALB in the Public Subnets inspects request URI paths (Path-based Routing) and routes traffic accordingly:
   - Requests matching `/api/auth*` are routed to the **Gateway Service** Target Group (Port 3000).
   - Requests matching `/api/products*` are routed to the **Worker Service** Target Group (Port 3001).
   - Requests matching `/api/orders*` are routed to the **Order Service** Target Group (Port 3002).

3. Containerized microservices running on **Amazon ECS Fargate** inside Private Subnets receive requests forwarded from the ALB through the `ecs-tasks-sg` security group.

4. When processing persistent transactions, the Worker and Order services connect to the private **Amazon RDS MySQL** database on port 3306. The `rds-sg` security group strictly authorizes inbound requests originating exclusively from `ecs-tasks-sg`.

5. Sensitive credentials such as database passwords are retrieved securely from **AWS Secrets Manager** and injected into container runtime environments upon task startup.

6. Outbound internet connectivity for private containers (e.g., fetching dependencies or contacting external APIs) is routed securely through a **NAT Gateway** provisioned in the Public Subnet.

7. Application stdout/stderr logs (`awslogs`) and runtime performance metrics (CPU, Memory, Request Count) are streamed to **Amazon CloudWatch**. If CPU utilization exceeds predefined operational thresholds, **CloudWatch Alarms** publish alerts to an **Amazon SNS** topic, triggering email notifications to system administrators.

8. When workload demand drives CPU utilization above 50%, **ECS Service Auto Scaling** automatically provisions additional container tasks to distribute the load, scaling in seamlessly once traffic normalizes.

9. Upon code push events to the GitHub repository, automated **GitHub Actions** workflows authenticate with AWS, build updated Docker images, push tagged artifacts to **Amazon ECR**, and issue rolling update deployment commands to **Amazon ECS** with zero service interruption.

---

## 4. AWS Services and Tools Utilized

The workshop utilizes the following AWS services and DevOps tooling:

### Networking & Ingress

- Amazon VPC (Multi-AZ)
- Public Subnets & Private Subnets
- Internet Gateway (IGW)
- NAT Gateway & Elastic IP (EIP)
- Security Groups (alb-sg, ecs-tasks-sg, rds-sg)

### Compute & Load Balancing

- Amazon Elastic Container Service (Amazon ECS on AWS Fargate)
- Application Load Balancer (ALB)
- Application Auto Scaling (ECS Service Target Tracking)

### Data Persistence & Storage

- Amazon Relational Database Service (Amazon RDS for MySQL)
- Amazon S3 (Static Assets & Documentation)

### Containerization & Registry

- Docker
- Amazon Elastic Container Registry (Amazon ECR)

### Security & Identity

- AWS Identity and Access Management (AWS IAM)
- AWS Secrets Manager

### DevOps & CI/CD Automation

- GitHub Repository
- GitHub Actions (CI/CD Runner, Workflows)
- AWS CLI

### Monitoring & Operations

- Amazon CloudWatch (Logs, Metrics, Dashboard, Alarms)
- Amazon Simple Notification Service (Amazon SNS)

---

## 5. Expected Learning Outcomes

Upon completing this workshop, you will be able to:

- Containerize and standardize multi-tier Node.js microservices into production-grade Docker containers.
- Architect and provision a secure Multi-AZ network topology using Amazon VPC with strict Public/Private subnet separation.
- Deploy and configure an isolated relational database tier using Amazon RDS MySQL.
- Securely manage and inject application secrets at runtime using AWS Secrets Manager.
- Host container images in private Amazon ECR repositories and orchestrate serverless workloads on Amazon ECS Fargate.
- Configure an Application Load Balancer with Path-based Routing rules, target groups, and self-healing health check probes.
- Implement metric-driven ECS Service Auto Scaling policies to handle fluctuating workloads autonomously.
- Build automated CI/CD deployment pipelines using GitHub Actions to achieve zero-downtime rolling updates.
- Establish centralized observability dashboards with Amazon CloudWatch and configure automated incident alerting via Amazon SNS.
- Perform load and stress testing on microservices and execute orderly cloud resource teardowns to optimize costs.