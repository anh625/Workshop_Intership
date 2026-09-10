---
title: "Blog 2: Deploying Resilient Web Microservices Architecture with Amazon ECS Fargate and ALB"
date: 2026-08-25
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

As modern web applications outgrow the architectural boundaries of monolithic systems, migrating to decoupled microservices becomes essential to minimize blast radiuses, shorten software delivery cadences, and scale services independently. However, provisioning and maintaining traditional EC2 virtual machines for individual container workloads introduces operational complexity, ongoing operating system patching, and resource underutilization during idle intervals.

This article explores an enterprise-ready implementation of a 3-tier microservices system built on AWS Serverless Containers using Amazon Elastic Container Service (Amazon ECS Fargate), integrated with an Application Load Balancer (ALB) for path-based traffic routing and metric-driven Auto Scaling.

---

### 1. Decoupled 3-Tier Microservices Architecture

The platform adopts a decoupled Monorepo service design where business operations are segregated across dedicated application containers communicating over an isolated virtual network:

* **Gateway Service (Ingress & Authentication):** Listens on internal container port TCP 3000. Serves as the primary public entry point, coordinates incoming traffic, verifies user authentication tokens, and provides an active health check probe at `/api/auth/health`.
* **Worker Service (Product Catalog Business Logic):** Listens on internal container port TCP 3001. Processes catalog operations and product queries, interacts directly with the private MySQL database, and exposes a health check probe at `/api/products/health`.
* **Order Service (Transaction & Order Processing):** Listens on internal container port TCP 3002. Handles checkout workflows, updates order states in the persistence tier, and provides a health check probe at `/api/orders/health`.

---

### 2. Container Optimization and Image Management on Amazon ECR

To minimize cold-start container provisioning latency on AWS Fargate and harden runtime environments, each service is packaged using production-grade container specifications:

* **Lightweight Base Runtimes:** Utilizing slim images such as `node:22-slim` or `node:18-alpine` reduces overall artifact footprints from nearly 1GB down to under 150MB, significantly accelerating container startup times.
* **Production Dependency Isolation:** Incorporating `npm install --production` drops unnecessary developer utilities and testing frameworks from final container layers.
* **Artifact Hosting in Amazon ECR:** Dedicated private repositories (`gateway-repo`, `worker-repo`, `order-repo`) manage immutable build versions. Pushed artifacts are simultaneously tagged with their specific Git commit SHA for auditability and the `latest` pointer for continuous testing.

---

### 3. Serverless Amazon ECS Fargate Cluster & IAM Hardening

Unlike legacy EC2 infrastructure, AWS Fargate executes containers within a fully managed serverless runtime environment, abstracting host instances, storage management, and OS-level maintenance.

#### Least Privilege IAM Architecture
Each Fargate Task utilizes a scoped IAM Task Execution Role (`ecsTaskExecutionRole-custom`):
* Standard access via `AmazonECSTaskExecutionRolePolicy` enables container agents to pull images from Amazon ECR and push application output to Amazon CloudWatch Logs.
* Dedicated inline IAM permissions authorize `secretsmanager:GetSecretValue`. This pattern allows the ECS agent to inject database connection strings into container environments dynamically at task runtime using `ValueFrom` ARN references, completely eliminating plain-text credentials in application code.

#### Task Definitions Configuration
All three microservices are allocated baseline, cost-efficient resource footprints: 0.25 vCPU and 0.5 GB memory per container task, paired with `awslogs` drivers for centralized log collection in CloudWatch.

---

### 4. Traffic Orchestration via ALB Path-Based Routing

To expose all underlying microservices through a unified public DNS endpoint without leaking internal application ports to the web, the Application Load Balancer is configured with intelligent request routing:

#### Technical Prerequisite for Fargate: IP Target Type
Because tasks deployed on AWS Fargate operate under the `awsvpc` networking mode, each task receives an elastic network interface (ENI) with its own dedicated Private IP address within the subnet. Consequently, Target Groups mapped to ECS Fargate services must strictly declare their Target Type as **IP addresses** (rather than Instances).

#### Routing and Health Check Specification Matrix:

| Microservice Workload | Target Group | Target Port | Health Check Endpoint | ALB Path Routing Rule |
| :--- | :--- | :--- | :--- | :--- |
| **Gateway Service** | `tg-gateway` | TCP 3000 | `/api/auth/health` | Default Catch-All Rule & Path `/api/auth*` |
| **Worker Service** | `tg-worker` | TCP 3001 | `/api/products/health` | Forward to target upon Path match `/api/products*` (Priority 10) |
| **Order Service** | `tg-order` | TCP 3002 | `/api/orders/health` | Forward to target upon Path match `/api/orders*` (Priority 20) |

All backend services share a single external ALB Listener bound to port 80 (HTTP) or 443 (HTTPS). The load balancer evaluates incoming request paths dynamically and routes packets to the designated Target Group, keeping private container ports 3000, 3001, and 3002 completely shielded from direct public internet ingress.

---

### 5. Self-Healing Resilience and Horizontal Auto Scaling

System availability and elasticity under variable traffic are sustained through automated continuous probes and metric-driven scaling policies:

* **Automated Self-Healing:** The ALB executes routine HTTP health checks against container endpoints. Should a container become unresponsive or throw application errors, the ALB instantly deregisters its IP address from the routing pool, while the ECS Service automatically provisions a replacement container task in an available Private Subnet.
* **Target Tracking Scaling Policies:** Each ECS Service is governed by an automated scaling policy targeting `ECSServiceAverageCPUUtilization` at 50% to 60%:
  * Capacity Boundaries: Minimum capacity of 1 task, baseline desired capacity of 1 to 2 tasks, and a safety ceiling of 5 tasks to prevent runaway costs.
  * Cooldown Management: A 60-second cooldown period is enforced for both scale-out and scale-in activities. This buffer ensures newly launched tasks fully initialize before additional capacity assessments take place, preventing rapid scaling oscillations (flapping).

---

### 6. Deployment Validation and Load Verification

Upon completing the infrastructure configuration, the architecture was validated through standard verification procedures:
1. **Target Group Health Check Verification:** Monitored within the EC2 Console, all three target groups reported a healthy registered state of `Healthy (1/1)`.
2. **End-to-End Routing Execution:** Executed HTTP requests against the ALB DNS endpoint across `/api/auth/health`, `/api/products/health`, and `/api/orders/health`, receiving valid HTTP 200 OK responses with corresponding payload content.
3. **Stress Testing and Auto-Scale Activation:** Ran synthetic load tests using Apache Bench (`ab`) delivering 10,000 concurrent requests against the gateway endpoint. CloudWatch recorded a sharp rise in CPU utilization past the 50% target threshold, causing ECS Service Auto Scaling to automatically spin up additional tasks from 1 to 3 to accommodate incoming requests with zero service degradation.