---
title : "Cấu trúc dự án"
date : 2026-08-30
weight : 2
chapter : false
pre : " <b> 5.3.2. </b> "
---

## 1. Tạo cấu trúc thư mục dự án

Tạo thư mục gốc cho dự án:

```text
aws-microservices-project/
```

Trong thư mục dự án, tạo ba thư mục tương ứng với ba microservices:

```text
aws-microservices-project/
├── gateway/
├── worker/
├── order/
└── README.md
```

---

## 2. Cấu trúc Service Gateway

Service **Gateway** sử dụng cổng **3000** và Health Check Endpoint:

```text
/api/auth/health
```

Cấu trúc thư mục:

```text
gateway/
├── Dockerfile
├── buildspec.yml
├── package.json
└── src/
    └── index.js
```

---

## 3. Cấu trúc Service Worker

Service **Worker** sử dụng cổng **3001** và Health Check Endpoint:

```text
/api/products/health
```

Cấu trúc thư mục:

```text
worker/
├── Dockerfile
├── buildspec.yml
├── package.json
└── src/
    └── index.js
```

---

## 4. Cấu trúc Service Order

Service **Order** sử dụng cổng **3002** và Health Check Endpoint:

```text
/api/orders/health
```

Cấu trúc thư mục:

```text
order/
├── Dockerfile
├── buildspec.yml
├── package.json
└── src/
    └── index.js
```

---

## 5. Cấu trúc hoàn chỉnh

Sau khi tạo đầy đủ các thư mục và file, cấu trúc dự án sẽ như sau:

```text
aws-microservices-project/
├── gateway/
│   ├── Dockerfile
│   ├── buildspec.yml
│   ├── package.json
│   └── src/
│       └── index.js
├── worker/
│   ├── Dockerfile
│   ├── buildspec.yml
│   ├── package.json
│   └── src/
│       └── index.js
├── order/
│   ├── Dockerfile
│   ├── buildspec.yml
│   ├── package.json
│   └── src/
│       └── index.js
└── README.md
```

---

## 6. Kết quả mong đợi

Sau khi hoàn thành phần này, bạn sẽ có:

- Thư mục dự án được tổ chức theo mô hình microservices.
- Ba service **Gateway**, **Worker** và **Order** được tách biệt.
- Mỗi service có thư mục `src` riêng.
- Mỗi service có `Dockerfile` và `buildspec.yml` riêng.
- Mỗi service có file `package.json` và `src/index.js`.
- Các cổng và Health Check Endpoint được xác định cho từng service.
- Cấu trúc dự án sẵn sàng cho bước chuẩn bị mã nguồn chi tiết.