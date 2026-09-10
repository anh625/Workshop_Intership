---
title : "Khởi tạo Amazon RDS MySQL"
date : 2026-08-30
weight : 2
chapter : false
pre : " <b> 5.5.2. </b> "
---

## 1. Truy cập Amazon RDS

Đăng nhập vào **AWS Management Console**.

Tìm kiếm và truy cập dịch vụ **Amazon RDS**.

Đảm bảo Region đang sử dụng là:

```text
ap-southeast-1 (Singapore)
```

Tại menu bên trái, chọn:

```text
Databases
```

Nhấn **Create database** -> **Full configuration**.

---

## 2. Chọn phương thức tạo Database

Tại phần **Choose a database creation method**:

- Chọn **Full configuration**.

Phương thức này cho phép cấu hình chi tiết Engine, Instance, Storage, Connectivity và các tùy chọn bảo mật.

---

## 3. Cấu hình Engine

Tại phần **Engine options**:

| Thông số | Giá trị |
|---|---|
| Engine type | `MySQL` |
| Engine Version | Phiên bản MySQL 8.0.x được AWS khuyến nghị |

Chọn **Full configuration** để có thể cấu hình đầy đủ các thành phần của RDS.

---

## 4. Chọn Template

Tại phần **Templates**:

- Chọn **Sandbox**.

Template này phù hợp với môi trường thực hành/đồ án và giúp tối ưu chi phí.

> Không sử dụng cấu hình Multi-AZ Production nếu mục tiêu của project là thực hành và kiểm soát chi phí.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/rds1.png)

---

## 5. Cấu hình Database Settings

Tại phần **Settings**, cấu hình:

| Thông số | Giá trị |
|---|---|
| DB instance identifier | `project-mysql-db` |
| Master username | `admin` |
| Master password | Mật khẩu an toàn do người triển khai đặt (vd: Admin123456!)|

Ví dụ:

```text
Master username: admin
Master password: <YOUR_SECURE_PASSWORD>
```

Không commit hoặc lưu mật khẩu trực tiếp trong source code.

Mật khẩu này sẽ được sử dụng để cấu hình **AWS Secrets Manager** trong phần `5.5.3`.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/rds2.png)

---

## 6. Cấu hình Instance

Tại phần **Instance configuration**, chọn instance class phù hợp với môi trường thực hành:

- `db.t3.micro`
- hoặc `db.t4g.micro`

Ưu tiên sử dụng cấu hình nhỏ để kiểm soát chi phí trong quá trình thực hành.

---

## 7. Cấu hình Storage

Tại phần **Storage**:

| Thông số | Giá trị |
|---|---|
| Storage type | General Purpose SSD (`gp2` hoặc `gp3`) |
| Allocated storage | `20 GiB` |
| Storage autoscaling | Có thể bỏ chọn |

Thiết lập 20 GiB phù hợp với môi trường database của project.

Có thể tắt Storage Autoscaling để tránh việc dung lượng tự động tăng ngoài dự kiến trong quá trình thực hành.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/rds3.png)

---

## 8. Cấu hình Connectivity

Đây là phần quan trọng để đảm bảo RDS được triển khai trong Private Subnets.

Tại phần **Connectivity**, cấu hình:

| Thông số | Giá trị |
|---|---|
| Virtual Private Cloud (VPC) | `project-vpc` |
| DB Subnet Group | `project-db-subnet-group` |
| Public access | `No` |
| Database port | `3306` |

### VPC

Chọn:

```text
project-vpc
```

### DB Subnet Group

Chọn DB Subnet Group đã tạo ở phần `5.5.1`:

```text
project-db-subnet-group
```

### Public Access

Chọn:

```text
No
```

Thiết lập này đảm bảo RDS không được cấp địa chỉ truy cập công khai trực tiếp từ Internet.

---

## 9. Cấu hình Security Group

Tại **VPC security group (firewall)**:

- Chọn **Choose existing**.
- Xóa `default` Security Group nếu AWS tự động thêm vào.
- Chọn:

```text
rds-sg
```

