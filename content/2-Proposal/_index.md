---
title: "Proposal"
date: 2026-08-24
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Web Microservices CI/CD & Auto Scaling Platform

## Automated CI/CD and Auto Scaling Web Microservices System on AWS

---

# 1. Executive Summary

**Web Microservices CI/CD & Auto Scaling Platform** is a modern cloud-native distributed application system engineered to address variable traffic spikes, ensure high availability, and automate continuous software delivery pipelines for enterprise web applications.

The project adopts a containerized microservices architecture with 3 decoupled business services: **Gateway Service** (Port 3000), **Worker Service** (Port 3001), and **Order Service** (Port 3002). The platform leverages the comprehensive AWS managed ecosystem combined with DevOps tooling: **Amazon ECS (AWS Fargate)**, **Application Load Balancer (ALB)**, **Amazon ECR**, **GitHub Actions (CI/CD Runner)**, **Amazon RDS (MySQL)**, **Amazon DynamoDB**, **AWS Secrets Manager**, and **Amazon CloudWatch / SNS**. Source code is centrally managed within a GitHub Monorepo. Upon new code commits, GitHub Actions automatically orchestrates building Docker images, pushing them to Amazon ECR, and initiating rolling update deployments without service interruption (Zero-Downtime Deployment) on the ECS Fargate cluster.

The architecture ensures dynamic elasticity via ECS Service Auto Scaling Target Tracking based on runtime metrics (CPU Utilization), delivering high fault tolerance, localized blast radius containment, and optimized cloud operating expenditures.

---

# 2. Problem Statement

## Existing Challenges

Monolithic architectures and manual server operations present critical operational bottlenecks:

- **Slow and Risky Manual Deployments:** Packaging, testing, and deploying updates manually to individual servers consumes extensive labor, introduces human configuration errors, and forces scheduled application downtime.
- **Inflexible Scalability:** Monolithic applications must scale out the entire system footprint, wasting compute resources on low-demand components while struggling to react rapidly to localized traffic surges.
- **Single Point of Failure (SPOF):** A failure inside a secondary service can cascade across the system and overload backend database instances.
- **Complex Release Cycles:** Lack of automated testing and independent release pipelines between modules causes continuous merge conflicts and extends feature delivery cycles.

## Proposed Solution

The proposed solution establishes an **Automated CI/CD and Auto Scaling Web Microservices System on AWS** utilizing serverless container orchestration structured across 7 standardized technical steps:

- **Multi-AZ Amazon VPC:** Implements an isolated network partitioned into Public Subnets (ALB, NAT Gateway) and Private Subnets (ECS Tasks, RDS) governed by tiered Security Groups.
- **Application Load Balancer (ALB):** Ingests Internet traffic on ports 80/443 and distributes requests intelligently via Path-based Routing (`/api/auth*`, `/api/products*`, `/api/orders*`) to the corresponding Target Groups.
- **Amazon ECS on AWS Fargate:** Runs containerized microservices as Serverless Containers, eliminating the overhead of underlying OS provisioning, patching, and maintenance.
- **ECS Service Auto Scaling:** Automatically monitors workload demand and adjusts container task counts dynamically using Target Tracking Scaling Policies (maintaining target CPU Utilization at 50–60%).
- **Modern CI/CD Pipeline (GitHub Actions):** Fully automates delivery using GitHub Actions Runners: authenticates to ECR, builds Docker images, pushes tags, and triggers ECS Rolling Updates (`aws ecs update-service --force-new-deployment`) upon pushes to the `main` branch.
- **Amazon RDS & AWS Secrets Manager:** Isolates database engines within Private Subnets while injecting connection credentials securely from AWS Secrets Manager into ECS Tasks at runtime.

## Expected Benefits

