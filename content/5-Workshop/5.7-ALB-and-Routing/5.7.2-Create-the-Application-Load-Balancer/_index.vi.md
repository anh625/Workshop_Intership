---
title : "Khởi tạo Application Load Balancer"
date : 2026-09-01
weight : 2
chapter : false
pre : " <b> 5.7.2. </b> "
---

## 1. Tổng quan

Trong bước này, tạo một **Application Load Balancer (ALB)** để tiếp nhận traffic từ Internet và chuyển tiếp request tới các ECS Services đang chạy trong Private Subnets.

ALB được triển khai trong **Public Subnets** của `project-vpc` và sử dụng Security Group `alb-sg`.

Thông tin ALB:

| Thành phần | Giá trị |
|---|---|
| Load Balancer Name | `project-alb` |
| Load Balancer Type | Application Load Balancer |
| Scheme | Internet-facing |
| IP Address Type | IPv4 |
| VPC | `project-vpc` |
| Subnets | 2 Public Subnets |
| Security Group | `alb-sg` |
| Listener | HTTP : `80` |
| Default Target Group | `tg-gateway` |

---

## 2. Truy cập chức năng tạo Load Balancer

Đăng nhập vào **AWS Management Console**.

Truy cập:

**EC2 → Load Balancing → Load Balancers → Create load balancer**

Tại màn hình lựa chọn loại Load Balancer, chọn:

**Application Load Balancer**

Sau đó bấm **Create**.

---

## 3. Cấu hình Basic Configuration

Tại phần **Basic configuration**, cấu hình:

### Load balancer name

Nhập:

```text
project-alb
```

### Scheme

Chọn:

```text
Internet-facing
```

Thiết lập này cho phép ALB nhận traffic từ Internet.

### IP address type

Chọn:

```text
IPv4
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg7.png)

---

## 4. Cấu hình Network Mapping

Tại phần **Network mapping**:

### VPC

Chọn:

```text
project-vpc
```

Đây là VPC đã được tạo ở bước **5.4.1 Create VPC**.

### Availability Zones

Chọn **2 Availability Zones**.

Ví dụ:

- `ap-southeast-1a`
- `ap-southeast-1b`

Tại mỗi Availability Zone, chọn **Public Subnet** tương ứng.

Ví dụ:

| Availability Zone | Subnet |
|---|---|
| `ap-southeast-1a` | `Public-Subnet-1` |
| `ap-southeast-1b` | `Public-Subnet-2` |

Không chọn Private Subnets cho ALB trong cấu hình này.

Mục đích là đặt ALB ở Public Subnets để ALB có thể nhận traffic từ Internet.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg8.png)

---

## 5. Cấu hình Security Group

Tại phần **Security groups**:

Xóa Security Group mặc định nếu AWS tự động chọn.

Chọn Security Group:

```text
alb-sg
```

Security Group `alb-sg` đã được cấu hình ở bước **5.4.2 Configure Security Groups**.

Các inbound rules chính:

| Type | Protocol | Port | Source |
|---|---|---:|---|
| HTTP | TCP | `80` | `0.0.0.0/0` |
| HTTPS | TCP | `443` | `0.0.0.0/0` |

Trong phạm vi bài thực hành hiện tại, ALB sử dụng listener HTTP port `80`.

Luồng traffic:

```text
Internet
    |
    v
project-alb
    |
    v
alb-sg
```

ALB sau đó chuyển tiếp request tới các ECS Tasks thông qua Target Groups.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg9.png)

---

## 6. Cấu hình Listener

Tại phần **Listeners and routing**, tạo listener:

| Protocol | Port |
|---|---:|
| HTTP | `80` |

### Default action

Chọn:

**Forward to**

Sau đó chọn Target Group:

```text
tg-gateway
```

Target Group này tương ứng với Gateway Service chạy trên port `3000`.

Cấu hình:

```text
HTTP : 80
      |
      v
tg-gateway
      |
      v
Gateway : 3000
```

Các rule cho Worker và Order sẽ được cấu hình ở bước **5.7.3 Configure Path-based Routing**.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg10.png)

---

## 7. Kiểm tra lại cấu hình

Trước khi tạo ALB, kiểm tra:

| Configuration | Value |
|---|---|
| Name | `project-alb` |
| Type | Application Load Balancer |
| Scheme | Internet-facing |
| IP Address Type | IPv4 |
| VPC | `project-vpc` |
| Availability Zones | 2 |
| Subnets | 2 Public Subnets |
| Security Group | `alb-sg` |
| Listener | HTTP : `80` |
| Default Target Group | `tg-gateway` |

Nếu thông tin chính xác, bấm:

**Create load balancer**

---

## 8. Chờ ALB chuyển sang trạng thái Active

Sau khi tạo, AWS sẽ bắt đầu khởi tạo ALB.

Truy cập:

**EC2 → Load Balancing → Load Balancers**

Chọn:

```text
project-alb
```

Kiểm tra **Status**.

Đợi cho đến khi:

```text
Status: Active
```

Quá trình này có thể mất vài phút.

---

## 9. Lấy DNS Name của ALB

Sau khi ALB có trạng thái `Active`, mở thông tin chi tiết của `project-alb`.

Tìm trường:

**DNS name**

DNS sẽ có dạng tương tự:

```text
project-alb-xxxxxxxx.ap-southeast-1.elb.amazonaws.com
```

Lưu lại DNS Name này để sử dụng trong bước kiểm tra ALB ở phần **5.7.5**.

---

## 10. Kiểm tra Listener

Trong ALB:

**Listeners and rules**

Kiểm tra listener:

```text
HTTP : 80
```

Default action:

```text
Forward → tg-gateway
```

Ở thời điểm này, Worker và Order chưa được định tuyến theo path. Các rule `/api/products*` và `/api/orders*` sẽ được thêm ở bước tiếp theo.

---

## 11. Luồng hoạt động

Sau khi ALB được tạo, kiến trúc mạng của hệ thống sẽ có dạng:

```text
                    Internet
                       |
                       v
              +----------------+
              |   project-alb   |
              |    HTTP : 80    |
              +----------------+
                       |
                       v
                    alb-sg
                       |
                       v
              Target Groups
                       |
          +------------+------------+
          |            |            |
          v            v            v
    tg-gateway    tg-worker     tg-order
          |            |            |
          v            v            v
     Gateway       Worker        Order
      :3000         :3001         :3002
          \            |            /
           \           |           /
              ECS Fargate
             Private Subnets
```

---

## 12. Kết quả mong đợi

Sau khi hoàn thành bước này:

- Application Load Balancer `project-alb` được tạo thành công.
- ALB có Scheme là **Internet-facing**.
- ALB sử dụng IPv4.
- ALB được triển khai trên 2 Public Subnets thuộc `project-vpc`.
- ALB sử dụng Security Group `alb-sg`.
- Listener HTTP port `80` hoạt động.
- Default action của listener chuyển request tới `tg-gateway`.
- ALB chuyển sang trạng thái **Active**.
- DNS Name của ALB được lấy và lưu lại.
- ALB sẵn sàng để cấu hình **Path-based Routing** cho Worker và Order ở bước tiếp theo.