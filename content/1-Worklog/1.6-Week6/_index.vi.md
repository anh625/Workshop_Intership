---
title: "Worklog - Tuần 6"
date: 2026-08-22
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

- Tìm hiểu công nghệ Container hóa (Docker) và kho chứa ảnh Container Amazon Elastic Container Registry (ECR).
- Nắm vững kiến trúc điều phối Container với dịch vụ Amazon Elastic Container Service (ECS).
- Triển khai ứng dụng Web Microservices dạng Serverless Container sử dụng AWS Fargate.
- Cấu hình ECS Service định tuyến qua Application Load Balancer (ALB) theo từng Path-based Routing cho các dịch vụ Microservices.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 7 | - Tìm hiểu lý thuyết kiến trúc Microservices và Containerization với Docker.<br>- Tìm hiểu kiến trúc Amazon ECS: Cluster, Task Definition, Task, Service và Fargate Launch Type. | 22/08/2026 | 22/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| 2 | - Viết Dockerfile đóng gói các thành phần Microservices (Frontend UI, Product Service, Order Service).<br>- Build và kiểm thử chạy Container ổn định trên môi trường máy trạm local. | 24/08/2026 | 24/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | - Tạo Repository trên Amazon ECR.<br>- Xác thực Docker CLI với AWS ECR và push các Docker Images đã build lên kho chứa ECR. | 25/08/2026 | 25/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| 4 | - Khởi tạo ECS Cluster sử dụng hạ tầng AWS Fargate.<br>- Tạo ECS Task Definitions thiết lập CPU/RAM, Environment Variables, Logging (awslogs) và chỉ định Container Image từ ECR. | 26/08/2026 | 26/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| 5 | - Khởi tạo ECS Services, liên kết với Application Load Balancer sử dụng Path-based Routing (/api/products, /api/orders).<br>- Kiểm thử hoạt động giao tiếp độc lập giữa các Microservices. | 27/08/2026 | 27/08/2026 | https://cloudjourney.awsstudygroup.com/ |

### Kết quả đạt được tuần 6:

- Đóng gói toàn bộ mã nguồn ứng dụng theo kiến trúc Microservices thành các Docker Container chuẩn hóa.
- Quản lý và phân phối Docker Image an toàn qua kho lưu trữ Amazon ECR.
- Vận hành thành công hệ thống Microservices trên Amazon ECS Fargate không cần quản lý máy chủ nền tảng.