---
title : "Cấu hình ECS Service Auto Scaling"
date : 2026-09-01
weight : 1
chapter : false
pre : " <b> 5.8.1. </b> "
---

## PHẦN 1: Bật Service Auto Scaling trên ECS Console

Thao tác tuần tự cho cả 3 ECS Service đã tạo ở Bước 5:

1. Truy cập **Amazon ECS** → chọn **Clusters** → bấm vào cluster của dự án:

```text
project-ecs-cluster
```

2. Chuyển sang tab **Services** → chọn service đầu tiên:

```text
gateway-service
```

Sau đó bấm **Update** ở góc phải phía trên.

3. Kéo xuống mục **Service auto scaling**.

Tích chọn:

**Use service auto scaling**

Thiết lập:

- **Minimum number of tasks:** `1`

  Đảm bảo service luôn có ít nhất một Task hoạt động để tiếp nhận traffic.

- **Maximum number of tasks:** `5`

  Giới hạn số lượng Task tối đa nhằm kiểm soát tài nguyên và chi phí.

---

## PHẦN 2: Cấu hình Target Tracking Scaling Policy

Ngay bên dưới phần giới hạn số lượng Task, tại mục **Scaling policy**, thực hiện:

1. Chọn loại Policy:

**Target tracking**

2. Tại **Policy name**, nhập:

```text
gateway-cpu-scaling-policy
```

3. Tại **ECS service metric**, chọn:

**ECSServiceAverageCPUUtilization**

4. Tại **Target value**, nhập:

```text
50
```

Mức này có nghĩa là ECS sẽ cố gắng duy trì mức CPU trung bình của Service ở khoảng `50%`.

Khi CPU tăng cao, ECS có thể tự động tăng số lượng Task (**Scale-out**).

Khi CPU giảm, ECS có thể tự động giảm số lượng Task (**Scale-in**).

5. Tại **Scale-out cooldown period**, nhập:

```text
60 seconds
```

Đây là khoảng thời gian chờ giữa các lần Scale-out để Task mới có thời gian khởi động và bắt đầu phục vụ traffic.

6. Tại **Scale-in cooldown period**, nhập:

```text
60 seconds
```

Đây là khoảng thời gian chờ trước khi ECS tiếp tục giảm số lượng Task, giúp hạn chế việc tăng giảm Task liên tục khi tải thay đổi.

7. Kiểm tra lại cấu hình:

```text
Minimum number of tasks: 1
Maximum number of tasks: 5
Target tracking: ECSServiceAverageCPUUtilization
Target value: 50%
Scale-out cooldown: 60 seconds
Scale-in cooldown: 60 seconds
```

8. Bấm **Update service** để lưu cấu hình.

![Create Secret](/images/5-Workshop/5.8-Auto-Scaling/gw.png)

---

## PHẦN 3: Cấu hình cho Worker Service

Sau khi hoàn thành cấu hình cho `gateway-service`, thực hiện tương tự với:

```text
worker-service
```

Truy cập:

**Amazon ECS** → **Clusters** → `project-ecs-cluster` → **Services** → `worker-service` → **Update**

Thực hiện **giống hoàn toàn các bước ở Phần 1 và Phần 2**.

Chỉ thay đổi tên Policy thành:

```text
worker-cpu-scaling-policy
```

Các thông số còn lại giữ nguyên:

```text
Minimum number of tasks: 1
Maximum number of tasks: 5
ECS service metric: ECSServiceAverageCPUUtilization
Target value: 50%
Scale-out cooldown: 60 seconds
Scale-in cooldown: 60 seconds
```

Sau đó bấm **Update service**.

![Create Secret](/images/5-Workshop/5.8-Auto-Scaling/worker.png)

---

## PHẦN 4: Cấu hình cho Order Service

Tiếp tục thực hiện tương tự với:

```text
order-service
```

Truy cập:

**Amazon ECS** → **Clusters** → `project-ecs-cluster` → **Services** → `order-service` → **Update**

Thực hiện **giống hoàn toàn các bước ở Phần 1 và Phần 2**.

Chỉ thay đổi tên Policy thành:

```text
order-cpu-scaling-policy
```

Các thông số còn lại giữ nguyên:

```text
Minimum number of tasks: 1
Maximum number of tasks: 5
ECS service metric: ECSServiceAverageCPUUtilization
Target value: 50%
Scale-out cooldown: 60 seconds
Scale-in cooldown: 60 seconds
```

Sau đó bấm **Update service**.

![Create Secret](/images/5-Workshop/5.8-Auto-Scaling/order.png)

---

## PHẦN 5: Kiểm tra cấu hình Auto Scaling

Sau khi hoàn thành cả 3 Service, truy cập:

**Amazon ECS** → **Clusters** → `project-ecs-cluster` → **Services**

Kiểm tra lần lượt:

- `gateway-service`
- `worker-service`
- `order-service`

Trong phần **Service auto scaling**, đảm bảo Auto Scaling đã được bật và các giới hạn Task được cấu hình đúng.

Cấu hình cần đạt:

```text
Minimum: 1
Desired: 2
Maximum: 5
CPU Target: 50%
```

Khi hệ thống có tải cao, ECS có thể tự động **Scale-out**.

Khi tải giảm, ECS có thể tự động **Scale-in**.

Số lượng Task luôn nằm trong phạm vi:

```text
1 <= Tasks <= 5
```

Sau khi hoàn thành, hệ thống đã sẵn sàng cho bước tiếp theo: **Automated CI/CD**.

## PHẦN 6: Kết quả mong đợi

Sau khi hoàn thành cấu hình:

- `gateway-service` được bật **ECS Service Auto Scaling**.
- `worker-service` được bật **ECS Service Auto Scaling**.
- `order-service` được bật **ECS Service Auto Scaling**.
- Mỗi Service có **Minimum number of tasks = 1**.
- Mỗi Service có **Desired number of tasks = 2**.
- Mỗi Service có **Maximum number of tasks = 5**.
- Cả ba Service sử dụng **Target Tracking Scaling Policy**.
- Metric được sử dụng là **ECSServiceAverageCPUUtilization**.
- CPU Target được thiết lập ở mức **50%**.
- **Scale-out cooldown** được thiết lập `60 seconds`.
- **Scale-in cooldown** được thiết lập `60 seconds`.
- Khi mức tải tăng, ECS có thể tự động tăng số lượng Task.
- Khi mức tải giảm, ECS có thể tự động giảm số lượng Task.
- Số lượng Task của mỗi Service luôn nằm trong phạm vi từ `1` đến `5`.
- Auto Scaling của ECS có thể được theo dõi thông qua **Amazon CloudWatch**.
- Hệ thống sẵn sàng chuyển sang bước tiếp theo là **Automated CI/CD**.