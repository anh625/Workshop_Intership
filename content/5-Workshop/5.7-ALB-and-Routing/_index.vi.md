---
title : "ALB và Path-based Routing"
date : 2026-09-01
weight : 7
chapter : false
pre : " <b> 5.7. </b> "
---

### Mục tiêu

Cấu hình **Application Load Balancer (ALB)** để tiếp nhận traffic từ Internet và định tuyến request tới ba microservices chạy trên **Amazon ECS Fargate** trong Private Subnets.

Hệ thống sử dụng **Path-based Routing** để phân phối request tới đúng service dựa trên URL path.

---

## 1. Tổng quan

Trong bước này, hệ thống được cấu hình để traffic từ Internet đi qua **Application Load Balancer (ALB)** trước khi đến các ECS Tasks đang chạy trong Private Subnets.

Hệ thống sử dụng ba **Target Groups** tương ứng với ba microservices:

- `tg-gateway` — Gateway Service, port `3000`.
- `tg-worker` — Worker / Product Service, port `3001`.
- `tg-order` — Order Service, port `3002`.

Do ECS Fargate sử dụng network mode `awsvpc`, Target Type của các Target Groups phải được cấu hình là **IP addresses** thay vì Instances.

ALB `project-alb` được triển khai tại hai Public Subnets và sử dụng `alb-sg`. ALB lắng nghe HTTP trên port `80` và thực hiện định tuyến request dựa trên URL path.

Các ECS Services được triển khai trong hai Private Subnets, sử dụng `ecs-tasks-sg` và tắt **Auto-assign public IP**. Mỗi service được liên kết với Target Group tương ứng.

---

## 2. Nội dung thực hành

Thực hiện lần lượt các phần sau:

- **5.7.1 Tạo Target Groups**
- **5.7.2 Khởi tạo Application Load Balancer**
- **5.7.3 Cấu hình Path-based Routing**
- **5.7.4 Khởi tạo ECS Services**
- **5.7.5 Kiểm tra và nghiệm thu ALB**

---

## 3. Sơ đồ định tuyến

| Request Path | Target Group | Service | Port |
|---|---|---|---:|
| `/api/auth*` | `tg-gateway` | Gateway | `3000` |
| `/api/products*` | `tg-worker` | Worker | `3001` |
| `/api/orders*` | `tg-order` | Order | `3002` |
| `/` | `tg-gateway` | Gateway | `3000` |

Các request được phân phối theo URL path:

- `/api/auth*` → `tg-gateway` → Gateway Service.
- `/api/products*` → `tg-worker` → Worker Service.
- `/api/orders*` → `tg-order` → Order Service.
- Request `/` sử dụng default rule và chuyển tới `tg-gateway`.

---

## 4. Thông tin tài nguyên

| Thành phần | Tên / Giá trị |
|---|---|
| Application Load Balancer | `project-alb` |
| Scheme | Internet-facing |
| Listener | HTTP : `80` |
| Security Group | `alb-sg` |
| Gateway Target Group | `tg-gateway` |
| Worker Target Group | `tg-worker` |
| Order Target Group | `tg-order` |
| Gateway Port | `3000` |
| Worker Port | `3001` |
| Order Port | `3002` |
| ECS Cluster | `project-ecs-cluster` |
| Gateway Service | `gateway-service` |
| Worker Service | `worker-service` |
| Order Service | `order-service` |

---

## 5. Kết quả mong đợi

Sau khi hoàn thành bước này, hệ thống sẽ có:

- Ba Target Groups sử dụng Target Type `IP addresses`.
- `tg-gateway` kiểm tra Health Check tại `/api/auth/health`.
- `tg-worker` kiểm tra Health Check tại `/api/products/health`.
- `tg-order` kiểm tra Health Check tại `/api/orders/health`.
- Application Load Balancer `project-alb` hoạt động tại các Public Subnets.
- Listener HTTP port `80` hoạt động bình thường.
- Path-based Routing phân phối request tới đúng microservice.
- Ba ECS Services chạy Fargate trong Private Subnets.
- Các ECS Tasks sử dụng `ecs-tasks-sg` và không có Public IP.
- Cả ba Target Groups chuyển sang trạng thái **Healthy**.
- Các endpoint `/api/auth/health`, `/api/products/health` và `/api/orders/health` trả về HTTP `200 OK` thông qua DNS của ALB.