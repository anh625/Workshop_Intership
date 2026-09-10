---
title: "Worklog - Week 7"
date: 2026-08-29
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

- Master the Continuous Integration / Continuous Deployment (CI/CD) automation workflow on AWS.
- Build an automated delivery pipeline using AWS CodePipeline (or GitHub Actions) integrated with Amazon ECR and Amazon ECS.
- Establish comprehensive system observability using Amazon CloudWatch (Metrics, Logs, Alarms).
- Optimize operational expenditure and manage budget alert thresholds via AWS Budgets.

### Tasks to be deployed this week:

| Day | Tasks | Start Date | End Date | Resource / Documentation |
| --- | --- | --- | --- | --- |
| Sat | - Explore AWS DevOps CI/CD architecture: Source Control (GitHub), AWS CodeBuild, AWS CodeDeploy, and AWS CodePipeline.<br>- Study system observability patterns with Amazon CloudWatch and cloud cost alerting mechanisms. | 29/08/2026 | 29/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| Mon | - Write the buildspec.yml configuration to automate container image build processes and push artifacts to Amazon ECR.<br>- Integrate the source repository (GitHub) with AWS CodePipeline. | 31/08/2026 | 31/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| Tue | - Configure the Build stage (AWS CodeBuild) and Deploy stage (ECS Rolling Update) inside CodePipeline.<br>- Trigger a new Git commit push to test automated continuous deployment cycles to Amazon ECS. | 01/09/2026 | 01/09/2026 | https://cloudjourney.awsstudygroup.com/ |
| Wed | - Set up CloudWatch Logs to aggregate runtime logs from ECS containers and ALB access logs.<br>- Create a centralized CloudWatch Dashboard monitoring vital metrics (HTTP 5xx Errors, Response Latency, CPU/Memory Usage). | 02/09/2026 | 02/09/2026 | https://cloudjourney.awsstudygroup.com/ |
| Thu | - Configure CloudWatch Alarms to send email alerts via Amazon SNS during system errors or resource spikes.<br>- Re-evaluate AWS Budgets and Cost Anomaly Detection thresholds to control overall project costs. | 03/09/2026 | 03/09/2026 | https://cloudjourney.awsstudygroup.com/ |

### Week 7 Achievements:

- Successfully automated the container image build, push, and deployment lifecycle onto Amazon ECS using CI/CD pipelines.
- Implemented centralized monitoring via CloudWatch Dashboards and real-time event alerting through Amazon SNS.
- Established strict control over runtime metrics, infrastructure spending, and AWS budget limits.