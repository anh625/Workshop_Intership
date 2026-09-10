---
title : "Cấu hình Amazon CloudWatch và SNS"
date : 2026-09-01
weight : 3
chapter : false
pre : " <b> 5.9.3. </b> "
---

## 1. Tạo SNS Topic nhận email cảnh báo

- Truy cập dịch vụ **Amazon SNS** → **Topics** → **Create topic**.
- Chọn loại **Standard** và đặt tên:

```text
microservices-alerts-topic
```

![Create Secret](/images/5-Workshop/5.9-CICD-and-Monitoring/tp.png)


- Chuyển sang **Subscriptions** → **Create subscription**.
- Chọn giao thức **Email**, nhập email của bạn.
- Mở hộp thư và bấm **Confirm subscription**.

![Create Secret](/images/5-Workshop/5.9-CICD-and-Monitoring/sub.png)

---

## 2. Tạo CloudWatch Dashboard giám sát tập trung

- Vào **CloudWatch** → **Dashboards** → **Create dashboard**.
- Đặt tên:

```text
Microservices-Overview
```

- Thêm widget dạng biểu đồ:

  - Metric **AWS/ECS**: giám sát `CPUUtilization` của cả 3 services:
    - `gateway-service`
    - `worker-service`
    - `order-service`

![Create Secret](/images/5-Workshop/5.9-CICD-and-Monitoring/cw1.png)
![Create Secret](/images/5-Workshop/5.9-CICD-and-Monitoring/cw2.png)

---

## 3. Cấu hình CloudWatch Alarm

- Vào **CloudWatch** → **Alarms** → **Create alarm**.
- Chọn metric `CPUUtilization` của `gateway-service`.
![Create Secret](/images/5-Workshop/5.9-CICD-and-Monitoring/al.png)
- Đặt ngưỡng **Static**, lớn hơn hoặc bằng:

```text
>= 80%
```
![Create Secret](/images/5-Workshop/5.9-CICD-and-Monitoring/al1.png)

- Gán notification gửi về SNS Topic:

```text
microservices-alerts-topic
```

khi trạng thái chuyển sang **In alarm**.
![Create Secret](/images/5-Workshop/5.9-CICD-and-Monitoring/al2.png)
