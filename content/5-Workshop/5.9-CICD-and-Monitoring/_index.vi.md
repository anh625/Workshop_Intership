---
title : "CI/CD và Monitoring"
date : 2026-09-01
weight : 9
chapter : false
pre : " <b> 5.9. </b> "
---

### Mục tiêu

Thiết lập hệ thống **CI/CD tự động** bằng GitHub Actions để tự động build Docker Image, push Image lên Amazon ECR và triển khai phiên bản mới lên Amazon ECS Fargate.

Đồng thời cấu hình **Amazon CloudWatch** và **Amazon SNS** để giám sát hiệu năng hệ thống, theo dõi các chỉ số quan trọng và gửi cảnh báo khi hệ thống có dấu hiệu bất thường.

---

## 1. Tổng quan

Trong bước này, quy trình triển khai ứng dụng được tự động hóa bằng **GitHub Actions**.

Khi Developer thực hiện `push` commit mới lên GitHub Repository, workflow tương ứng sẽ được kích hoạt để thực hiện các bước:

- Checkout source code từ GitHub.
- Cấu hình AWS Credentials.
- Đăng nhập vào Amazon ECR.
- Build Docker Image.
- Tag Docker Image theo Git Commit.
- Push Docker Image lên Amazon ECR.
- Trigger ECS Service Deployment.
- ECS triển khai phiên bản container mới theo cơ chế **Rolling Update**.

Mỗi microservice có một GitHub Actions workflow riêng:

- **Gateway Service** → `deploy-gateway.yml`
- **Worker Service** → `deploy-worker.yml`
- **Order Service** → `deploy-order.yml`

Workflow được cấu hình để chỉ kích hoạt khi source code của microservice tương ứng có thay đổi.

Bên cạnh CI/CD, **Amazon CloudWatch** được sử dụng để giám sát hoạt động của ECS và Application Load Balancer.

Các chỉ số chính được theo dõi bao gồm:

- `CPUUtilization`
- `MemoryUtilization`
- `RequestCount`
- `TargetResponseTime`
- `HTTPCode_Target_5XX_Count`

**Amazon CloudWatch Dashboard** được sử dụng để tập trung các metric quan trọng vào một giao diện theo dõi duy nhất.

Ngoài ra, **Amazon SNS** được sử dụng để gửi thông báo qua Email khi CloudWatch Alarm phát hiện điều kiện cảnh báo.

---

## 2. Nội dung thực hành

Thực hiện lần lượt các phần sau:

- **5.9.1 Cấu hình IAM và GitHub Secrets cho CI/CD**
- **5.9.2 Cấu hình GitHub Actions CI/CD**
- **5.9.3 Cấu hình Amazon CloudWatch và SNS**

---

## 3. Quy trình CI/CD

Quy trình CI/CD của hệ thống được thực hiện theo luồng:

```text
Developer
    ↓
GitHub Repository
    ↓
GitHub Actions
    ↓
Build Docker Image
    ↓
Amazon ECR
    ↓
Amazon ECS Fargate
    ↓
Rolling Update
    ↓
New ECS Tasks
```

Mỗi microservice sử dụng một workflow độc lập.

### Gateway Service

Workflow:

```text
gateway/**
    ↓
deploy-gateway.yml
    ↓
gateway-repo
    ↓
gateway-service
```

### Worker Service

Workflow:

```text
worker/**
    ↓
deploy-worker.yml
    ↓
worker-repo
    ↓
worker-service
```

### Order Service

Workflow:

```text
order/**
    ↓
deploy-order.yml
    ↓
order-repo
    ↓
order-service
```

Sau khi Docker Image mới được push lên Amazon ECR, GitHub Actions thực hiện cập nhật ECS Service để triển khai phiên bản mới.

---

## 4. Monitoring và Alerting

Hệ thống sử dụng **Amazon CloudWatch** để theo dõi trạng thái của ECS Services và Application Load Balancer.

Dashboard được đặt tên:

```text
Microservices-Overview
```

Các metric của ECS được theo dõi:

```text
CPUUtilization
MemoryUtilization
```

Các metric của Application Load Balancer được theo dõi:

```text
RequestCount
TargetResponseTime
HTTPCode_Target_5XX_Count
```

Amazon SNS được sử dụng để gửi cảnh báo.

SNS Topic:

```text
microservices-alerts-topic
```

Ví dụ, cấu hình CloudWatch Alarm để phát hiện khi CPU của Gateway Service đạt hoặc vượt:

```text
CPUUtilization >= 80%
```

Khi điều kiện Alarm xảy ra, CloudWatch gửi notification đến SNS Topic và SNS gửi Email Notification tới người đăng ký.

---

## 5. Mối quan hệ giữa CI/CD, Auto Scaling và Monitoring

Các thành phần được cấu hình trong các bước trước và bước này phối hợp với nhau theo kiến trúc:

```text
GitHub
   ↓
GitHub Actions
   ↓
Amazon ECR
   ↓
Amazon ECS Fargate
   ↓
ECS Services
   ↓
Application Load Balancer
   ↓
Users

ECS / ALB
   ↓
Amazon CloudWatch
   ↓
CloudWatch Alarm
   ↓
Amazon SNS
   ↓
Email Notification
```

Trong đó:

- **GitHub Actions** chịu trách nhiệm tự động hóa quá trình build và deployment.
- **Amazon ECR** lưu trữ Docker Images.
- **Amazon ECS Fargate** chạy các container.
- **Application Load Balancer** phân phối traffic tới các microservices.
- **ECS Service Auto Scaling** điều chỉnh số lượng Tasks dựa trên tải hệ thống.
- **Amazon CloudWatch** thu thập và hiển thị các metric.
- **Amazon SNS** gửi cảnh báo khi xảy ra điều kiện bất thường.

Phần kiểm thử các chức năng này sẽ được thực hiện riêng trong **5.10 - Testing**.

---

## 6. Kết quả mong đợi

Sau khi hoàn thành bước này, hệ thống sẽ có:

- IAM permissions cần thiết cho quá trình CI/CD được cấu hình.
- GitHub Secrets được thiết lập để GitHub Actions có thể xác thực với AWS.
- Ba GitHub Actions workflows cho Gateway, Worker và Order.
- Workflow tự động build Docker Image khi source code được cập nhật.
- Docker Image được tag theo Git Commit và push lên Amazon ECR.
- ECS Service có thể được trigger deployment tự động từ GitHub Actions.
- ECS thực hiện Rolling Update khi triển khai phiên bản mới.
- Amazon CloudWatch Dashboard `Microservices-Overview` được tạo.
- ECS CPU và Memory metrics được theo dõi.
- ALB Request Count, Response Time và HTTP 5XX metrics được theo dõi.
- CloudWatch Alarm được cấu hình cho các điều kiện cảnh báo.
- SNS Topic `microservices-alerts-topic` được tạo.
- Email notification được cấu hình thông qua Amazon SNS.
- Hệ thống hoàn thiện phần **CI/CD và Monitoring**.
- Hệ thống sẵn sàng chuyển sang bước tiếp theo là **5.10 - System Testing & Stress Test**.