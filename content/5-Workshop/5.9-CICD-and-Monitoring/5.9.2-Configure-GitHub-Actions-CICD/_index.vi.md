---
title : "Cấu hình GitHub Actions CI/CD"
date : 2026-09-01
weight : 2
chapter : false
pre : " <b> 5.9.2. </b> "
---

## 1. Tạo thư mục GitHub Actions Workflow

Trong thư mục gốc của project, tạo:

```text
.github/
└── workflows/
    ├── deploy-gateway.yml
    ├── deploy-worker.yml
    └── deploy-order.yml
```

---

## 2. Cấu hình CI/CD Workflow cho Gateway Service

Tạo file:

```text
.github/workflows/deploy-gateway.yml
```

Thêm nội dung:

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

## 3. Cấu hình CI/CD Workflow cho Worker Service

Tạo file:

```text
.github/workflows/deploy-worker.yml
```

Thêm nội dung:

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

## 4. Cấu hình CI/CD Workflow cho Order Service

Tạo file:

```text
.github/workflows/deploy-order.yml
```

Thêm nội dung:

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

## 5. Commit và Push Workflow lên GitHub

Kiểm tra trạng thái project:

```powershell
git status
```

Thêm các Workflow:

```powershell
git add .github/workflows/
```

Tạo commit:

```powershell
git commit -m "Add GitHub Actions CI/CD workflows"
```

Push lên branch `main`:

```powershell
git push origin main
```

---

## 6. Kiểm tra GitHub Actions

Truy cập GitHub Repository và chọn:

**Actions**

Các Workflow sau sẽ được hiển thị:

```text
Deploy Gateway Service
Deploy Worker Service
Deploy Order Service
```

Workflow chỉ được kích hoạt khi có thay đổi trong thư mục tương ứng.

Ví dụ, sau khi chỉnh sửa:

```text
gateway/src/index.js
```

Thực hiện:

```powershell
git add gateway/
git commit -m "Update Gateway Service"
git push origin main
```

Workflow sau sẽ được kích hoạt:

```text
deploy-gateway.yml
```

---

## 7. Kiểm tra Docker Images trên Amazon ECR

Sau khi GitHub Actions Workflow hoàn thành, kiểm tra Gateway Image:

```powershell
aws ecr describe-images `
  --repository-name gateway-repo `
  --region ap-southeast-1
```

Kiểm tra Worker Image:

```powershell
aws ecr describe-images `
  --repository-name worker-repo `
  --region ap-southeast-1
```

Kiểm tra Order Image:

```powershell
aws ecr describe-images `
  --repository-name order-repo `
  --region ap-southeast-1
```

Các Repository phải chứa Docker Images với các tag:

```text
<Git Commit SHA>
latest
```

---

## 8. Kiểm tra ECS Deployment

Truy cập:

**AWS Console → ECS → Clusters → `project-ecs-cluster` → Services**

Kiểm tra các Service:

```text
gateway-service
worker-service
order-service
```

Kiểm tra các thông tin:

- Deployment status.
- Running tasks.
- Desired tasks.
- Deployment history.
- Task definition.
- Health status.

Có thể sử dụng AWS CLI:

```powershell
aws ecs describe-services `
  --cluster project-ecs-cluster `
  --services gateway-service worker-service order-service `
  --region ap-southeast-1
```

---

## Kết quả mong đợi

Sau khi hoàn thành cấu hình:

- Ba GitHub Actions Workflow được tạo thành công.
- `deploy-gateway.yml` được cấu hình cho Gateway Service.
- `deploy-worker.yml` được cấu hình cho Worker Service.
- `deploy-order.yml` được cấu hình cho Order Service.
- Workflow được kích hoạt khi có thay đổi trong thư mục service tương ứng trên branch `main`.
- GitHub Actions có thể xác thực với AWS thông qua GitHub Secrets.
- Docker Image của Gateway, Worker và Order được tự động build.
- Docker Images được tag bằng Git Commit SHA và `latest`.
- Docker Images được push thành công lên Amazon ECR.
- ECS Service Deployment được tự động kích hoạt.
- ECS Fargate bắt đầu triển khai phiên bản container mới.
- Quy trình CI/CD từ **GitHub → GitHub Actions → Amazon ECR → Amazon ECS** được cấu hình thành công.
- Hệ thống sẵn sàng chuyển sang bước **5.9.3 Cấu hình Amazon CloudWatch và SNS**.