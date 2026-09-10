---
title : "Tổng quan Workshop"
date : 2026-08-30
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

### Mục tiêu

Workshop này hướng dẫn triển khai **Hệ thống Web Microservices chuẩn CI/CD và Auto Scaling** trên nền tảng AWS bằng cách sử dụng kiến trúc Cloud-Native, các dịch vụ được quản lý (Managed Services), triển khai container serverless và quy trình DevOps CI/CD tự động hóa qua GitHub Actions. Sau khi hoàn thành workshop, bạn sẽ có thể triển khai một hệ thống microservices hoàn chỉnh với khả năng tự động co giãn theo tải, tính sẵn sàng cao, bảo mật nhiều tầng và cập nhật phiên bản không gián đoạn dịch vụ (Zero-Downtime Deployment).

---

## 1. Giới thiệu bài toán và giải pháp

Các ứng dụng web thương mại và dịch vụ hiện đại thường xuyên đối mặt với sự biến động lớn về lượng truy cập và yêu cầu cao về tính liên tục của hệ thống. Kiến trúc khối nguyên khối (Monolithic) truyền thống bộc lộ nhiều hạn chế về khả năng mở rộng cục bộ, rủi ro lỗi đơn điểm (Single Point of Failure) và quy trình phát hành phức tạp, tốn thời gian.

Để giải quyết triệt để vấn đề này, workshop áp dụng mô hình kiến trúc Cloud-Native Microservices đa tầng trên nền tảng AWS. Ứng dụng được chia tách thành 3 dịch vụ độc lập: **Gateway Service** (cổng tiếp nhận và xác thực), **Worker Service** (xử lý danh mục nghiệp vụ) và **Order Service** (xử lý giao dịch đơn hàng). Mỗi dịch vụ được đóng gói bằng **Docker** và triển khai dưới dạng serverless container trên cụm **Amazon ECS (AWS Fargate)**.

Tầng mạng được thiết kế cô lập trên **Amazon VPC** đa vùng sẵn sàng (Multi-AZ) với các lớp bảo mật phân cấp (Security Groups Least Privilege). **Application Load Balancer (ALB)** điều phối lưu lượng truy cập biên thông qua kỹ thuật rẽ nhánh theo đường dẫn (Path-based Routing). Hệ thống tự động thích ứng với biến động tải nhờ **ECS Service Auto Scaling** theo mức độ sử dụng CPU.

Dữ liệu quan hệ được lưu trữ an toàn trên **Amazon RDS (MySQL)** đặt trong phân vùng mạng riêng (Private Subnet), cùng với **AWS Secrets Manager** giúp quản lý và tiêm mật khẩu an toàn lúc container khởi động. Toàn bộ quy trình tích hợp và chuyển giao liên tục (CI/CD) được tự động hóa hoàn toàn thông qua **GitHub Actions**, cho phép xây dựng Docker image, đẩy lên **Amazon ECR** và thực hiện cập nhật phiên bản không gián đoạn (Rolling Update). Hoạt động hệ thống được giám sát tập trung qua **Amazon CloudWatch** kết hợp cảnh báo sự cố tức thời bằng **Amazon SNS**.

---

## 2. Kiến trúc hệ thống

Kiến trúc của hệ thống bao gồm các thành phần chính sau:

- Người dùng truy cập (External Clients / Web Users)
- Hạ tầng mạng cô lập (Multi-AZ Custom VPC, Public/Private Subnets, Internet Gateway, NAT Gateway)
- Cân bằng tải và định tuyến ứng dụng (Application Load Balancer với Path-based Routing)
- Tầng container vi dịch vụ (Amazon ECS Fargate Cluster: Gateway, Worker, Order Tasks)
- Tự động co giãn theo tải (ECS Service Auto Scaling Target Tracking)
- Tầng cơ sở dữ liệu và bí mật (Amazon RDS MySQL, AWS Secrets Manager)
- Kho chứa container (Amazon Elastic Container Registry - ECR)
- Đường ống tự động hóa phát hành (GitHub Repository & GitHub Actions CI/CD Workflows)
- Tầng giám sát và cảnh báo (Amazon CloudWatch Logs/Metrics/Alarms & Amazon SNS)

**Hình 1 – Kiến trúc hệ thống Web Microservices chuẩn CI/CD và Auto Scaling trên AWS**

![Kiến trúc hệ thống](/images/5-Workshop/5.1-Workshop-overview/microservices_architecture.png)

---

## 3. Quy trình hoạt động của hệ thống

Luồng xử lý chính của hệ thống diễn ra theo các bước sau:

1. Người dùng gửi yêu cầu truy cập HTTP (Port 80) hoặc HTTPS (Port 443) tới địa chỉ DNS của **Application Load Balancer (ALB)** thông qua **Internet Gateway**.

2. ALB tại tầng Public Subnet tiếp nhận kết nối và phân tích đường dẫn URL (Path-based Routing) để chuyển tiếp yêu cầu:
   - Các yêu cầu tới `/api/auth*` được chuyển tiếp tới Target Group của **Gateway Service** (Port 3000).
   - Các yêu cầu tới `/api/products*` được chuyển tiếp tới Target Group của **Worker Service** (Port 3001).
   - Các yêu cầu tới `/api/orders*` được chuyển tiếp tới Target Group của **Order Service** (Port 3002).

