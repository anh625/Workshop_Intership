---
title : "Cấu hình AWS Secrets Manager"
date : 2026-08-30
weight : 3
chapter : false
pre : " <b> 5.5.3. </b> "
---

## 1. Truy cập AWS Secrets Manager

Đăng nhập vào **AWS Management Console**.

Tìm kiếm và truy cập dịch vụ **AWS Secrets Manager**.

Đảm bảo Region đang sử dụng là:

```text
ap-southeast-1 (Singapore)
```

Tại giao diện Secrets Manager, nhấn **Store a new secret**.

---

## 2. Chọn Secret Type

Tại phần **Choose secret type**, chọn:

```text
Credentials for Amazon RDS database
```

Tại phần thông tin Credentials, nhập:

| Thông số | Giá trị |
|---|---|
| User name | `admin` |
| Password | Mật khẩu Master của RDS |
| Database | `project-mysql-db` |

Username phải khớp với tài khoản Master Username đã cấu hình khi tạo RDS MySQL.

Không ghi mật khẩu trực tiếp vào source code hoặc Docker Image.

---

## 3. Kiểm tra thông tin Database

Kiểm tra lại database được chọn:

```text
project-mysql-db
```

Đảm bảo đây chính là RDS MySQL Instance đã tạo ở phần `5.5.2`.

Nhấn **Next**.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/sm1.png)

---

## 4. Đặt tên Secret

Tại phần cấu hình Secret name, nhập:

```text
project/mysql/credentials
```

Tên Secret được đặt theo cấu trúc để dễ quản lý khi sử dụng cho các ECS Task Definition.

Nhấn **Next**.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/sm2.png)

---

## 5. Cấu hình Rotation

Tại phần cấu hình **Rotation**:

- Có thể giữ cấu hình mặc định.
- Đối với môi trường thực hành/đồ án, để **Rotation disabled**.

Sau đó nhấn **Next** và kiểm tra lại toàn bộ thông tin Secret.

Nhấn **Store** để tạo Secret.

---

## 6. Lấy Secret ARN

Sau khi Secret được tạo thành công, mở Secret:

```text
project/mysql/credentials
```

Tìm trường **Secret ARN** và lưu lại giá trị.

ARN có dạng tương tự:

```text
arn:aws:secretsmanager:ap-southeast-1:xxxx:secret:project/mysql/credentials-xxxx
```

Secret ARN sẽ được sử dụng trong **ECS Task Definition** ở các bước triển khai ECS tiếp theo.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/sm3.png)

---

## 7. Kiểm tra Secret

Tại danh sách Secrets Manager, kiểm tra:

| Mục | Giá trị mong đợi |
|---|---|
| Secret name | `project/mysql/credentials` |
| Secret type | RDS Database Credentials |
| Username | `admin` |
| Database | `project-mysql-db` |
| Region | `ap-southeast-1` |
| Rotation | Disabled |
| Secret ARN | Đã tạo |

Có thể mở Secret để kiểm tra phần **Secret value**.

Không đưa Secret value, password hoặc các thông tin nhạy cảm vào GitHub Repository.

---

## 8. Vai trò của Secret trong hệ thống

Sau khi hoàn thành cấu hình, thông tin xác thực database sẽ được quản lý tập trung bởi AWS Secrets Manager.

Luồng sử dụng Secret trong các bước tiếp theo:

```text
AWS Secrets Manager
        │
        │ Secret ARN
        ▼
ECS Task Definition
        │
        │ Inject Secret
        ▼
Worker / Order Container
        │
        │ DB credentials
        ▼
RDS MySQL
```

Các thông tin kết nối của ứng dụng gồm:

| Environment Variable | Giá trị |
|---|---|
| `DB_HOST` | RDS Endpoint |
| `DB_USER` | `admin` |
| `DB_PASSWORD` | Lấy từ Secrets Manager |
| `DB_NAME` | `microservices_db` |
| `DB_PORT` | `3306` |

Trong đó, `DB_PASSWORD` không được hardcode trong source code.

---

## 9. Kết quả mong đợi

Sau khi hoàn thành:

- AWS Secrets Manager Secret được tạo thành công.
- Secret có tên `project/mysql/credentials`.
- Secret chứa thông tin xác thực của `project-mysql-db`.
- Username là `admin`.
- Password được lưu trong Secrets Manager thay vì source code.
- Secret ARN được lưu lại để sử dụng trong ECS Task Definition.
- Rotation được để Disabled cho môi trường thực hành.
- Thông tin đăng nhập database không được commit lên GitHub.
- AWS Secrets Manager sẵn sàng cung cấp credentials cho Worker và Order trong quá trình triển khai ECS.