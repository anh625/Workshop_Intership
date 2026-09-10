---
title: "Worklog - Tuần 4"
date: 2026-08-08
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

- Nắm vững kiến thức về cơ sở dữ liệu quan hệ (Relational Database) với Amazon RDS và cơ sở dữ liệu phi quan hệ (NoSQL) với Amazon DynamoDB.
- Hiểu kiến trúc cơ sở dữ liệu trên Cloud: Multi-AZ Deployment, Read Replicas, Backup & Restore.
- Thực hành triển khai hệ quản trị CSDL (MySQL/PostgreSQL) đặt trong Private Subnet đảm bảo tính an toàn dữ liệu.
- Thiết kế bảng NoSQL DynamoDB và tích hợp kết nối từ ứng dụng backend.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 7 | - Tìm hiểu dịch vụ Amazon Relational Database Service (RDS), so sánh việc tự quản trị DB trên EC2 và dùng Managed RDS.<br>- Tìm hiểu tổng quan Amazon DynamoDB (Khái niệm Table, Item, Attributes, Partition Key, Sort Key). | 08/08/2026 | 08/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| 2 | - Tạo DB Subnet Group gồm các Private Subnets trên 2 AZ khác nhau.<br>- Cấu hình Security Group cho RDS (chỉ cho phép truy cập Inbound từ Security Group của tầng ứng dụng/Web). | 10/08/2026 | 10/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | - Khởi tạo Amazon RDS Instance (MySQL/PostgreSQL) với cấu hình Multi-AZ thử nghiệm.<br>- Tìm hiểu cơ chế Automated Snapshots, Point-In-Time Recovery và bảo trì tự động trên RDS. | 11/08/2026 | 11/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| 4 | - Khởi tạo bảng Amazon DynamoDB, cấu hình Capacity Mode (On-Demand / Provisioned).<br>- Thao tác CRUD (Create, Read, Update, Delete) dữ liệu trực tiếp trên DynamoDB Console và AWS CLI. | 12/08/2026 | 12/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| 5 | - Cấu hình ứng dụng Web Backend kết nối tới RDS để đọc/ghi dữ liệu quan hệ và DynamoDB để lưu trữ Session/Log.<br>- Kiểm thử độ trễ và khả năng ngắt kết nối an toàn từ ngoài mạng Internet. | 13/08/2026 | 13/08/2026 | https://cloudjourney.awsstudygroup.com/ |

### Kết quả đạt được tuần 4:

- Triển khai thành công hạ tầng cơ sở dữ liệu quan hệ Amazon RDS đặt an toàn trong vùng mạng riêng (Private Subnet).
- Nắm vững kiến trúc dự phòng cơ sở dữ liệu với Multi-AZ và kỹ thuật phân phối tải đọc qua Read Replicas.
- Hiểu cách tổ chức cấu trúc dữ liệu linh hoạt trên Amazon DynamoDB và kết nối ổn định từ ứng dụng Web.