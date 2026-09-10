---
title : "Tạo VPC"
date : 2026-08-30
weight : 1
chapter : false
pre : " <b> 5.4.1. </b> "
---

## 1. Truy cập dịch vụ VPC

Đăng nhập vào **AWS Management Console**.

Tìm kiếm và truy cập dịch vụ **VPC**.

Tại thanh điều hướng bên trái, chọn **Your VPCs**.

Nhấp **Create VPC** để bắt đầu tạo VPC.

Đảm bảo AWS Region đang được chọn đúng Region sử dụng cho project:

```text
ap-southeast-1 (Singapore)
```

---

## 2. Chọn phương thức tạo VPC

Tại mục **Resources to create**, chọn:

```text
VPC and more
```

Tùy chọn này cho phép AWS tự động tạo VPC cùng các thành phần mạng cơ bản như Subnets, Route Tables và Internet Gateway.

---

## 3. Cấu hình VPC

Thiết lập các thông số:

| Parameter | Value |
|---|---|
| Name tag auto-generation | `project-vpc` |
| IPv4 CIDR block | `10.0.0.0/16` |
| Number of Availability Zones | `2` |
| Number of public subnets | `2` |
| Number of private subnets | `2` |
| NAT gateways | `In 1 AZ` hoặc `None` |
| VPC endpoints | `None` |

### 3.1. VPC Name

Tại **Name tag auto-generation**, nhập:

```text
project-vpc
```

Tên này được sử dụng làm tiền tố cho các tài nguyên mạng được tạo tự động.

### 3.2. IPv4 CIDR Block

Tại **IPv4 CIDR block**, nhập:

```text
10.0.0.0/16
```

CIDR này cung cấp không gian địa chỉ IP riêng cho toàn bộ hệ thống Networking của project.

![Create Secret](/images/5-Workshop/5.4-Networking/create-vpc-1.png)

### 3.3. Availability Zones

Tại **Number of Availability Zones**, chọn:

```text
2
```

Việc sử dụng 2 Availability Zones cho phép các thành phần mạng được phân bố trên hai AZ.

### 3.4. Public Subnets

Tại **Number of public subnets**, chọn:

```text
2
```

Hai Public Subnets sẽ được sử dụng cho các thành phần cần khả năng truy cập từ Internet, chẳng hạn như Application Load Balancer.

### 3.5. Private Subnets

Tại **Number of private subnets**, chọn:

```text
2
```

Hai Private Subnets được sử dụng cho các thành phần ứng dụng và database cần được đặt trong vùng mạng riêng.
![Create Secret](/images/5-Workshop/5.4-Networking/create-vpc-2.png)
### 3.6. NAT Gateway

Tại **NAT gateways**, chọn:

```text
In 1 AZ
```

Phương án này tạo một NAT Gateway trong một Availability Zone nhằm tiết kiệm chi phí.

Theo tài liệu triển khai, có thể chọn:

```text
None
```

nếu muốn tự tạo NAT Gateway ở bước sau.

### 3.7. VPC Endpoints

Tại **VPC endpoints**, chọn:

```text
None
```
![Create Secret](/images/5-Workshop/5.4-Networking/create-vpc-3.png)
---

## 4. Kiểm tra cấu hình

Trước khi tạo VPC, kiểm tra lại các thông số:

```text
VPC Name       : project-vpc
IPv4 CIDR      : 10.0.0.0/16
Availability Zones : 2
Public Subnets : 2
Private Subnets: 2
NAT Gateway    : In 1 AZ / None
VPC Endpoints  : None
```

Sau khi xác nhận cấu hình, nhấp:

**Create VPC**

Chờ AWS hoàn tất quá trình tạo các tài nguyên.

---

## 5. Kiểm tra kết quả

Sau khi quá trình tạo hoàn tất, truy cập **Your VPCs** và kiểm tra VPC:

```text
project-vpc
```

Kiểm tra tiếp các thành phần Networking được tạo:

- VPC.
- Public Subnets.
- Private Subnets.
- Route Tables.
- Internet Gateway.
- NAT Gateway nếu đã chọn `In 1 AZ`.

Đảm bảo các tài nguyên thuộc đúng VPC `project-vpc`.

![Create Secret](/images/5-Workshop/5.4-Networking/create-vpc-4.png)
---

## 6. Kết quả mong đợi

Sau khi hoàn thành:

- VPC `project-vpc` được tạo thành công.
- IPv4 CIDR của VPC là `10.0.0.0/16`.
- VPC sử dụng 2 Availability Zones.
- Có 2 Public Subnets.
- Có 2 Private Subnets.
- NAT Gateway được cấu hình theo phương án đã chọn.
- VPC Endpoints được đặt là `None`.
- Các thành phần Networking cơ bản đã sẵn sàng cho bước cấu hình Security Groups.