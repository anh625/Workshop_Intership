---
title : "Cấu hình Security Groups"
date : 2026-08-30
weight : 2
chapter : false
pre : " <b> 5.4.2. </b> "
---

## 1. Chuẩn bị

Mở **AWS Management Console**, tìm kiếm và truy cập dịch vụ **VPC**.

Tại thanh điều hướng bên trái, chọn:

**Security → Security groups**

Đảm bảo đang sử dụng đúng AWS Region:

```text
ap-southeast-1 (Singapore)
```

Hệ thống sử dụng ba Security Groups theo thứ tự:

```text
alb-sg → ecs-tasks-sg → rds-sg
```

Thứ tự này cần được giữ nguyên vì `ecs-tasks-sg` sử dụng `alb-sg` làm nguồn Inbound Rule, và `rds-sg` sử dụng `ecs-tasks-sg` làm nguồn.

---

## 2. Tạo Security Group cho ALB

Security Group `alb-sg` bảo vệ **Application Load Balancer**, đóng vai trò cửa ngõ Public của hệ thống và tiếp nhận traffic từ Internet.

### 2.1. Basic Details

Nhấp **Create security group** và cấu hình:

| Parameter | Value |
|---|---|
| Security group name | `alb-sg` |
| Description | `Security group for Application Load Balancer` |
| VPC | `project-vpc` |

### 2.2. Inbound Rules

Thêm hai Inbound Rules:

| Type | Port | Source | Description |
|---|---:|---|---|
| HTTP | `80` | `0.0.0.0/0` | Allow HTTP from internet |
| HTTPS | `443` | `0.0.0.0/0` | Allow HTTPS from internet |

### 2.3. Outbound Rules

Giữ cấu hình mặc định:

```text
All traffic → 0.0.0.0/0
```

Nhấp **Create security group**.

Lưu lại Security Group ID có dạng:

```text
sg-xxxxxx
```

![Create Secret](/images/5-Workshop/5.4-Networking/sg-alb.png)

---

## 3. Tạo Security Group cho ECS Tasks

Security Group `ecs-tasks-sg` bảo vệ các container **ECS Fargate Tasks** trong Private Subnets.

Chỉ cho phép traffic từ ALB đến ba microservices:

- Gateway: port `3000`.
- Worker: port `3001`.
- Order: port `3002`.

### 3.1. Basic Details

Nhấp **Create security group** và cấu hình:

| Parameter | Value |
|---|---|
| Security group name | `ecs-tasks-sg` |
| Description | `Security group for ECS Fargate microservices tasks` |
| VPC | `project-vpc` |

### 3.2. Inbound Rules

Thêm ba Inbound Rules:

| Service | Type | Port | Source | Description |
|---|---|---:|---|---|
| Gateway | Custom TCP | `3000` | `alb-sg` | Allow traffic from ALB to Gateway |
| Worker | Custom TCP | `3001` | `alb-sg` | Allow traffic from ALB to Worker |
| Order | Custom TCP | `3002` | `alb-sg` | Allow traffic from ALB to Order |

Tại **Source**, chọn **Custom** và sử dụng Security Group `alb-sg`.

Không sử dụng `0.0.0.0/0` cho các rule này vì ECS Tasks chỉ được phép nhận traffic từ ALB.

### 3.3. Outbound Rules

Giữ cấu hình mặc định:

```text
All traffic → 0.0.0.0/0
```

Cấu hình này cho phép ECS Tasks thực hiện các kết nối outbound cần thiết, chẳng hạn như kéo container image hoặc gọi các API bên ngoài.

Nhấp **Create security group**.

Lưu lại Security Group ID:

```text
sg-yyyyyy
```

![Create Secret](/images/5-Workshop/5.4-Networking/sg-ecs.png)

---

## 4. Tạo Security Group cho RDS

Security Group `rds-sg` bảo vệ database và chỉ cho phép các ECS Tasks kết nối tới RDS MySQL.

### 4.1. Basic Details

Nhấp **Create security group** và cấu hình:

| Parameter | Value |
|---|---|
| Security group name | `rds-sg` |
| Description | `Security group for RDS database instance` |
| VPC | `project-vpc` |

### 4.2. Inbound Rules

Đối với Amazon RDS MySQL, thêm rule:

| Type | Port | Source | Description |
|---|---:|---|---|
| MySQL/Aurora | `3306` | `ecs-tasks-sg` | Allow MySQL access only from ECS tasks |

Tại **Source**, chọn **Custom** và sử dụng Security Group:

```text
ecs-tasks-sg
```

Điều này đảm bảo database không nhận kết nối trực tiếp từ Internet.

### 4.3. Outbound Rules

Giữ cấu hình mặc định.

Nhấp **Create security group**.

![Create Secret](/images/5-Workshop/5.4-Networking/sg-rds.png)

---

## 5. Kiểm tra Security Group Configuration

Sau khi tạo ba Security Groups, kiểm tra lại cấu hình:

| Security Group | Inbound | Source | Outbound |
|---|---|---|---|
| `alb-sg` | HTTP `80`, HTTPS `443` | `0.0.0.0/0` | All Traffic |
| `ecs-tasks-sg` | TCP `3000`, `3001`, `3002` | `alb-sg` | All Traffic |
| `rds-sg` | MySQL `3306` | `ecs-tasks-sg` | All Traffic |

Luồng traffic cuối cùng:

```text
Internet
    |
    | 80 / 443
    v
alb-sg
    |
    | 3000 / 3001 / 3002
    v
ecs-tasks-sg
    |
    | 3306
    v
rds-sg
```

Không được cấu hình:

```text
Internet → ECS Tasks
Internet → RDS
ALB → RDS
```

---

## 6. Kết quả mong đợi

Sau khi hoàn thành:

- `alb-sg` được tạo trong `project-vpc`.
- `ecs-tasks-sg` được tạo trong `project-vpc`.
- `rds-sg` được tạo trong `project-vpc`.
- ALB nhận HTTP/HTTPS traffic từ Internet trên port `80/443`.
- ECS Tasks chỉ nhận traffic từ `alb-sg` trên port `3000`, `3001`, `3002`.
- RDS MySQL chỉ nhận traffic từ `ecs-tasks-sg` trên port `3306`.
- Không cho phép Internet truy cập trực tiếp ECS Tasks hoặc RDS.
- Security Groups hoàn tất và sẵn sàng cho các bước triển khai ECS và RDS tiếp theo.