Security Group `rds-sg` đã được cấu hình ở bước `5.4.2` để chỉ cho phép kết nối MySQL port `3306` từ `ecs-tasks-sg`.

Mô hình truy cập:

```text
Internet
    ↓
ALB
    ↓
ECS Tasks
    ↓
RDS MySQL :3306
```

Không cấu hình truy cập trực tiếp:

```text
Internet → RDS
```

---

## 10. Cấu hình Availability Zone và Port

Tại phần Connectivity:

- **Availability Zone:** chọn `No preference`.
- **Database port:** giữ nguyên:

```text
3306
```

Port `3306` là port MySQL được sử dụng để các ECS Tasks kết nối tới RDS.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/rds4.png)

---

## 11. Cấu hình Additional Configuration

Tại phần **Additional configuration**:

### Initial database name

Nhập:

```text
microservices_db
```

Database này sẽ được sử dụng bởi các microservices cần truy cập dữ liệu như Worker và Order.

### Automated Backups

Có thể giữ thời gian lưu backup từ:

```text
1 - 7 days
```

Tùy nhu cầu kiểm thử và sao lưu của project.

### Deletion Protection

Đối với môi trường thực hành, có thể **bỏ chọn Deletion Protection** để thuận tiện cho việc xóa tài nguyên sau khi hoàn thành project.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/rds5.png)

---

## 12. Tạo RDS Database

Kiểm tra lại toàn bộ cấu hình:

| Hạng mục | Giá trị |
|---|---|
| Engine | MySQL |
| DB Identifier | `project-mysql-db` |
| Instance | `db.t3.micro` hoặc `db.t4g.micro` |
| Storage | `20 GiB` |
| VPC | `project-vpc` |
| DB Subnet Group | `project-db-subnet-group` |
| Public Access | `No` |
| Security Group | `rds-sg` |
| Port | `3306` |
| Initial Database | `microservices_db` |

Kéo xuống cuối trang và nhấn **Create database**.

Quá trình khởi tạo có thể mất vài phút.

Chờ trạng thái chuyển từ:

```text
Creating
```

sang:

```text
Available
```

---

## 13. Lấy RDS Endpoint

Sau khi RDS có trạng thái **Available**:

1. Nhấn vào database `project-mysql-db`.
2. Tại phần **Connectivity & security**, tìm **Endpoint**.
3. Sao chép Endpoint của RDS.

Endpoint có dạng tương tự:

```text
project-mysql-db.cxxxxxx.ap-southeast-1.rds.amazonaws.com
```

Endpoint này sẽ được sử dụng làm giá trị `DB_HOST` khi cấu hình các microservices và ECS Task Definition.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/rds6.png)

---

## 14. Kiểm tra cấu hình mạng và bảo mật

Kiểm tra lại các thông tin:

- RDS thuộc `project-vpc`.
- RDS sử dụng `project-db-subnet-group`.
- DB Subnet Group chứa 2 Private Subnets.
- **Public Access = No**.
- Security Group = `rds-sg`.
- Port = `3306`.
- Database = `microservices_db`.
- RDS Status = `Available`.

Mô hình bảo mật mong muốn:

```text
Internet
   │
   ▼
ALB (alb-sg)
   │
   ▼
ECS Fargate Tasks (ecs-tasks-sg)
   │
   │ TCP 3306
   ▼
RDS MySQL (rds-sg)
```

---

## 15. Kết quả mong đợi

Sau khi hoàn thành:

- Amazon RDS MySQL `project-mysql-db` được tạo thành công.
- RDS sử dụng MySQL 8.0.x.
- RDS sử dụng `project-db-subnet-group`.
- Database được triển khai trong Private Subnets.
- **Public Access được đặt là `No`**.
- RDS sử dụng `rds-sg`.
- Chỉ ECS Tasks được phép kết nối tới RDS thông qua port `3306`.
- Database `microservices_db` được khởi tạo.
- RDS chuyển sang trạng thái **Available**.
- RDS Endpoint được lấy lại để sử dụng ở các bước cấu hình ECS và Secrets Manager.