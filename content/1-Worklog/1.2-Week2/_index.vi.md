---
title: "Worklog - Tuần 2"
date: 2026-07-25
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

- Nắm vững kiến thức nền tảng về mạng ảo trên AWS (Amazon Virtual Private Cloud - VPC).
- Thiết kế mô hình mạng an toàn gồm Public Subnet và Private Subnet trải rộng trên nhiều Availability Zones (Multi-AZ).
- Hiểu và cấu hình Internet Gateway (IGW), NAT Gateway cùng các bảng định tuyến (Route Tables).
- Phân biệt và áp dụng cơ chế kiểm soát bảo mật mạng thông qua Security Groups và Network Access Control Lists (NACLs).

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 7 | - Tìm hiểu tổng quan về Amazon VPC, địa chỉ IPv4/IPv6 và quy tắc cấp phát dải mạng CIDR Block.<br>- Vẽ sơ đồ kiến trúc hạ tầng mạng cơ bản chuẩn bị triển khai. | 25/07/2026 | 25/07/2026 | https://cloudjourney.awsstudygroup.com/ |
| 2 | - Khởi tạo Custom VPC trên AWS Console.<br>- Tạo Public Subnets và Private Subnets trên 2 Availability Zones khác nhau nhằm đảm bảo tính sẵn sàng cao (High Availability). | 27/07/2026 | 27/07/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | - Cấu hình Internet Gateway (IGW) và gắn vào VPC để cấp Internet cho Public Subnet.<br>- Thiết lập Route Table cho Public Subnet và kiểm tra cấu hình định tuyến ra ngoài. | 28/07/2026 | 28/07/2026 | https://cloudjourney.awsstudygroup.com/ |
| 4 | - Khởi tạo NAT Gateway trong Public Subnet để cho phép tài nguyên trong Private Subnet truy cập ra Internet một chiều.<br>- Cấu hình Route Table riêng cho Private Subnet trỏ về NAT Gateway. | 29/07/2026 | 29/07/2026 | https://cloudjourney.awsstudygroup.com/ |
| 5 | - Cấu hình Security Groups (Stateful) và Network ACLs (Stateless) để phân tầng bảo mật cho Web, App và Database.<br>- Kiểm tra phân luồng mạng và cô lập tài nguyên an toàn. | 30/07/2026 | 30/07/2026 | https://cloudjourney.awsstudygroup.com/ |

### Kết quả đạt được tuần 2:

- Xây dựng hoàn chỉnh hạ tầng mạng VPC đa AZ tùy chỉnh với đầy đủ Public/Private Subnets.
- Kết nối thành công Internet Gateway và NAT Gateway đảm bảo Private Subnet có thể kết nối Internet ra ngoài an toàn.
- Hiểu rõ cơ chế cô lập tài nguyên mạng và thiết lập các lớp tường lửa Security Groups, NACLs đúng chuẩn Best Practices.