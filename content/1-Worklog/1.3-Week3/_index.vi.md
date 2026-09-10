---
title: "Worklog - Tuần 3"
date: 2026-08-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

- Nắm vững kiến thức về dịch vụ điện toán đám mây Amazon Elastic Compute Cloud (EC2) và lưu trữ đối tượng Amazon S3.
- Hiểu sự khác biệt giữa Block Storage (Amazon EBS, Instance Store) và Object Storage (Amazon S3).
- Thực hành khởi tạo, kết nối bảo mật tới máy chủ EC2 (SSH/Session Manager) và gắn IAM Role.
- Triển khai ứng dụng Web cơ bản trên EC2 và cấu hình lưu trữ tài nguyên tĩnh (Static Assets) trên S3.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 7 | - Tìm hiểu các dòng EC2 Instance Types, mô hình định giá (On-Demand, Spot, Reserved) và tổng quan Amazon EBS.<br>- Tìm hiểu cấu trúc và tính năng của Amazon Simple Storage Service (S3). | 01/08/2026 | 01/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| 2 | - Khởi tạo EC2 Instance chạy hệ điều hành Amazon Linux 2023 trong Public Subnet.<br>- Tạo Key Pair, cấu hình Security Group (mở port 22 SSH, 80 HTTP) và kết nối vào máy chủ ảo qua SSH/EC2 Instance Connect. | 03/08/2026 | 03/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | - Tìm hiểu quản lý phân vùng ổ đĩa Amazon EBS (gắn thêm Volume, mở rộng dung lượng, tạo EBS Snapshot sao lưu).<br>- Viết User Data script tự động cài đặt Web Server (Nginx/Node.js) khi khởi động instance. | 04/08/2026 | 04/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| 4 | - Tạo S3 Bucket với tên định danh duy nhất và cấu hình tính năng Versioning, Encryption.<br>- Cấu hình Static Website Hosting hoặc S3 Bucket Policy cho phép lưu trữ tài sản tĩnh của ứng dụng web. | 05/08/2026 | 05/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| 5 | - Gắn IAM Instance Profile (Role) vào EC2 để máy chủ có quyền truy cập S3 mà không cần lưu cứng Access Key.<br>- Kiểm tra luồng tải tệp tin từ máy chủ EC2 lên Amazon S3. | 06/08/2026 | 06/08/2026 | https://cloudjourney.awsstudygroup.com/ |

### Kết quả đạt được tuần 3:

- Khởi tạo và làm chủ quy trình quản trị máy chủ Amazon EC2, thao tác thành thạo với ổ đĩa Amazon EBS.
- Hiểu và ứng dụng thành công Amazon S3 để lưu trữ dữ liệu tệp tin tĩnh với mức độ an toàn cao.
- Vận hành ứng dụng Web cơ bản trên EC2 giao tiếp an toàn với S3 thông qua cơ chế IAM Role.