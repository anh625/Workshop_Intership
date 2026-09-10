---
title : "Create Amazon RDS MySQL"
date : 2026-08-30
weight : 2
chapter : false
pre : " <b> 5.5.2. </b> "
---

## 1. Access Amazon RDS

Sign in to the **AWS Management Console**.

Search for and open **Amazon RDS**.

Make sure the selected Region is:

```text
ap-southeast-1 (Singapore)
```

From the left navigation menu, select:

```text
Databases
```

Click **Create database** -> **Full configuration**.

---

## 2. Select the Database Creation Method

Under **Choose a database creation method**:

- Select **Full configuration**.

This option provides detailed control over the Engine, Instance, Storage, Connectivity, and security settings.

---

## 3. Configure the Database Engine

Under **Engine options**:

| Parameter | Value |
|---|---|
| Engine type | `MySQL` |
| Engine Version | AWS-recommended MySQL 8.0.x version |

Select **Full configuration** to configure the RDS components in detail.

---

## 4. Select a Template

Under **Templates**:

- Select **Sandbox**.

This template is suitable for a training or project environment and helps control costs.

> Do not use the Multi-AZ Production configuration if the project is intended for practice and cost optimization.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/rds1.png)

---

## 5. Configure Database Settings

Under **Settings**, configure:

| Parameter | Value |
|---|---|
| DB instance identifier | `project-mysql-db` |
| Master username | `admin` |
| Master password | Secure password defined by the administrator (Ex: Admin123456!) |

Example:

```text
Master username: admin
Master password: <YOUR_SECURE_PASSWORD>
```

Do not commit or store the password directly in the source code.

This password will be used to configure **AWS Secrets Manager** in section `5.5.3`.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/rds2.png)

---

## 6. Configure the Instance

Under **Instance configuration**, select a suitable instance class for the project:

- `db.t3.micro`
- or `db.t4g.micro`

A small instance should be preferred for the project environment to control costs.

---

## 7. Configure Storage

Under **Storage**:

| Parameter | Value |
|---|---|
| Storage type | General Purpose SSD (`gp2` or `gp3`) |
| Allocated storage | `20 GiB` |
| Storage autoscaling | Optional; can be disabled |

A 20 GiB configuration is suitable for the project's database environment.

Storage Autoscaling can be disabled to prevent unexpected automatic storage expansion during testing.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/rds3.png)

---

## 8. Configure Connectivity

This is an important step to ensure that RDS is deployed inside the Private Subnets.

Under **Connectivity**, configure:

| Parameter | Value |
|---|---|
| Virtual Private Cloud (VPC) | `project-vpc` |
| DB Subnet Group | `project-db-subnet-group` |
| Public access | `No` |
| Database port | `3306` |

### VPC

Select:

```text
project-vpc
```

### DB Subnet Group

Select the DB Subnet Group created in section `5.5.1`:

```text
project-db-subnet-group
```

### Public Access

Select:

```text
No
```

This ensures that the RDS instance does not receive direct public Internet access.

---

## 9. Configure the Security Group

Under **VPC security group (firewall)**:

- Select **Choose existing**.
- Remove the `default` Security Group if it is automatically added.
- Select:

```text
rds-sg
```

The `rds-sg` Security Group was configured in section `5.4.2` to allow MySQL traffic on port `3306` only from `ecs-tasks-sg`.

Access flow:

```text
Internet
    ↓
ALB
    ↓
ECS Tasks
    ↓
RDS MySQL :3306
```

Do not configure direct access:

```text
Internet → RDS
```

---

## 10. Configure Availability Zone and Port

Under Connectivity:

- **Availability Zone:** select `No preference`.
- **Database port:** keep the default:

```text
3306
```

Port `3306` is used by the ECS Tasks to connect to the RDS MySQL instance.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/rds4.png)

---

## 11. Configure Additional Configuration

Under **Additional configuration**:

### Initial database name

Enter:

```text
microservices_db
```

This database will be used by microservices that require database access, such as Worker and Order.

### Automated Backups

A backup retention period of:

```text
1 - 7 days
```

can be used depending on the project's testing and backup requirements.

### Deletion Protection

For a training environment, **Deletion Protection can be disabled** to make it easier to remove resources after completing the project.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/rds5.png)

---

## 12. Create the RDS Database

Review the complete configuration:

| Item | Value |
|---|---|
| Engine | MySQL |
| DB Identifier | `project-mysql-db` |
| Instance | `db.t3.micro` or `db.t4g.micro` |
| Storage | `20 GiB` |
| VPC | `project-vpc` |
| DB Subnet Group | `project-db-subnet-group` |
| Public Access | `No` |
| Security Group | `rds-sg` |
| Port | `3306` |
| Initial Database | `microservices_db` |

Scroll to the bottom and click **Create database**.

The initialization process may take several minutes.

Wait until the status changes from:

```text
Creating
```

to:

```text
Available
```

---

## 13. Retrieve the RDS Endpoint

After the RDS instance reaches **Available** status:

1. Click the `project-mysql-db` database.
2. Under **Connectivity & security**, find **Endpoint**.
3. Copy the RDS Endpoint.

The Endpoint has a format similar to:

```text
project-mysql-db.cxxxxxx.ap-southeast-1.rds.amazonaws.com
```

This Endpoint will be used as the `DB_HOST` value when configuring the microservices and ECS Task Definition.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/rds6.png)

---

## 14. Verify Network and Security Configuration

Verify the following:

- RDS belongs to `project-vpc`.
- RDS uses `project-db-subnet-group`.
- The DB Subnet Group contains two Private Subnets.
- **Public Access = No**.
- Security Group = `rds-sg`.
- Port = `3306`.
- Database = `microservices_db`.
- RDS Status = `Available`.

Expected security architecture:

```text
Internet
   │
   ▼
ALB (alb-sg)
   │
   ▼
ECS Fargate Tasks (ecs-tasks-sg)
   │
   │ TCP 3306
   ▼
RDS MySQL (rds-sg)
```

---

## 15. Expected Results

After completing this section:

- The `project-mysql-db` Amazon RDS MySQL instance is created successfully.
- RDS uses MySQL 8.0.x.
- RDS uses `project-db-subnet-group`.
- The database is deployed inside the Private Subnets.
- **Public Access is set to `No`**.
- RDS uses `rds-sg`.
- Only ECS Tasks are allowed to connect to RDS through port `3306`.
- The `microservices_db` database is initialized.
- The RDS instance reaches **Available** status.
- The RDS Endpoint is available for the subsequent ECS and Secrets Manager configuration steps.