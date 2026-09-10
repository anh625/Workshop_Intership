---
title: "Workshop"
date: 2026-09-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Deploying a Microservices Web Platform with CI/CD and Auto Scaling on AWS

#### Overview

In this workshop, we will build and deploy a production-ready **Microservices Web Platform with CI/CD and Auto Scaling** adhering to modern cloud-native architectural best practices on AWS.

The platform is designed with three decoupled microservices (**Gateway Service**, **Worker Service**, and **Order Service**) hosted on the serverless container runtime **Amazon ECS (AWS Fargate)**, integrated with **Amazon ECR**, **Application Load Balancer (ALB)**, **Amazon RDS (MySQL)**, **AWS Secrets Manager**, and a centralized observability tier using **Amazon CloudWatch** & **Amazon SNS**. Continuous Integration and Continuous Deployment (CI/CD) pipelines are fully automated via **GitHub Actions**, enabling seamless **Zero-Downtime Rolling Updates** whenever new code is pushed to the repository.

Throughout this workshop, you will containerize source code and validate services locally with Docker, provision an isolated Multi-AZ VPC network, establish a private database layer, set up ECR container registries and an ECS Fargate cluster, route client traffic using ALB Path-based Routing, configure dynamic ECS Service Auto Scaling, implement automated GitHub Actions deployment pipelines paired with CloudWatch monitoring, execute end-to-end stress tests, and finally decommission all provisioned AWS resources.

#### Table of Contents

1. [Workshop Overview](5.1-Workshop-overview/)
2. [Prerequisites](5.2-Prerequisite/)
3. [Step 1: Source Code Preparation & Containerization](5.3-Source-and-Docker/)
4. [Step 2: Secure Network Infrastructure Setup (VPC & Security Groups)](5.4-Networking/)
5. [Step 3: Distributed Data Tier Initialization (RDS & Secrets Manager)](5.5-Database-Tier/)
6. [Step 4: Container Registry (Amazon ECR) & Cluster Setup (Amazon ECS Fargate)](5.6-ECR-and-ECS/)
7. [Step 5: Application Load Balancer (ALB) & Path-based Routing Configuration](5.7-ALB-and-Routing/)
8. [Step 6: ECS Service Auto Scaling Configuration](5.8-Auto-Scaling/)
9. [Step 7: Automated CI/CD (GitHub Actions) & Observability Setup (Amazon CloudWatch)](5.9-CICD-and-Monitoring/)
10. [System Testing & Load Verification (Stress Test)](5.10-Testing/)
11. [Resource Cleanup](5.11-Cleanup/)