- **Zero-Downtime Continuous Delivery:** Reduces release turnarounds from weeks to minutes using GitHub Actions while eliminating update interruptions.
- **Elastic Scalability:** Adjusts compute capacity in near real-time during load spikes and tears down unneeded tasks when idle to maintain optimal performance.
- **High Availability & Fault Isolation:** Multi-AZ deployment ensures continuity; failures in a single microservice do not degrade adjacent platform services.
- **Infrastructure Cost Optimization:** Serverless Fargate execution, free GitHub Actions build allowances, and auto-scaling ensure expenses are incurred strictly for provisioned CPU/RAM hours.
- **Centralized Observability:** Aggregates real-time container metrics and access logs in CloudWatch Dashboards, issuing instant anomaly notifications to administrators via Amazon SNS.

---

# 3. Architecture Design

The system adheres to a multi-tier cloud-native microservices architecture on AWS integrated with GitHub Actions CI/CD.

## System Architecture

![Microservices Architecture](/images/proposal/microservices_architecture.png)

## AWS & DevOps Services Utilized

- **Networking & Load Balancing:** Amazon VPC (Multi-AZ), Internet Gateway, NAT Gateway, Application Load Balancer (ALB).
- **Compute & Containers:** Amazon ECS (AWS Fargate), Amazon Elastic Container Registry (ECR).
- **DevOps & Automation:** GitHub Repository, GitHub Actions Workflows (3 independent pipelines for 3 services).
- **Databases & Security:** Amazon RDS (MySQL), Amazon DynamoDB, AWS Secrets Manager, AWS IAM.
- **Observability & Alerting:** Amazon CloudWatch (Logs, Metrics, Dashboards, Alarms), Amazon SNS.

## Component Breakdown

### Network & Ingress Layer (Steps 2 & 5)
- **Amazon VPC:** Configured with CIDR block `10.0.0.0/16` spanning across 2 Availability Zones (`ap-southeast-1a`, `ap-southeast-1b`).
- **Public Subnet Tier:** Hosts the Internet Gateway (IGW) for public entry, a NAT Gateway providing outbound egress for Private Subnets, and the Application Load Balancer.
- **Application Load Balancer:** Operates on ports 80/443 and utilizes Path-based Routing rules:
  - `/api/auth*` $\rightarrow$ Target Group `tg-gateway` (Port 3000)
  - `/api/products*` $\rightarrow$ Target Group `tg-worker` (Port 3001)
  - `/api/orders*` $\rightarrow$ Target Group `tg-order` (Port 3002)

### Microservices Container & Auto Scaling Layer (Steps 4 & 6)
- **Amazon ECS Cluster (AWS Fargate):** Runs 3 decoupled microservices inside Private App Subnets:
  - *Gateway Service:* Handles user authentication, JWT token issuance, and routing coordination.
  - *Worker Service:* Delivers product catalog endpoints and processes business operations.
  - *Order Service:* Manages shopping carts, order persistence, and transaction statuses.
- **Amazon ECR:** 3 isolated repositories (`gateway-repo`, `worker-repo`, `order-repo`) storing immutable Docker images tagged by commit SHA and `latest`.
- **ECS Service Auto Scaling:** Employs Target Tracking Scaling Policies (maintaining target CPU utilization at 50%), configuring Min Tasks = 1, Desired Tasks = 1–2, and Max Tasks = 5 per service.

### Database & Security Layer (Steps 2 & 3)
- **Tiered Least-Privilege Security Groups:** `Internet` $\rightarrow$ `alb-sg` (Port 80/443) $\rightarrow$ `ecs-tasks-sg` (Port 3000, 3001, 3002) $\rightarrow$ `rds-sg` (Port 3306).
- **Amazon RDS MySQL:** Hosted inside an isolated DB Subnet Group residing strictly within Private Database Subnets.
- **AWS Secrets Manager:** Securely manages database credentials (`project/mysql/credentials`), injected directly into ECS Task Definitions using `ValueFrom` ARN references upon initialization.

