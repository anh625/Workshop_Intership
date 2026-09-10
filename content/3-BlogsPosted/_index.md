---
title: "Blogs Posted"
date: 2026-08-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

During the 8-week internship, I completed and published 3 technical blog posts on the [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj) community. These articles synthesize core theoretical knowledge and hands-on operational experience gained while building secure cloud network architectures, deploying serverless containerized microservices, and automating CI/CD pipelines on AWS:

---

### Technical Blog Posts List:

#### [1. Blog Post 1: Designing Secure Multi-Tier VPC Infrastructure and Optimizing NAT Gateway Costs on AWS](3.1-Blog1/)
* **Topic:** AWS Networking & Security (Amazon VPC, Subnets, Internet Gateway, NAT Gateway, Security Groups & NACLs)
* **Summary of Content:**
  - Comprehensive guide on architecting a standardized Multi-AZ Custom VPC featuring 2 Public Subnets and isolated Private Subnets for application and database workloads.
  - In-depth comparison and collaborative implementation of Security Groups (Stateful) and Network Access Control Lists (NACLs - Stateless) following the Principle of Least Privilege.
  - Practical cost-optimization techniques: Best practices for managing, provisioning, and dynamically tearing down NAT Gateways during hands-on labs to prevent unexpected personal billing spikes.

---

#### [2. Blog Post 2: Deploying Resilient Web Microservices Architecture with Amazon ECS Fargate and ALB](3.2-Blog2/)
* **Topic:** Containers & High Availability (Docker, Amazon ECR, Amazon ECS Fargate, Application Load Balancer)
* **Summary of Content:**
  - Standardized Docker multi-stage build workflows for containerizing 3 independent microservices (Gateway Service, Worker Service, Order Service).
  - Storing container artifacts on Amazon ECR and launching an Amazon ECS Cluster powered by AWS Fargate (Serverless compute engine without underlying EC2 server management).
  - Configuring Application Load Balancers (ALB) with Target Groups (IP target mode) and setting up Path-based Routing rules (`/api/auth*`, `/api/products*`, `/api/orders*`).
  - Implementing ECS Service Auto Scaling (Target Tracking Policy based on 50% CPU utilization) to enable seamless horizontal elasticity and self-healing mechanisms.

---

#### [3. Blog Post 3: Automating Zero-Downtime CI/CD Continuous Delivery for ECS Fargate Using GitHub Actions](3.3-Blog3/)
* **Topic:** DevOps & Release Automation (GitHub Actions, Rolling Update, CloudWatch & Amazon SNS)
* **Summary of Content:**
  - Building modern, end-to-end automated CI/CD pipelines using GitHub Actions Runners to bypass CodeBuild quota limitations on standard tier accounts.
  - Designing isolated workflows per service with Git path filters (`paths`) to trigger automated builds and ECR pushes exclusively for modified microservices code.
  - Hardening sensitive database credentials via AWS Secrets Manager alongside secure IAM CLI credential configurations.
  - Executing zero-downtime rolling deployments (`aws ecs update-service --force-new-deployment`) paired with centralized observability on CloudWatch Dashboards and real-time incident alerting through Amazon SNS.

---

### Community Value and Contribution
- Contributed detailed, step-by-step technical implementation guides tailored to real-world cloud internship challenges within the AWS FCAJ program.
- Assisted community members and aspiring cloud engineers in transitioning from monolithic legacy systems to modern, resilient, and cost-optimized Cloud-Native Microservices architectures.