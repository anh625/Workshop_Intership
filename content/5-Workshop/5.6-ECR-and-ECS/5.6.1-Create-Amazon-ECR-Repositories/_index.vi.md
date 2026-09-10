---
title : "Tạo Amazon ECR Repositories"
date : 2026-08-30
weight : 1
chapter : false
pre : " <b> 5.6.1. </b> "
---

## 1. Tạo Amazon ECR Repositories

Amazon Elastic Container Registry (ECR) được sử dụng để lưu trữ các Docker Image của ba microservices trước khi triển khai lên Amazon ECS Fargate.

Hệ thống sử dụng ba Repository độc lập:

| Microservice | ECR Repository | Port |
|---|---|---:|
| Gateway | `gateway-repo` | `3000` |
| Worker | `worker-repo` | `3001` |
| Order | `order-repo` | `3002` |

Tất cả Repository được tạo trong AWS Region:

```text
ap-southeast-1
```

---

## 2. Tạo Gateway ECR Repository

### Bước 1: Mở Amazon ECR

Truy cập **AWS Management Console** và tìm kiếm:

```text
Elastic Container Registry
```

Chọn:

```text
Elastic Container Registry (ECR)
```

Trong menu bên trái, chọn:

```text
Repositories
```

Sau đó chọn:

```text
Create repository
```

---

### Bước 2: Cấu hình Repository

Tại trang **Create repository**, cấu hình:

| Thuộc tính | Giá trị |
|---|---|
| Repository name | `gateway-repo` |
| Tag immutability | Disabled |
| Scan on push | Enabled hoặc Disabled |
| Encryption | AES-256 |

Có thể sử dụng cấu hình:

```text
Repository name: gateway-repo
Visibility: Private
Tag immutability: Disabled
Encryption: AES-256
```

Sau đó chọn:

```text
Create repository
```

---

### Bước 3: Kiểm tra Gateway Repository

Sau khi tạo thành công, Repository:

```text
gateway-repo
```

sẽ xuất hiện trong danh sách ECR Repositories.

Repository URI có dạng:

```text
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/gateway-repo
```

Lưu lại Repository URI để sử dụng trong bước push Docker Image.

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/repo1.png)

---

## 3. Tạo Worker ECR Repository

Thực hiện tương tự như Gateway.

Chọn:

```text
Create repository
```

Cấu hình:

| Thuộc tính | Giá trị |
|---|---|
| Repository name | `worker-repo` |
| Tag immutability | Disabled |
| Scan on push | Enabled hoặc Disabled |
| Encryption | AES-256 |

Chọn:

```text
Create repository
```

Sau khi tạo thành công, Repository URI có dạng:

```text
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/worker-repo
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/repo2.png)

---

## 4. Tạo Order ECR Repository

Tiếp tục chọn:

```text
Create repository
```

Cấu hình:

| Thuộc tính | Giá trị |
|---|---|
| Repository name | `order-repo` |
| Tag immutability | Disabled |
| Scan on push | Enabled hoặc Disabled |
| Encryption | AES-256 |

Chọn:

```text
Create repository
```

Repository URI có dạng:

```text
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/order-repo
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/repo3.png)

---

## 5. Kiểm tra các ECR Repositories

Sau khi hoàn tất, quay lại:

```text
Amazon ECR → Repositories
```

Kiểm tra danh sách:

| Repository | Visibility | Image |
|---|---|---|
| `gateway-repo` | Private | Chưa có |
| `worker-repo` | Private | Chưa có |
| `order-repo` | Private | Chưa có |

Ở thời điểm này các Repository có thể chưa có Docker Image. Image sẽ được build và push trong phần **5.6.2 Push Docker Images to Amazon ECR**.

---

## 6. Kiểm tra bằng AWS CLI

Nếu AWS CLI đã được cấu hình, có thể kiểm tra các Repository bằng:

```bash
aws ecr describe-repositories \
  --repository-names gateway-repo worker-repo order-repo \
  --region ap-southeast-1
```

Hoặc kiểm tra riêng từng Repository:

```bash
aws ecr describe-repositories \
  --repository-name gateway-repo \
  --region ap-southeast-1
```

```bash
aws ecr describe-repositories \
  --repository-name worker-repo \
  --region ap-southeast-1
```

```bash
aws ecr describe-repositories \
  --repository-name order-repo \
  --region ap-southeast-1
```

Nếu Repository tồn tại, AWS CLI sẽ trả về thông tin tương ứng.

---

## 7. Lưu lại Repository URI

Các URI cần sử dụng ở bước tiếp theo:

```text
Gateway:
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/gateway-repo

Worker:
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/worker-repo

Order:
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/order-repo
```

Trong đó:

```text
<AWS_ACCOUNT_ID>
```

là AWS Account ID của tài khoản đang sử dụng.

Có thể lấy Account ID bằng:

```bash
aws sts get-caller-identity \
  --query Account \
  --output text
```

---

## 8. Kết quả mong đợi

Sau khi hoàn thành phần này:

- Repository `gateway-repo` được tạo thành công.
- Repository `worker-repo` được tạo thành công.
- Repository `order-repo` được tạo thành công.
- Cả ba Repository đều ở chế độ **Private**.
- Các Repository được tạo trong Region `ap-southeast-1`.
- Repository URI của cả ba service được xác định.
- ECR đã sẵn sàng nhận Docker Image của Gateway, Worker và Order.
- Các Docker Image sẽ được build và push lên các Repository này trong phần **5.6.2 Push Docker Images to Amazon ECR**.