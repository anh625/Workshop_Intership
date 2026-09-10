---
title : "Dọn dẹp tài nguyên"
date : 2026-09-01
weight : 11
chapter : false
pre : " <b> 5.11. </b> "
---

Sau khi hoàn thành quá trình triển khai và kiểm thử hệ thống, cần xóa các tài nguyên AWS không còn sử dụng để tránh phát sinh chi phí. Việc dọn dẹp được thực hiện theo thứ tự từ các tài nguyên bên ngoài vào bên trong, đảm bảo các tài nguyên phụ thuộc được giải phóng trước.

---

# 1. Xóa CloudWatch Alarms và SNS

### CloudWatch Alarms

- Truy cập **CloudWatch → Alarms**.
- Chọn Alarm đã tạo, ví dụ:
```text
gateway-high-cpu-alarm
```
- Chọn **Actions → Delete**.

### SNS

- Truy cập **Amazon SNS → Subscriptions**.
- Chọn email subscription → **Delete**.
- Vào **Topics**.
- Chọn:
```text
microservices-alerts-topic
```
- Chọn **Delete**.

---

# 2. Xóa ECS Services và ECS Cluster

- Truy cập **Amazon ECS → Clusters**.
- Chọn:
```text
project-ecs-cluster
```
- Vào tab **Services**.
- Xóa lần lượt:
  - `gateway-service`
  - `worker-service`
  - `order-service`
- Xác nhận bằng cách nhập `delete`.
- Kiểm tra số lượng Tasks đã về `0`.
- Sau khi tất cả Services được xóa, chọn **Delete cluster**.

Việc xóa ECS Services trước giúp giải phóng các Task ENI trong VPC. :contentReference[oaicite:1]{index=1}

---

# 3. Xóa Application Load Balancer và Target Groups

### Application Load Balancer

- Truy cập **EC2 → Load Balancers**.
- Chọn:
```text
project-alb
```
- Chọn **Actions → Delete load balancer**.
- Xác nhận xóa và chờ ALB được xóa hoàn toàn.

### Target Groups

- Vào **EC2 → Target Groups**.
- Chọn:
  - `tg-gateway`
  - `tg-worker`
  - `tg-order`
- Chọn **Actions → Delete**.

ALB cần được xóa trước để giải phóng các network interface liên quan. :contentReference[oaicite:2]{index=2}

---

# 4. Xóa Amazon RDS

### RDS Database

- Truy cập **Amazon RDS → Databases**.
- Chọn:
```text
project-mysql-db
```
- Chọn **Actions → Delete**.
- Nếu không cần backup, bỏ chọn **Create final snapshot**.
- Xác nhận không cần backup.
- Nhập `delete me` và chọn **Delete**.
- Chờ database chuyển từ trạng thái **Deleting** và biến mất hoàn toàn.

### DB Subnet Group

- Vào **RDS → Subnet groups**.
- Chọn:
```text
project-db-subnet-group
```
- Chọn **Delete**.

:contentReference[oaicite:3]{index=3}

---

# 5. Xóa AWS Secrets Manager

- Truy cập **AWS Secrets Manager**.
- Chọn secret:
```text
project/mysql/credentials
```
- Chọn **Actions → Delete secret**.
- Chọn tùy chọn xóa phù hợp và xác nhận.

Nếu cần xóa ngay bằng AWS CLI:

```powershell
aws secretsmanager delete-secret `
  --secret-id project/mysql/credentials `
  --force-delete-without-recovery `
  --region ap-southeast-1
```

:contentReference[oaicite:4]{index=4}

---

# 6. Xóa Amazon ECR Repositories

- Truy cập **Amazon ECR → Repositories**.
- Chọn:
  - `gateway-repo`
  - `worker-repo`
  - `order-repo`
- Chọn **Delete**.
- Nhập `delete` để xác nhận.

Thao tác này xóa cả Repository và các Docker Images bên trong. :contentReference[oaicite:5]{index=5}

---

# 7. Xóa NAT Gateway và Release Elastic IP

Đây là bước quan trọng vì **NAT Gateway phát sinh chi phí theo thời gian sử dụng**.

### NAT Gateway

- Truy cập **VPC → NAT gateways**.
- Chọn NAT Gateway, ví dụ:
```text
project-nat-public1-ap-southeast-1a
```
- Chọn **Actions → Delete NAT gateway**.
- Xác nhận bằng `delete`.
- Chờ NAT Gateway chuyển sang trạng thái **Deleted**.

### Elastic IP

- Vào **VPC → Elastic IPs**.
- Chọn Elastic IP được cấp cho NAT Gateway.
- Chọn **Actions → Release Elastic IP addresses**.
- Xác nhận Release.

Cần Release Elastic IP sau khi NAT Gateway đã được xóa để tránh giữ lại một Elastic IP không sử dụng. :contentReference[oaicite:6]{index=6}

---

# 8. Xóa VPC và Security Groups

### VPC

- Truy cập **VPC → Your VPCs**.
- Chọn:
```text
project-vpc
```
- Chọn **Actions → Delete VPC**.
- Xác nhận xóa.

Sau khi các tài nguyên phụ thuộc đã được xóa, AWS sẽ xử lý các thành phần mạng liên quan như Subnets, Route Tables và Internet Gateway. :contentReference[oaicite:7]{index=7}

### Security Groups

- Vào **VPC → Security Groups**.
- Kiểm tra các Security Groups còn lại:
  - `alb-sg`
  - `ecs-tasks-sg`
  - `rds-sg`
- Nếu vẫn còn, chọn **Delete security groups**.

---

# 9. Dọn dẹp IAM và CloudWatch Logs

### IAM

Nếu không còn sử dụng:

- Vào **IAM → Roles**.
- Xóa:
```text
ecsTaskExecutionRole-custom
```
- Nếu đã tạo Access Key cho GitHub Actions, vào **Security credentials** của IAM User.
- **Deactivate** hoặc **Delete** Access Key không còn sử dụng.

### CloudWatch Log Groups

- Vào **CloudWatch → Logs → Log Management**.
- Chọn các Log Groups của ECS:
  - `/ecs/gateway-task`
  - `/ecs/worker-task`
  - `/ecs/order-task`
- Chọn **Delete log group(s)**.

:contentReference[oaicite:8]{index=8}

---

# Kết quả

Sau khi hoàn thành Cleanup:

- CloudWatch Alarms và SNS Topic được xóa.
- ECS Services và ECS Cluster được xóa.
- Application Load Balancer và Target Groups được xóa.
- Amazon RDS và DB Subnet Group được xóa.
- AWS Secrets Manager Secret được xóa.
- Amazon ECR Repositories và Docker Images được xóa.
- NAT Gateway được xóa và Elastic IP được Release.
- VPC và các Security Groups không còn sử dụng được dọn dẹp.
- IAM Role, GitHub Actions Access Key và CloudWatch Log Groups không còn sử dụng được xử lý.
- Các tài nguyên AWS chính của project được dọn dẹp, hạn chế phát sinh chi phí ngoài dự kiến.