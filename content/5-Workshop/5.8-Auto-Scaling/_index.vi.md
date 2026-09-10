---
title : "Auto Scaling"
date : 2026-09-01
weight : 8
chapter : false
pre : " <b> 5.8. </b> "
---

### Mục tiêu

Cấu hình ECS Service Auto Scaling để hệ thống tự động điều chỉnh số lượng ECS Tasks của các microservices dựa trên mức tải thực tế, đảm bảo khả năng đáp ứng lưu lượng và duy trì tính sẵn sàng của dịch vụ.

---

## 1. Tổng quan

Trong bước này, **ECS Service Auto Scaling** được cấu hình độc lập cho ba ECS Services:

- `gateway-service`
- `worker-service`
- `order-service`

Auto Scaling cho phép hệ thống tự động tăng số lượng Task khi tải tăng (**Scale-out**) và giảm số lượng Task khi tải giảm (**Scale-in**).

Phạm vi số lượng Task được thiết lập:

| Cấu hình | Giá trị |
|---|---:|
| Minimum Tasks | `1` |
| Desired Tasks | `2` |
| Maximum Tasks | `5` |

Hệ thống sử dụng **Target Tracking Scaling Policy** dựa trên chỉ số CPU trung bình của ECS Service.

Metric chính:

```text
ECSServiceAverageCPUUtilization
```

Ngưỡng mục tiêu:

```text
50%
```

Ngoài CPU Utilization, có thể cấu hình thêm **ALBRequestCountPerTarget** cho các Service chịu nhiều lưu lượng truy cập.

---

## 2. Nội dung thực hành

Thực hiện lần lượt các phần sau:

- **5.8.1 Cấu hình ECS Service Auto Scaling**

---

## 3. Thông số cấu hình

| Thành phần | Giá trị |
|---|---|
| ECS Services | `gateway-service`, `worker-service`, `order-service` |
| Minimum Tasks | `1` |
| Desired Tasks | `2` |
| Maximum Tasks | `5` |
| Scaling Policy | Target Tracking |
| CPU Metric | `ECSServiceAverageCPUUtilization` |
| CPU Target | `50%` |
| Scale-out Cooldown | `60 seconds` |
| Scale-in Cooldown | `60 seconds` |
| Optional Metric | `ALBRequestCountPerTarget` |

Auto Scaling được áp dụng độc lập cho từng ECS Service.

---

## 4. Kết quả mong đợi

Sau khi hoàn thành bước này:

- `gateway-service` được cấu hình ECS Service Auto Scaling.
- `worker-service` được cấu hình ECS Service Auto Scaling.
- `order-service` được cấu hình ECS Service Auto Scaling.
- Minimum Task được đặt là `1`.
- Desired Task được đặt là `2`.
- Maximum Task được đặt là `5`.
- Target Tracking Scaling Policy được cấu hình với CPU mục tiêu `50%`.
- Scale-out và Scale-in cooldown được đặt là `60 seconds`.
- ECS có thể tự động tăng số lượng Task khi tải tăng.
- ECS có thể tự động giảm số lượng Task khi tải giảm.
- Hệ thống duy trì tối thiểu một Task hoạt động cho mỗi Service.
- Có thể sử dụng thêm `ALBRequestCountPerTarget` để Auto Scaling dựa trên lưu lượng truy cập.
- Hệ thống sẵn sàng cho bước tiếp theo: **Automated CI/CD**.