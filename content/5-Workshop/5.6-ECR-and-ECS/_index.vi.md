---
title : "ECR và ECS Fargate"
date : 2026-08-30
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---

### Mục tiêu

Tạo kho lưu trữ Docker Image bằng Amazon ECR và triển khai môi trường container serverless bằng Amazon ECS Fargate cho ba microservices: Gateway, Worker và Order.

---

## 1. Tổng quan

Trong bước này, các Docker Image của ba microservices được đưa lên **Amazon Elastic Container Registry (ECR)** để làm nguồn image cho quá trình triển khai ECS.

Hệ thống sử dụng ba ECR Repository độc lập:

- `gateway-repo`
- `worker-repo`
- `order-repo`

Sau đó, một **Amazon ECS Cluster** được tạo với **AWS Fargate** làm nền tảng chạy container.

Mỗi microservice được định nghĩa bằng một **ECS Task Definition**, trong đó khai báo:

- Docker Image từ ECR.
- CPU và Memory.
- Container Port.
- Environment Variables.
- IAM Execution Role.
- Database connection settings đối với Worker và Order.
- Secret từ AWS Secrets Manager đối với mật khẩu RDS.

IAM Role được sử dụng để cho phép ECS Fargate thực hiện các thao tác cần thiết như lấy Docker Image từ ECR, ghi log lên CloudWatch và đọc Secret từ AWS Secrets Manager. :contentReference[oaicite:0]{index=0}

---

## 2. Nội dung thực hành

Thực hiện lần lượt các phần sau:

- **5.6.1 Tạo Amazon ECR Repositories**
- **5.6.2 Push Docker Images lên Amazon ECR**
- **5.6.3 Cấu hình IAM Roles cho ECS**
- **5.6.4 Tạo Amazon ECS Cluster với Fargate**
- **5.6.5 Tạo ECS Task Definitions**

---

## 3. Thông tin các tài nguyên

| Thành phần | Tên / Giá trị |
|---|---|
| ECR Gateway | `gateway-repo` |
| ECR Worker | `worker-repo` |
| ECR Order | `order-repo` |
| ECS Cluster | `project-ecs-cluster` |
| Gateway Task Definition | `gateway-task` |
| Worker Task Definition | `worker-task` |
| Order Task Definition | `order-task` |
| Gateway Port | `3000` |
| Worker Port | `3001` |
| Order Port | `3002` |
| Launch Type | AWS Fargate |
| CPU | `0.25 vCPU` |
| Memory | `0.5 GB` |

---

## 4. Kết quả mong đợi

Sau khi hoàn thành bước này, hệ thống sẽ có:

- Ba Amazon ECR Repositories cho Gateway, Worker và Order.
- Docker Image `latest` của cả ba service được push thành công lên ECR.
- IAM Execution Role được cấu hình để ECS có thể lấy image từ ECR, ghi log và đọc Secret.
- Amazon ECS Cluster `project-ecs-cluster` được tạo ở chế độ Fargate.
- Ba ECS Task Definitions:
  - `gateway-task`
  - `worker-task`
  - `order-task`
- Các container sử dụng đúng image và port tương ứng `3000`, `3001`, `3002`.
- Worker và Order được cấu hình thông tin kết nối tới RDS MySQL.
- Mật khẩu database được lấy từ AWS Secrets Manager thay vì hardcode.
- Container definitions sẵn sàng cho bước tiếp theo: cấu hình ALB, Target Groups và ECS Services.