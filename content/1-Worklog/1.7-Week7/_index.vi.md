---
title: "Worklog - Tuần 7"
date: 2026-08-29
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

- Nắm vững quy trình tự động hóa triển khai Continuous Integration / Continuous Deployment (CI/CD) trên nền tảng AWS.
- Xây dựng Pipeline tự động với AWS CodePipeline (hoặc GitHub Actions) kết nối liên thông với Amazon ECR và Amazon ECS.
- Giám sát toàn diện hệ thống với Amazon CloudWatch (Metrics, Logs, Alarms).
- Tối ưu hóa chi phí vận hành và quản lý cảnh báo ngân sách với AWS Budgets.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 7 | - Tìm hiểu quy trình DevOps CI/CD trên AWS: Source (GitHub), AWS CodeBuild, AWS CodeDeploy và AWS CodePipeline.<br>- Tìm hiểu kiến trúc giám sát hệ thống với Amazon CloudWatch và các phương thức cảnh báo chi phí. | 29/08/2026 | 29/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| 2 | - Viết tệp cấu hình buildspec.yml phục vụ quy trình tự động đóng gói Docker Image và push lên Amazon ECR.<br>- Kết nối Source Repository (GitHub) với AWS CodePipeline. | 31/08/2026 | 31/08/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | - Thiết lập các giai đoạn Build (CodeBuild) và Deploy (CodeDeploy tới Amazon ECS) trong CodePipeline.<br>- Thử nghiệm đẩy commit mã nguồn mới lên GitHub và kiểm chứng quá trình tự động cập nhật phiên bản mới trên ECS (Rolling Update). | 01/09/2026 | 01/09/2026 | https://cloudjourney.awsstudygroup.com/ |
| 4 | - Cấu hình CloudWatch Logs thu thập log tập trung của các Container ECS và ALB Access Logs.<br>- Tạo CloudWatch Dashboard theo dõi trực quan các chỉ số quan trọng (HTTP 5xx Errors, Latency, CPU/Memory Utilization). | 02/09/2026 | 02/09/2026 | https://cloudjourney.awsstudygroup.com/ |
| 5 | - Cấu hình CloudWatch Alarms gửi cảnh báo email qua Amazon SNS khi hệ thống phát sinh lỗi hoặc quá tải.<br>- Thiết lập lại AWS Budgets và Cost Anomaly Detection để theo dõi và kiểm soát chặt chẽ ngân sách đồ án. | 03/09/2026 | 03/09/2026 | https://cloudjourney.awsstudygroup.com/ |

### Kết quả đạt được tuần 7:

- Tự động hóa hoàn toàn quy trình đóng gói và phát hành ứng dụng lên Amazon ECS thông qua đường ống CI/CD Pipeline.
- Thiết lập hệ thống giám sát tập trung qua CloudWatch Dashboard và cơ chế gửi cảnh báo tự động qua Amazon SNS.
- Kiểm soát chặt chẽ chỉ số vận hành, ngân sách sử dụng và chi phí tài nguyên điện toán trên AWS.