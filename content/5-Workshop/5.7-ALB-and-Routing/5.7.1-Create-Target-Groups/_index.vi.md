---
title : "Tạo Target Groups"
date : 2026-09-01
weight : 1
chapter : false
pre : " <b> 5.7.1. </b> "
---

## 1. Tổng quan

Trong bước này, tạo ba **Target Groups** để ALB có thể định tuyến traffic tới ba microservices chạy trên Amazon ECS Fargate.

Do ECS Fargate sử dụng network mode `awsvpc`, Target Type bắt buộc phải chọn **IP addresses** thay vì **Instances**.

Ba Target Groups được tạo tương ứng với:

| Target Group | Service | Protocol | Port | Health Check |
|---|---|---|---:|---|
| `tg-gateway` | Gateway | HTTP | `3000` | `/api/auth/health` |
| `tg-worker` | Worker | HTTP | `3001` | `/api/products/health` |
| `tg-order` | Order | HTTP | `3002` | `/api/orders/health` |

Không đăng ký IP thủ công trong bước này. Khi ECS Services được tạo và các Tasks chạy, ECS sẽ tự động đăng ký IP của các Tasks vào Target Groups.

---

## 2. Tạo Target Group cho Gateway

Truy cập:

**AWS Console → EC2 → Load Balancing → Target Groups → Create target group**

### 2.1. Basic configuration

Thiết lập:

- **Choose a target type:** `IP addresses`
- **Target group name:** `tg-gateway`
- **Protocol:** `HTTP`
- **Port:** `3000`
- **IP address type:** `IPv4`
- **VPC:** `project-vpc`

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg1.png)

### 2.2. Health checks

Cấu hình:

- **Health check protocol:** `HTTP`
- **Health check path:** `/api/auth/health`

Các thông số Health Check còn lại có thể giữ giá trị mặc định.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg2.png)

### 2.3. Register targets

Tại bước **Register targets**:

- Không nhập IP Address.
- Không đăng ký target thủ công.
- Bấm **Next** hoặc **Create target group** tùy giao diện AWS.

Sau khi ECS Service được tạo, Gateway Task sẽ tự động được đăng ký vào `tg-gateway`.

---

## 3. Tạo Target Group cho Worker

Thực hiện lại:

**EC2 → Load Balancing → Target Groups → Create target group**

Thiết lập:

- **Choose a target type:** `IP addresses`
- **Target group name:** `tg-worker`
- **Protocol:** `HTTP`
- **Port:** `3001`
- **IP address type:** `IPv4`
- **VPC:** `project-vpc`

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg3.png)

### Health Check

- **Health check protocol:** `HTTP`
- **Health check path:** `/api/products/health`

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg4.png)

Tại **Register targets**, không đăng ký IP thủ công.

Bấm **Create target group**.


---

## 4. Tạo Target Group cho Order

Thực hiện lại:

**EC2 → Load Balancing → Target Groups → Create target group**

Thiết lập:

- **Choose a target type:** `IP addresses`
- **Target group name:** `tg-order`
- **Protocol:** `HTTP`
- **Port:** `3002`
- **IP address type:** `IPv4`
- **VPC:** `project-vpc`

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg5.png)

### Health Check

- **Health check protocol:** `HTTP`
- **Health check path:** `/api/orders/health`

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg6.png)

Tại **Register targets**, không đăng ký IP thủ công.

Bấm **Create target group**.

---

## 5. Kiểm tra các Target Groups

Sau khi tạo xong, truy cập:

**EC2 → Load Balancing → Target Groups**

Kiểm tra có đủ ba Target Groups:

| Target Group | Port | Target Type | Health Check |
|---|---:|---|---|
| `tg-gateway` | `3000` | IP | `/api/auth/health` |
| `tg-worker` | `3001` | IP | `/api/products/health` |
| `tg-order` | `3002` | IP | `/api/orders/health` |

Ở thời điểm này, mục **Targets** có thể chưa có target hoặc chưa có trạng thái `Healthy`. Đây là điều bình thường vì ECS Services chưa được tạo.

Sau khi hoàn thành bước **5.7.4 Khởi tạo ECS Services**, các ECS Tasks sẽ được tự động đăng ký vào Target Groups.

---

## 6. Luồng hoạt động

Sau khi hoàn thành toàn bộ Step 5, traffic sẽ đi theo mô hình:

```text
Internet
   |
   v
Application Load Balancer
project-alb : 80
   |
   +---- /api/auth* ------> tg-gateway ------> Gateway : 3000
   |
   +---- /api/products* --> tg-worker  ------> Worker  : 3001
   |
   +---- /api/orders* ----> tg-order   ------> Order   : 3002
```

Các ECS Tasks chạy trong **Private Subnets** và Target Groups sử dụng địa chỉ IP của các Tasks.

---

## 7. Kết quả mong đợi

Sau khi hoàn thành bước này:

- Đã tạo thành công `tg-gateway`.
- Đã tạo thành công `tg-worker`.
- Đã tạo thành công `tg-order`.
- Cả ba Target Groups đều sử dụng Target Type **IP addresses**.
- Gateway sử dụng port `3000`.
- Worker sử dụng port `3001`.
- Order sử dụng port `3002`.
- Health Check của mỗi service được cấu hình đúng endpoint.
- Không có IP nào được đăng ký thủ công.
- Các Target Groups đã sẵn sàng để liên kết với ALB và ECS Services ở các bước tiếp theo.