### CI/CD DevOps & Observability Layer (Step 7)
- **GitHub Actions Workflows:** 3 workflow definitions under `.github/workflows/` (`deploy-gateway.yml`, `deploy-worker.yml`, `deploy-order.yml`) using `paths` filtering to trigger deployments exclusively for modified services.
- **Runner Execution Flow:** Authenticates to AWS via IAM Access Keys stored in GitHub Secrets, builds container images, pushes them to ECR, and executes `aws ecs update-service --force-new-deployment`.
- **Amazon CloudWatch & SNS:** Aggregates logs (`awslogs`), monitors container metrics on CloudWatch Dashboards, and triggers SNS email alerts to operations teams when CPU utilization exceeds 80%.

### Data & CI/CD Flow

Client Request

↓

Application Load Balancer _(Path matching: `/api/auth*`, `/api/products*`, `/api/orders*`)_

↓

Target Groups (IP Mode) $\rightarrow$ ECS Services (Fargate Tasks running in Private Subnets)

↓

Backend Databases _(Amazon RDS MySQL / DynamoDB in Private Subnets)_

---

*(Parallel CI/CD Flow: Git Push $\rightarrow$ GitHub Actions $\rightarrow$ Amazon ECR $\rightarrow$ ECS Force New Deployment / Rolling Update)*

---

# 4. Technical Implementation (7-Step Standardized Roadmap)

The project implementation follows 7 standardized technical steps:

### Step 1: Source Code Preparation & Containerization (Local/Repository)
- Organize the GitHub Monorepo into 3 distinct application directories: `gateway/`, `worker/`, and `order/`.
- Author standardized multi-stage `Dockerfile` definitions per service exposing target application ports (3000, 3001, 3002) and health check endpoints (`/api/auth/health`, `/api/products/health`, `/api/orders/health`).
- Verify local container builds and runtimes using Docker CLI.

### Step 2: Secure Network Infrastructure Provisioning (VPC & Security Groups)
- Provision a Custom Multi-AZ VPC (`10.0.0.0/16`) spanning 2 Availability Zones.
- Allocate 2 Public Subnets associated with an Internet Gateway and a NAT Gateway.
- Create dedicated Private Subnets for ECS container tasks and backend databases.
- Establish tiered Security Groups: `alb-sg` (allowing 80/443 from `0.0.0.0/0`), `ecs-tasks-sg` (allowing ingress strictly from `alb-sg` on ports 3000–3002), and `rds-sg` (allowing port 3306 strictly from `ecs-tasks-sg`).

### Step 3: Database Tier Deployment
- Configure a DB Subnet Group across private subnets.
- Provision an Amazon RDS MySQL instance (with Multi-AZ or read-replica readiness) secured by `rds-sg`.
- Store database credentials inside AWS Secrets Manager to eliminate hardcoded values in codebases.

### Step 4: Container Registry (Amazon ECR) & Cluster Setup (Amazon ECS Fargate)
- Create 3 Amazon ECR repositories: `gateway-repo`, `worker-repo`, and `order-repo`.
- Build and push initial baseline images (`v1` / `latest`) to ECR repositories to prime deployments.
- Initialize a Serverless Amazon ECS Cluster powered by AWS Fargate.
- Define ECS Task Definitions per service: define CPU/RAM allocations, container ports, `awslogs` drivers, and inject secrets from Secrets Manager via the IAM Execution Role.

### Step 5: Application Load Balancer & Path-based Routing Configuration
- Create 3 Target Groups (Target type: IP Mode) configured with respective health check endpoints.
- Deploy an Application Load Balancer across Public Subnets and attach `alb-sg`.
- Configure Listener Rules for Path-based Routing: forward `/api/auth*` to `tg-gateway`, `/api/products*` to `tg-worker`, and `/api/orders*` to `tg-order`.
- Instantiate ECS Services associated with their respective Target Groups running within Private Subnets.

### Step 6: ECS Service Auto Scaling Configuration
- Enable Service Auto Scaling across all 3 ECS services.
- Define scaling task thresholds: Min Tasks = 1, Desired Tasks = 1–2, and Max Tasks = 5.
- Apply Target Tracking Scaling Policies targeting `ECSServiceAverageCPUUtilization` at 50% with calibrated scale-out/scale-in cooldown intervals.

