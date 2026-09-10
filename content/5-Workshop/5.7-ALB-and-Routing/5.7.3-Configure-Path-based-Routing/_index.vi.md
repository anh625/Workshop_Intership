---
title : "Cấu hình Path-based Routing"
date : 2026-09-01
weight : 3
chapter : false
pre : " <b> 5.7.3. </b> "
---

## 1. Tổng quan

Trong bước này, cấu hình **Listener Rules** trên Application Load Balancer `project-alb` để định tuyến request tới đúng microservice dựa trên URL path.

Listener sử dụng:

```text
HTTP : 80
```

Các request được định tuyến như sau:

| Path | Target Group | Service | Priority |
|---|---|---|---:|
| `/api/products*` | `tg-worker` | Worker | `10` |
| `/api/orders*` | `tg-order` | Order | `20` |
| `/api/auth*` | `tg-gateway` | Gateway | Default |
| `/` | `tg-gateway` | Gateway | Default |

Target Group `tg-gateway` được cấu hình làm **Default Target Group** của listener trong bước `5.7.2`.

---

## 2. Truy cập Listener Rules

Truy cập:

**AWS Console → EC2 → Load Balancing → Load Balancers**

Chọn:

```text
project-alb
```

Sau đó chọn:

**Listeners and rules → HTTP:80**

Tại phần Rules, chọn:

**Manage rules → Add rule**

Các rule sẽ được thêm vào listener HTTP port `80`.

---

## 3. Tạo Rule cho Worker / Products

### 3.1. Tạo Rule

Chọn:

**Add rule**

Đặt tên:

```text
route-products
```

### 3.2. Cấu hình Condition

Tại phần **Conditions**:

Chọn:

**Add condition → Path**

Nhập:

```text
/api/products*
```

Điều kiện này áp dụng cho các request có path bắt đầu bằng `/api/products`.

Ví dụ:

```text
/api/products
/api/products/
/api/products/123
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/path1.png)

### 3.3. Cấu hình Action

Tại phần **Actions**:

Chọn:

**Forward to**

Target Group:

```text
tg-worker
```

Luồng request:

```text
/api/products*
       |
       v
route-products
       |
       v
tg-worker
       |
       v
Worker Service : 3001
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/path2.png)

### 3.4. Cấu hình Priority

Đặt:

```text
Priority: 10
```

Sau đó chọn **Next** và **Save**.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/path3.png)

---

## 4. Tạo Rule cho Order

### 4.1. Tạo Rule

Chọn:

**Add rule**

Đặt tên:

```text
route-orders
```

### 4.2. Cấu hình Condition

Chọn:

**Add condition → Path**

Nhập:

```text
/api/orders*
```

Điều kiện này áp dụng cho các request có path bắt đầu bằng `/api/orders`.

Ví dụ:

```text
/api/orders
/api/orders/
/api/orders/123
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/path4.png)

### 4.3. Cấu hình Action

Chọn:

**Forward to**

Target Group:

```text
tg-order
```

Luồng request:

```text
/api/orders*
       |
       v
route-orders
       |
       v
tg-order
       |
       v
Order Service : 3002
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/path5.png)

### 4.4. Cấu hình Priority

Đặt:

```text
Priority: 20
```

Sau đó chọn **Next** và **Save**.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/path6.png)

---

## 5. Kiểm tra Default Rule cho Gateway

Sau khi tạo hai rule trên, kiểm tra listener:

**HTTP:80 → Manage rules**

Cấu hình cần có:

| Priority | Condition | Action |
|---:|---|---|
| `10` | Path `/api/products*` | Forward → `tg-worker` |
| `20` | Path `/api/orders*` | Forward → `tg-order` |
| Default | Default rule | Forward → `tg-gateway` |

Default Rule sẽ xử lý những request không khớp với `/api/products*` hoặc `/api/orders*`.

Do `tg-gateway` là Target Group mặc định, các request dành cho Gateway sẽ được chuyển tới Gateway Service.

Ví dụ:

```text
/api/auth
/api/auth/health
/
```

sẽ được chuyển tới:

```text
tg-gateway
      |
      v
Gateway Service : 3000
```

---

## 6. Kiểm tra thứ tự Priority

ALB xử lý các Listener Rules dựa trên Priority.

Cấu hình cần đạt:

```text
Priority 10
/api/products*
      |
      v
tg-worker

Priority 20
/api/orders*
      |
      v
tg-order

Default
      |
      v
tg-gateway
```

Priority `10` được xử lý trước Priority `20`.

Các request không khớp với những rule đã cấu hình sẽ được xử lý bởi **Default Rule**.

---

## 7. Kiểm tra Listener Rules

Sau khi lưu các rule, giao diện **Listeners and rules** cần hiển thị:

| Rule | Condition | Forward to |
|---|---|---|
| `route-products` | `/api/products*` | `tg-worker` |
| `route-orders` | `/api/orders*` | `tg-order` |
| Default | Default | `tg-gateway` |

Kiểm tra lại:

- `route-products` có Priority `10`.
- `route-orders` có Priority `20`.
- `/api/products*` được forward tới `tg-worker`.
- `/api/orders*` được forward tới `tg-order`.
- Default Rule được forward tới `tg-gateway`.

---

## 8. Sơ đồ Path-based Routing

Sau khi hoàn thành cấu hình, luồng traffic sẽ có dạng:

```text
                         Internet
                            |
                            v
                   +----------------+
                   |   project-alb   |
                   |    HTTP : 80    |
                   +----------------+
                            |
                     Listener HTTP:80
                            |
             +--------------+--------------+
             |              |              |
             v              v              v
     /api/products*   /api/orders*     Default
             |              |              |
             v              v              v
        tg-worker       tg-order       tg-gateway
             |              |              |
             v              v              v
       Worker :3001    Order :3002    Gateway :3000
```

---

## 9. Kiểm tra cấu hình

Có thể kiểm tra Listener bằng AWS CLI:

```powershell
aws elbv2 describe-listeners `
  --load-balancer-arn <ALB_ARN> `
  --region ap-southeast-1
```

Kiểm tra các Listener Rules:

```powershell
aws elbv2 describe-rules `
  --listener-arn <LISTENER_ARN> `
  --region ap-southeast-1
```

Trong kết quả cần tìm thấy các path condition:

```text
/api/products*
/api/orders*
```

và các Target Group tương ứng:

```text
tg-worker
tg-order
```

---

## 10. Kết quả mong đợi

Sau khi hoàn thành bước này:

- Listener `HTTP:80` của `project-alb` có các Path-based Routing Rules.
- Request `/api/products*` được chuyển tới `tg-worker`.
- Request `/api/orders*` được chuyển tới `tg-order`.
- Request `/api/auth*` được xử lý bởi Default Rule và chuyển tới `tg-gateway`.
- Request `/` được xử lý bởi Default Rule và chuyển tới `tg-gateway`.
- Rule `route-products` có Priority `10`.
- Rule `route-orders` có Priority `20`.
- ALB đã sẵn sàng định tuyến traffic tới ba microservices.
- Bước tiếp theo sẽ tạo các **ECS Services** và liên kết ECS Tasks với các Target Groups.