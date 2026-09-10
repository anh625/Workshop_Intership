---
title : "Networking"
date : 2026-08-30
weight : 4
chapter : false
pre : " <b> 5.4. </b> "
---

### Mục tiêu

Xây dựng lớp Networking cho hệ thống Web Microservices trên AWS, bao gồm việc tạo VPC và cấu hình Security Groups để kiểm soát lưu lượng giữa Internet, Application Load Balancer (ALB), ECS Fargate Tasks và Amazon RDS.

## 1. Tổng quan

Trong bước này, hệ thống được triển khai trong một Amazon VPC riêng với IPv4 CIDR `10.0.0.0/16`.

VPC được cấu hình với:

- 2 Availability Zones.
- 2 Public Subnets.
- 2 Private Subnets.
- NAT Gateway trong 1 AZ hoặc tạo sau tùy theo phương án triển khai.
- Không sử dụng VPC Endpoints.

Hệ thống sử dụng ba Security Groups theo mô hình bảo mật nhiều tầng:

```text
Internet
    ↓
ALB Security Group
    ↓
ECS Tasks Security Group
    ↓
RDS Security Group
```

Luồng truy cập được giới hạn theo nguyên tắc **Defense in Depth** và **Least Privilege**:

- Internet → ALB: Port `80/443`.
- ALB → ECS Tasks: Port `3000/3001/3002`.
- ECS Tasks → RDS: Port `3306`.

## 2. Nội dung thực hành

Thực hiện lần lượt các phần sau:

- **5.4.1 Tạo VPC**
- **5.4.2 Cấu hình Security Groups**

## 3. Kết quả mong đợi

Sau khi hoàn thành bước này:

- VPC `project-vpc` được tạo thành công với CIDR `10.0.0.0/16`.
- VPC có 2 Availability Zones, 2 Public Subnets và 2 Private Subnets.
- Ba Security Groups `alb-sg`, `ecs-tasks-sg` và `rds-sg` được tạo và cấu hình.
- ALB có thể nhận traffic HTTP/HTTPS từ Internet.
- ECS Tasks chỉ nhận traffic từ ALB trên các port `3000`, `3001`, `3002`.
- RDS MySQL chỉ cho phép kết nối từ ECS Tasks trên port `3306`.
- Networking layer sẵn sàng cho bước triển khai Amazon RDS tiếp theo.