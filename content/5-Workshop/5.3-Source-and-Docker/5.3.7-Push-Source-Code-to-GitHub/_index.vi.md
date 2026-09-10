---
title : "Đẩy mã nguồn lên GitHub"
date : 2026-08-30
weight : 7
chapter : false
pre : " <b> 5.3.7. </b> "
---

## 1. Kiểm tra trạng thái Git Repository

Từ thư mục gốc của project, kiểm tra trạng thái Git:

```powershell
git status
```

Nếu project chưa được khởi tạo Git Repository, thực hiện:

```powershell
git init
```

Kiểm tra lại:

```powershell
git status
```

---

## 2. Tạo GitHub Repository

Truy cập GitHub và tạo một Repository mới để lưu source code của project.

Đặt tên Repository, ví dụ:

```text
aws-microservices-project
```

Repository có thể để **Public** hoặc **Private** tùy theo yêu cầu của project.

Sau khi tạo Repository, không cần tạo thêm source code trên GitHub vì source code sẽ được push từ máy local.

---

## 3. Kiểm tra Git Remote

Kiểm tra remote hiện tại:

```powershell
git remote -v
```

Nếu project đang liên kết với một Repository cũ, xóa remote:

```powershell
git remote remove origin
```

Kiểm tra lại:

```powershell
git remote -v
```

---

## 4. Kết nối với GitHub Repository cá nhân

Thêm GitHub Repository mới làm remote `origin`:

```powershell
git remote add origin https://github.com/<YOUR_USERNAME>/aws-microservices-project.git
```

Kiểm tra:

```powershell
git remote -v
```

Kết quả cần hiển thị Repository GitHub vừa cấu hình.

> Thay `<YOUR_USERNAME>` bằng GitHub username của bạn.

---

## 5. Kiểm tra Source Code trước khi Commit

Kiểm tra danh sách các file:

```powershell
git status
```

Project cần bao gồm các thành phần chính:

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

Đặc biệt, không đưa các thông tin nhạy cảm như:

- Database password.
- AWS Access Key.
- AWS Secret Access Key.
- Các credentials hoặc secret khác.

vào Git Repository.

---

## 6. Add Source Code

Thêm toàn bộ source code vào Git Staging Area:

```powershell
git add .
```

Kiểm tra lại:

```powershell
git status
```

Các file cần commit sẽ được hiển thị trong phần **Changes to be committed**.

---

## 7. Tạo Commit

Tạo commit đầu tiên:

```powershell
git commit -m "Prepare microservices source code and Docker configuration"
```

Kiểm tra lịch sử commit:

```powershell
git log --oneline
```

Commit cần xuất hiện trong danh sách lịch sử Git.

---

## 8. Đặt Branch chính là main

Đổi tên branch hiện tại thành `main`:

```powershell
git branch -M main
```

Kiểm tra:

```powershell
git branch
```

Kết quả:

```text
* main
```

---

## 9. Push Source Code lên GitHub

Push branch `main` lên GitHub:

```powershell
git push -u origin main
```

Nếu GitHub yêu cầu xác thực, thực hiện đăng nhập theo phương thức xác thực được GitHub hỗ trợ.

Sau khi push thành công, terminal sẽ hiển thị thông báo tương tự:

```text
branch 'main' set up to track 'origin/main'.
```

---

## 10. Kiểm tra trên GitHub

Mở GitHub Repository vừa tạo và kiểm tra source code.

Repository cần hiển thị:

```text
gateway/
worker/
order/
README.md
```

Kiểm tra bên trong từng service để đảm bảo các file sau đã được push:

- `Dockerfile`
- `buildspec.yml`
- `package.json`
- `src/index.js`

Đặc biệt:

- Worker phải chứa dependency `mysql2`.
- Order phải chứa dependency `mysql2`.
- Gateway sử dụng endpoint `/api/auth`.
- Worker sử dụng `/api/products`.
- Order sử dụng `/api/orders`.

---

## 11. Kiểm tra Commit trên GitHub

Kiểm tra commit đã xuất hiện trên branch `main`.

Có thể kiểm tra bằng Git:

```powershell
git log --oneline --decorate -5
```

Kiểm tra remote:

```powershell
git remote -v
```

Kiểm tra branch tracking:

```powershell
git branch -vv
```

Branch `main` cần theo dõi `origin/main`.

---

## 12. Các lần cập nhật tiếp theo

Sau khi thay đổi source code, sử dụng quy trình:

```powershell
git status
git add .
git commit -m "Update microservices source code"
git push
```

Quy trình này sẽ được sử dụng xuyên suốt project khi source code được cập nhật.

Đặc biệt, các thay đổi liên quan đến:

- Dockerfile.
- `package.json`.
- `index.js`.
- `buildspec.yml`.
- GitHub Actions.
- Cấu hình CI/CD.

đều cần được commit và push lên Repository để các bước triển khai và CI/CD sử dụng phiên bản source code mới nhất.

---

## 13. Kết quả mong đợi

Sau khi hoàn thành phần này:

- Git Repository local được liên kết với GitHub Repository cá nhân.
- Branch chính là `main`.
- Source code của Gateway, Worker và Order được commit.
- Dockerfile của ba service được lưu trên GitHub.
- `buildspec.yml` của ba service được lưu trên GitHub.
- Source code mới nhất của `index.js` được push thành công.
- `worker/package.json` và `order/package.json` chứa dependency `mysql2`.
- GitHub Repository sẵn sàng được sử dụng làm source cho các bước AWS và CI/CD tiếp theo.