---
title : "Đẩy Docker Images lên Amazon ECR"
date : 2026-08-30
weight : 2
chapter : false
pre : " <b> 5.6.2. </b> "
---

## 1. Xác thực Docker với Amazon ECR

Trước khi đẩy Docker Images lên Amazon ECR, Docker cần được xác thực với ECR Registry.

Mở **PowerShell** hoặc **Command Prompt** và kiểm tra cấu hình AWS CLI:

```bash
aws sts get-caller-identity
```

Lệnh trên sẽ trả về thông tin về AWS Account hiện tại.

Lấy AWS Account ID:

```bash
aws sts get-caller-identity \
  --query Account \
  --output text
```

Có thể lưu AWS Account ID vào biến môi trường:

```powershell
$AWS_ACCOUNT_ID = aws sts get-caller-identity --query Account --output text
```

Thiết lập AWS Region:

```powershell
$AWS_DEFAULT_REGION = "ap-southeast-1"
```

Xác thực Docker với Amazon ECR:

```powershell
aws ecr get-login-password --region ap-southeast-1 | `
docker login --username AWS --password-stdin `
"$AWS_ACCOUNT_ID.dkr.ecr.ap-southeast-1.amazonaws.com"
```

Nếu xác thực thành công, Docker sẽ trả về:

```text
Login Succeeded
```

---

## 2. Build Docker Image cho Gateway

Di chuyển đến thư mục gốc của project:

```bash
cd aws-microservices-project
```

Build Docker Image cho Gateway:

```bash
docker build -t <AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/gateway-repo:latest ./gateway
```

Docker Image được build từ `Dockerfile` tại:

```text
gateway/Dockerfile
```

Kiểm tra Docker Image trên máy local:

```bash
docker images
```

Gateway Image sẽ xuất hiện với Repository:

```text
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/gateway-repo
```

---

## 3. Push Gateway Image lên Amazon ECR

Đẩy Image với tag `latest`:

```bash
docker push <AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/gateway-repo:latest
```

Docker sẽ upload các image layers lên Amazon ECR.

Sau khi push thành công, Repository Gateway sẽ chứa:

```text
gateway-repo
└── latest
```

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/image1.png)

---

## 4. Build Docker Image cho Worker

Build Worker Image:

```bash
docker build -t <AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/worker-repo:latest ./worker
```

Image được build từ:

```text
worker/Dockerfile
```

Kiểm tra Image:

```bash
docker images
```

---

## 5. Push Worker Image lên Amazon ECR

Đẩy Worker Image:

```bash
docker push <AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/worker-repo:latest
```

Sau khi push thành công, Repository:

```text
worker-repo
└── latest
```

sẽ có mặt trên Amazon ECR.

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/image2.png)

---

## 6. Build Docker Image cho Order

Build Order Image:

```bash
docker build -t <AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/order-repo:latest ./order
```

Image được build từ:

```text
order/Dockerfile
```

Kiểm tra Image:

```bash
docker images
```

---

## 7. Push Order Image lên Amazon ECR

Đẩy Order Image:

```bash
docker push <AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/order-repo:latest
```

Sau khi push thành công, Repository:

```text
order-repo
└── latest
```

sẽ có mặt trên Amazon ECR.

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/image3.png)

---

## 8. Kiểm tra Images trên Amazon ECR

Mở:

```text
AWS Management Console
→ Amazon ECR
→ Repositories
```

Các Repository sau đây phải chứa Docker Images:

| Microservice | Repository | Tag |
|---|---|---|
| Gateway | `gateway-repo` | `latest` |
| Worker | `worker-repo` | `latest` |
| Order | `order-repo` | `latest` |

Chọn từng Repository và kiểm tra Image xuất hiện với tag `latest`.

---

## 9. Kiểm tra bằng AWS CLI

Kiểm tra Gateway Image:

```bash
aws ecr describe-images \
  --repository-name gateway-repo \
  --region ap-southeast-1
```

Kiểm tra Worker Image:

```bash
aws ecr describe-images \
  --repository-name worker-repo \
  --region ap-southeast-1
```

Kiểm tra Order Image:

```bash
aws ecr describe-images \
  --repository-name order-repo \
  --region ap-southeast-1
```

Kết quả trả về phải chứa Image Tag:

```text
latest
```

---

## 10. Lưu lại ECR Image URIs

Các Docker Image URI sẽ được sử dụng trong ECS Task Definitions:

```text
Gateway:
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/gateway-repo:latest

Worker:
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/worker-repo:latest

Order:
<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/order-repo:latest
```

Các Image URI này sẽ được sử dụng khi cấu hình các ECS Task Definition tương ứng trong phần **5.6.5 Tạo ECS Task Definitions**.

---

## 11. Kết quả mong đợi

Sau khi hoàn thành phần này:

- Docker được xác thực thành công với Amazon ECR.
- Docker Image của Gateway được build thành công.
- Docker Image của Worker được build thành công.
- Docker Image của Order được build thành công.
- Gateway Image được push lên `gateway-repo`.
- Worker Image được push lên `worker-repo`.
- Order Image được push lên `order-repo`.
- Cả ba Repository đều chứa Image với tag `latest`.
- ECR Image URI của cả ba service được xác định để cấu hình ECS Task Definitions.
- Các Docker Images đã sẵn sàng để triển khai trên Amazon ECS Fargate.