---
title: "Worklog - Tuần 5"
date: 2026-08-15
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

- Nắm vững nguyên lý hoạt động của bộ cân bằng tải Application Load Balancer (ALB) trong việc phân phối lưu lượng truy cập.
- Hiểu và cấu hình nhóm tự động co giãn Auto Scaling Groups (ASG) cho tầng máy chủ.
- Thiết lập các chính sách co giãn tự động (Scaling Policies) dựa trên tải hệ thống thực tế (CPU, Network, Request Count).
- Xây dựng hệ thống Web có độ sẵn sàng cao (High Availability), chịu lỗi (Fault Tolerance) và tự phục hồi (Self-Healing).

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 7 | - Tìm hiểu lý thuyết Elastic Load Balancing (ELB) và chuyên sâu Application Load Balancer (Layer 7).<br>- Tìm hiểu cơ chế hoạt động của Auto Scaling Groups, Launch Templates và Target Groups. | 15/08/2026 | 15/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| 2 | - Tạo Launch Template chuẩn hóa cấu hình máy chủ EC2 (AMI, Instance Type, Security Group, User Data tự triển khai Web App).<br>- Tạo Target Group và cấu hình Health Checks để giám sát trạng thái máy chủ. | 17/08/2026 | 17/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | - Khởi tạo Application Load Balancer (ALB) nằm trên các Public Subnets.<br>- Cấu hình Listeners và Routing Rules điều phối traffic về Target Group. | 18/08/2026 | 18/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| 4 | - Khởi tạo Auto Scaling Group (ASG) gắn với Launch Template, triển khai instance trong các Private Subnets.<br>- Thiết lập dung lượng nhóm (Min Capacity, Desired Capacity, Max Capacity) và tích hợp vào Target Group của ALB. | 19/08/2026 | 19/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| 5 | - Cấu hình Dynamic Scaling Policy (Target Tracking dựa trên chỉ số CPU 50%).<br>- Thực hiện Stress Test tải máy chủ để quan sát quá trình Scale-out (tự thêm máy chủ) và Scale-in (tự giảm máy chủ). | 20/08/2026 | 20/08/2026 | https://cloudjourney.awsstudygroup.com/ |

### Kết quả đạt được tuần 5:

- Thiết lập thành công mô hình cân bằng tải ALB kết hợp Auto Scaling Groups trên đa vùng Availability Zone.
- Hệ thống tự động phát hiện máy chủ lỗi và thay thế máy chủ mới mà không làm gián đoạn dịch vụ người dùng.
- Kiểm chứng thành công khả năng tự động co giãn hệ thống khi chịu tải giả lập cao.