3. Các container microservices chạy trên **Amazon ECS Fargate** trong các Private Subnet tiếp nhận request từ ALB thông qua nhóm bảo mật `ecs-tasks-sg`.

4. Khi cần truy xuất hoặc ghi nhận dữ liệu giao dịch, các container kết nối an toàn tới cơ sở dữ liệu **Amazon RDS MySQL** qua cổng 3306. Quyền truy cập được kiểm soát chặt chẽ bởi nhóm bảo mật `rds-sg`, chỉ chấp nhận luồng dữ liệu bắt nguồn từ `ecs-tasks-sg`.

5. Thông tin nhạy cảm như tên đăng nhập và mật khẩu cơ sở dữ liệu được lấy tự động từ **AWS Secrets Manager** và nạp dưới dạng biến môi trường khi container khởi động.

6. Lưu lượng kết nối ra ngoài Internet một chiều của các container (như cài đặt gói phụ thuộc hoặc kéo tài nguyên ngoài) được định tuyến thông qua **NAT Gateway** đặt tại Public Subnet.

7. Toàn bộ nhật ký ứng dụng (`awslogs`) và số liệu hiệu năng (CPU, Memory, Request Count) được gửi liên tục về **Amazon CloudWatch**. Khi mức tải CPU trung bình chạm ngưỡng cảnh báo, **CloudWatch Alarms** kích hoạt **Amazon SNS** gửi email thông báo sự cố tức thời đến quản trị viên.

8. Khi tải truy cập tăng cao vượt ngưỡng 50% CPU, chính sách **ECS Service Auto Scaling** tự động bổ sung container tasks mới vào Target Group để chia sẻ tải, và tự động thu hồi tài nguyên khi lưu lượng giảm.

9. Khi lập trình viên đẩy mã nguồn mới lên GitHub, workflow **GitHub Actions** tự động kích hoạt quá trình xác thực, đóng gói Docker Image, đẩy ảnh mới lên **Amazon ECR** và phát lệnh triển khai phiên bản mới trên **Amazon ECS** theo cơ chế Rolling Update mà không gây gián đoạn dịch vụ.

---

## 4. Các dịch vụ được sử dụng

Workshop sử dụng các dịch vụ AWS và công cụ DevOps sau:

### Hạ tầng mạng

- Amazon VPC (Multi-AZ)
- Public Subnet
- Private Subnet
- Internet Gateway (IGW)
- NAT Gateway
- Elastic IP (EIP)
- Security Groups (alb-sg, ecs-tasks-sg, rds-sg)

### Dịch vụ tính toán & Cân bằng tải

- Amazon Elastic Container Service (Amazon ECS on AWS Fargate)
- Application Load Balancer (ALB)
- Application Auto Scaling (ECS Service Target Tracking)

### Cơ sở dữ liệu & Lưu trữ

- Amazon Relational Database Service (Amazon RDS for MySQL)
- Amazon S3 (Static Assets & Documentation)

### Kho chứa Container & Đóng gói

- Docker
- Amazon Elastic Container Registry (Amazon ECR)

### Bảo mật & Quản lý danh tính

- AWS Identity and Access Management (AWS IAM)
- AWS Secrets Manager

### DevOps & Tự động hóa CI/CD

- GitHub Repository
- GitHub Actions (CI/CD Runner, Workflows)
- AWS CLI

### Giám sát & Vận hành

- Amazon CloudWatch (Logs, Metrics, Dashboard, Alarms)
- Amazon Simple Notification Service (Amazon SNS)

---

## 5. Kết quả đạt được

Sau khi hoàn thành workshop, bạn sẽ có thể:

- Đóng gói và chuẩn hóa các dịch vụ Node.js microservices thành các Docker container độc lập.
- Thiết kế và xây dựng hạ tầng mạng an toàn đa vùng sẵn sàng bằng Amazon VPC với mô hình phân cấp Public/Private Subnets.
- Triển khai và quản trị cơ sở dữ liệu quan hệ Amazon RDS MySQL trong vùng mạng cô lập.
- Bảo vệ an toàn chuỗi kết nối và mật khẩu quản trị bằng AWS Secrets Manager.
- Quản trị ảnh container trên Amazon ECR và vận hành cụm container serverless với Amazon ECS Fargate.
- Cấu hình Application Load Balancer với kỹ thuật định tuyến đường dẫn (Path-based Routing) và cơ chế tự phục hồi (Self-Healing).
- Cấu hình chính sách Auto Scaling theo dõi chỉ số tải CPU để hệ thống tự động co giãn linh hoạt.
- Xây dựng quy trình tự động hóa CI/CD hoàn chỉnh bằng GitHub Actions để triển khai Rolling Update không gián đoạn dịch vụ.
- Giám sát toàn diện hệ thống bằng Amazon CloudWatch và cấu hình thông báo cảnh báo tự động qua Amazon SNS.
- Thực hiện kiểm thử tải hệ thống (Stress Test) và thực hiện quy trình dọn dẹp tài nguyên AWS theo đúng thứ tự an toàn để tối ưu chi phí.