### Step 7: Automated CI/CD Pipeline (GitHub Actions) & Observability (Amazon CloudWatch)
- **IAM Credentials & GitHub Secrets:** Create an IAM CLI user assigned `AmazonEC2ContainerRegistryPowerUser` and `AmazonECS_FullAccess`, storing `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` inside GitHub Secrets.
- **GitHub Actions Workflows:** Build 3 workflow configurations under `.github/workflows/deploy-*.yml` using path filtering. On push events to `main`, the workflow logs into ECR, builds/pushes container images, and invokes `aws ecs update-service --force-new-deployment` to trigger zero-downtime rolling updates.
- **Observability Setup:** Build a consolidated CloudWatch Dashboard displaying ECS CPU/Memory utilization and ALB request counts; configure a CloudWatch Alarm triggering SNS email notifications when CPU utilization exceeds 80%.
- **Validation & Stress Testing:** Validate end-to-end CI/CD deployments, verify ALB routing responses with `curl`, and perform load testing using Apache Bench (`ab`) to trigger container scale-out events.

---

# 5. Project Roadmap

The project is structured across an 8-week curriculum:

| Week | Implementation Tasks & Milestones |
| :--- | :--- |
| **Week 1 – Cloud Foundations & IAM Governance** | Explore AWS basics; configure secure account access using IAM (MFA, Admin User/Group, Least Privilege); set up cost tracking budgets in AWS Budgets. |
| **Week 2 – Secure Network Architecture (VPC)** | Design and provision Custom Multi-AZ VPC; establish Public Subnets, Private Subnets, IGW, and NAT Gateway; construct Route Tables and tiered Security Groups (Step 2). |
| **Week 3 – Compute Runtimes & Static Storage** | Study EC2 and Amazon S3 fundamentals; validate private network communication; create an S3 bucket for asset hosting with IAM Role-based access. |
| **Week 4 – Distributed Database Layer** | Provision Amazon RDS MySQL within an isolated DB Subnet Group; explore DynamoDB; store database secrets securely in AWS Secrets Manager (Step 3). |
| **Week 5 – Load Balancing & Scaling Patterns** | Deploy Application Load Balancer in Public Subnets; create Target Groups (IP Mode); test and validate Path-based Routing rules (Step 5). |
| **Week 6 – Container Packaging & Microservices** | Standardize Dockerfiles across 3 services (Step 1); create Amazon ECR repositories; launch ECS Fargate Cluster, define Task Definitions, and deploy ECS Services (Steps 4 & 6). |
| **Week 7 – CI/CD Automation (GitHub Actions) & Observability** | Configure GitHub Secrets; implement 3 GitHub Actions workflows for automated ECR builds and ECS Rolling Updates; configure CloudWatch Dashboards and SNS Alarms (Step 7). |
| **Week 8 – Hardening, Validation & Capstone Review** | Review IAM policies; execute stress testing using Apache Bench (`ab`) to evaluate Auto Scaling; complete technical documentation, demonstration decks, and final report. |

---

# 6. Cost Estimation

## Infrastructure Cost Breakdown

Resource expenditures are minimized through AWS Free Tier allocations, pay-as-you-go serverless Fargate execution, and GitHub Actions (eliminating ongoing pipeline orchestration charges).

