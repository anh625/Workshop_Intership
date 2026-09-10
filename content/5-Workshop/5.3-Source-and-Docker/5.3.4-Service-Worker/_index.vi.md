---
title : "Service Worker"
date : 2026-08-30
weight : 4
chapter : false
pre : " <b> 5.3.4. </b> "
---

## 1. Cấu hình mã nguồn Worker

Service **Worker** đảm nhiệm nghiệp vụ Catalog/Product và chạy trên port **3001**.

Worker sử dụng **Node.js + Express** và được cấu hình Connection Pool bằng thư viện `mysql2/promise` để chuẩn bị kết nối tới **Amazon RDS MySQL**.

Tạo hoặc cập nhật file:

```text
worker/src/index.js
```

Nội dung:

```javascript
'use strict';

const express = require('express');
const mysql = require('mysql2/promise');

const PORT = process.env.PORT || 3001;
const HOST = process.env.HOST || "0.0.0.0";

const app = express();

app.use(express.json());

// Cấu hình Connection Pool kết nối tới Amazon RDS MySQL
const dbPool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME || 'microservices_db',
  port: process.env.DB_PORT || 3306,
  waitForConnections: true,
  connectionLimit: 5,
  connectTimeout: 5000,
  ssl: {
    rejectUnauthorized: false
  }
});

// 1. Health check endpoint cho ALB Target Group
app.get('/api/products/health', (req, res) => {
  res.status(200).json({
    status: 'OK',
    service: 'worker-product'
  });
});

// 2. Endpoint kiểm thử kết nối MySQL
app.get('/api/products/db-test', async (req, res) => {
  try {
    const [rows] = await dbPool.query(
      'SELECT 1 + 1 AS solution, NOW() AS currentTime'
    );

    res.json({
      database_status: "Connected successfully to RDS MySQL!",
      query_result: rows[0]
    });
  } catch (error) {
    res.status(500).json({
      database_status: "Connection failed",
      error_code: error.code,
      details: error.message
    });
  }
});

// 3. Endpoint dữ liệu nghiệp vụ
app.get('/api/products', (req, res) => {
  res.json({
    message: "Hello from Worker Service!",
    timestamp: new Date()
  });
});

app.listen(PORT, HOST, () => {
  console.log(`Worker service running on http://${HOST}:${PORT}`);
});
```

---

## 2. Giải thích các thành phần chính

### 2.1. Express và MySQL

Worker sử dụng:

```javascript
const express = require('express');
const mysql = require('mysql2/promise');
```

Trong đó:

- `express` dùng để xây dựng HTTP API.
- `mysql2/promise` cung cấp API Promise để làm việc với MySQL.
- Worker không còn phụ thuộc vào MongoDB local.
- Connection Pool được chuẩn bị để kết nối tới Amazon RDS MySQL.

---

### 2.2. Cấu hình Connection Pool

Connection Pool được tạo bằng:

```javascript
const dbPool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME || 'microservices_db',
  port: process.env.DB_PORT || 3306,
  waitForConnections: true,
  connectionLimit: 5,
  connectTimeout: 5000,
  ssl: {
    rejectUnauthorized: false
  }
});
```

Các thông tin kết nối database được lấy từ Environment Variables:

| Variable | Mục đích | Giá trị mặc định |
|---|---|---|
| `DB_HOST` | Địa chỉ RDS MySQL | Không có |
| `DB_USER` | Username MySQL | Không có |
| `DB_PASSWORD` | Password MySQL | Không có |
| `DB_NAME` | Tên database | `microservices_db` |
| `DB_PORT` | Port MySQL | `3306` |

Các biến này sẽ được cấu hình khi triển khai Worker Container trên AWS.

---

## 3. Health Check Endpoint

Worker cung cấp endpoint:

```text
GET /api/products/health
```

Code:

```javascript
app.get('/api/products/health', (req, res) => {
  res.status(200).json({
    status: 'OK',
    service: 'worker-product'
  });
});
```

Endpoint này không thực hiện truy vấn database mà chỉ kiểm tra Worker có đang hoạt động hay không.

Sau này endpoint được sử dụng làm Health Check Path cho **ALB Target Group**.

Kiểm tra:

```powershell
curl.exe http://localhost:3001/api/products/health
```

Kết quả:

```json
{
  "status": "OK",
  "service": "worker-product"
}
```

---

## 4. Kiểm thử kết nối Amazon RDS MySQL

Worker cung cấp endpoint:

```text
GET /api/products/db-test
```

Code:

```javascript
app.get('/api/products/db-test', async (req, res) => {
  try {
    const [rows] = await dbPool.query(
      'SELECT 1 + 1 AS solution, NOW() AS currentTime'
    );

    res.json({
      database_status: "Connected successfully to RDS MySQL!",
      query_result: rows[0]
    });
  } catch (error) {
    res.status(500).json({
      database_status: "Connection failed",
      error_code: error.code,
      details: error.message
    });
  }
});
```

Endpoint thực hiện câu truy vấn:

```sql
SELECT 1 + 1 AS solution, NOW() AS currentTime
```

Nếu kết nối thành công, Worker trả về trạng thái:

```json
{
  "database_status": "Connected successfully to RDS MySQL!",
  "query_result": {
    "solution": 2,
    "currentTime": "..."
  }
}
```

Nếu kết nối thất bại, API trả về HTTP `500` cùng mã lỗi và thông tin lỗi:

```json
{
  "database_status": "Connection failed",
  "error_code": "...",
  "details": "..."
}
```

Endpoint này được sử dụng để kiểm tra kết nối giữa Worker Container và Amazon RDS MySQL sau khi hệ thống AWS được triển khai.

---

## 5. API nghiệp vụ Products

Worker cung cấp API:

```text
GET /api/products
```

Code:

```javascript
app.get('/api/products', (req, res) => {
  res.json({
    message: "Hello from Worker Service!",
    timestamp: new Date()
  });
});
```

Kiểm tra:

```powershell
curl.exe http://localhost:3001/api/products
```

Kết quả:

```json
{
  "message": "Hello from Worker Service!",
  "timestamp": "..."
}
```

---

## 6. Cấu hình package.json

Do Worker sử dụng MySQL, package `mysql2` phải được khai báo trong `worker/package.json`.

Dependencies cần có:

```json
{
  "dependencies": {
    "express": "^5.1.0",
    "mysql2": "^3.15.3"
  }
}
```

Cài đặt dependencies:

```powershell
cd worker
npm install
```

Kiểm tra:

```powershell
npm list --depth=0
```

Kết quả cần có `express` và `mysql2`.

---

## 7. Cấu hình Dockerfile

File:

```text
worker/Dockerfile
```

Nội dung:

```dockerfile
FROM node:22-slim

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm install --production

