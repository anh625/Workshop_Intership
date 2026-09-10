---
title: "Worklog - Week 6"
date: 2026-08-22
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

- Explore Containerization technology (Docker) and the Amazon Elastic Container Registry (ECR) image repository.
- Master container orchestration architecture using Amazon Elastic Container Service (ECS).
- Deploy Web Microservices applications as Serverless Containers using AWS Fargate.
- Configure ECS Services integrated with Application Load Balancer (ALB) utilizing Path-based Routing for microservices endpoints.

### Tasks to be deployed this week:

| Day | Tasks | Start Date | End Date | Resource / Documentation |
| --- | --- | --- | --- | --- |
| Sat | - Learn Microservices architecture concepts and containerization using Docker.<br>- Understand Amazon ECS architecture: Clusters, Task Definitions, Tasks, Services, and Fargate Launch Type. | 22/08/2026 | 22/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| Mon | - Write Dockerfiles to package individual microservices components (Frontend UI, Product Service, Order Service).<br>- Build and verify stable container runtime locally. | 24/08/2026 | 24/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| Tue | - Create repositories in Amazon ECR.<br>- Authenticate Docker CLI with AWS ECR and push built container images to ECR repositories. | 25/08/2026 | 25/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| Wed | - Provision an ECS Cluster running on AWS Fargate infrastructure.<br>- Create ECS Task Definitions configuring CPU/RAM allocations, Environment Variables, Logging (awslogs), and container image URLs from ECR. | 26/08/2026 | 26/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| Thu | - Create ECS Services and attach them to Application Load Balancer using Path-based Routing rules (/api/products, /api/orders).<br>- Test end-to-end communication and isolation between individual microservices. | 27/08/2026 | 27/08/2026 | https://cloudjourney.awsstudygroup.com/ |

### Week 6 Achievements:

- Successfully containerized all microservices source components into standardized Docker images.
- Managed and securely distributed container images through Amazon ECR repositories.
- Deployed and operated a scalable Microservices system on Amazon ECS Fargate without managing underlying server instances.