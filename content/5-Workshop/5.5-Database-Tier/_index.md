---
title : "Database Tier"
date : 2026-08-30
weight : 5
chapter : false
pre : " <b> 5.5. </b> "
---

### Objective

Create the database tier for the Microservices system using Amazon RDS MySQL, deploy the database inside Private Subnets, and secure database credentials using AWS Secrets Manager.

---

## 1. Overview

In this step, the database tier is deployed using **Amazon RDS for MySQL** inside the **Private Subnets** of `project-vpc`.

The database is configured with **Public Access: No** to prevent direct Internet access and uses `rds-sg` to allow MySQL connections only from the ECS Tasks.

In addition, database credentials are securely stored in **AWS Secrets Manager** instead of being hardcoded in the source code or Docker Images.

Microservices that require database access, such as the **Worker Service** and **Order Service**, will use Environment Variables to connect to the RDS MySQL instance.

---

## 2. Practical Implementation

Complete the following sections in order:

- **5.5.1 Configure DB Subnet Group**
- **5.5.2 Create Amazon RDS MySQL**
- **5.5.3 Configure AWS Secrets Manager**

---

## 3. Expected Results

After completing this step, the system will have:

- A DB Subnet Group using two Private Subnets across two Availability Zones.
- An Amazon RDS MySQL instance deployed inside `project-vpc`.
- RDS using `rds-sg` and allowing MySQL connections on port `3306` only from `ecs-tasks-sg`.
- RDS configured with **Public Access: No**, preventing direct Internet access to the database.
- The `microservices_db` database initialized for the system.
- RDS credentials securely stored in AWS Secrets Manager.
- The Secret ARN saved for use in the ECS Task Definition in subsequent steps.
- The database tier ready for Amazon ECR and Amazon ECS Fargate deployment.