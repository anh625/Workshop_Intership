---
title : "Kiểm tra và nghiệm thu ALB"
date : 2026-09-01
weight : 5
chapter : false
pre : " <b> 5.7.5. </b> "
---

## 1. Kiểm tra Application Load Balancer

Truy cập:

**AWS Console → EC2 → Load Balancing → Load Balancers**

Chọn:

$$$text
project-alb
$$$

Kiểm tra các thông tin sau:

| Cấu hình | Giá trị mong đợi |
|---|---|
| Load Balancer Type | Application Load Balancer |
| Scheme | Internet-facing |
| IP Address Type | IPv4 |
| VPC | `project-vpc` |
| Availability Zones | 2 AZs |
| Subnets | Public Subnet 1, Public Subnet 2 |
| Security Group | `alb-sg` |
| Listener | HTTP : 80 |
| State | Active |

ALB phải ở trạng thái **Active** trước khi tiếp tục kiểm tra.

---

## 2. Kiểm tra ALB DNS Name

Trong phần thông tin của `project-alb`, tìm:

**DNS name**

Ví dụ:

$$$text
project-alb-123456789.ap-southeast-1.elb.amazonaws.com
$$$

Lưu lại DNS Name này để sử dụng khi kiểm tra các microservices.

Có thể gán DNS Name vào một biến PowerShell:

$$$powershell
$ALB_DNS = "<ALB-DNS-NAME>"
$$$

Ví dụ:

$$$powershell
$ALB_DNS = "project-alb-123456789.ap-southeast-1.elb.amazonaws.com"
$$$

---

## 3. Kiểm tra ALB Listener

Truy cập:

**EC2 → Load Balancers → project-alb → Listeners and rules**

ALB cần có Listener:

$$$text
HTTP : 80
$$$

Listener phải chứa các Rule định tuyến:

| Priority | Condition | Action |
|---:|---|---|
| `10` | `/api/products*` | Forward → `tg-worker` |
| `20` | `/api/orders*` | Forward → `tg-order` |
| Default | Default | Forward → `tg-gateway` |

Kiểm tra:

- `/api/products*` được chuyển tới `tg-worker`.
- `/api/orders*` được chuyển tới `tg-order`.
- Default Rule được chuyển tới `tg-gateway`.

---

## 4. Kiểm tra Target Groups

Truy cập:

**EC2 → Target Groups**

Kiểm tra ba Target Groups.

### 4.1. Gateway Target Group

$$$text
tg-gateway
$$$

Cấu hình mong đợi:

| Cấu hình | Giá trị |
|---|---|
| Target Type | IP addresses |
| Protocol | HTTP |
| Port | `3000` |
| Health Check Path | `/api/auth/health` |
| Target Status | Healthy |

### 4.2. Worker Target Group

$$$text
tg-worker
$$$

Cấu hình mong đợi:

| Cấu hình | Giá trị |
|---|---|
| Target Type | IP addresses |
| Protocol | HTTP |
| Port | `3001` |
| Health Check Path | `/api/products/health` |
| Target Status | Healthy |

### 4.3. Order Target Group

$$$text
tg-order
$$$

Cấu hình mong đợi:

| Cấu hình | Giá trị |
|---|---|
| Target Type | IP addresses |
| Protocol | HTTP |
| Port | `3002` |
| Health Check Path | `/api/orders/health` |
| Target Status | Healthy |

Các ECS Task IP đã đăng ký phải chuyển sang trạng thái:

$$$text
Healthy
$$$

---

## 5. Kiểm tra Gateway Service

Sử dụng ALB DNS Name để kiểm tra Gateway:

$$$powershell
curl.exe "http://$ALB_DNS/api/auth/health"
$$$

Kết quả mong đợi:

$$$json
{
  "status": "OK",
  "service": "gateway-auth"
}
$$$

HTTP Response:

$$$text
HTTP 200 OK
$$$

Luồng request:

$$$text
Internet
   |
   v
ALB : 80
   |
   v
Default Rule
   |
   v
tg-gateway
   |
   v
Gateway Container : 3000
$$$

---

## 6. Kiểm tra Worker Service

Kiểm tra Worker Health Check:

$$$powershell
curl.exe "http://$ALB_DNS/api/products/health"
$$$

Kết quả mong đợi:

$$$json
{
  "status": "OK",
  "service": "worker-product"
}
$$$

HTTP Response:

$$$text
HTTP 200 OK
$$$

Điều này xác nhận Path-based Routing Rule hoạt động:

$$$text
/api/products/health
          |
          v
Priority 10
          |
          v
tg-worker
          |
          v
Worker Container : 3001
$$$

---

## 7. Kiểm tra Order Service

Kiểm tra Order Health Check:

$$$powershell
curl.exe "http://$ALB_DNS/api/orders/health"
$$$

Kết quả mong đợi:

$$$json
{
  "status": "OK",
  "service": "order-service"
}
$$$

