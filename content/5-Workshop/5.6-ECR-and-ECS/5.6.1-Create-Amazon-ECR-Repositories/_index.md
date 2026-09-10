---
title : "Create Amazon ECR Repositories"
date : 2026-08-30
weight : 1
chapter : false
pre : " <b> 5.6.1. </b> "
---

## 1. Create Amazon ECR Repositories

Amazon Elastic Container Registry (ECR) is used to store the Docker Images of the three microservices before deploying them to Amazon ECS Fargate.

The system uses three independent repositories:

| Microservice | ECR Repository | Port |
|---|---|---:|
| Gateway | `gateway-repo` | `3000` |
| Worker | `worker-repo` | `3001` |
| Order | `order-repo` | `3002` |

All repositories are created in the following AWS Region:

```text
ap-southeast-1
```

---

## 2. Create the Gateway ECR Repository

### Step 1: Open Amazon ECR

Open the **AWS Management Console** and search for:

```text
Elastic Container Registry
```

Select:

```text
Elastic Container Registry (ECR)
```

From the left navigation menu, select:

```text
Repositories
```

Then select:

```text
Create repository
```

---

### Step 2: Configure the Repository

On the **Create repository** page, configure the following settings:

| Property | Value |
|---|---|
| Repository name | `gateway-repo` |
| Tag immutability | Disabled |
| Scan on push | Enabled or Disabled |
| Encryption | AES-256 |

The following configuration can be used:

```text
Repository name: gateway-repo
Visibility: Private
Tag immutability: Disabled
Encryption: AES-256
```

Then select:

```text
Create repository
```

---

### Step 3: Verify the Gateway Repository

After the repository is created successfully, the following repository:

```text
gateway-repo
```

will appear in the ECR Repositories list.

The Repository URI has the following format:

```text
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/gateway-repo
```

Save the Repository URI for the Docker Image push operation in the next section.


![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/repo1.png)

---

## 3. Create the Worker ECR Repository

Repeat the same process for the Worker Service.

Select:

```text
Create repository
```

Configure the following settings:

| Property | Value |
|---|---|
| Repository name | `worker-repo` |
| Tag immutability | Disabled |
| Scan on push | Enabled or Disabled |
| Encryption | AES-256 |

Then select:

```text
Create repository
```

After the repository is created successfully, the Repository URI will have the following format:

```text
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/worker-repo
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/repo2.png)


---

## 4. Create the Order ECR Repository

Select:

```text
Create repository
```

Configure the following settings:

| Property | Value |
|---|---|
| Repository name | `order-repo` |
| Tag immutability | Disabled |
| Scan on push | Enabled or Disabled |
| Encryption | AES-256 |

Then select:

```text
Create repository
```

The Repository URI will have the following format:

```text
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/order-repo
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/repo3.png)

---

## 5. Verify the ECR Repositories

After creating all three repositories, return to:

```text
Amazon ECR → Repositories
```

Verify the following repositories:

| Repository | Visibility | Image |
|---|---|---|
| `gateway-repo` | Private | None |
| `worker-repo` | Private | None |
| `order-repo` | Private | None |

At this stage, the repositories may not contain any Docker Images yet. The images will be built and pushed in **5.6.2 Push Docker Images to Amazon ECR**.

---

## 6. Verify Using AWS CLI

If AWS CLI has already been configured, the repositories can be verified using:

```bash
aws ecr describe-repositories \
  --repository-names gateway-repo worker-repo order-repo \
  --region ap-southeast-1
```

Alternatively, each repository can be checked individually:

```bash
aws ecr describe-repositories \
  --repository-name gateway-repo \
  --region ap-southeast-1
```

```bash
aws ecr describe-repositories \
  --repository-name worker-repo \
  --region ap-southeast-1
```

```bash
aws ecr describe-repositories \
  --repository-name order-repo \
  --region ap-southeast-1
```

If the repositories exist, AWS CLI will return the corresponding repository information.

---

## 7. Save the Repository URIs

The following Repository URIs will be used in the next section:

```text
Gateway:
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/gateway-repo

Worker:
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/worker-repo

Order:
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/order-repo
```

Where:

```text
<AWS_ACCOUNT_ID>
```

is the AWS Account ID of the account being used.

The Account ID can be retrieved using:

```bash
aws sts get-caller-identity \
  --query Account \
  --output text
```

---

## 8. Expected Results

After completing this section:

- The `gateway-repo` repository is created successfully.
- The `worker-repo` repository is created successfully.
- The `order-repo` repository is created successfully.
- All three repositories are configured as **Private**.
- All repositories are created in the `ap-southeast-1` Region.
- The Repository URI of each microservice is identified.
- Amazon ECR is ready to receive the Docker Images for Gateway, Worker, and Order.
- The Docker Images will be built and pushed to these repositories in **5.6.2 Push Docker Images to Amazon ECR**.