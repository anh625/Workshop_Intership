---
title : "Khởi tạo ECS Services"
date : 2026-09-01
weight : 4
chapter : false
pre : " <b> 5.7.4. </b> "
---

## 1. Khởi tạo Gateway ECS Service

Truy cập:

**AWS Console → ECS → Clusters**

Chọn:

```text
project-ecs-cluster
```

Chọn:

**Services → Create**

### 1.1. Cấu hình Environment

Chọn:

**Compute options**

- Launch type: `Fargate`
- Platform version: `LATEST`

Tại phần **Application type**:

```text
Service
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs1.png)

### 1.2. Cấu hình Service 

Chọn Task Definition:

```text
gateway-task
```

Service name:

```text
gateway-service
```

Desired tasks:

```text
1
```

Có thể sử dụng `2` tasks nếu muốn kiểm tra khả năng phân phối traffic và High Availability.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs2.png)

### 1.3. Cấu hình Networking

Tại phần **Networking**:

VPC:

```text
project-vpc
```

Subnets:

```text
Private Subnet 1
Private Subnet 2
```

Security Group:

```text
ecs-tasks-sg
```

Public IP:

```text
OFF
```

ECS Task không được cấp Public IP vì traffic từ Internet sẽ đi qua Application Load Balancer.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs3.png)

### 1.4. Cấu hình Load Balancing

Chọn:

**Use load balancing**

Load Balancer:

```text
project-alb
```

Container:

```text
gateway-container : 3000
```

Target Group:

```text
tg-gateway
```

Listener:

```text
HTTP : 80
```

Service sẽ đăng ký IP của ECS Task vào `tg-gateway`.

Luồng traffic:

```text
Internet
    |
    v
project-alb : 80
    |
    v
tg-gateway
    |
    v
gateway-service
    |
    v
Gateway Container : 3000
```

Sau đó chọn:

**Create**

Chờ ECS tạo Service và khởi chạy Task.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs4.png)

---

## 2. Khởi tạo Worker ECS Service

Tại:

**ECS → Clusters → project-ecs-cluster → Services → Create**

### 2.1. Cấu hình Service

Launch type:

```text
Fargate
```

Task Definition:

```text
worker-task
```

Service name:

```text
worker-service
```

Desired tasks:

```text
1
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs5.png)

### 2.2. Cấu hình Networking

VPC:

```text
project-vpc
```

Subnets:

```text
Private Subnet 1
Private Subnet 2
```

Security Group:

```text
ecs-tasks-sg
```

Public IP:

```text
OFF
```

Worker Container chỉ nhận traffic từ Application Load Balancer thông qua `ecs-tasks-sg`.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs6.png)

### 2.3. Cấu hình Load Balancing

Load Balancer:

```text
project-alb
```

Container:

```text
worker-container : 3001
```

Target Group:

```text
tg-worker
```

Listener:

```text
HTTP : 80
```

Service sẽ tự động đăng ký ECS Task vào Target Group `tg-worker`.

Luồng traffic:

```text
Internet
    |
    v
project-alb : 80
    |
    v
/api/products*
    |
    v
tg-worker
    |
    v
worker-service
    |
    v
Worker Container : 3001
```

Chọn:

**Create**

Chờ Worker Task chuyển sang trạng thái:

```text
RUNNING
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs7.png)

---

## 3. Khởi tạo Order ECS Service

Tại:

**ECS → Clusters → project-ecs-cluster → Services → Create**

### 3.1. Cấu hình Service

Launch type:

```text
Fargate
```

Task Definition:

```text
order-task
```

Service name:

```text
order-service
```

Desired tasks:

```text
1
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs8.png)

### 3.2. Cấu hình Networking

VPC:

```text
project-vpc
```

Subnets:

```text
Private Subnet 1
Private Subnet 2
```

Security Group:

```text
ecs-tasks-sg
```

Public IP:

```text
OFF
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs9.png)

### 3.3. Cấu hình Load Balancing

Load Balancer:

```text
project-alb
```

Container:

```text
order-container : 3002
```

Target Group:

```text
tg-order
```

Listener:

```text
HTTP : 80
```

Service sẽ đăng ký ECS Task vào Target Group `tg-order`.

Luồng traffic:

```text
Internet
    |
    v
project-alb : 80
    |
    v
/api/orders*
    |
    v
tg-order
    |
    v
order-service
    |
    v
Order Container : 3002
```

Chọn:

**Create**

Chờ Order Task chuyển sang:

```text
RUNNING
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/ecs10.png)

---

## 4. Kiểm tra ECS Services

Sau khi tạo cả ba Services, truy cập:

