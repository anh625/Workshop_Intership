---
title : "Resource Cleanup"
date : 2026-09-01
weight : 11
chapter : false
pre : " <b> 5.11. </b> "
---

After completing the deployment and testing process, unused AWS resources should be deleted to avoid unnecessary charges. Cleanup is performed from external resources inward, ensuring dependent resources are removed first.

---

# 1. Delete CloudWatch Alarms and SNS

### CloudWatch Alarms

- Go to **CloudWatch → Alarms**.
- Select the created alarm, for example:
```text
gateway-high-cpu-alarm
```
- Select **Actions → Delete**.

### SNS

- Go to **Amazon SNS → Subscriptions**.
- Select the email subscription → **Delete**.
- Go to **Topics**.
- Select:
```text
microservices-alerts-topic
```
- Select **Delete**.

---

# 2. Delete ECS Services and ECS Cluster

- Go to **Amazon ECS → Clusters**.
- Select:
```text
project-ecs-cluster
```
- Open the **Services** tab.
- Delete:
  - `gateway-service`
  - `worker-service`
  - `order-service`
- Enter `delete` to confirm.
- Verify that the number of running Tasks becomes `0`.
- After all Services are deleted, select **Delete cluster**.

ECS Services should be deleted first to release the Task ENIs associated with the VPC. :contentReference[oaicite:9]{index=9}

---

# 3. Delete Application Load Balancer and Target Groups

### Application Load Balancer

- Go to **EC2 → Load Balancers**.
- Select:
```text
project-alb
```
- Select **Actions → Delete load balancer**.
- Confirm and wait until the ALB is completely removed.

### Target Groups

- Go to **EC2 → Target Groups**.
- Select:
  - `tg-gateway`
  - `tg-worker`
  - `tg-order`
- Select **Actions → Delete**.

The ALB should be deleted first to release its associated network interfaces. :contentReference[oaicite:10]{index=10}

---

# 4. Delete Amazon RDS

### RDS Database

- Go to **Amazon RDS → Databases**.
- Select:
```text
project-mysql-db
```
- Select **Actions → Delete**.
- If no backup is required, disable **Create final snapshot**.
- Confirm that no backup is required.
- Enter `delete me` and select **Delete**.
- Wait until the database is completely removed.

### DB Subnet Group

- Go to **RDS → Subnet groups**.
- Select:
```text
project-db-subnet-group
```
- Select **Delete**.

:contentReference[oaicite:11]{index=11}

---

# 5. Delete AWS Secrets Manager Secret

- Go to **AWS Secrets Manager**.
- Select:
```text
project/mysql/credentials
```
- Select **Actions → Delete secret**.
- Select the appropriate deletion option and confirm.

To delete the secret immediately using AWS CLI:

```powershell
aws secretsmanager delete-secret `
  --secret-id project/mysql/credentials `
  --force-delete-without-recovery `
  --region ap-southeast-1
```

:contentReference[oaicite:12]{index=12}

---

# 6. Delete Amazon ECR Repositories

- Go to **Amazon ECR → Repositories**.
- Select:
  - `gateway-repo`
  - `worker-repo`
  - `order-repo`
- Select **Delete**.
- Enter `delete` to confirm.

This removes both the repositories and the Docker Images stored inside them. :contentReference[oaicite:13]{index=13}

---

# 7. Delete NAT Gateway and Release Elastic IP

This step is important because **NAT Gateway incurs charges based on usage time**.

### NAT Gateway

- Go to **VPC → NAT gateways**.
- Select the NAT Gateway, for example:
```text
project-nat-public1-ap-southeast-1a
```
- Select **Actions → Delete NAT gateway**.
- Enter `delete` to confirm.
- Wait until the NAT Gateway reaches the **Deleted** state.

### Elastic IP

- Go to **VPC → Elastic IPs**.
- Select the Elastic IP assigned to the NAT Gateway.
- Select **Actions → Release Elastic IP addresses**.
- Confirm the release.

The Elastic IP should be released after the NAT Gateway is deleted to avoid retaining an unused Elastic IP. :contentReference[oaicite:14]{index=14}

---

# 8. Delete VPC and Security Groups

### VPC

- Go to **VPC → Your VPCs**.
- Select:
```text
project-vpc
```
- Select **Actions → Delete VPC**.
- Confirm the deletion.

After dependent resources have been removed, AWS can clean up associated components such as Subnets, Route Tables, and the Internet Gateway. :contentReference[oaicite:15]{index=15}

### Security Groups

- Go to **VPC → Security Groups**.
- Check for remaining Security Groups:
  - `alb-sg`
  - `ecs-tasks-sg`
  - `rds-sg`
- If they still exist, select **Delete security groups**.

---

# 9. Clean Up IAM and CloudWatch Logs

### IAM

If no longer required:

- Go to **IAM → Roles**.
- Delete:
```text
ecsTaskExecutionRole-custom
```
- If an Access Key was created for GitHub Actions, open the IAM User's **Security credentials**.
- **Deactivate** or **Delete** the unused Access Key.

### CloudWatch Log Groups

- Go to **CloudWatch → Logs → Log Management**.
- Select the ECS Log Groups:
  - `/ecs/gateway-task`
  - `/ecs/worker-task`
  - `/ecs/order-task`
- Select **Delete log group(s)**.

:contentReference[oaicite:16]{index=16}

---

# Cleanup Results

After completing the cleanup process:

- CloudWatch Alarms and the SNS Topic are deleted.
- ECS Services and the ECS Cluster are deleted.
- The Application Load Balancer and Target Groups are deleted.
- Amazon RDS and the DB Subnet Group are deleted.
- The AWS Secrets Manager Secret is deleted.
- Amazon ECR Repositories and Docker Images are deleted.
- The NAT Gateway is deleted and the Elastic IP is released.
- The VPC and unused Security Groups are cleaned up.
- Unused IAM Roles, GitHub Actions Access Keys, and CloudWatch Log Groups are removed.
- The main AWS resources used by the project are cleaned up, minimizing unnecessary AWS charges.