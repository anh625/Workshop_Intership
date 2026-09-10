---
title : "Chuẩn bị mã nguồn"
date : 2026-08-30
weight : 3
chapter : false
pre : " <b> 5.3. </b> "
---

### Mục tiêu

Chuẩn bị mã nguồn cho hệ thống Web Microservices, chuẩn hóa ba microservices và Docker hóa từng service để sẵn sàng triển khai trên AWS.

---

## 1. Tổng quan

Trong bước này, mã nguồn của hệ thống được chuẩn bị và tổ chức thành ba microservices độc lập:

- **Gateway Service** — chạy trên port `3000`.
- **Worker Service** — chạy trên port `3001`.
- **Order Service** — chạy trên port `3002`.

Các service được xây dựng bằng **Node.js + Express** và được Docker hóa bằng base image `node:22-slim`.

Mỗi service được bổ sung một **Health Check Endpoint** để phục vụ việc kiểm tra trạng thái container và cấu hình Health Check cho **Application Load Balancer (ALB)**.

Ngoài ra, **Worker** và **Order** được chuẩn bị để kết nối tới **Amazon RDS MySQL** thông qua các Environment Variables. Hai service sử dụng `mysql2/promise` và Connection Pool để thực hiện kết nối database.

Sau khi hoàn tất việc chuẩn bị và kiểm thử local, source code sẽ được đẩy lên GitHub Repository để sử dụng trong các bước triển khai AWS và CI/CD tiếp theo.

---

## 2. Cấu hình các Microservices

Thực hiện lần lượt các phần sau:

- **5.3.1 Chuẩn bị môi trường**
- **5.3.2 Cấu trúc dự án**
- **5.3.3 Service Gateway**
- **5.3.4 Service Worker**
- **5.3.5 Service Order**
- **5.3.6 Docker Container Testing**
- **5.3.7 Đẩy mã nguồn lên GitHub**

---

## 3. Thông tin các Service

| Service | Port | Health Check | Database |
|---|---:|---|---|
| Gateway | `3000` | `/api/auth/health` | - |
| Worker | `3001` | `/api/products/health` | Amazon RDS MySQL |
| Order | `3002` | `/api/orders/health` | Amazon RDS MySQL |

---

## 4. Kết quả mong đợi

Sau khi hoàn thành bước này, hệ thống sẽ có:

- Mã nguồn của ba microservices được tổ chức độc lập.
- Dockerfile cho từng microservice.
- Health Check Endpoint cho từng service.
- Worker và Order được chuẩn bị để kết nối Amazon RDS MySQL.
- Docker Image cho Gateway, Worker và Order có thể được build trên môi trường local.
- Các container có thể được chạy và kiểm tra độc lập.
- `buildspec.yml` được chuẩn bị cho quá trình build và push Docker Image lên Amazon ECR.
- Source code được chuẩn bị để push lên GitHub.
- Hệ thống sẵn sàng cho các bước triển khai hạ tầng AWS tiếp theo.