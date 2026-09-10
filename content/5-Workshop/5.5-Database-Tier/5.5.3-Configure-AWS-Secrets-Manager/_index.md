---
title : "Configure AWS Secrets Manager"
date : 2026-08-30
weight : 3
chapter : false
pre : " <b> 5.5.3. </b> "
---

## 1. Access AWS Secrets Manager

Sign in to the **AWS Management Console**.

Search for and open **AWS Secrets Manager**.

Make sure the selected Region is:

```text
ap-southeast-1 (Singapore)
```

In the Secrets Manager console, click **Store a new secret**.

---

## 2. Select the Secret Type

Under **Choose secret type**, select:

```text
Credentials for Amazon RDS database
```

Enter the following credential information:

| Parameter | Value |
|---|---|
| User name | `admin` |
| Password | RDS Master password |
| Database | `project-mysql-db` |

The username must match the Master Username configured when creating the RDS MySQL instance.

Do not store the password directly in the source code or Docker Image.

---

## 3. Verify the Database

Verify that the selected database is:

```text
project-mysql-db
```

Make sure this is the same RDS MySQL instance created in section `5.5.2`.

Click **Next**.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/sm1.png)

---

## 4. Configure the Secret Name

Under the Secret name configuration, enter:

```text
project/mysql/credentials
```

This naming structure makes the Secret easier to manage when it is referenced by ECS Task Definitions.

Click **Next**.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/sm2.png)

---

## 5. Configure Rotation

Under **Rotation**:

- Keep the default configuration.
- For the project/training environment, leave **Rotation disabled**.

Click **Next** and review the Secret configuration.

Click **Store** to create the Secret.

---

## 6. Retrieve the Secret ARN

After the Secret has been created successfully, open:

```text
project/mysql/credentials
```

Find the **Secret ARN** and save it.

The ARN has a format similar to:

```text
arn:aws:secretsmanager:ap-southeast-1:xxxx:secret:project/mysql/credentials-xxxx
```

The Secret ARN will be used in the **ECS Task Definition** during the subsequent ECS deployment steps.

---

## 7. Verify the Secret

In the Secrets Manager list, verify:

| Item | Expected Value |
|---|---|
| Secret name | `project/mysql/credentials` |
| Secret type | RDS Database Credentials |
| Username | `admin` |
| Database | `project-mysql-db` |
| Region | `ap-southeast-1` |
| Rotation | Disabled |
| Secret ARN | Created successfully |

The Secret can be opened to verify the **Secret value**.

Do not commit the Secret value, password, or other sensitive information to the GitHub Repository.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/sm3.png)


---

## 8. Secret Usage in the System

After completing this configuration, database credentials will be centrally managed by AWS Secrets Manager.

The Secret will be used in the following flow:

```text
AWS Secrets Manager
        │
        │ Secret ARN
        ▼
ECS Task Definition
        │
        │ Inject Secret
        ▼
Worker / Order Container
        │
        │ DB credentials
        ▼
RDS MySQL
```

The application's database connection variables are:

| Environment Variable | Value |
|---|---|
| `DB_HOST` | RDS Endpoint |
| `DB_USER` | `admin` |
| `DB_PASSWORD` | Retrieved from Secrets Manager |
| `DB_NAME` | `microservices_db` |
| `DB_PORT` | `3306` |

The `DB_PASSWORD` value must not be hardcoded in the source code.

---

## 9. Expected Results

After completing this section:

- An AWS Secrets Manager Secret is created successfully.
- The Secret is named `project/mysql/credentials`.
- The Secret contains credentials for `project-mysql-db`.
- The username is `admin`.
- The password is stored in Secrets Manager instead of the source code.
- The Secret ARN is saved for use in the ECS Task Definition.
- Rotation is disabled for the project/training environment.
- Database credentials are not committed to GitHub.
- AWS Secrets Manager is ready to provide credentials to the Worker and Order services during ECS deployment.