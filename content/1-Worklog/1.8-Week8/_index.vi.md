---
title: "Worklog - Tuần 8"
date: 2026-08-31
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

- Tăng cường bảo mật toàn diện cho hệ thống: quản lý thông tin nhạy cảm với AWS Secrets Manager và bảo vệ tầng biên với AWS WAF.
- Thực hiện kiểm thử tải (Stress/Load Testing) và hoàn thiện các kịch bản khắc phục sự cố hệ thống (Troubleshooting).
- Hoàn thiện toàn bộ mã nguồn, tài liệu kiến trúc kỹ thuật và slide báo cáo đồ án thực tập.
- Tổng kết kiến thức và thực hiện bảo vệ dự án tổng hợp: Hệ thống Web Microservices chuẩn CI/CD và Auto Scaling trên AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 7 | - Tìm hiểu phương pháp thắt chặt bảo mật (IAM Hardening, Least Privilege) và bảo mật lưu trữ thông tin mật (Secrets Manager/Parameter Store).<br>- Tìm hiểu cấu hình tường lửa ứng dụng web AWS WAF để ngăn chặn các cuộc tấn công phổ biến (SQL Injection, XSS). | 05/09/2026 | 05/09/2026 | https://cloudjourney.awsstudygroup.com/ |
| 2 | - Lưu trữ thông tin kết nối CSDL trong AWS Secrets Manager và cấu hình ứng dụng lấy tự động khi khởi chạy.<br>- Gắn Web ACL (AWS WAF) vào Application Load Balancer để kiểm soát và lọc lưu lượng truy cập độc hại. | 07/09/2026 | 07/09/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | - Tiến hành kiểm thử tải toàn diện bằng công cụ mô phỏng (Locust / Artillery) để kiểm tra hoạt động đồng bộ giữa ALB, Auto Scaling và ECS.<br>- Xây dựng tài liệu hướng dẫn khắc phục sự cố (Troubleshooting Guide) cho các lỗi hạ tầng phổ biến. | 08/09/2026 | 08/09/2026 | https://cloudjourney.awsstudygroup.com/ |
| 4 | - Hoàn thiện tài liệu kiến trúc hệ thống chi tiết (High-Level / Low-Level Architecture Diagrams).<br>- Chuẩn hóa mã nguồn GitHub Repository và viết hướng dẫn triển khai (README.md). | 09/09/2026 | 09/09/2026 | https://cloudjourney.awsstudygroup.com/ |
| 5 | - Dọn dẹp các tài nguyên dư thừa không dùng đến để tránh phát sinh chi phí.<br>- Hoàn thành báo cáo tổng kết thực tập. | 10/09/2026 | 10/09/2026 | https://cloudjourney.awsstudygroup.com/ |

### Kết quả đạt được tuần 8:

- Tăng cường bảo mật toàn diện cho hệ thống Web Microservices từ tầng mạng, tầng ứng dụng đến tầng dữ liệu.
- Kiểm chứng hệ thống vận hành ổn định, tự động phục hồi và co giãn tốt dưới tải trọng lớn.
- Hoàn thành đầy đủ hồ sơ dự án, tài liệu kỹ thuật và slide báo cáo tổng kết kỳ thực tập.