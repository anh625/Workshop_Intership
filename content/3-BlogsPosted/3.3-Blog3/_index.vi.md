---
title: "Blog 3: Tự động hóa CI/CD Zero-Downtime cho ECS Fargate bằng GitHub Actions"
date: 2026-08-26
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

Trong môi trường điện toán đám mây hiện đại, việc duy trì một quy trình phát hành phần mềm liên tục (CI/CD) tự động, an toàn và không gây gián đoạn dịch vụ là tiêu chuẩn cốt lõi của văn hóa DevOps. Khi xây dựng kiến trúc Web Microservices trên Amazon ECS Fargate, các nhóm kỹ thuật thường đối mặt với thách thức: làm thế nào để mỗi commit mã nguồn của một service riêng biệt được đóng gói và cập nhật tức thời mà không ảnh hưởng đến các service lân cận, đồng thời bảo đảm người dùng bên ngoài không gặp tình trạng rớt kết nối (Zero-Downtime)?

Bài viết này chia sẻ toàn bộ giải pháp thiết lập đường ống CI/CD tự động bằng GitHub Actions, cơ chế xoay vòng Task (Rolling Update) trên Amazon ECS Fargate, tích hợp bảo mật thông tin với AWS Secrets Manager, cùng hệ thống giám sát và cảnh báo sự cố tức thì với Amazon CloudWatch và Amazon SNS.

---

### 1. Tư duy kiến trúc: Tối ưu CI/CD với GitHub Actions thay vì Pipeline truyền thống

Khi triển khai trên các tài khoản AWS mới hoặc tài khoản thực tập cá nhân, việc sử dụng AWS CodePipeline kết hợp AWS CodeBuild thường gặp một số rào cản kỹ thuật:
* Giới hạn hạn ngạch cấp phát máy chủ build (AccountLimitExceededException).
* Chi phí duy trì pipeline cố định và độ trễ khi tích hợp với kho mã nguồn bên ngoài.

Chuyển đổi sang GitHub Actions mang lại lợi thế vượt trội:
* Tận dụng máy ảo Ubuntu Runner được cấp phát độc lập, thực thi song song hoàn toàn miễn phí trong hạn ngạch mã nguồn mở.
* Áp dụng cơ chế lọc đường dẫn thay đổi (Path Filtering): Chỉ kích hoạt đóng gói và triển khai đúng microservice có mã nguồn chỉnh sửa, tiết kiệm tối đa thời gian build.

---

### 2. Cấu hình bảo mật IAM và GitHub Secrets

Để GitHub Actions Runner có quyền tương tác với tài nguyên đám mây AWS mà không để lộ thông tin xác thực, nguyên tắc đặc quyền tối thiểu (Least Privilege) được áp dụng chặt chẽ:

#### Khởi tạo IAM User & Phân quyền CLI
Khởi tạo một IAM User chuyên trách cho CI/CD và gán trực tiếp 2 chính sách quyền hạn:
1. `AmazonEC2ContainerRegistryPowerUser`: Cho phép đăng nhập, tạo token xác thực và đẩy (push) Docker image lên các kho Amazon ECR.
2. `AmazonECS_FullAccess`: Cho phép cập nhật dịch vụ ECS (`update-service`) và kiểm tra trạng thái triển khai.

Tạo cặp khóa bảo mật CLI (Access Key ID và Secret Access Key) từ IAM User này.

#### Lưu trữ bảo mật trên GitHub Secrets
Tại giao diện GitHub Repository, truy cập `Settings` > `Secrets and variables` > `Actions` và thiết lập 2 biến bí mật môi trường:
* `AWS_ACCESS_KEY_ID`: Lưu mã định danh Access Key.
* `AWS_SECRET_ACCESS_KEY`: Lưu chuỗi khóa bí mật Secret Access Key.

---

### 3. Thiết lập Workflows GitHub Actions độc lập cho Microservices

Dự án được tổ chức theo cấu trúc Monorepo với 3 thư mục độc lập (`gateway/`, `worker/`, `order/`). Tương ứng với từng service, ta thiết lập 3 file workflow YAML độc lập đặt tại thư mục `.github/workflows/`.

#### Cấu hình mẫu cho Gateway Service (`.github/workflows/deploy-gateway.yml`):

```yaml
name: Deploy Gateway to Amazon ECS

on:
  push:
    branches: [ "main" ]
    paths:
      - 'gateway/**'

env:
  AWS_REGION: ap-southeast-1
  ECR_REPOSITORY: gateway-repo
  ECS_SERVICE: gateway-service
  ECS_CLUSTER: project-ecs-cluster

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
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

      - name: Build, tag, and push image to Amazon ECR
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG -t $ECR_REGISTRY/$ECR_REPOSITORY:latest -f gateway/Dockerfile gateway/
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest

      - name: Deploy to Amazon ECS (Rolling Update)
        run: |
          aws ecs update-service --cluster ${{ env.ECS_CLUSTER }} --service${{ env.ECS_SERVICE }} --force-new-deployment