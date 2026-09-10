---
title : "Tạo ECS Task Definitions"
date : 2026-08-30
weight : 5
chapter : false
pre : " <b> 5.6.5. </b> "
---

## 1. Tổng quan

ECS Task Definition được sử dụng để định nghĩa cách mỗi microservice chạy trên Amazon ECS Fargate.

Hệ thống sử dụng ba Task Definition:

| Microservice | Task Definition | Container | Port |
|---|---|---|---:|
| Gateway | `gateway-task` | `gateway-container` | `3000` |
| Worker | `worker-task` | `worker-container` | `3001` |
| Order | `order-task` | `order-container` | `3002` |

Các Task Definition sử dụng Docker Images đã được push lên Amazon ECR trong phần **5.6.2 Đẩy Docker Images lên Amazon ECR**.

---

## 2. Tạo Gateway Task Definition

Truy cập:

```text
Amazon ECS
→ Task definitions
→ Create new task definition
```

Chọn:

```text
Create new task definition
```

### Bước 1: Cấu hình Task Definition

Cấu hình:

| Thuộc tính | Giá trị |
|---|---|
| Task definition family | `gateway-task` |
| Launch type | AWS Fargate |
| Operating system | Linux |
| Architecture | X86_64 |
| CPU | `0.25 vCPU` |
| Memory | `0.5 GB` |
| Task execution role | `ecsTaskExecutionRole-custom` |
| Task role | Để trống |

Task Execution Role là Role đã được tạo trong phần **5.6.3 Cấu hình IAM Roles cho ECS**.

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task1.png)

---

### Bước 2: Cấu hình Gateway Container

Thêm Container:

```text
Container name:
gateway-container
```

Image URI:

```text
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/gateway-repo:latest
```

Container Port:

```text
3000
```

Protocol:

```text
TCP
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task2.png)

Cấu hình Environment Variable:

| Name | Value |
|---|---|
| `PORT` | `3000` |

Nếu Gateway cần giao tiếp với Worker Service, có thể cấu hình thêm:

| Name | Value |
|---|---|
| `SERVICE_URL` | Worker Service URL |

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task3.png)

---

### Bước 3: Cấu hình CloudWatch Logs

Cấu hình Log Driver:

```text
awslogs
```

Log Group:

```text
/ecs/gateway-task
```

AWS Region:

```text
ap-southeast-1
```

Log Stream Prefix:

```text
ecs
```

CloudWatch Logs được sử dụng để theo dõi trạng thái và lỗi của Gateway Container.

Sau đó chọn:

```text
Create
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task4.png)

---

## 3. Tạo Worker Task Definition

Tạo Task Definition mới:

```text
Amazon ECS
→ Task definitions
→ Create new task definition
```

### Bước 1: Cấu hình Task Definition

| Thuộc tính | Giá trị |
|---|---|
| Task definition family | `worker-task` |
| Launch type | AWS Fargate |
| Operating system | Linux |
| Architecture | X86_64 |
| CPU | `0.25 vCPU` |
| Memory | `0.5 GB` |
| Task execution role | `ecsTaskExecutionRole-custom` |
| Task role | Để trống |

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task5.png)

---

### Bước 2: Cấu hình Worker Container

Container name:

```text
worker-container
```

Image URI:

```text
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/worker-repo:latest
```

Container Port:

```text
3001
```

Protocol:

```text
TCP
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task6.png)

---

### Bước 3: Cấu hình Environment Variables

Worker Service cần các biến môi trường để kết nối tới Amazon RDS MySQL:

| Name | Value |
|---|---|
| `PORT` | `3001` |
| `DB_HOST` | RDS Endpoint |
| `DB_USER` | `admin` |
| `DB_NAME` | `microservices_db` |
| `DB_PORT` | `3306` |
| `DB_PASSWORD` | `Secret ARN (vd: arn:aws:secretsmanager:ap-southeast-1:xxxx:secret:project/mysql/credentials-xxxx:password::)` |

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task7.png)

---

### Bước 4: Cấu hình CloudWatch Logs

Sử dụng Log Driver:

```text
awslogs
```

Log Group:

```text
/ecs/worker-task
```

Region:

```text
ap-southeast-1
```

Log Stream Prefix:

```text
ecs
```

Sau đó chọn:

```text
Create
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task8.png)

---

## 4. Tạo Order Task Definition

Tạo Task Definition mới:

```text
Amazon ECS
→ Task definitions
→ Create new task definition
```

### Bước 1: Cấu hình Task Definition