HTTP Response:

$$$text
HTTP 200 OK
$$$

Điều này xác nhận Path-based Routing Rule hoạt động:

$$$text
/api/orders/health
          |
          v
Priority 20
          |
          v
tg-order
          |
          v
Order Container : 3002
$$$

---

## 8. Kiểm tra các API Endpoint

Ngoài các Health Check Endpoint, kiểm tra các API chính của từng Service.

### Gateway

$$$powershell
curl.exe "http://$ALB_DNS/api/auth"
$$$

Kết quả mong đợi:

$$$json
{
  "message": "gateway Service is operational"
}
$$$

### Worker

$$$powershell
curl.exe "http://$ALB_DNS/api/products"
$$$

Kết quả mong đợi chứa:

$$$text
Hello from Worker Service!
$$$

### Order

$$$powershell
curl.exe "http://$ALB_DNS/api/orders"
$$$

Kết quả mong đợi chứa response của Order Service và dữ liệu order mẫu.

---

## 9. Kiểm tra Root Path

Path `/` được xử lý bởi Default Rule và chuyển tới `tg-gateway`.

Thực hiện:

$$$powershell
curl.exe "http://$ALB_DNS/"
$$$

Kết quả mong đợi:

$$$text
Gateway Auth Service is running!
$$$

Luồng traffic:

$$$text
/
|
v
Default Rule
|
v
tg-gateway
|
v
Gateway Container : 3000
$$$

---

## 10. Kiểm tra Path-based Routing

Thực hiện cả ba Health Check:

$$$powershell
curl.exe "http://$ALB_DNS/api/auth/health"
curl.exe "http://$ALB_DNS/api/products/health"
curl.exe "http://$ALB_DNS/api/orders/health"
$$$

Kết quả mong đợi:

| Request Path | Target Group | Service | Port | Status |
|---|---|---|---:|---:|
| `/api/auth/health` | `tg-gateway` | Gateway | `3000` | `200 OK` |
| `/api/products/health` | `tg-worker` | Worker | `3001` | `200 OK` |
| `/api/orders/health` | `tg-order` | Order | `3002` | `200 OK` |

Kết quả này xác nhận ALB có thể phân phối request tới ba microservices dựa trên URL Path.

---

## 11. Kiểm tra Security Groups

Kiểm tra Security Groups được sử dụng bởi ALB và ECS Tasks.

### ALB Security Group

$$$text
alb-sg
$$$

Inbound Rules mong đợi:

| Protocol | Port | Source |
|---|---:|---|
| HTTP | `80` | `0.0.0.0/0` |
| HTTPS | `443` | `0.0.0.0/0` |

### ECS Security Group

$$$text
ecs-tasks-sg
$$$

Inbound Rules mong đợi:

| Protocol | Port | Source |
|---|---:|---|
| Custom TCP | `3000` | `alb-sg` |
| Custom TCP | `3001` | `alb-sg` |
| Custom TCP | `3002` | `alb-sg` |

ECS Tasks không được cho phép truy cập trực tiếp từ Internet.

Luồng traffic mong đợi:

$$$text
Internet
    |
    v
alb-sg
    |
    v
Application Load Balancer
    |
    v
ecs-tasks-sg
    |
    +---- Gateway : 3000
    |
    +---- Worker  : 3001
    |
    +---- Order   : 3002
$$$

---

## 12. Kiểm tra ECS Services

Truy cập:

**ECS → Clusters → project-ecs-cluster → Services**

Kiểm tra:

| Service | Desired | Running | Status |
|---|---:|---:|---|
| `gateway-service` | `1` | `1` | Active |
| `worker-service` | `1` | `1` | Active |
| `order-service` | `1` | `1` | Active |

Tất cả ECS Tasks phải ở trạng thái:

$$$text
RUNNING
$$$

Không có ECS Task liên tục chuyển sang trạng thái `STOPPED`.

---

## 13. Kiểm tra Target Health

Đối với từng Target Group, mở:

**Targets → Registered targets**

Kết quả mong đợi:

| Target Group | Số Target mong đợi | Trạng thái |
|---|---:|---|
| `tg-gateway` | `1` | Healthy |
| `tg-worker` | `1` | Healthy |
| `tg-order` | `1` | Healthy |

Nếu tất cả Target đều `Healthy`, ALB đã giao tiếp thành công với các ECS Tasks.

---

## 14. Kiểm tra bằng AWS CLI

### 14.1. Lấy ALB ARN

$$$powershell
aws elbv2 describe-load-balancers `
  --names project-alb `
  --region ap-southeast-1
$$$

### 14.2. Kiểm tra trạng thái ALB

Kết quả cần chứa:

$$$text
"State": {
    "Code": "active"
}
$$$

### 14.3. Kiểm tra Listener

$$$powershell
aws elbv2 describe-listeners `
  --load-balancer-arn <ALB_ARN> `
  --region ap-southeast-1
