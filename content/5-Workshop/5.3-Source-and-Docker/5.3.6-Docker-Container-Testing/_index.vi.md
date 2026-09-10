---
title : "Docker Container Testing"
date : 2026-08-30
weight : 6
chapter : false
pre : " <b> 5.3.6. </b> "
---

## 1. Mục đích kiểm thử

Sau khi hoàn thành cấu hình cho ba microservices, tiến hành build và chạy các Docker Container trên môi trường local.

Mục tiêu của phần này là kiểm tra:

- Docker Image của từng service có build thành công hay không.
- Các container có khởi động bình thường hay không.
- Port của từng service có được mapping chính xác hay không.
- Health Check Endpoint của từng service có phản hồi HTTP `200` hay không.
- Các API chính của Gateway, Worker và Order có hoạt động hay không.

Việc kiểm tra kết nối Amazon RDS MySQL sẽ được thực hiện sau khi RDS và AWS Networking được thiết lập.

---

## 2. Dọn dẹp các Container cũ

Trước khi bắt đầu, kiểm tra các container hiện có:

```powershell
docker ps -a
```

Nếu các container kiểm thử cũ vẫn tồn tại, xóa chúng:

```powershell
docker rm -f test-gw test-wk test-order
```

Nếu Docker báo container không tồn tại, có thể bỏ qua thông báo lỗi.

---

## 3. Build Docker Images

Từ thư mục gốc của project:

```powershell
docker build -t gateway:local ./gateway
```

Build Worker:

```powershell
docker build -t worker:local ./worker
```

Build Order:

```powershell
docker build -t order:local ./order
```

Kiểm tra các Docker Images:

```powershell
docker images
```

Cần có ba image:

| Service | Docker Image | Port |
|---|---|---:|
| Gateway | `gateway:local` | `3000` |
| Worker | `worker:local` | `3001` |
| Order | `order:local` | `3002` |

---

## 4. Chạy các Docker Container

### 4.1. Gateway

```powershell
docker run -d -p 3000:3000 --name test-gw gateway:local
```

### 4.2. Worker

```powershell
docker run -d -p 3001:3001 --name test-wk worker:local
```

### 4.3. Order

```powershell
docker run -d -p 3002:3002 --name test-order order:local
```

Kiểm tra trạng thái:

```powershell
docker ps
```

Cả ba container phải có trạng thái `Up`.

---

## 5. Kiểm tra Gateway

### 5.1. Health Check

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

### 5.2. Gateway API

```powershell
curl.exe http://localhost:3000/api/auth
```

Kết quả mong đợi:

```json
{
  "message": "gateway Service is operational"
}
```

### 5.3. Root Endpoint

```powershell
curl.exe http://localhost:3000/
```

Kết quả:

```text
Gateway Auth Service is running!
```

---

## 6. Kiểm tra Worker

### 6.1. Health Check

```powershell
curl.exe http://localhost:3001/api/products/health
```

Kết quả mong đợi:

```json
{
  "status": "OK",
  "service": "worker-product"
}
```

### 6.2. Products API

```powershell
curl.exe http://localhost:3001/api/products
```

Worker phải trả về message cùng timestamp.

### 6.3. RDS MySQL Connection Test

```powershell
curl.exe http://localhost:3001/api/products/db-test
```

Endpoint này chỉ có thể kiểm tra kết nối RDS thành công khi container được cung cấp các biến môi trường:

```text
DB_HOST
DB_USER
DB_PASSWORD
DB_NAME
DB_PORT
```

Do RDS chưa được triển khai ở bước này, không yêu cầu endpoint này phải trả về trạng thái `Connected successfully`.

---

## 7. Kiểm tra Order

### 7.1. Health Check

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

### 7.2. Order API

```powershell
curl.exe http://localhost:3002/api/orders
```

API phải trả về danh sách Order mẫu.

### 7.3. RDS MySQL Connection Test

```powershell
curl.exe http://localhost:3002/api/orders/db-test
```

Endpoint này dùng để kiểm tra kết nối tới Amazon RDS MySQL sau khi database và networking được thiết lập.

Ở giai đoạn local testing hiện tại, chỉ cần đảm bảo container khởi động bình thường và Health Check hoạt động.

---

## 8. Kiểm tra Logs

Có thể xem log của từng container:

### Gateway

```powershell
docker logs test-gw
```

### Worker

```powershell
docker logs test-wk
```

### Order

```powershell
docker logs test-order
```

Có thể theo dõi log theo thời gian thực:

```powershell
docker logs -f test-gw
```

Nhấn `Ctrl + C` để dừng theo dõi log.

---

## 9. Kiểm tra trạng thái Container

Sử dụng:

```powershell
docker ps
```

Hoặc xem thông tin chi tiết:

```powershell
docker inspect test-gw
docker inspect test-wk
docker inspect test-order
```

Kiểm tra port mapping:

```powershell
docker port test-gw
docker port test-wk
docker port test-order
```

Kết quả cần tương ứng:

```text
3000 -> Gateway
3001 -> Worker
3002 -> Order
```

---

## 10. Dọn dẹp sau khi kiểm thử

Sau khi hoàn thành toàn bộ kiểm thử:

```powershell
docker rm -f test-gw test-wk test-order
```

Có thể kiểm tra lại:

```powershell
docker ps -a
```

Các container kiểm thử không còn xuất hiện trong danh sách.

Docker Images có thể được giữ lại để sử dụng cho các lần kiểm thử tiếp theo.

---

## 11. Kết quả mong đợi

Sau khi hoàn thành Docker Container Testing:

- Docker Image `gateway:local` được build thành công.
- Docker Image `worker:local` được build thành công.
- Docker Image `order:local` được build thành công.
- Cả ba container khởi động thành công.
- Gateway hoạt động trên port `3000`.
- Worker hoạt động trên port `3001`.
- Order hoạt động trên port `3002`.
- `/api/auth/health` trả về HTTP `200`.
- `/api/products/health` trả về HTTP `200`.
- `/api/orders/health` trả về HTTP `200`.
- Gateway API hoạt động bình thường.
- Worker Products API hoạt động bình thường.
- Order API hoạt động bình thường.
- Worker và Order đã sẵn sàng cho việc kiểm tra kết nối Amazon RDS MySQL ở các bước AWS tiếp theo.