| Thuộc tính | Giá trị |
|---|---|
| Task definition family | `order-task` |
| Launch type | AWS Fargate |
| Operating system | Linux |
| Architecture | X86_64 |
| CPU | `0.25 vCPU` |
| Memory | `0.5 GB` |
| Task execution role | `ecsTaskExecutionRole-custom` |
| Task role | Để trống |

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task9.png)

---

### Bước 2: Cấu hình Order Container

Container name:

```text
order-container
```

Image URI:

```text
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/order-repo:latest
```

Container Port:

```text
3002
```

Protocol:

```text
TCP
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task10.png)

---

### Bước 3: Cấu hình Environment Variables

Order Service sử dụng các Environment Variables sau:

| Name | Value |
|---|---|
| `PORT` | `3002` |
| `DB_HOST` | RDS Endpoint |
| `DB_USER` | `admin` |
| `DB_NAME` | `microservices_db` |
| `DB_PORT` | `3306` |
| `DB_PASSWORD` | `Secret ARN (vd: arn:aws:secretsmanager:ap-southeast-1:xxxx:secret:project/mysql/credentials-xxxx:password::)` |

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task11.png)

---

### Bước 4: Cấu hình CloudWatch Logs

Log Driver:

```text
awslogs
```

Log Group:

```text
/ecs/order-task
```

Region:

```text
ap-southeast-1
```

Log Stream Prefix:

```text
ecs
```

Sau đó chọn:

```text
Create
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/task12.png)

---

## 5. Kiểm tra các ECS Task Definitions

Sau khi tạo tất cả Task Definitions, truy cập:

```text
Amazon ECS
→ Task definitions
```

Kiểm tra ba Task Definitions:

| Task Definition | Image | Port | Database |
|---|---|---:|---|
| `gateway-task` | `gateway-repo:latest` | `3000` | Không |
| `worker-task` | `worker-repo:latest` | `3001` | RDS MySQL |
| `order-task` | `order-repo:latest` | `3002` | RDS MySQL |

Kiểm tra Execution Role:

```text
ecsTaskExecutionRole-custom
```

Kiểm tra Worker và Order có các biến:

```text
DB_HOST
DB_USER
DB_PASSWORD
DB_NAME
DB_PORT
DB_PASSWORD
```

Trong đó `DB_PASSWORD` phải được lấy từ AWS Secrets Manager.

---

## 6. Kiểm tra bằng AWS CLI

Liệt kê các Task Definitions:

```bash
aws ecs list-task-definitions \
  --region ap-southeast-1
```

Kiểm tra Gateway Task Definition:

```bash
aws ecs describe-task-definition \
  --task-definition gateway-task \
  --region ap-southeast-1
```

Kiểm tra Worker Task Definition:

```bash
aws ecs describe-task-definition \
  --task-definition worker-task \
  --region ap-southeast-1
```

Kiểm tra Order Task Definition:

```bash
aws ecs describe-task-definition \
  --task-definition order-task \
  --region ap-southeast-1
```

---

## 7. Kiểm tra kết nối giữa các thành phần

Kiến trúc triển khai các Task được chuẩn bị như sau:

```text
                    Amazon ECS Cluster
                           │
                     AWS Fargate
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
     Gateway Task     Worker Task      Order Task
       :3000             :3001            :3002
                          │                │
                          └───────┬────────┘
                                  │
                                  ▼
                         Amazon RDS MySQL
                              :3306
                                  ▲
                                  │
                       AWS Secrets Manager
```

Gateway, Worker và Order sử dụng Docker Images được lưu trữ trên Amazon ECR.

Worker và Order sử dụng RDS MySQL làm database backend và lấy database password từ AWS Secrets Manager.

---

## 8. Kết quả mong đợi

Sau khi hoàn thành phần này:

- ECS Task Definition `gateway-task` được tạo thành công.
- ECS Task Definition `worker-task` được tạo thành công.
- ECS Task Definition `order-task` được tạo thành công.
- Cả ba Task Definition đều sử dụng AWS Fargate.
- Gateway sử dụng Docker Image từ `gateway-repo:latest`.
- Worker sử dụng Docker Image từ `worker-repo:latest`.
- Order sử dụng Docker Image từ `order-repo:latest`.
- Gateway sử dụng port `3000`.
- Worker sử dụng port `3001`.
- Order sử dụng port `3002`.
- Worker và Order được cấu hình kết nối tới Amazon RDS MySQL.
- Database password được lấy từ AWS Secrets Manager.
- Các Task Definition sử dụng `ecsTaskExecutionRole-custom`.
- CloudWatch Logs được cấu hình cho các Container.
- Các Task Definition đã sẵn sàng để tạo ECS Services và kết nối với Application Load Balancer trong bước tiếp theo.