| Service | Cost Model | Estimated Monthly Cost |
| :--- | :--- | :--- |
| **Amazon ECS (AWS Fargate)** | 3 services for testing using baseline allocations (0.25 vCPU / 0.5 GB RAM) | ~$10.00 - $12.00 / month |
| **Application Load Balancer** | Hourly active provision and processed LCU metrics | ~$16.00 / month |
| **Amazon RDS (db.t4g.micro/db.t3.micro)** | MySQL hosting (Covered under 750-hour new account Free Tier) | ~$0.00 - $13.00 / month |
| **NAT Gateway** | 1 NAT Gateway for private egress (provisioned strictly during active testing) | ~$8.00 / month |
| **Amazon ECR & S3** | Container image storage and static files (< 5GB) | ~$0.50 / month |
| **GitHub Actions** | Hosted workflow runners (Within 2,000 monthly free tier minutes) | **$0.00 / month** (Free) |
| **Amazon CloudWatch & SNS** | Runtime logs, basic metrics, and SNS email notifications | ~$0.50 / month |
| **Total Projected Cost** | **Estimated Monthly Internship Infrastructure Budget** | **~$20.00 - $35.00 USD / month** |

### Cost Optimization Guidelines

- **AWS Budgets:** Configure automated budget threshold alerts triggering email warnings at **$20.00 / month**.
- **Flexible NAT Gateway Management:** NAT Gateways incur fixed hourly charges regardless of traffic; decommission or automate teardown of NAT Gateways and RDS outside lab windows.
- **Leverage GitHub Actions:** Utilizing GitHub Actions avoids CodeBuild build-minute expenses and sidesteps account concurrency limits (`AccountLimitExceededException`).
- **ECR Lifecycle Policies:** Configure image lifecycle rules retaining only the 2–3 most recent image tags to prevent unnecessary ECR storage accumulation.

---

# 7. Risk Management

## Identified Risks & Mitigation Strategies

- **Risk 1 – Build Failures & Account Limits on CI/CD:** New AWS accounts frequently face CodeBuild service quota restrictions or unexpected pipeline orchestration fees.
  - _Mitigation:_ Migrate to GitHub Actions hosted runners, which operate independently of AWS build quotas without additional infrastructure cost.
- **Risk 2 – Rolling Deployment Stalls Caused by Crashing Tasks:** A container failure during task startup fails ALB health checks, causing ECS deployments to hang.
  - _Mitigation:_ Verify database connection secrets in Secrets Manager; inspect `Stopped reason` logs in CloudWatch Logs; configure an adequate Health Check Grace Period (60–120 seconds).
- **Risk 3 – Database Connectivity Drops via Security Group Misconfigurations:** Microservices in Private Subnets are denied connections to RDS MySQL.
  - _Mitigation:_ Use security group cross-referencing (inbound rules on `rds-sg` strictly permit traffic from `ecs-tasks-sg` on port 3306 rather than hardcoded CIDRs).
- **Risk 4 – ALB Ingress Path Mismatches:** Incoming request paths fail to match listener rule patterns, yielding HTTP 404 or 502 responses.
  - _Mitigation:_ Independently test each Target Group endpoint with `curl` or Postman prior to activating composite routing; ensure route prefixes (`/api/auth/*`, `/api/products/*`, `/api/orders/*`) are standardized in code.

---

# 8. Expected Outcomes

## Technical Deliverables

- Production deployment of a 3-tier microservices application (`Gateway`, `Worker`, `Order`) running on serverless Amazon ECS Fargate.
- Intelligent, secure request routing managed by an Application Load Balancer via Path-based Routing.
- Automated horizontal elasticity via ECS Service Auto Scaling dynamically adjusting tasks based on runtime CPU utilization.
- A fully automated CI/CD pipeline powered by GitHub Actions: code pushed to `main` is packaged into Docker images, pushed to ECR, and deployed with zero downtime.
- Relational database (RDS MySQL) fully secured inside Private Subnets with credentials managed via AWS Secrets Manager.
- Consolidated CloudWatch operational dashboards accompanied by real-time SNS email notifications under high utilization.

## Practical Value

- Demonstrates practical engineering competence across modern **Cloud Architecture** and **DevOps** methodologies.
- Eliminates manual deployment steps, accelerating feature release velocities.
- Validates the technical requirements of the AWS internship curriculum: identity management, VPC isolation, containerized microservices, CI/CD automation, and cloud financial governance.