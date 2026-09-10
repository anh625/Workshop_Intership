---
title: "Worklog - Week 4"
date: 2026-08-08
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

- Master relational databases using Amazon RDS and non-relational (NoSQL) databases using Amazon DynamoDB.
- Understand cloud database architectures: Multi-AZ Deployment, Read Replicas, Backup, and Restore.
- Practice provisioning database engines (MySQL/PostgreSQL) within Private Subnets for secure data management.
- Design NoSQL DynamoDB tables and integrate backend application connectivity.

### Tasks to be deployed this week:

| Day | Tasks | Start Date | End Date | Resource / Documentation |
| --- | --- | --- | --- | --- |
| Sat | - Learn Amazon Relational Database Service (RDS) fundamentals and compare self-managed DB on EC2 vs. Managed RDS.<br>- Explore Amazon DynamoDB core concepts (Tables, Items, Attributes, Partition Keys, and Sort Keys). | 08/08/2026 | 08/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| Mon | - Create a DB Subnet Group across Private Subnets in 2 distinct AZs.<br>- Configure Security Groups for RDS (restricting inbound access exclusively to the Application/Web Security Group). | 10/08/2026 | 10/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| Tue | - Provision an Amazon RDS instance (MySQL/PostgreSQL) with Multi-AZ configuration.<br>- Explore Automated Snapshots, Point-In-Time Recovery, and maintenance windows on RDS. | 11/08/2026 | 11/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| Wed | - Create an Amazon DynamoDB table and configure Capacity Modes (On-Demand / Provisioned).<br>- Perform CRUD operations directly using the DynamoDB Console and AWS CLI. | 12/08/2026 | 12/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| Thu | - Connect backend web application to RDS for relational data and DynamoDB for session/log storage.<br>- Verify latency performance and confirm complete network isolation from the public internet. | 13/08/2026 | 13/08/2026 | https://cloudjourney.awsstudygroup.com/ |

### Week 4 Achievements:

- Successfully deployed a secure Amazon RDS relational database inside Private Subnets.
- Mastered database high availability with Multi-AZ failover and read scaling via Read Replicas.
- Understood flexible schema modeling with Amazon DynamoDB and established stable application connectivity.