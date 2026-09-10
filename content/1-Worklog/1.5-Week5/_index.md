---
title: "Worklog - Week 5"
date: 2026-08-15
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

- Master the operational principles of Application Load Balancers (ALB) for effective traffic distribution.
- Understand and configure Auto Scaling Groups (ASG) for the compute tier.
- Implement Dynamic Scaling Policies based on real-time system metrics (CPU Utilization, Network In/Out, Request Count).
- Build a resilient web architecture ensuring High Availability, Fault Tolerance, and Self-Healing capabilities.

### Tasks to be deployed this week:

| Day | Tasks | Start Date | End Date | Resource / Documentation |
| --- | --- | --- | --- | --- |
| Sat | - Learn Elastic Load Balancing (ELB) fundamentals with a deep dive into Application Load Balancer (Layer 7).<br>- Understand Auto Scaling Groups, Launch Templates, and Target Groups mechanisms. | 15/08/2026 | 15/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| Mon | - Create a Launch Template standardizing EC2 instance configuration (AMI, Instance Type, Security Groups, User Data for web app startup).<br>- Create a Target Group and configure Health Checks to monitor instance health. | 17/08/2026 | 17/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| Tue | - Provision an Application Load Balancer (ALB) across Multi-AZ Public Subnets.<br>- Configure HTTP Listeners and Routing Rules to forward incoming requests to the Target Group. | 18/08/2026 | 18/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| Wed | - Provision an Auto Scaling Group (ASG) using the Launch Template across Private Subnets.<br>- Set group capacities (Min, Desired, Max) and attach the ASG to the ALB Target Group. | 19/08/2026 | 19/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| Thu | - Configure a Target Tracking Dynamic Scaling Policy based on Average CPU Utilization (50%).<br>- Execute server stress tests to observe automated Scale-Out (instance addition) and Scale-In (instance termination) lifecycles. | 20/08/2026 | 20/08/2026 | https://cloudjourney.awsstudygroup.com/ |

### Week 5 Achievements:

- Successfully built a Multi-AZ load balancing and auto-scaling infrastructure using ALB and ASG.
- Verified automatic failure detection and self-healing node replacement without impacting user availability.
- Validated dynamic horizontal scaling behavior under simulated high-traffic conditions.