**ECS → Clusters → project-ecs-cluster → Services**

Cần có:

| Service | Task Definition | Container Port | Target Group | Desired |
|---|---|---:|---|---:|
| `gateway-service` | `gateway-task` | `3000` | `tg-gateway` | `1` |
| `worker-service` | `worker-task` | `3001` | `tg-worker` | `1` |
| `order-service` | `order-task` | `3002` | `tg-order` | `1` |

Kiểm tra trạng thái:

```text
gateway-service → Active
worker-service  → Active
order-service   → Active
```

---

## 5. Kiểm tra ECS Tasks

Chọn từng Service và mở tab:

**Tasks**

Kết quả mong đợi:

| Service | Task Status | Public IP |
|---|---|---|
| `gateway-service` | `RUNNING` | Không có |
| `worker-service` | `RUNNING` | Không có |
| `order-service` | `RUNNING` | Không có |

Việc không có Public IP là đúng với kiến trúc của hệ thống.

Traffic từ Internet phải đi theo luồng:

```text
Internet
   |
   v
Application Load Balancer
   |
   v
Private Subnets
   |
   +---- Gateway Task
   |
   +---- Worker Task
   |
   +---- Order Task
```

---

## 6. Kiểm tra Target Groups

Truy cập:

**AWS Console → EC2 → Target Groups**

Kiểm tra ba Target Groups:

### Gateway

```text
tg-gateway
```

Expected:

```text
Targets: 1
Status: Healthy
```

### Worker

```text
tg-worker
```

Expected:

```text
Targets: 1
Status: Healthy
```

### Order

```text
tg-order
```

Expected:

```text
Targets: 1
Status: Healthy
```

Nếu Target có trạng thái `Unhealthy`, kiểm tra:

- ECS Task có đang `RUNNING` hay không.
- Container có listen đúng port hay không.
- Health Check Path có chính xác hay không.
- `ecs-tasks-sg` có cho phép traffic từ `alb-sg` hay không.
- Container Port có khớp với Target Group hay không.

Các Health Check Path cần tương ứng:

| Target Group | Health Check |
|---|---|
| `tg-gateway` | `/api/auth/health` |
| `tg-worker` | `/api/products/health` |
| `tg-order` | `/api/orders/health` |

---

## 7. Kiểm tra Service Events

Trong từng ECS Service, mở:

**Events**

Kiểm tra quá trình khởi tạo Task.

Các trạng thái cần đạt:

```text
Task started
      |
      v
Task RUNNING
      |
      v
Registered with Target Group
      |
      v
Target HEALTHY
```

Nếu Task liên tục bị `STOPPED`, cần kiểm tra:

- ECS Task Definition.
- ECR Image URI.
- IAM Execution Role.
- CloudWatch Logs.
- Environment Variables.
- Secrets Manager.
- Security Groups.
- Network connectivity.

---

## 8. Kiểm tra CloudWatch Logs

Truy cập:

**AWS Console → CloudWatch → Logs → Log groups**

Kiểm tra các Log Group:

```text
/ecs/gateway-task
/ecs/worker-task
/ecs/order-task
```

Có thể mở Log Stream của từng Task để kiểm tra application logs.

Gateway dự kiến có log tương tự:

```text
Gateway service running on http://0.0.0.0:3000
```

Worker:

```text
Worker service running on http://0.0.0.0:3001
```

Order:

```text
Order service running on http://0.0.0.0:3002
```

---

## 9. Kiểm tra kết nối tới RDS

Worker và Order sử dụng các Environment Variables đã cấu hình trong Task Definition:

```text
DB_HOST
DB_USER
DB_PASSWORD
DB_NAME
DB_PORT
```

Trong đó:

```text
DB_HOST     = RDS Endpoint
DB_USER     = admin
DB_NAME     = microservices_db
DB_PORT     = 3306
DB_PASSWORD = AWS Secrets Manager
```

Luồng kết nối:

```text
Worker / Order ECS Task
          |
          v
AWS Secrets Manager
          |
          v
Database Credentials
          |
          v
RDS MySQL : 3306
```

Không lưu password RDS trực tiếp trong source code hoặc Docker Image.

---

## 10. Kiểm tra bằng ALB DNS

Truy cập:

**EC2 → Load Balancers → project-alb**

Copy:

```text
DNS name
```

Ví dụ:

```text
project-alb-123456789.ap-southeast-1.elb.amazonaws.com
```

Kiểm tra Gateway:

```powershell
curl.exe http://<ALB-DNS-NAME>/api/auth/health
```

Expected:

```json
{
  "status": "OK",
  "service": "gateway-auth"
}
```

