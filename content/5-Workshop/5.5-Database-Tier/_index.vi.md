---
title : "Database Tier"
date : 2026-08-30
weight : 5
chapter : false
pre : " <b> 5.5. </b> "
---

### Mục tiêu

Khởi tạo tầng dữ liệu cho hệ thống Microservices bằng Amazon RDS MySQL, triển khai database trong Private Subnet và bảo vệ thông tin đăng nhập bằng AWS Secrets Manager.

---

## 1. Tổng quan

Trong bước này, tầng dữ liệu của hệ thống được triển khai trên **Amazon RDS for MySQL** trong **Private Subnets** của `project-vpc`.

Database được cấu hình để không truy cập trực tiếp từ Internet thông qua thiết lập **Public Access: No** và sử dụng `rds-sg` để chỉ cho phép kết nối MySQL từ các ECS Tasks.

Ngoài ra, thông tin xác thực của database được lưu trữ trên **AWS Secrets Manager** thay vì hardcode trong source code hoặc Docker Image.

Các microservices cần truy cập database như **Worker Service** và **Order Service** sẽ sử dụng các Environment Variables để kết nối tới RDS MySQL.

---

## 2. Nội dung thực hành

Thực hiện lần lượt các phần sau:

- **5.5.1 Cấu hình DB Subnet Group**
- **5.5.2 Khởi tạo Amazon RDS MySQL**
- **5.5.3 Cấu hình AWS Secrets Manager**

---

## 3. Kết quả mong đợi

Sau khi hoàn thành bước này, hệ thống sẽ có:

- DB Subnet Group sử dụng 2 Private Subnets thuộc 2 Availability Zones.
- Amazon RDS MySQL được triển khai trong `project-vpc`.
- RDS sử dụng `rds-sg` và chỉ cho phép kết nối MySQL trên port `3306` từ `ecs-tasks-sg`.
- RDS được cấu hình **Public Access: No**, đảm bảo database không được truy cập trực tiếp từ Internet.
- Database `microservices_db` được khởi tạo cho hệ thống.
- Thông tin đăng nhập RDS được lưu trữ an toàn trên AWS Secrets Manager.
- Secret ARN được lưu lại để sử dụng trong ECS Task Definition ở các bước tiếp theo.
- Tầng dữ liệu sẵn sàng để triển khai Amazon ECR và Amazon ECS Fargate.