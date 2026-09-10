---
title : "Push Docker Images to Amazon ECR"
date : 2026-08-30
weight : 2
chapter : false
pre : " <b> 5.6.2. </b> "
---

## 1. Authenticate Docker with Amazon ECR

Before pushing Docker Images to Amazon ECR, Docker must be authenticated with the ECR Registry.

Open **PowerShell** or **Command Prompt** and verify the AWS CLI configuration:

```bash
aws sts get-caller-identity
```

The command should return information about the current AWS account.

Retrieve the AWS Account ID:

```bash
aws sts get-caller-identity \
  --query Account \
  --output text
```

Set the AWS Account ID as an environment variable if desired:

```powershell
$AWS_ACCOUNT_ID = aws sts get-caller-identity --query Account --output text
```

Set the AWS Region:

```powershell
$AWS_DEFAULT_REGION = "ap-southeast-1"
```

Authenticate Docker with Amazon ECR:

```powershell
aws ecr get-login-password --region ap-southeast-1 | `
docker login --username AWS --password-stdin `
"$AWS_ACCOUNT_ID.dkr.ecr.ap-southeast-1.amazonaws.com"
```

If authentication is successful, Docker returns:

```text
Login Succeeded
```

---

## 2. Build the Gateway Docker Image

Navigate to the root directory of the project:

```bash
cd aws-microservices-project
```

Build the Gateway Docker Image:

```bash
docker build -t <AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/gateway-repo:latest ./gateway
```

The Docker Image is built using the `Dockerfile` located in:

```text
gateway/Dockerfile
```

Verify the image locally:

```bash
docker images
```

The Gateway Image should appear with the following repository:

```text
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/gateway-repo
```

---

## 3. Push the Gateway Image to Amazon ECR

Push the image using the `latest` tag:

```bash
docker push <AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/gateway-repo:latest
```

Docker will upload the image layers to Amazon ECR.

After the push completes successfully, the Gateway repository will contain:

```text
gateway-repo
└── latest
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/image1.png)

---

## 4. Build the Worker Docker Image

Build the Worker Image:

```bash
docker build -t <AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/worker-repo:latest ./worker
```

The image is built from:

```text
worker/Dockerfile
```

Verify the image:

```bash
docker images
```

---

## 5. Push the Worker Image to Amazon ECR

Push the Worker Image:

```bash
docker push <AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/worker-repo:latest
```

After a successful push:

```text
worker-repo
└── latest
```

will be available in Amazon ECR.

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/image2.png)


---

## 6. Build the Order Docker Image

Build the Order Image:

```bash
docker build -t <AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/order-repo:latest ./order
```

The image is built from:

```text
order/Dockerfile
```

Verify the image:

```bash
docker images
```

---

## 7. Push the Order Image to Amazon ECR

Push the Order Image:

```bash
docker push <AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/order-repo:latest
```

After a successful push:

```text
order-repo
└── latest
```

will be available in Amazon ECR.

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/image3.png)

---

## 8. Verify Images in Amazon ECR

Open:

```text
AWS Management Console
→ Amazon ECR
→ Repositories
```

The following repositories should now contain Docker Images:

| Microservice | Repository | Tag |
|---|---|---|
| Gateway | `gateway-repo` | `latest` |
| Worker | `worker-repo` | `latest` |
| Order | `order-repo` | `latest` |

Select each repository and verify that the image appears with the `latest` tag.

---

## 9. Verify Using AWS CLI

The Gateway Image can be checked using:

```bash
aws ecr describe-images \
  --repository-name gateway-repo \
  --region ap-southeast-1
```

Check the Worker Image:

```bash
aws ecr describe-images \
  --repository-name worker-repo \
  --region ap-southeast-1
```

Check the Order Image:

```bash
aws ecr describe-images \
  --repository-name order-repo \
  --region ap-southeast-1
```

The returned information should contain the `latest` image tag.

---

## 10. Record the ECR Image URIs

The Docker Image URIs that will be used in the ECS Task Definitions are:

```text
Gateway:
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/gateway-repo:latest

Worker:
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/worker-repo:latest

Order:
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/order-repo:latest
```

These Image URIs should be used when configuring the corresponding ECS Task Definitions in **5.6.5 Create ECS Task Definitions**.

---

## 11. Expected Results

After completing this section:

- Docker is successfully authenticated with Amazon ECR.
- The Gateway Docker Image is built successfully.
- The Worker Docker Image is built successfully.
- The Order Docker Image is built successfully.
- The Gateway Image is pushed to `gateway-repo`.
- The Worker Image is pushed to `worker-repo`.
- The Order Image is pushed to `order-repo`.
- All three repositories contain the `latest` image tag.
- The ECR Image URIs are available for configuring ECS Task Definitions.
- The Docker Images are ready to be deployed on Amazon ECS Fargate.