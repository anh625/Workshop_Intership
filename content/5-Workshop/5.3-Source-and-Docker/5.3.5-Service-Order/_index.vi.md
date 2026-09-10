---
title : "Service Order"
date : 2026-08-30
weight : 5
chapter : false
pre : " <b> 5.3.5. </b> "
---

## 1. Cấu hình mã nguồn Order

Service **Order** đảm nhiệm nghiệp vụ đơn hàng và chạy trên port **3002**.

Order sử dụng **Node.js + Express** và được cấu hình Connection Pool bằng thư viện `mysql2/promise` để chuẩn bị kết nối tới **Amazon RDS MySQL**.

Tạo hoặc cập nhật file:

```text
order/src/index.js
```

Nội dung:

```javascript
'use strict';

const express = require('express');
const mysql = require('mysql2/promise');

const PORT = process.env.PORT || 3002;
const HOST = process.env.HOST || "0.0.0.0";

const app = express();

app.use(express.json());

// Khởi tạo Connection Pool tới Amazon RDS MySQL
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
app.get('/api/orders/health', (req, res) => {
  res.status(200).json({
    status: 'OK',
    service: 'order-service'
  });
});

// 2. API nghiệp vụ Order giả lập
app.get('/api/orders', (req, res) => {
  res.json({
    message: "Order Service is operational",
    orders: [
      { id: "ORD-001", item: "AWS Cloud Course", total: 91.0 },
      { id: "ORD-002", item: "Microservices Book", total: 41.0 }
    ]
  });
});

// 3. Endpoint kiểm thử kết nối MySQL
app.get('/api/orders/db-test', async (req, res) => {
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

app.listen(PORT, HOST, () => {
  console.log(`Order service running on http://${HOST}:${PORT}`);
});
```

---

## 2. Cấu hình Connection Pool

Order sử dụng `mysql2/promise` để tạo Connection Pool:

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

Thông tin kết nối database được lấy từ Environment Variables:

| Variable | Mục đích | Giá trị mặc định |
|---|---|---|
| `DB_HOST` | Địa chỉ Amazon RDS MySQL | Không có |
| `DB_USER` | Username MySQL | Không có |
| `DB_PASSWORD` | Password MySQL | Không có |
| `DB_NAME` | Tên database | `microservices_db` |
| `DB_PORT` | Port MySQL | `3306` |

Cách cấu hình này giúp source code không chứa trực tiếp thông tin kết nối database. Các giá trị thực tế sẽ được cung cấp khi triển khai container trên AWS.

---

## 3. Health Check Endpoint

Order cung cấp Health Check Endpoint:

```text
GET /api/orders/health
```

Code:

```javascript
app.get('/api/orders/health', (req, res) => {
  res.status(200).json({
    status: 'OK',
    service: 'order-service'
  });
});
```

Kiểm tra:

```powershell
curl.exe http://localhost:3002/api/orders/health
```

Kết quả mong đợi:

```json
{
  "status": "OK",
  "service": "order-service"
}
```

Endpoint này sẽ được sử dụng làm Health Check Path cho **Order Target Group** trên Application Load Balancer.

---

## 4. API nghiệp vụ Order

Order cung cấp API:

```text
GET /api/orders
```

Code:

```javascript
app.get('/api/orders', (req, res) => {
  res.json({
    message: "Order Service is operational",
    orders: [
      { id: "ORD-001", item: "AWS Cloud Course", total: 91.0 },
      { id: "ORD-002", item: "Microservices Book", total: 41.0 }
    ]
  });
});
```

Kiểm tra API:

```powershell
curl.exe http://localhost:3002/api/orders
```

Kết quả:

```json
{
  "message": "Order Service is operational",
  "orders": [
    {
      "id": "ORD-001",
      "item": "AWS Cloud Course",
      "total": 91.0
    },
    {
      "id": "ORD-002",
      "item": "Microservices Book",
      "total": 41.0
    }
  ]
}
```

API hiện tại sử dụng dữ liệu Order giả lập nhằm kiểm tra hoạt động của service. Việc lưu trữ và truy vấn dữ liệu thực tế trên Amazon RDS sẽ được thực hiện ở các bước triển khai database tiếp theo.

---

## 5. Kiểm thử kết nối Amazon RDS MySQL

Order cung cấp endpoint:

```text
GET /api/orders/db-test
```

Code:

```javascript
app.get('/api/orders/db-test', async (req, res) => {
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

Nếu kết nối thành công:

```json
{
  "database_status": "Connected successfully to RDS MySQL!",
  "query_result": {
    "solution": 2,
    "currentTime": "..."
  }
}
```

Nếu kết nối thất bại, API trả về HTTP `500`:

```json
{
  "database_status": "Connection failed",
  "error_code": "...",
  "details": "..."
}
```

Endpoint này được sử dụng để kiểm tra kết nối giữa Order Container và Amazon RDS MySQL sau khi RDS và networking được thiết lập.

---

## 6. Cấu hình package.json

Do Order sử dụng MySQL, cần bổ sung package `mysql2` vào:

```text
order/package.json
```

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
cd order
npm install
```

Kiểm tra:

```powershell
npm list --depth=0
```

Kết quả cần có:

- `express`
- `mysql2`

---

## 7. Cấu hình Dockerfile

File:

```text
order/Dockerfile
```

Nội dung:

```dockerfile
FROM node:22-slim

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm install --production

COPY . .

EXPOSE 3002

ENV PORT=3002

CMD ["node", "src/index.js"]
```

Docker Image sử dụng `node:22-slim` và expose port `3002`.

---

## 8. Cấu hình buildspec.yml

File:

```text
order/buildspec.yml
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
      - echo "Building Order image..."
      - docker build -t $REPOSITORY_URI:latest -f order/Dockerfile order/
      - docker tag $REPOSITORY_URI:latest $REPOSITORY_URI:$IMAGE_TAG

  post_build:
    commands:
      - echo "Pushing Order image to ECR..."
      - docker push $REPOSITORY_URI:latest
      - docker push $REPOSITORY_URI:$IMAGE_TAG
      - printf '[{"name":"order-container","imageUri":"%s"}]' $REPOSITORY_URI:$IMAGE_TAG > imagedefinitions.json

artifacts:
  files:
    - imagedefinitions.json
```

Buildspec thực hiện:

- Đăng nhập vào Amazon ECR.
- Xác định ECR repository.
- Tạo image tag dựa trên commit hash.
- Build Docker Image của Order.
- Push image lên ECR.
- Tạo `imagedefinitions.json` phục vụ triển khai ECS.

---

## 9. Build Docker Image

Từ thư mục gốc project:

```powershell
docker build -t order:local ./order
```

Kiểm tra image:

```powershell
docker images order
```

---

## 10. Chạy Order Container

Khởi chạy container:

```powershell
docker run -d -p 3002:3002 --name test-order order:local
```

Kiểm tra:

```powershell
docker ps
```

Container Order phải ở trạng thái đang chạy.

---

## 11. Kiểm tra Health Check

Thực hiện:

```powershell
curl.exe http://localhost:3002/api/orders/health
```

Kết quả:

```json
{
  "status": "OK",
  "service": "order-service"
}
```

---

## 12. Kiểm tra Order API

Thực hiện:

```powershell
curl.exe http://localhost:3002/api/orders
```

API phải trả về thông tin Order mẫu.

---

## 13. Kiểm tra kết nối RDS MySQL

Thực hiện:

```powershell
curl.exe http://localhost:3002/api/orders/db-test
```

Lưu ý: endpoint `/api/orders/db-test` chỉ kiểm tra được kết nối Amazon RDS MySQL khi container được cung cấp đầy đủ các Environment Variables:

- `DB_HOST`
- `DB_USER`
- `DB_PASSWORD`
- `DB_NAME`
- `DB_PORT`

Trong quá trình local testing trước khi triển khai RDS, chỉ cần kiểm tra Health Check và Order API. Việc kiểm tra RDS sẽ được thực hiện sau khi hoàn thành các bước thiết lập database và network trên AWS.

---

## 14. Dọn dẹp Container

Sau khi hoàn tất kiểm thử:

```powershell
docker rm -f test-order
```

---

## 15. Kết quả mong đợi

Sau khi hoàn thành phần Order:

- Order chạy trên port `3002`.
- Order sử dụng `mysql2/promise`.
- Connection Pool được cấu hình cho Amazon RDS MySQL.
- `/api/orders/health` trả về HTTP `200`.
- `/api/orders` trả về dữ liệu Order mẫu.
- `/api/orders/db-test` có thể kiểm tra kết nối RDS MySQL khi được cung cấp Environment Variables.
- Docker Image `order:local` được build thành công.
- Order Container có thể khởi động độc lập.
- `buildspec.yml` sẵn sàng cho quá trình build và push image lên Amazon ECR.