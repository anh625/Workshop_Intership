---
title: "Blog 1: Designing Secure Multi-Tier VPC Infrastructure and Optimizing NAT Gateway Costs on AWS"
date: 2026-08-24
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

Designing a robust Virtual Private Cloud (Amazon VPC) is the cornerstone of building secure, highly available, and enterprise-grade Cloud-Native architectures. For modern microservices running on serverless containers (Amazon ECS Fargate), a poorly planned network layout can introduce critical security risks or trigger unexpected billing surges caused by unmonitored NAT Gateway usage.

This article details the foundational design principles, step-by-step configuration workflows, and cost-control strategies applied when deploying a production-ready Multi-AZ Custom VPC on AWS.

---

### 1. Architectural Requirements and Multi-AZ Design Principles

To host containerized microservices managed by Application Load Balancers (ALB) and connected to backend relational databases (Amazon RDS MySQL), the underlying networking layer must comply with core AWS Well-Architected standards:

* **Multi-AZ High Availability:** Network resources must span across at least two physically separated Availability Zones (specifically `ap-southeast-1a` and `ap-southeast-1b`) to ensure automatic fault tolerance against datacenter outages.
* **Application Load Balancer Constraints:** An ALB strictly requires associations with at least two Public Subnets located in different AZs for redundant DNS resolution and round-robin traffic routing.
* **Zero-Trust Private Workload Isolation:** Backend compute workloads (ECS Tasks) and database instances (Amazon RDS MySQL) must reside exclusively inside Private Subnets with public IP assignment disabled (`Auto-assign public IP: DISABLED`).
* **One-Way Egress Internet Connectivity:** Private containers require outbound internet connectivity to pull base images from Amazon ECR and install application packages, while strictly blocking all unsolicited inbound connections from the public web.

---

### 2. Network Planning and Subnet Partitioning

The VPC is allocated a primary IPv4 CIDR block of `10.0.0.0/16` (65,536 private IP addresses), cleanly partitioned into four dedicated subnets across two AZs:

| Subnet Identifier | Availability Zone | CIDR Block | Architectural Role | Hosted Resources & Components |
| :--- | :--- | :--- | :--- | :--- |
| **Public-Subnet-1** | `ap-southeast-1a` | `10.0.1.0/24` | Primary Ingress Gateway | Internet Gateway route, ALB Node 1, NAT Gateway & Elastic IP |
| **Public-Subnet-2** | `ap-southeast-1b` | `10.0.2.0/24` | Secondary Ingress Gateway | Internet Gateway route, ALB Node 2 (Multi-AZ failover target) |
| **Private-Subnet-1** | `ap-southeast-1a` | `10.0.11.0/24` | Primary Isolated Workload Tier | ECS Tasks (Gateway, Worker, Order), Primary RDS MySQL Instance |
| **Private-Subnet-2** | `ap-southeast-1b` | `10.0.12.0/24` | Standby Isolated Workload Tier | ECS Auto-scaled Tasks, DB Subnet Group failover target |

#### Route Table Routing Policies
* **Public Route Table:** Associated with Public Subnet 1 and Public Subnet 2, configured with the default rule `0.0.0.0/0 -> project-igw`.
* **Private Route Table:** Associated with Private Subnet 1 and Private Subnet 2, configured with the outbound rule `0.0.0.0/0 -> project-nat-public1-ap-southeast-1a`.

---

### 3. Layered Defense: Security Groups Chaining (Least Privilege)

To prevent lateral threat progression, the architecture implements Defense in Depth by referencing security groups dynamically rather than whitelisting broad IP subnets:

**Internet (0.0.0.0/0) ──[Port 80/443]──> alb-sg ──[Port 3000, 3001, 3002]──> ecs-tasks-sg ──[Port 3306]──> rds-sg**

