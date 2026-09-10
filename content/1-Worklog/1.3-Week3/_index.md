---
title: "Worklog - Week 3"
date: 2026-08-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

- Master Amazon Elastic Compute Cloud (EC2) compute services and Amazon S3 object storage.
- Understand the core differences between Block Storage (Amazon EBS, Instance Store) and Object Storage (Amazon S3).
- Practice provisioning and establishing secure connections to EC2 instances (via SSH/Session Manager) and attaching IAM Roles.
- Deploy a baseline Web application on EC2 and configure S3 for static asset storage.

### Tasks to be deployed this week:

| Day | Tasks | Start Date | End Date | Resource / Documentation |
| --- | --- | --- | --- | --- |
| Sat | - Learn EC2 Instance Types, pricing models (On-Demand, Spot, Reserved), and Amazon EBS architecture.<br>- Explore the fundamentals and core features of Amazon Simple Storage Service (S3). | 01/08/2026 | 01/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| Mon | - Provision an EC2 Instance running Amazon Linux 2023 inside the Public Subnet.<br>- Create Key Pairs, configure Security Groups (inbound ports 22 SSH, 80 HTTP), and connect via SSH/EC2 Instance Connect. | 03/08/2026 | 03/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| Tue | - Manage Amazon EBS volumes (attaching additional volumes, resizing storage, creating EBS Snapshots).<br>- Write User Data scripts to automate Web Server (Nginx/Node.js) installation during instance launch. | 04/08/2026 | 04/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| Wed | - Create a uniquely named S3 Bucket and configure Bucket Versioning and Server-Side Encryption.<br>- Configure Static Website Hosting or S3 Bucket Policies to serve static web assets. | 05/08/2026 | 05/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| Thu | - Attach an IAM Instance Profile (Role) to EC2 for secure S3 access without hardcoding AWS Access Keys.<br>- Verify file upload and download operations between the EC2 server and Amazon S3. | 06/08/2026 | 06/08/2026 | https://cloudjourney.awsstudygroup.com/ |

### Week 3 Achievements:

- Successfully launched and managed Amazon EC2 instances with full administrative control over Amazon EBS volumes.
- Understood and implemented Amazon S3 for secure, highly durable static asset storage.
- Operationalized a functional web application on EC2 communicating securely with S3 via IAM Roles.