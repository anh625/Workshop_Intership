---
title : "Create an Amazon ECS Cluster with Fargate"
date : 2026-08-30
weight : 4
chapter : false
pre : " <b> 5.6.4. </b> "
---

## 1. Open Amazon ECS

Sign in to the **AWS Management Console**.

Search for:

```text
Elastic Container Service
```

Select:

```text
Elastic Container Service (ECS)
```

Make sure the selected AWS Region is:

```text
ap-southeast-1
```

From the left navigation menu, select:

```text
Clusters
```

Then select:

```text
Create cluster
```

---

## 2. Configure the ECS Cluster

On the **Create cluster** page, configure the Cluster as follows:

| Property | Value |
|---|---|
| Cluster name | `project-ecs-cluster` |
| Infrastructure | AWS Fargate |
| Container Insights | Optional |
| Region | `ap-southeast-1` |

Set the Cluster name to:

```text
project-ecs-cluster
```

AWS Fargate is used as the container runtime platform. With Fargate, there is no need to provision or manage EC2 instances for the ECS Cluster.

---

## 3. Configure AWS Fargate

Under **Infrastructure**, select:

```text
AWS Fargate (serverless)
```

Fargate allows ECS to run containers without provisioning or managing EC2 instances.

The deployment architecture will be:

```text
Amazon ECS Cluster
        │
        └── AWS Fargate
                │
                ├── Gateway Task
                ├── Worker Task
                └── Order Task
```

The corresponding Task Definitions will be created in **5.6.5 Create ECS Task Definitions**.

---

## 4. Create the ECS Cluster

After reviewing the configuration:

```text
Cluster name: project-ecs-cluster
Infrastructure: AWS Fargate
```

Select:

```text
Create
```

AWS ECS will create the Cluster.

Wait until the creation process is completed.

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/clu1.png)


---

## 5. Verify the ECS Cluster

After the Cluster has been created, navigate to:

```text
Amazon ECS
→ Clusters
→ project-ecs-cluster
```

Check the Cluster status.

The Cluster should have the following status:

```text
Active
```

At this stage, the Cluster may not have any Services or Running Tasks yet. This is expected because the Task Definitions and ECS Services will be created in the following steps.

---

## 6. Verify the ECS Cluster Using AWS CLI

The Cluster can also be verified using AWS CLI:

```bash
aws ecs describe-clusters \
  --clusters project-ecs-cluster \
  --region ap-southeast-1
```

The returned result should contain information about:

```text
project-ecs-cluster
```

with the status:

```text
ACTIVE
```

The Cluster status can also be retrieved directly:

```bash
aws ecs describe-clusters \
  --clusters project-ecs-cluster \
  --region ap-southeast-1 \
  --query "clusters[0].status" \
  --output text
```

Expected result:

```text
ACTIVE
```

---

## 7. Check the Cluster Information

The list of ECS Clusters can be checked using:

```bash
aws ecs list-clusters \
  --region ap-southeast-1
```

The Cluster ARN has the following format:

```text
arn:aws:ecs:ap-southeast-1:<AWS_ACCOUNT_ID>:cluster/project-ecs-cluster
```

Save the Cluster ARN if it is required for subsequent ECS configuration steps.

---

## 8. Expected Results

After completing this section:

- The `project-ecs-cluster` Amazon ECS Cluster is created successfully.
- The Cluster is deployed in the `ap-southeast-1` Region.
- AWS Fargate is used as the container runtime platform.
- No EC2 instances are required or managed for the ECS Cluster.
- The Cluster has an **Active** status.
- The ECS Cluster is ready to deploy the Task Definitions for Gateway, Worker, and Order.
- The ECS Task Definitions will be configured in **5.6.5 Create ECS Task Definitions**.