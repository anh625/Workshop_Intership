---
title : "Kiểm thử"
date : 2026-09-01
weight : 10
chapter : false
pre : " <b> 5.10. </b> "
---

Phần này trình bày quá trình kiểm thử hoàn chỉnh hệ thống Web Microservices trên AWS. Các kiểm thử tập trung vào khả năng hoạt động của Gateway, Worker và Order Service, Application Load Balancer, Amazon RDS MySQL, CI/CD, Auto Scaling và hệ thống Monitoring.

---

# 1. Kiểm thử các Microservices

## A. Gateway Service

Kiểm tra Gateway Service thông qua Application Load Balancer.

### Health Check

Truy cập:

```text
http://<ALB-DNS>/api/auth/health
```

Kết quả mong đợi:

```json
{
  "status": "OK",
  "service": "gateway-auth"
}
```

![Gateway Health Check](/images/5-Workshop/5.10-Testing/gateway-health.png)

---

## B. Worker Service

Kiểm tra Worker Service thông qua ALB.

### Health Check

Truy cập:

```text
http://<ALB-DNS>/api/products/health
```

Kết quả mong đợi:

```json
{
  "status": "OK",
  "service": "worker-product"
}
```

![Worker Health Check](/images/5-Workshop/5.10-Testing/worker-health.png)

### Kiểm tra kết nối RDS

Truy cập:

```text
http://<ALB-DNS>/api/products/db-test
```

Kết quả mong đợi là kết nối thành công tới Amazon RDS MySQL.

![Worker RDS Test](/images/5-Workshop/5.10-Testing/worker-db-test.png)

---

## C. Order Service

Kiểm tra Order Service thông qua ALB.

### Health Check

Truy cập:

```text
http://<ALB-DNS>/api/orders/health
```

Kết quả mong đợi:

```json
{
  "status": "OK",
  "service": "order-service"
}
```

![Order Health Check](/images/5-Workshop/5.10-Testing/order-health.png)

### Kiểm tra kết nối RDS

Truy cập:

```text
http://<ALB-DNS>/api/orders/db-test
```

Kết quả mong đợi là kết nối thành công tới Amazon RDS MySQL.

![Order RDS Test](/images/5-Workshop/5.10-Testing/order-db-test.png)

---

# 2. Kiểm thử Application Load Balancer

Kiểm tra khả năng **Path-based Routing** của Application Load Balancer.

| Request Path | Service |
|---|---|
| `/api/auth*` | Gateway |
| `/api/products*` | Worker |
| `/api/orders*` | Order |
| `/` | Gateway |

Các request được gửi tới ALB và phải được chuyển tiếp đúng tới ECS Service tương ứng.

![ALB Routing](/images/5-Workshop/5.10-Testing/alb-routing.png)

---

# 3. Kiểm thử CI/CD

Thực hiện thay đổi source code và push commit mới lên GitHub.

```text
GitHub
   ↓
GitHub Actions
   ↓
Docker Build
   ↓
Amazon ECR
   ↓
Amazon ECS
```

Kiểm tra Workflow tương ứng trong **GitHub Actions** và xác nhận ECS triển khai phiên bản mới thành công.

![GitHub Actions](/images/5-Workshop/5.10-Testing/github-actions.png)

---

# 4. Kiểm thử Auto Scaling

Tạo tải bằng cách gửi nhiều request tới Application Load Balancer.

Theo dõi **ECS Service Auto Scaling** và **CloudWatch**.

Khi CPU tăng, số lượng ECS Tasks có thể tự động tăng trong phạm vi:

```text
Minimum = 1
Desired = 2
Maximum = 5
```

![Auto Scaling](/images/5-Workshop/5.10-Testing/auto-scaling.png)

---

# 5. Kiểm thử Monitoring và Alerting

Kiểm tra **CloudWatch Dashboard**:

```text
Microservices-Overview
```

Dashboard hiển thị metric:

- CPUUtilization

Kiểm tra CloudWatch Alarm `gateway-cpu-high` với ngưỡng:

```text
CPUUtilization >= 80%
```

Khi Alarm chuyển sang **In alarm**, notification được gửi thông qua SNS Topic:

```text
microservices-alerts-topic
```

![CloudWatch Dashboard](/images/5-Workshop/5.10-Testing/cloudwatch-dashboard.png)

---

# Kết quả kiểm thử

Các chức năng chính của hệ thống được kiểm thử thành công:

- Gateway Service hoạt động bình thường.
- Worker Service hoạt động và kết nối được Amazon RDS MySQL.
- Order Service hoạt động và kết nối được Amazon RDS MySQL.
- Application Load Balancer định tuyến request đúng tới từng Microservice.
- GitHub Actions thực hiện CI/CD và triển khai phiên bản mới.
- ECS thực hiện Rolling Update.
- ECS Service Auto Scaling có khả năng điều chỉnh số lượng Tasks.
- CloudWatch theo dõi các metric của hệ thống.
- SNS gửi cảnh báo khi CloudWatch Alarm được kích hoạt.

Việc các chức năng trên hoạt động thành công chứng minh hệ thống Web Microservices đã được triển khai và vận hành đúng theo kiến trúc AWS đã thiết kế.