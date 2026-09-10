---
title : "Cấu hình DB Subnet Group"
date : 2026-08-30
weight : 1
chapter : false
pre : " <b> 5.5.1. </b> "
---

## 1. Truy cập Amazon RDS

Đăng nhập vào **AWS Management Console**.

Tại thanh tìm kiếm dịch vụ, tìm và truy cập **Amazon RDS**.

Đảm bảo Region đang sử dụng là:

```text
ap-southeast-1 (Singapore)
```

Tại menu bên trái, chọn:

```text
RDS > Subnet groups
```

Nhấn **Create DB subnet group**.

---

## 2. Cấu hình DB Subnet Group

Tại phần **Subnet group details**, nhập các thông tin:

| Thông số | Giá trị |
|---|---|
| Name | `project-db-subnet-group` |
| Description | `Subnet group for MySQL RDS in private subnets` |
| VPC | `project-vpc` |

Đảm bảo VPC được chọn chính xác là VPC đã tạo trong bước **5.4.1 Create VPC**.

---

## 3. Chọn Availability Zones

Tại phần **Add subnets**:

### Availability Zones

Chọn 2 Availability Zones đã sử dụng để tạo Private Subnets.

Ví dụ:

```text
ap-southeast-1a
ap-southeast-1b
```

### Subnets

Chỉ chọn **2 Private Subnets** của hệ thống.

Theo cấu hình của project:

```text
10.0.11.0/24
10.0.12.0/24
```

Không chọn các Public Subnets.

Cấu hình cuối cùng:

| Availability Zone | Subnet | Loại |
|---|---|---|
| `ap-southeast-1a` | `10.0.11.0/24` | Private |
| `ap-southeast-1b` | `10.0.12.0/24` | Private |

Việc sử dụng các Private Subnets thuộc 2 Availability Zones giúp DB Subnet Group đáp ứng yêu cầu mạng của Amazon RDS.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/db.png)

---

## 4. Tạo DB Subnet Group

Kiểm tra lại các thông tin:

- Name: `project-db-subnet-group`
- VPC: `project-vpc`
- Có đúng 2 Availability Zones.
- Có đúng 2 Private Subnets.
- Không chọn Public Subnets.

Sau đó nhấn **Create**.

---

## 5. Kiểm tra DB Subnet Group

Sau khi tạo thành công, chọn:

```text
RDS > Subnet groups
```

Tìm:

```text
project-db-subnet-group
```

Kiểm tra thông tin của Subnet Group:

| Mục kiểm tra | Giá trị mong đợi |
|---|---|
| Name | `project-db-subnet-group` |
| VPC | `project-vpc` |
| Availability Zones | 2 AZs |
| Subnets | `10.0.11.0/24`, `10.0.12.0/24` |
| Subnet type | Private |

DB Subnet Group này sẽ được sử dụng khi tạo **Amazon RDS MySQL Instance** trong phần tiếp theo.

---

## 6. Kết quả mong đợi

Sau khi hoàn thành, hệ thống có:

- DB Subnet Group `project-db-subnet-group` được tạo thành công.
- DB Subnet Group thuộc `project-vpc`.
- Hai Private Subnets được sử dụng:
  - `10.0.11.0/24`
  - `10.0.12.0/24`
- Hai Private Subnets nằm trên hai Availability Zones.
- Không sử dụng Public Subnets cho database.
- DB Subnet Group sẵn sàng để sử dụng khi tạo Amazon RDS MySQL.