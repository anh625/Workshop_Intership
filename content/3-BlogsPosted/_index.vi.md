---
title: "Các bài blogs đã đăng"
date: 2026-08-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Trong 8 tuần thực tập, tôi đã hoàn thiện và xuất bản 3 bài blog trên [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj). Các bài viết tập trung đúc kết những kiến thức cốt lõi, kinh nghiệm thực tế giải quyết bài toán hạ tầng, tối ưu chi phí và tự động hóa quy trình triển khai cho hệ thống Web Microservices trên AWS:

---

### Danh sách 3 bài blog kỹ thuật:

#### [1. Bài Blog 1: Thiết kế hạ tầng mạng an toàn và tối ưu chi phí NAT Gateway trên AWS](3.1-Blog1/)
* **Chủ đề:** Mạng & Bảo mật AWS (Amazon VPC, Subnets, Internet Gateway, NAT Gateway, Security Groups & NACLs)
* **Tóm tắt nội dung:**
  - Hướng dẫn thiết kế Custom VPC Multi-AZ chuẩn hóa với 2 Public Subnets và các Private Subnets độc lập cho ứng dụng và cơ sở dữ liệu.
  - Phân tích sự khác biệt và phối hợp giữa Security Groups (Stateful) và Network ACLs (Stateless) theo nguyên tắc đặc quyền tối thiểu (Least Privilege).
  - Kinh nghiệm thực chiến kiểm soát ngân sách: Phương pháp quản lý, tự động bật/tắt NAT Gateway linh hoạt khi thực hành để tránh thâm hụt chi phí cho tài khoản cá nhân.

---

#### [2. Bài Blog 2: Triển khai kiến trúc Web Microservices chịu tải cao với Amazon ECS Fargate và ALB](3.2-Blog2/)
* **Chủ đề:** Container & Cân bằng tải (Docker, Amazon ECR, Amazon ECS Fargate, Application Load Balancer)
* **Tóm tắt nội dung:**
  - Quy trình chuẩn hóa đóng gói 3 Microservices độc lập (Gateway Service, Worker Service, Order Service) bằng Docker đa tầng (Multi-stage build).
  - Quản lý và lưu trữ image trên Amazon ECR; khởi tạo cụm Serverless Container Amazon ECS chạy trên AWS Fargate mà không cần quản trị máy chủ EC2.
  - Cấu hình Application Load Balancer với Target Groups (chế độ IP Target Type) và kỹ thuật định tuyến theo đường dẫn (Path-based Routing: `/api/auth*`, `/api/products*`, `/api/orders*`).
  - Cấu hình ECS Service Auto Scaling (Target Tracking Policy theo chỉ số CPU 50%) giúp hệ thống tự động co giãn và tự phục hồi (Self-Healing).

---

#### [3. Bài Blog 3: Tự động hóa CI/CD Zero-Downtime cho ECS Fargate bằng GitHub Actions](3.3-Blog3/)
* **Chủ đề:** DevOps & Tự động hóa phát hành (GitHub Actions, Rolling Update, CloudWatch & Amazon SNS)
* **Tóm tắt nội dung:**
  - Xây dựng đường ống CI/CD hiện đại hoàn toàn tự động bằng GitHub Actions Runner, loại bỏ các rào cản về hạn ngạch tài khoản AWS CodeBuild.
  - Thiết lập các workflows độc lập kết hợp bộ lọc đường dẫn (`paths`), giúp chỉ build và deploy đúng microservice có mã nguồn thay đổi.
  - Tích hợp bảo mật chuỗi kết nối cơ sở dữ liệu qua AWS Secrets Manager và phân quyền IAM CLI bảo mật.
  - Thực thi cập nhật ứng dụng không gián đoạn dịch vụ (Zero-Downtime Rolling Update) và thiết lập hệ thống quan sát tập trung qua CloudWatch Dashboard kèm cảnh báo sự cố tức thì qua Amazon SNS.

---

### Giá trị và đóng góp cho cộng đồng
- Đóng góp chuỗi bài hướng dẫn kỹ thuật chi tiết (step-by-step) bám sát các tình huống thực tế của kỳ thực tập đám mây AWS FCAJ.
- Giúp các thành viên mới tiếp cận nắm vững quy trình chuyển đổi từ mô hình Monolithic truyền thống sang kiến trúc Cloud-Native Microservices hiện đại, an toàn và tối ưu chi phí.