#### Layer-by-Layer Security Specifications:
1. **Edge Ingress Layer (alb-sg):**
   * Stationed in the Public Subnets to receive public web traffic.
   * Inbound Rules: Allow HTTP (Port 80) and HTTPS (Port 443) from `0.0.0.0/0`.
   * Outbound Rules: Default allow all traffic.
2. **Container Application Layer (ecs-tasks-sg):**
   * Shields container workloads in Private Subnets, denying all direct connections from the internet.
   * Inbound Rules: Authorize custom TCP ports 3000 (Gateway), 3001 (Worker), and 3002 (Order) sourced exclusively from `alb-sg`.
   * Outbound Rules: Default allow all traffic through the NAT Gateway for ECR pulls and outbound API integration.
3. **Data Persistence Layer (rds-sg):**
   * Isolated within the DB Subnet Group.
   * Inbound Rules: Authorize MySQL TCP port 3306 restricted strictly to traffic originating from `ecs-tasks-sg`.
   * Outbound Rules: Default configurations.

---

### 4. The NAT Gateway Dilemma: Production HA vs. Lab Cost Optimization

A Managed NAT Gateway provides reliable throughput and zero administration overhead, yet its baseline pricing makes it one of the leading drivers of unexpected cloud costs during student internships and sandbox evaluations.

#### Pricing Model Mechanics
* **Fixed Hourly Surcharge:** Approximately `$0.045/hour` per NAT Gateway ($\approx \$32.40\text{/month}$), billed continuously as long as the resource remains provisioned.
* **Data Processing Fee:** Charged at approximately `$0.045/GB` for all outbound traffic flowing through the gateway.
* **Unattached Elastic IP Penalty:** Allocated Elastic IPs must be associated with an active NAT Gateway. Releasing the NAT Gateway without releasing its Elastic IP results in idle IP address penalties.

#### Strategy Evaluation:
* **Enterprise Production Environments (Full High-Availability):** Deploy **2 NAT Gateways** across both Public Subnets (*1 per AZ* setting). If an outage impacts `AZ-a`, workloads in `AZ-b` maintain uninterrupted outbound internet egress.
* **Internship and Lab Workloads (Cost-Optimized):** Provision only **1 NAT Gateway** situated inside `Public-Subnet-1` (*In 1 AZ* setting). Both private subnets route outbound traffic through this single gateway. Delete the NAT Gateway and release the Elastic IP immediately after testing to eliminate passive spend.

---

### 5. Deployment Guide and Safe Decommissioning Workflow

#### Rapid Deployment via VPC Wizard ("VPC and more")
1. Open the AWS Management Console > **VPC** > Click **Create VPC** > Select **VPC and more**.
2. Set configuration parameters: `Name tag auto-generation`: `project-vpc`; `IPv4 CIDR block`: `10.0.0.0/16`.
3. Specify topology: Select **2 Availability Zones**, **2 Public subnets**, and **2 Private subnets**.
4. Set routing settings: Choose **In 1 AZ** under `NAT gateways` and set `VPC Endpoints` to **None**.
5. Verify that **Enable DNS hostnames** and **Enable DNS resolution** remain active to ensure internal DNS resolution for AWS services.
6. Click **Create VPC** to automatically orchestrate all VPC infrastructure components.

#### Clean-Up Protocol (Preventing Association Lockouts)
To avoid detachment conflicts (`Cannot be released with association IDs`), teardown must follow a strict reverse dependency order:
1. **Delete NAT Gateway:** Navigate to `NAT gateways` > Select `project-nat-...` > Click **Actions** > **Delete NAT gateway**, then wait until status updates to *Deleted*.
2. **Release Elastic IP:** Open `Elastic IPs` > Select the EIP previously bound to the NAT Gateway > Click **Actions** > **Release Elastic IP addresses**.
3. **Delete VPC:** Navigate to `Your VPCs` > Select `project-vpc` > Click **Actions** > **Delete VPC** (all linked subnets, route tables, and gateways are purged safely).