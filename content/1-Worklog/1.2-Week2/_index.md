---
title: "Worklog - Week 2"
date: 2026-07-25
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

- Master the fundamental concepts of virtual networking on AWS (Amazon Virtual Private Cloud - VPC).
- Design a secure network architecture consisting of Public and Private Subnets across multiple Availability Zones (Multi-AZ).
- Understand and configure Internet Gateways (IGW), NAT Gateways, and Route Tables.
- Differentiate and implement network security controls using Security Groups and Network Access Control Lists (NACLs).

### Tasks to be deployed this week:

| Day | Tasks | Start Date | End Date | Resource / Documentation |
| --- | --- | --- | --- | --- |
| Sat | - Learn the overview of Amazon VPC, IPv4/IPv6 addressing, and CIDR Block allocation rules.<br>- Design the baseline network architecture diagram for deployment. | 25/07/2026 | 25/07/2026 | https://cloudjourney.awsstudygroup.com/ |
| Mon | - Provision a Custom VPC via the AWS Console.<br>- Create Public Subnets and Private Subnets across 2 Availability Zones to ensure High Availability. | 27/07/2026 | 27/07/2026 | https://cloudjourney.awsstudygroup.com/ |
| Tue | - Configure an Internet Gateway (IGW) and attach it to the VPC for Public Subnet internet access.<br>- Set up Route Tables for Public Subnets and verify outbound routing. | 28/07/2026 | 28/07/2026 | https://cloudjourney.awsstudygroup.com/ |
| Wed | - Provision a NAT Gateway in the Public Subnet to enable outbound-only internet connectivity for Private Subnets.<br>- Configure dedicated Route Tables for Private Subnets pointing to the NAT Gateway. | 29/07/2026 | 29/07/2026 | https://cloudjourney.awsstudygroup.com/ |
| Thu | - Configure Security Groups (Stateful) and Network ACLs (Stateless) for multi-tier security (Web, App, and Database).<br>- Test traffic flow and verify proper network resource isolation. | 30/07/2026 | 30/07/2026 | https://cloudjourney.awsstudygroup.com/ |

### Week 2 Achievements:

- Successfully built a custom Multi-AZ VPC network infrastructure with fully configured Public and Private Subnets.
- Connected Internet Gateways and NAT Gateways, ensuring safe outbound internet communication for Private Subnets.
- Acquired a clear understanding of network isolation mechanisms and implemented Security Groups and NACLs aligned with AWS Best Practices.