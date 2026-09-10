---
title: "Workshop"
date: 2026-09-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Triển khai Hệ thống Web Microservices chuẩn CI/CD và Auto Scaling trên AWS

#### Tổng quan

Trong workshop này, chúng ta sẽ xây dựng và triển khai hoàn chỉnh **Hệ thống Web Microservices chuẩn CI/CD và Auto Scaling** theo kiến trúc cloud-native hiện đại trên AWS.

Hệ thống được thiết kế với 3 microservices độc lập (**Gateway Service**, **Worker Service**, **Order Service**) vận hành trên môi trường container không máy chủ **Amazon ECS (AWS Fargate)** kết hợp với **Amazon ECR**, **Application Load Balancer (ALB)**, **Amazon RDS (MySQL)**, **AWS Secrets Manager** và hệ sinh thái quan sát **Amazon CloudWatch** & **Amazon SNS**. Đặc biệt, quy trình phát hành liên tục (CI/CD) được tự động hóa hoàn toàn thông qua **GitHub Actions**, cho phép thực hiện cập nhật phiên bản không gián đoạn dịch vụ (**Zero-Downtime Rolling Update**) mỗi khi có commit mới được đẩy lên kho mã nguồn.

Trong suốt workshop này, bạn sẽ chuẩn bị mã nguồn và container hóa từng service, thiết lập môi trường mạng VPC Multi-AZ an toàn, cấu hình tầng cơ sở dữ liệu quan hệ, tạo kho ảnh ECR và cụm ECS Fargate, phân luồng lưu lượng với ALB Path-based Routing, cấu hình tự động co giãn ECS Auto Scaling, thiết lập đường ống CI/CD tự động bằng GitHub Actions kết hợp giám sát CloudWatch, thực hiện kiểm thử tải nghiệm thu và cuối cùng dọn dẹp tài nguyên AWS.

#### Nội dung

1. [Tổng quan Workshop](5.1-Workshop-overview/)
2. [Điều kiện chuẩn bị](5.2-Prerequisite/)
3. [Bước 1: Chuẩn bị mã nguồn từ GitHub & Docker hóa](5.3-Source-and-Docker/)
4. [Bước 2: Thiết lập hạ tầng mạng an toàn (VPC & Security Groups)](5.4-Networking/)
5. [Bước 3: Khởi tạo tầng dữ liệu (Database Tier & Secrets)](5.5-Database-Tier/)
6. [Bước 4: Tạo kho chứa Container (Amazon ECR) & Cụm Amazon ECS (Fargate)](5.6-ECR-and-ECS/)
7. [Bước 5: Cấu hình Cân bằng tải (ALB) & Path-based Routing](5.7-ALB-and-Routing/)
8. [Bước 6: Cấu hình ECS Service Auto Scaling](5.8-Auto-Scaling/)
9. [Bước 7: Thiết lập CI/CD (GitHub Actions) & Giám sát (Amazon CloudWatch)](5.9-CICD-and-Monitoring/)
10. [Kiểm thử hệ thống & Tải (Stress Test)](5.10-Testing/)
11. [Dọn dẹp tài nguyên](5.11-Cleanup/)