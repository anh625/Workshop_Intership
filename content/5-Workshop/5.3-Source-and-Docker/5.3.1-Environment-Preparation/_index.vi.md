---
title : "Chuẩn bị môi trường"
date : 2026-08-30
weight : 1
chapter : false
pre : " <b> 5.3.1. </b> "
---

## 1. Kiểm tra các công cụ cần thiết

Trước khi bắt đầu xây dựng và kiểm thử các Docker Container, cần kiểm tra các công cụ được sử dụng trong quá trình phát triển.

Mở **PowerShell** và lần lượt thực hiện các lệnh sau.

### Kiểm tra Git

```powershell
git --version
```

Git được sử dụng để quản lý source code và đồng bộ mã nguồn với GitHub Repository.

### Kiểm tra Docker

```powershell
docker --version
```

Kiểm tra Docker Engine:

```powershell
docker ps
```

Nếu Docker hoạt động bình thường, lệnh `docker ps` sẽ hiển thị danh sách container hiện tại.

### Kiểm tra Node.js

```powershell
node -v
```

Kiểm tra npm:

```powershell
npm -v
```

Node.js và npm được sử dụng để phát triển và cài đặt dependencies cho các microservices.

### Kiểm tra cURL

```powershell
curl.exe --version
```

`curl` được sử dụng để gửi HTTP request tới các API và Health Check Endpoint trong quá trình kiểm thử.

---

## 2. Cài đặt và kiểm tra Docker Desktop

Docker Desktop được sử dụng để build và chạy các Docker Container trên máy local.

Nếu môi trường Windows chưa có WSL, có thể cài đặt bằng PowerShell với quyền Administrator:

```powershell
wsl --install
```

Sau khi cài đặt WSL, tiến hành cài đặt **Docker Desktop**.

Sau khi Docker Desktop được cài đặt và khởi động, kiểm tra Docker Engine:

```powershell
docker ps
```

Nếu lệnh thực thi thành công, môi trường Docker đã sẵn sàng.

---

## 3. Kiểm tra Node.js Image

Các microservices trong project sử dụng Node.js.

Để chuẩn bị Docker Image cho môi trường chạy Node.js, tải image `node:22-slim`:

```powershell
docker pull node:22-slim
```

Kiểm tra image:

```powershell
docker images node
```

---

## 4. Kiểm tra Node.js bên trong Docker Container

Khởi chạy một container tạm thời từ image `node:22-slim`:

```powershell
docker run -it --rm --entrypoint sh node:22-slim
```

Sau khi vào shell của container, kiểm tra phiên bản Node.js:

```bash
node -v
```

Kiểm tra npm:

```bash
npm -v
```

Sau khi hoàn tất kiểm tra, thoát khỏi container:

```bash
exit
```

Tham số `--rm` giúp Docker tự động xóa container sau khi container kết thúc.

---

## 5. Kiểm tra môi trường hoàn chỉnh

Sau khi hoàn thành các bước trên, môi trường phát triển cần có các thành phần:

| Công cụ | Mục đích |
|---|---|
| Git | Quản lý source code |
| Docker Desktop | Build và chạy Docker Container |
| WSL | Backend hỗ trợ Docker trên Windows |
| Node.js | Phát triển microservices |
| npm | Quản lý Node.js dependencies |
| cURL | Kiểm thử HTTP API |
| `node:22-slim` | Base Image cho Docker Container |

---

## 6. Kết quả mong đợi

Sau khi hoàn thành phần chuẩn bị môi trường:

- Git được cài đặt và có thể sử dụng từ PowerShell.
- Docker Engine hoạt động bình thường.
- Docker Desktop đã được cài đặt và khởi động.
- Node.js và npm có thể sử dụng trên máy local.
- cURL có thể thực hiện HTTP request.
- Docker Image `node:22-slim` đã được tải thành công.
- Node.js và npm hoạt động bên trong Docker Container.
- Môi trường đã sẵn sàng cho việc xây dựng và kiểm thử ba microservices **Gateway**, **Worker** và **Order**.