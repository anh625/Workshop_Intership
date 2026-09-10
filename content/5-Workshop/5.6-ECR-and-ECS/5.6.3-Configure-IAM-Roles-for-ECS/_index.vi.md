---
title : "Cấu hình IAM Roles cho ECS"
date : 2026-08-30
weight : 3
chapter : false
pre : " <b> 5.6.3. </b> "
---

## 1. Tạo IAM Execution Role cho ECS

IAM Execution Role cho phép Amazon ECS Fargate thực hiện các thao tác cần thiết thay cho container, bao gồm:

- Pull Docker Images từ Amazon ECR.
- Ghi Container Logs lên Amazon CloudWatch Logs.
- Truy cập AWS Secrets Manager để lấy thông tin xác thực database.

Mở **AWS Management Console** và truy cập:

```text
IAM → Roles
```

Chọn:

```text
Create role
```

---

### Bước 1: Chọn Trusted Entity

Tại **Trusted entity type**, chọn:

```text
AWS service
```

Tại **Service or use case**, chọn:

```text
Elastic Container Service
```

Sau đó chọn use case:

```text
Elastic Container Service Task
```

Chọn:

```text
Next
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/role1.png)

---

### Bước 2: Gắn AWS Managed Policy

Tìm và chọn policy:

```text
AmazonECSTaskExecutionRolePolicy
```

Policy này cho phép ECS Task thực hiện các thao tác cơ bản như lấy Docker Image từ Amazon ECR và ghi logs.

Chọn:

```text
Next
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/role2.png)

---

### Bước 3: Đặt tên IAM Role

Đặt Role name:

```text
ecsTaskExecutionRole-custom
```

Có thể nhập Description:

```text
IAM execution role for ECS Fargate tasks
```

Chọn:

```text
Create role
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/role3.png)

---

## 2. Cấu hình quyền truy cập AWS Secrets Manager

Worker và Order Service cần lấy mật khẩu RDS MySQL từ AWS Secrets Manager.

Do đó, IAM Execution Role cần có quyền đọc Secret.

Truy cập:

```text
IAM → Roles
→ ecsTaskExecutionRole-custom
```

Chọn:

```text
Add permissions
→ Create inline policy
```

Chuyển sang:

```text
JSON
```

Nhập policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "*"
    }
  ]
}
```

Chọn:

```text
Next
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/role4.png)

Đặt tên policy:

```text
ECSSecretsManagerReadPolicy
```

Sau đó chọn:

```text
Create policy
```

> Trong môi trường production, nên thay `"Resource": "*"` bằng ARN cụ thể của Secret để áp dụng nguyên tắc **Least Privilege**.

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/role5.png)

---

## 3. Kiểm tra IAM Execution Role

Quay lại:

```text
IAM → Roles
```

Tìm:

```text
ecsTaskExecutionRole-custom
```

Kiểm tra các permissions của Role.

Role cần có:

| Policy | Mục đích |
|---|---|
| `AmazonECSTaskExecutionRolePolicy` | Pull Image từ ECR và ghi CloudWatch Logs |
| `ECSSecretsManagerReadPolicy` | Đọc database credentials từ Secrets Manager |

Kiểm tra **Trust relationships** của Role.

Trusted service phải cho phép:

```text
ecs-tasks.amazonaws.com
```

Điều này cho phép ECS Tasks sử dụng Role khi chạy trên AWS Fargate.

---

## 4. Kiểm tra ARN của IAM Role

Trong trang chi tiết của Role, lưu lại Role ARN.

ARN có dạng:

```text
arn:aws:iam::<AWS_ACCOUNT_ID>:role/ecsTaskExecutionRole-custom
```

ARN này sẽ được sử dụng khi cấu hình **ECS Task Definitions** trong phần **5.6.5 Tạo ECS Task Definitions**.

---

## 5. Phân biệt Execution Role và Task Role

Trong hệ thống này cần phân biệt hai loại IAM Role:

| Role | Chức năng |
|---|---|
| Execution Role | ECS Agent sử dụng để pull image, ghi logs và lấy Secret |
| Task Role | Application bên trong container sử dụng để gọi AWS APIs |

Đối với Gateway, Worker và Order, các thao tác như pull image từ ECR, ghi CloudWatch Logs và inject Secret vào container được thực hiện thông qua **Execution Role**.

Nếu application không trực tiếp gọi AWS APIs, **Task Role có thể để trống**.

---

## 6. Sơ đồ quyền IAM

Luồng hoạt động của Execution Role:

```text
ECS Fargate Task
       │
       │ Assume Role
       ▼
ecsTaskExecutionRole-custom
       │
       ├── Amazon ECR
       │      └── Pull Docker Image
       │
       ├── CloudWatch Logs
       │      └── Write Container Logs
       │
       └── AWS Secrets Manager
              └── Get RDS Credentials
```

Sau khi ECS Task khởi chạy, ECS sử dụng Execution Role để thực hiện các thao tác cần thiết trước và trong quá trình chạy container.

---

## 7. Kết quả mong đợi

Sau khi hoàn thành phần này:

- IAM Role `ecsTaskExecutionRole-custom` được tạo thành công.
- Role có Trusted Entity là ECS Tasks.
- Policy `AmazonECSTaskExecutionRolePolicy` được gắn vào Role.
- Policy `ECSSecretsManagerReadPolicy` được cấu hình để đọc Secret.
- ECS có quyền pull Docker Images từ Amazon ECR.
- ECS có quyền ghi Container Logs lên CloudWatch Logs.
- ECS có quyền lấy database credentials từ AWS Secrets Manager.
- ARN của `ecsTaskExecutionRole-custom` được lưu lại.
- IAM Role đã sẵn sàng để sử dụng trong các ECS Task Definitions.