COPY . .

EXPOSE 3001

ENV PORT=3001

CMD ["node", "src/index.js"]
```

Docker Image sử dụng `node:22-slim` và expose port `3001`.

Quá trình build:

1. Sử dụng Node.js 22 Slim.
2. Thiết lập working directory.
3. Copy các file package.
4. Cài đặt production dependencies.
5. Copy source code.
6. Expose port `3001`.
7. Khởi chạy `src/index.js`.

---

## 8. Cấu hình buildspec.yml

File:

```text
worker/buildspec.yml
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
      - echo "Building Worker image..."
      - docker build -t $REPOSITORY_URI:latest -f worker/Dockerfile worker/
      - docker tag $REPOSITORY_URI:latest $REPOSITORY_URI:$IMAGE_TAG

  post_build:
    commands:
      - echo "Pushing Worker image to ECR..."
      - docker push $REPOSITORY_URI:latest
      - docker push $REPOSITORY_URI:$IMAGE_TAG
      - printf '[{"name":"worker-container","imageUri":"%s"}]' $REPOSITORY_URI:$IMAGE_TAG > imagedefinitions.json

artifacts:
  files:
    - imagedefinitions.json
```

Buildspec thực hiện:

- Đăng nhập Amazon ECR.
- Xác định ECR repository.
- Tạo image tag từ commit hash.
- Build Worker Docker Image.
- Push image lên Amazon ECR.
- Tạo `imagedefinitions.json` cho quá trình triển khai ECS.

---

## 9. Build Docker Image

Từ thư mục gốc project:

```powershell
docker build -t worker:local ./worker
```

Kiểm tra:

```powershell
docker images worker
```

---

## 10. Chạy Worker Container

Khởi chạy container:

```powershell
docker run -d -p 3001:3001 --name test-wk worker:local
```

Kiểm tra:

```powershell
docker ps
```

Worker Container phải ở trạng thái đang chạy.

---

## 11. Kiểm tra Health Check

Thực hiện:

```powershell
curl.exe http://localhost:3001/api/products/health
```

Kết quả:

```json
{
  "status": "OK",
  "service": "worker-product"
}
```

---

## 12. Kiểm tra API Products

Thực hiện:

```powershell
curl.exe http://localhost:3001/api/products
```

API phải trả về message của Worker cùng timestamp.

---

## 13. Kiểm tra kết nối RDS MySQL

Endpoint:

```powershell
curl.exe http://localhost:3001/api/products/db-test
```

Lưu ý: endpoint `/api/products/db-test` chỉ có thể kiểm tra kết nối RDS thành công khi container được cung cấp đầy đủ các biến môi trường `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` và `DB_PORT`.

Trong quá trình local testing ở bước này, có thể chỉ kiểm tra **Health Check** và API Products. Việc kiểm tra kết nối RDS sẽ được thực hiện sau khi RDS và networking được thiết lập trên AWS.

---

## 14. Dọn dẹp Container

Sau khi hoàn tất kiểm thử:

```powershell
docker rm -f test-wk
```

---

## 15. Kết quả mong đợi

Sau khi hoàn thành phần Worker:

- Worker chạy trên port `3001`.
- Worker sử dụng `mysql2/promise`.
- Connection Pool được cấu hình để kết nối Amazon RDS MySQL.
- `/api/products/health` trả về HTTP `200`.
- `/api/products` trả về dữ liệu nghiệp vụ.
- `/api/products/db-test` có thể kiểm tra kết nối tới RDS MySQL khi được cung cấp đúng Environment Variables.
- Docker Image `worker:local` được build thành công.
- Worker Container có thể khởi động độc lập mà không phụ thuộc MongoDB local.
- `buildspec.yml` sẵn sàng cho quá trình build và push image lên Amazon ECR.