---
title : "Configure GitHub Actions CI/CD"
date : 2026-09-01
weight : 2
chapter : false
pre : " <b> 5.9.2. </b> "
---

## 1. Create GitHub Actions Workflow Directory

In the project root directory, create:

```text
.github/
└── workflows/
    ├── deploy-gateway.yml
    ├── deploy-worker.yml
    └── deploy-order.yml
```

---

## 2. Configure Gateway CI/CD Workflow

Create:

```text
.github/workflows/deploy-gateway.yml
```

Add:

```yaml
name: Deploy Gateway Service

on:
  push:
    branches:
      - main
    paths:
      - 'gateway/**'

env:
  AWS_REGION: ap-southeast-1
  ECR_REPOSITORY: gateway-repo
  ECS_SERVICE: gateway-service
  ECS_CLUSTER: project-ecs-cluster

jobs:
  deploy:
    name: Build and Deploy Gateway
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build, tag and push Docker Image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build \
            -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG \
            -t $ECR_REGISTRY/$ECR_REPOSITORY:latest \
            -f gateway/Dockerfile gateway/

          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest

      - name: Deploy to Amazon ECS
        run: |
          aws ecs update-service \
            --cluster $ECS_CLUSTER \
            --service $ECS_SERVICE \
            --force-new-deployment \
            --region $AWS_REGION
```

---

## 3. Configure Worker CI/CD Workflow

Create:

```text
.github/workflows/deploy-worker.yml
```

Add:

```yaml
name: Deploy Worker Service

on:
  push:
    branches:
      - main
    paths:
      - 'worker/**'

env:
  AWS_REGION: ap-southeast-1
  ECR_REPOSITORY: worker-repo
  ECS_SERVICE: worker-service
  ECS_CLUSTER: project-ecs-cluster

jobs:
  deploy:
    name: Build and Deploy Worker
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build, tag and push Docker Image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build \
            -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG \
            -t $ECR_REGISTRY/$ECR_REPOSITORY:latest \
            -f worker/Dockerfile worker/

          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest

      - name: Deploy to Amazon ECS
        run: |
          aws ecs update-service \
            --cluster $ECS_CLUSTER \
            --service $ECS_SERVICE \
            --force-new-deployment \
            --region $AWS_REGION
```

---

## 4. Configure Order CI/CD Workflow

Create:

```text
.github/workflows/deploy-order.yml
```

Add:

```yaml
name: Deploy Order Service

on:
  push:
    branches:
      - main
    paths:
      - 'order/**'

env:
  AWS_REGION: ap-southeast-1
  ECR_REPOSITORY: order-repo
  ECS_SERVICE: order-service
  ECS_CLUSTER: project-ecs-cluster

jobs:
  deploy:
    name: Build and Deploy Order
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build, tag and push Docker Image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build \
            -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG \
            -t $ECR_REGISTRY/$ECR_REPOSITORY:latest \
            -f order/Dockerfile order/

          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest

      - name: Deploy to Amazon ECS
        run: |
          aws ecs update-service \
            --cluster $ECS_CLUSTER \
            --service $ECS_SERVICE \
            --force-new-deployment \
            --region $AWS_REGION
```

---

## 5. Commit and Push Workflows to GitHub

Check the project status:

```powershell
git status
```

Add the GitHub Actions workflows:

```powershell
git add .github/workflows/
```

Create a commit:

```powershell
git commit -m "Add GitHub Actions CI/CD workflows"
```

Push to the `main` branch:

```powershell
git push origin main
```

---

## 6. Verify GitHub Actions

Open the GitHub Repository and select:

**Actions**

The following workflows should be displayed:

```text
Deploy Gateway Service
Deploy Worker Service
Deploy Order Service
```

The workflows are triggered only when changes are pushed to the corresponding service directory.

For example, after modifying:

```text
gateway/src/index.js
```

run:

```powershell
git add gateway/
git commit -m "Update Gateway Service"
git push origin main
```

The following workflow will be triggered:

```text
deploy-gateway.yml
```

---

## 7. Verify Docker Images in Amazon ECR

After the GitHub Actions Workflow completes, verify the Gateway Image:

```powershell
aws ecr describe-images `
  --repository-name gateway-repo `
  --region ap-southeast-1
```

Verify the Worker Image:

```powershell
aws ecr describe-images `
  --repository-name worker-repo `
  --region ap-southeast-1
```

Verify the Order Image:

```powershell
aws ecr describe-images `
  --repository-name order-repo `
  --region ap-southeast-1
```

The repositories should contain Docker Images with:

```text
<Git Commit SHA>
latest
```

---

## 8. Verify ECS Deployment

Open:

**AWS Console → ECS → Clusters → `project-ecs-cluster` → Services**

Verify the following Services:

```text
gateway-service
worker-service
order-service
```

Check:

- Deployment status.
- Running tasks.
- Desired tasks.
- Deployment history.
- Task definition.
- Health status.

Use AWS CLI to verify the Services:

```powershell
aws ecs describe-services `
  --cluster project-ecs-cluster `
  --services gateway-service worker-service order-service `
  --region ap-southeast-1
```

---

## Expected Results

After completing the configuration:

- Three GitHub Actions Workflows are created successfully.
- `deploy-gateway.yml` is configured for the Gateway Service.
- `deploy-worker.yml` is configured for the Worker Service.
- `deploy-order.yml` is configured for the Order Service.
- Workflows are triggered when changes are pushed to the corresponding service directory on the `main` branch.
- GitHub Actions can authenticate with AWS using GitHub Secrets.
- Docker Images for Gateway, Worker, and Order are built automatically.
- Docker Images are tagged using the Git Commit SHA and `latest`.
- Docker Images are successfully pushed to Amazon ECR.
- ECS Service deployment is triggered automatically.
- ECS Fargate starts deploying the new container version.
- The CI/CD pipeline from **GitHub → GitHub Actions → Amazon ECR → Amazon ECS** is configured successfully.
- The system is ready for **5.9.3 Configure Amazon CloudWatch and SNS**.