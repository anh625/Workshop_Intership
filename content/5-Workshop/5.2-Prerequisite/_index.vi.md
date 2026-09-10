---
title : "Điều kiện chuẩn bị"
date : 2026-08-30
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---

### Mục tiêu

Đảm bảo người đọc có đầy đủ tài khoản, công cụ phát triển và mã nguồn cần thiết trước khi bắt đầu triển khai hệ thống **Automated CI/CD and Auto Scaling Web Microservices System on AWS**.

---

## 1. Tài khoản và công cụ cần chuẩn bị

Workshop sử dụng **AWS Management Console (Web UI)** để tạo và quản lý các tài nguyên AWS, kết hợp với **GitHub và GitHub Actions** để thực hiện CI/CD tự động.

Chuẩn bị các tài khoản và phần mềm sau:

- **AWS Account**: Dùng để tạo và quản lý các tài nguyên AWS.
- **GitHub Account**: Dùng để lưu trữ source code và thực hiện CI/CD.
- **Git**: Quản lý và tải mã nguồn dự án.
- **Docker Desktop**: Dùng để build và kiểm tra Docker Image.
- **Node.js (v18+) hoặc Python**: Tùy thuộc vào công nghệ được sử dụng bởi các microservices.
- **Visual Studio Code (hoặc IDE khác)**: Dùng để chỉnh sửa và quản lý source code.

---

## 2. Các bước thực hiện

**Đăng nhập AWS Console:** Đăng nhập vào AWS Management Console và đảm bảo Region được chọn là **ap-southeast-1 (Singapore)**.

**Checkpoint:** Xác nhận Region đang sử dụng là **ap-southeast-1** trước khi bắt đầu tạo các tài nguyên AWS.

**Kiểm tra tài khoản GitHub:** Đảm bảo có quyền truy cập repository chứa source code microservices và có thể thực hiện fork, clone hoặc push source code.

**Checkpoint:** Repository GitHub hoạt động bình thường và sẵn sàng cho quá trình triển khai CI/CD.

**Kiểm tra các công cụ cục bộ:** Đảm bảo Git, Docker và môi trường runtime của source code đã được cài đặt thành công.

```bash
node --version
npm --version
git --version
docker --version
```
**Checkpoint:** Các lệnh trả về phiên bản hợp lệ.

**Tải mã nguồn dự án:** Clone source code microservices từ GitHub và mở dự án bằng Visual Studio Code.

**Checkpoint:** Source code được tải thành công và sẵn sàng để thực hiện quá trình Docker hóa và triển khai lên AWS.

---

## 3. Kết quả mong đợi

- Đăng nhập thành công vào AWS Management Console.
- Xác nhận Region sử dụng là **ap-southeast-1 (Singapore)**.
- Có tài khoản và repository GitHub sẵn sàng sử dụng.
- Chuẩn bị đầy đủ môi trường phát triển cần thiết.
- Tải thành công source code microservices.
- Hoàn thành các điều kiện chuẩn bị trước khi chuyển sang các bước triển khai hệ thống.