---
title : "Configure IAM Roles for ECS"
date : 2026-08-30
weight : 3
chapter : false
pre : " <b> 5.6.3. </b> "
---

## 1. Create the ECS Execution Role

The IAM Execution Role allows Amazon ECS Fargate to perform the required operations on behalf of the container, including:

- Pulling Docker Images from Amazon ECR.
- Writing Container Logs to Amazon CloudWatch Logs.
- Accessing AWS Secrets Manager to retrieve database credentials.

Open the **AWS Management Console** and navigate to:

```text
IAM → Roles
```

Select:

```text
Create role
```

---

### Step 1: Select the Trusted Entity

Under **Trusted entity type**, select:

```text
AWS service
```

Under **Service or use case**, select:

```text
Elastic Container Service
```

Then select the use case:

```text
Elastic Container Service Task
```

Select:

```text
Next
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/role1.png)

---

### Step 2: Attach the AWS Managed Policy

Search for and select:

```text
AmazonECSTaskExecutionRolePolicy
```

This policy allows ECS Tasks to perform basic operations such as pulling Docker Images from Amazon ECR and writing logs.

Select:

```text
Next
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/role2.png)

---

### Step 3: Configure the IAM Role Name

Set the Role name to:

```text
ecsTaskExecutionRole-custom
```

The following description can be used:

```text
IAM execution role for ECS Fargate tasks
```

Select:

```text
Create role
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/role3.png)

---

## 2. Configure AWS Secrets Manager Permissions

The Worker and Order Services need to retrieve the RDS MySQL password from AWS Secrets Manager.

Therefore, the IAM Execution Role needs permission to read the Secret.

Navigate to:

```text
IAM → Roles
→ ecsTaskExecutionRole-custom
```

Select:

```text
Add permissions
→ Create inline policy
```

Switch to:

```text
JSON
```

Enter the following policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "*"
    }
  ]
}
```

Select:

```text
Next
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/role4.png)

Set the policy name to:

```text
ECSSecretsManagerReadPolicy
```

Then select:

```text
Create policy
```

> In a production environment, `"Resource": "*"` should be replaced with the specific Secret ARN to follow the **Least Privilege** principle.

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/role5.png)

---

## 3. Verify the IAM Execution Role

Return to:

```text
IAM → Roles
```

Find:

```text
ecsTaskExecutionRole-custom
```

Check the permissions attached to the Role.

The Role should contain:

| Policy | Purpose |
|---|---|
| `AmazonECSTaskExecutionRolePolicy` | Pull Images from ECR and write CloudWatch Logs |
| `ECSSecretsManagerReadPolicy` | Read database credentials from Secrets Manager |

Check the **Trust relationships** of the Role.

The trusted service should allow:

```text
ecs-tasks.amazonaws.com
```

This allows ECS Tasks to assume the Role when running on AWS Fargate.

---

## 4. Check the IAM Role ARN

On the Role details page, save the Role ARN.

The ARN has the following format:

```text
arn:aws:iam::<AWS_ACCOUNT_ID>:role/ecsTaskExecutionRole-custom
```

This ARN will be used when configuring the **ECS Task Definitions** in **5.6.5 Create ECS Task Definitions**.

---

## 5. Understand Execution Role and Task Role

The two IAM Roles should be distinguished in the ECS architecture:

| Role | Purpose |
|---|---|
| Execution Role | Used by the ECS Agent to pull images, write logs, and retrieve Secrets |
| Task Role | Used by the application inside the container to call AWS APIs |

For Gateway, Worker, and Order, operations such as pulling images from ECR, writing CloudWatch Logs, and injecting Secrets into the containers are handled through the **Execution Role**.

If the application does not directly call AWS APIs, the **Task Role can be left empty**.

---

## 6. IAM Permission Flow

The Execution Role operates as follows:

```text
ECS Fargate Task
       │
       │ Assume Role
       ▼
ecsTaskExecutionRole-custom
       │
       ├── Amazon ECR
       │      └── Pull Docker Image
       │
       ├── CloudWatch Logs
       │      └── Write Container Logs
       │
       └── AWS Secrets Manager
              └── Get RDS Credentials
```

When an ECS Task starts, ECS uses the Execution Role to perform the required operations before and during container startup.

---

## 7. Expected Results

After completing this section:

- The `ecsTaskExecutionRole-custom` IAM Role is created successfully.
- The Role has ECS Tasks as its Trusted Entity.
- The `AmazonECSTaskExecutionRolePolicy` policy is attached to the Role.
- The `ECSSecretsManagerReadPolicy` policy is configured to read the Secret.
- ECS has permission to pull Docker Images from Amazon ECR.
- ECS has permission to write Container Logs to CloudWatch Logs.
- ECS has permission to retrieve database credentials from AWS Secrets Manager.
- The ARN of `ecsTaskExecutionRole-custom` is saved.
- The IAM Role is ready to be used in the ECS Task Definitions.