Kiểm tra Worker:

```powershell
curl.exe http://<ALB-DNS-NAME>/api/products/health
```

Expected:

```json
{
  "status": "OK",
  "service": "worker-product"
}
```

Kiểm tra Order:

```powershell
curl.exe http://<ALB-DNS-NAME>/api/orders/health
```

Expected:

```json
{
  "status": "OK",
  "service": "order-service"
}
```

---

## 11. Kiểm tra Path-based Routing

Thực hiện các request:

```text
/api/auth/health
        |
        v
tg-gateway
        |
        v
Gateway : 3000
```

```text
/api/products/health
        |
        v
tg-worker
        |
        v
Worker : 3001
```

```text
/api/orders/health
        |
        v
tg-order
        |
        v
Order : 3002
```

Kết quả mong đợi:

| URL Path | Service | HTTP Status |
|---|---|---:|
| `/api/auth/health` | Gateway | `200` |
| `/api/products/health` | Worker | `200` |
| `/api/orders/health` | Order | `200` |

---

## 12. Kiểm tra bằng AWS CLI

Liệt kê ECS Services:

```powershell
aws ecs list-services `
  --cluster project-ecs-cluster `
  --region ap-southeast-1
```

Kiểm tra các Task đang chạy:

```powershell
aws ecs list-tasks `
  --cluster project-ecs-cluster `
  --region ap-southeast-1
```

Kiểm tra trạng thái Service:

```powershell
aws ecs describe-services `
  --cluster project-ecs-cluster `
  --services gateway-service worker-service order-service `
  --region ap-southeast-1
```

Kiểm tra Task:

```powershell
aws ecs describe-tasks `
  --cluster project-ecs-cluster `
  --tasks <TASK_ARN> `
  --region ap-southeast-1
```

---

## 13. Sơ đồ tổng thể sau khi tạo ECS Services

```text
                         Internet
                            |
                            v
                   +----------------+
                   |   project-alb   |
                   |    HTTP : 80    |
                   +----------------+
                            |
              +-------------+-------------+
              |             |             |
              v             v             v
       /api/auth*    /api/products*  /api/orders*
              |             |             |
              v             v             v
        tg-gateway      tg-worker      tg-order
              |             |             |
              v             v             v
       Gateway :3000   Worker :3001   Order :3002
              |             |             |
              |             +------+------+
              |                    |
              |                    v
              |              RDS MySQL :3306
              |                    ^
              |                    |
              +--------------> Secrets Manager
```

Các ECS Tasks được triển khai trong **Private Subnets** và không nhận traffic trực tiếp từ Internet.

---

## 14. Lưu ý về Network Connectivity

Các ECS Fargate Tasks trong Private Subnets cần có đường outbound phù hợp để:

- Pull Docker Image từ Amazon ECR.
- Gửi logs tới CloudWatch Logs.
- Truy cập AWS Secrets Manager.
- Kết nối tới các AWS services cần thiết.

Nếu `project-vpc` được tạo với **NAT Gateway**, các Private Subnets có thể sử dụng NAT Gateway cho outbound traffic.

Nếu không sử dụng NAT Gateway, cần cấu hình các **VPC Endpoints** phù hợp cho các AWS services cần thiết.

Nếu Task bị `STOPPED` trong quá trình khởi động và log cho thấy không thể pull image hoặc không thể lấy Secret, cần kiểm tra phần Network Connectivity này trước khi kiểm tra Application Code.

---

## 15. Kết quả mong đợi

Sau khi hoàn thành bước này:

- `gateway-service` được tạo thành công trên ECS Fargate.
- `worker-service` được tạo thành công trên ECS Fargate.
- `order-service` được tạo thành công trên ECS Fargate.
- Cả ba Services sử dụng đúng Task Definition.
- Các ECS Tasks chạy trong Private Subnets.
- Các ECS Tasks không được cấp Public IP.
- `gateway-container` sử dụng port `3000`.
- `worker-container` sử dụng port `3001`.
- `order-container` sử dụng port `3002`.
- `tg-gateway` có Target `Healthy`.
- `tg-worker` có Target `Healthy`.
- `tg-order` có Target `Healthy`.
- ALB có thể phân phối request tới cả ba microservices.
- `/api/auth/health` trả về HTTP `200`.
- `/api/products/health` trả về HTTP `200`.
- `/api/orders/health` trả về HTTP `200`.
- Worker và Order có thể sử dụng thông tin database từ AWS Secrets Manager để kết nối RDS.
- Hệ thống hoàn tất phần triển khai ECS Services và sẵn sàng cho bước kiểm tra nghiệm thu ALB.