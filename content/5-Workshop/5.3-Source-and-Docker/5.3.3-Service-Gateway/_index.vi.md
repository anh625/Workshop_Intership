---
title : "Service Gateway"
date : 2026-08-30
weight : 3
chapter : false
pre : " <b> 5.3.3. </b> "
---

## 1. Tổng quan Service Gateway

Service **Gateway** là service tiếp nhận request ở cổng **3000** của hệ thống.

Gateway được xây dựng bằng **Node.js + Express** và có các thành phần chính:

- Health Check Endpoint phục vụ Application Load Balancer (ALB).
- Root route để kiểm tra service.
- API `/api/auth` đại diện cho nghiệp vụ Auth.
- Sử dụng biến môi trường `PORT`, `HOST` và `SERVICE_URL` để có thể cấu hình khi chạy container.

Thông tin cấu hình:

| Thành phần | Giá trị |
|---|---|
| Service | Gateway |
| Port | `3000` |
| Health Check | `/api/auth/health` |
| API | `/api/auth` |
| Base Image | `node:22-slim` |

---

## 2. Cấu hình mã nguồn Gateway

Tạo file:

```text
gateway/src/index.js
```

Sử dụng nội dung sau:

```javascript
'use strict';

const express = require('express');
const axios = require('axios');

const PORT = process.env.PORT || 3000;
const HOST = process.env.HOST || "0.0.0.0";
const SERVICE_URL = process.env.SERVICE_URL || "http://worker:3001";

const app = express();

// 1. Health check endpoint cho ALB Target Group
app.get('/api/auth/health', (req, res) => {
  res.status(200).json({
    status: 'OK',
    service: 'gateway-auth'
  });
});

// 2. Root route
app.get("/", (req, res) => {
  res.send('Gateway Auth Service is running!\n');
});

// 3. Endpoint dữ liệu nghiệp vụ giả lập
app.get("/api/auth", async (req, res) => {
  res.json({
    message: "gateway Service is operational",
  });
});

app.listen(PORT, HOST, () => {
  console.log(`Gateway service running on http://${HOST}:${PORT}`);
});

// Trigger CI/CD test
```

Trong đó:

- `PORT` xác định port mà Gateway sử dụng, mặc định là `3000`.
- `HOST` mặc định là `0.0.0.0` để service có thể nhận request từ bên ngoài container.
- `/api/auth/health` trả về HTTP `200` khi service hoạt động bình thường.
- `/api/auth` là endpoint nghiệp vụ giả lập của Gateway.
- `SERVICE_URL` được chuẩn bị để cấu hình địa chỉ của Worker service trong môi trường container.

---

## 3. Cấu hình package.json

File:

```text
gateway/package.json
```

Gateway sử dụng hai package chính:

```json
{
  "dependencies": {
    "axios": "^1.13.2",
    "express": "^5.1.0"
  }
}
```

Sau khi cập nhật `package.json`, cài đặt dependencies:

```powershell
cd gateway
npm install
```

Có thể kiểm tra dependencies:

```powershell
npm list --depth=0
```

---

## 4. Cấu hình Dockerfile

Tạo hoặc cập nhật file:

```text
gateway/Dockerfile
```

Nội dung:

```dockerfile
FROM node:22-slim

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm install --production

COPY . .

EXPOSE 3000

ENV PORT=3000

CMD ["node", "src/index.js"]
```

Dockerfile sử dụng `node:22-slim` làm base image để tạo container Node.js có kích thước tương đối nhẹ.

Quy trình build gồm:

1. Chọn Node.js 22 Slim.
2. Thiết lập thư mục `/usr/src/app`.
3. Copy `package.json` và `package-lock.json`.
4. Cài đặt production dependencies.
5. Copy source code vào container.
6. Expose port `3000`.
7. Khởi chạy `src/index.js`.

---

## 5. Cấu hình buildspec.yml

Tạo file:

```text
gateway/buildspec.yml
```

Nội dung:

```yaml
version: 0.2

phases:
  pre_build:
    commands:
      - echo "Logging in to Amazon ECR..."
      - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com
      - REPOSITORY_URI=$AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com/$IMAGE_REPO_NAME
      - COMMIT_HASH=$(echo $CODEBUILD_RESOLVED_SOURCE_VERSION | cut -c 1-7)
      - IMAGE_TAG=${COMMIT_HASH:=latest}

  build:
    commands:
      - echo "Building Gateway image..."
      - docker build -t $REPOSITORY_URI:latest -f gateway/Dockerfile gateway/
      - docker tag $REPOSITORY_URI:latest $REPOSITORY_URI:$IMAGE_TAG

  post_build:
    commands:
      - echo "Pushing Gateway image to ECR..."
      - docker push $REPOSITORY_URI:latest
      - docker push $REPOSITORY_URI:$IMAGE_TAG
      - printf '[{"name":"gateway-container","imageUri":"%s"}]' $REPOSITORY_URI:$IMAGE_TAG > imagedefinitions.json

artifacts:
  files:
    - imagedefinitions.json
```

File `buildspec.yml` thực hiện các bước:

- Đăng nhập vào Amazon ECR.
- Xác định repository image.
- Lấy 7 ký tự đầu của commit hash làm image tag.
- Build Docker Image của Gateway.
- Tag image với `latest` và commit hash.
- Push image lên Amazon ECR.
- Tạo `imagedefinitions.json` phục vụ quá trình triển khai ECS.

---

## 6. Build Docker Image

Từ thư mục gốc của project, chạy:

```powershell
docker build -t gateway:local ./gateway
```

Kiểm tra image:

```powershell
docker images gateway
```

Kết quả mong đợi là image `gateway` với tag `local` xuất hiện trong danh sách Docker Images.

---

## 7. Chạy Gateway Container

Khởi chạy container:

```powershell
docker run -d -p 3000:3000 --name test-gw gateway:local
```

Kiểm tra container:

```powershell
docker ps
```

Gateway phải có trạng thái đang chạy và port `3000` được mapping từ máy host tới container.

---

## 8. Kiểm tra Health Check

Gửi request tới Health Check Endpoint:

```powershell
curl.exe http://localhost:3000/api/auth/health
```

Kết quả mong đợi:

```json
{
  "status": "OK",
  "service": "gateway-auth"
}
```

Endpoint này sẽ được sử dụng sau này làm **Health Check Path** cho Target Group của Gateway trên Application Load Balancer.

---

## 9. Kiểm tra Gateway API

Kiểm tra root route:

```powershell
curl.exe http://localhost:3000/
```

Kết quả:

```text
Gateway Auth Service is running!
```

Tiếp tục kiểm tra API Gateway:

```powershell
curl.exe http://localhost:3000/api/auth
```

Kết quả:

```json
{
  "message": "gateway Service is operational"
}
```

---

## 10. Dọn dẹp Container

Sau khi hoàn tất kiểm thử:

```powershell
docker rm -f test-gw
```

---

## 11. Kết quả mong đợi

Sau khi hoàn thành phần Gateway, cần đạt được:

- Gateway chạy trên port `3000`.
- Docker Image `gateway:local` được build thành công.
- Container Gateway khởi động thành công.
- `/api/auth/health` trả về HTTP `200`.
- `/` trả về thông báo Gateway đang hoạt động.
- `/api/auth` trả về dữ liệu nghiệp vụ giả lập.
- Dockerfile sẵn sàng cho việc build image trên AWS.
- `buildspec.yml` sẵn sàng cho quá trình build và push image lên Amazon ECR.