$$$

Kiểm tra Listener:

$$$text
HTTP : 80
$$$

### 14.4. Kiểm tra Listener Rules

$$$powershell
aws elbv2 describe-rules `
  --listener-arn <LISTENER_ARN> `
  --region ap-southeast-1
$$$

Kiểm tra các Path:

$$$text
/api/products*
/api/orders*
$$$

và Target Groups tương ứng:

$$$text
tg-worker
tg-order
$$$

---

## 15. Kiểm tra Target Health bằng AWS CLI

Lấy Target Group ARN:

$$$powershell
aws elbv2 describe-target-groups `
  --names tg-gateway tg-worker tg-order `
  --region ap-southeast-1
$$$

Sau đó kiểm tra Health của từng Target Group.

### Gateway

$$$powershell
aws elbv2 describe-target-health `
  --target-group-arn <TG_GATEWAY_ARN> `
  --region ap-southeast-1
$$$

### Worker

$$$powershell
aws elbv2 describe-target-health `
  --target-group-arn <TG_WORKER_ARN> `
  --region ap-southeast-1
$$$

### Order

$$$powershell
aws elbv2 describe-target-health `
  --target-group-arn <TG_ORDER_ARN> `
  --region ap-southeast-1
$$$

Trạng thái mong đợi:

$$$text
"State": "healthy"
$$$

---

## 16. Bảng nghiệm thu

Sử dụng bảng sau để ghi nhận kết quả kiểm tra cuối cùng:

| Hạng mục kiểm tra | Kết quả mong đợi | Trạng thái |
|---|---|---|
| ALB State | `Active` | PASS |
| HTTP Listener | Port `80` | PASS |
| Gateway Target | `Healthy` | PASS |
| Worker Target | `Healthy` | PASS |
| Order Target | `Healthy` | PASS |
| `/api/auth/health` | HTTP `200` | PASS |
| `/api/products/health` | HTTP `200` | PASS |
| `/api/orders/health` | HTTP `200` | PASS |
| `/api/auth` | Gateway response | PASS |
| `/api/products` | Worker response | PASS |
| `/api/orders` | Order response | PASS |
| Gateway ECS Task | `RUNNING` | PASS |
| Worker ECS Task | `RUNNING` | PASS |
| Order ECS Task | `RUNNING` | PASS |
| ECS Tasks Public IP | Không có | PASS |
| Path-based Routing | Hoạt động chính xác | PASS |

---

## 17. Kiểm tra kiến trúc tổng thể

Sau khi hoàn thành quá trình nghiệm thu, kiến trúc hệ thống cần đạt:

$$$text
                              Internet
                                  |
                                  v
                       +---------------------+
                       |    project-alb       |
                       |      HTTP : 80       |
                       +---------------------+
                                  |
                     +-------------+-------------+
                     |             |             |
                     v             v             v
              /api/auth*   /api/products*  /api/orders*
                     |             |             |
                     v             v             v
               tg-gateway     tg-worker      tg-order
                     |             |             |
                     v             v             v
               Gateway :3000  Worker :3001  Order :3002
                                   |             |
                                   +------+------+
                                          |
                                          v
                                   RDS MySQL :3306
                                          ^
                                          |
                                   Secrets Manager
$$$

Kiến trúc mạng cuối cùng:

$$$text
Internet
    |
    v
Application Load Balancer
    |
    v
Public Subnets
    |
    v
Private Subnets
    |
    +---- Gateway ECS Service
    |
    +---- Worker ECS Service
    |
    +---- Order ECS Service
             |
             v
          RDS MySQL
$$$

Không có ECS Task hoặc RDS Instance nào được expose trực tiếp ra Internet.

---

## 18. Kết quả mong đợi

Sau khi hoàn thành bước kiểm tra và nghiệm thu ALB:

- `project-alb` ở trạng thái `Active`.
- ALB được triển khai trên hai Public Subnets.
- HTTP Listener hoạt động trên port `80`.
- `tg-gateway`, `tg-worker` và `tg-order` đều có Target ở trạng thái `Healthy`.
- `gateway-service`, `worker-service` và `order-service` đang chạy trên ECS Fargate.
- Tất cả ECS Tasks chạy trong Private Subnets và không có Public IP.
- Request `/api/auth*` được xử lý bởi Gateway Service.
- Request `/api/products*` được chuyển tới Worker Service.
- Request `/api/orders*` được chuyển tới Order Service.
- Cả ba Health Check Endpoint đều trả về HTTP `200`.
- Các API chính có thể được truy cập thông qua ALB DNS Name.
- Security Groups giới hạn đúng traffic giữa ALB và ECS Tasks.
- ALB hoạt động như một điểm truy cập duy nhất cho ba microservices.
- Cấu hình ALB và ECS Services đã hoàn tất và hệ thống sẵn sàng cho bước tiếp theo: **ECS Service Auto Scaling và Automated CI/CD**.