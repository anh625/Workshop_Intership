---
title: "Đề xuất"
date: 2026-08-24
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Web Microservices CI/CD & Auto Scaling Platform

## Hệ thống Web Microservices chuẩn CI/CD và Auto Scaling trên AWS

---

# 1. Tóm Tắt Dự Án

**Web Microservices CI/CD & Auto Scaling Platform** là giải pháp kiến trúc ứng dụng phân tán hiện đại trên nền tảng đám mây (Cloud-Native Architecture), được thiết kế nhằm giải quyết bài toán chịu tải biến động, đảm bảo tính sẵn sàng cao và tự động hóa quy trình phát hành phần mềm liên tục cho hệ thống web doanh nghiệp.

Dự án áp dụng mô hình kiến trúc Microservices với 3 dịch vụ container hóa độc lập: **Gateway Service** (Port 3000), **Worker Service** (Port 3001) và **Order Service** (Port 3002). Hệ thống tận dụng hệ sinh thái quản lý toàn diện của AWS kết hợp DevOps gồm: **Amazon ECS (AWS Fargate)**, **Application Load Balancer (ALB)**, **Amazon ECR**, **GitHub Actions (CI/CD Runner)**, **Amazon RDS (MySQL)**, **Amazon DynamoDB**, **AWS Secrets Manager** và **Amazon CloudWatch / SNS**. Mã nguồn được quản lý tập trung trên GitHub Monorepo. Khi có commit mới, GitHub Actions tự động kích hoạt tiến trình đóng gói Docker Image, đẩy lên Amazon ECR và phát lệnh thực hiện Rolling Update mượt mà không gián đoạn (Zero-Downtime Deployment) trên cụm ECS Fargate.

Giải pháp mang lại khả năng mở rộng quy mô linh hoạt (Auto Scaling Target Tracking) theo nhu cầu tải thực tế (CPU Utilization), đảm bảo khả năng chịu lỗi cao (Fault Tolerance), cô lập lỗi cục bộ và tối ưu hóa chi phí vận hành hạ tầng đám mây.

---

# 2. Đặt Vấn Đề

## Vấn đề hiện tại

Các mô hình ứng dụng nguyên khối (Monolithic) và phương thức vận hành, triển khai thủ công truyền thống bộc lộ nhiều điểm nghẽn nghiêm trọng:

- **Quy trình triển khai thủ công chậm trễ và rủi ro:** Việc build, test và deploy thủ công tốn nhiều công sức, dễ sai sót cấu hình nhân tạo và buộc hệ thống phải chấp nhận thời gian ngừng hoạt động (downtime).
- **Hạn chế trong việc co giãn tải:** Ứng dụng nguyên khối chỉ có thể nâng cấp đồng loạt toàn bộ hệ thống, gây lãng phí tài nguyên máy chủ và không phản ứng kịp trước các đợt lưu lượng truy cập tăng đột biến.
- **Rủi ro điểm lỗi đơn lẻ (Single Point of Failure):** Lỗi phát sinh ở một tính năng phụ có thể làm tê liệt toàn bộ ứng dụng và hạ gục máy chủ cơ sở dữ liệu.
- **Quản lý phiên bản phức tạp:** Thiếu cơ chế tự động hóa kiểm thử và phát hành độc lập giữa các module dịch vụ dẫn đến chu kỳ release tính năng mới bị kéo dài.

## Giải pháp

Xây dựng **Hệ thống Web Microservices chuẩn CI/CD và Auto Scaling trên AWS** với kiến trúc container hóa serverless chuẩn hóa theo 7 bước kỹ thuật:

- **Amazon VPC đa vùng (Multi-AZ):** Thiết lập mạng an toàn, phân tách hoàn toàn tầng Public Subnets (ALB, NAT Gateway) và Private Subnets (ECS Tasks, RDS) bằng Security Groups nhiều lớp.
- **Application Load Balancer (ALB):** Tiếp nhận lưu lượng Internet qua cổng 80/443 và phân phối thông minh qua cơ chế Path-based Routing (`/api/auth*`, `/api/products*`, `/api/orders*`) tới các Target Groups tương ứng.
- **Amazon ECS trên AWS Fargate:** Vận hành các microservices dưới dạng Serverless Containers, loại bỏ gánh nặng cấu hình và vá lỗi máy chủ vật lý.
- **ECS Service Auto Scaling:** Tự động giám sát tải và kích hoạt thêm/bớt container task linh hoạt dựa trên Target Tracking Scaling Policy (CPU Utilization giữ ở ngưỡng 50–60%).
- **Đường ống CI/CD hiện đại (GitHub Actions):** Tự động hóa hoàn toàn chu trình CI/CD qua GitHub Actions Runner: tự đăng nhập ECR, build Docker Image, push image và kích hoạt ECS Rolling Update (`aws ecs update-service --force-new-deployment`) ngay khi push code lên nhánh `main`.
- **Amazon RDS & AWS Secrets Manager:** Vận hành cơ sở dữ liệu an toàn trong Private Subnets, tiêm an toàn thông tin đăng nhập từ AWS Secrets Manager vào ECS Task lúc khởi động.

## Lợi ích

- **Tự động hóa phát hành (Zero-Downtime CI/CD):** Rút ngắn chu kỳ release tính năng từ hàng tuần xuống vài phút nhờ GitHub Actions, loại bỏ hoàn toàn rủi ro gián đoạn dịch vụ.
- **Tự động co giãn theo tải (High Elasticity):** Hệ thống thích ứng tức thì với các đợt truy cập tăng vọt và tự động thu hồi tài nguyên khi tải giảm.
- **Độ sẵn sàng và khả năng chịu lỗi cao:** Kiến trúc phân tán Multi-AZ kết hợp cô lập dịch vụ giúp hệ thống hoạt động liên tục; sự cố ở một microservice không làm sập toàn bộ nền tảng.
- **Tối ưu hóa chi phí hạ tầng (Cost Efficiency):** Nhờ cơ chế Fargate Serverless, GitHub Actions (miễn phí gói runner) và Auto Scaling, chi phí hạ tầng chỉ phát sinh chính xác theo lượng CPU/RAM thực tế sử dụng.
- **Giám sát và cảnh báo tập trung (Observability):** Theo dõi toàn diện số liệu container qua CloudWatch Dashboard và nhận cảnh báo sự cố tức thời qua Amazon SNS về email quản trị viên.

---

# 3. Kiến Trúc Giải Pháp

Hệ thống tuân theo kiến trúc Cloud-Native Microservices đa tầng trên nền tảng AWS kết hợp GitHub Actions CI/CD.

## Kiến trúc giải pháp

![Microservices Architecture](/images/proposal/microservices_architecture.png)

## Các dịch vụ AWS & DevOps sử dụng

- **Mạng & Cân bằng tải:** Amazon VPC (Multi-AZ), Internet Gateway, NAT Gateway, Application Load Balancer (ALB).
- **Điện toán & Container:** Amazon ECS (AWS Fargate), Amazon Elastic Container Registry (ECR).
- **DevOps & Tự động hóa:** GitHub Repository, GitHub Actions Workflows (3 workflows độc lập cho 3 services).
- **Cơ sở dữ liệu & Bảo mật:** Amazon RDS (MySQL), Amazon DynamoDB, AWS Secrets Manager, AWS IAM.
- **Giám sát & Cảnh báo:** Amazon CloudWatch (Logs, Metrics, Dashboard, Alarms), Amazon SNS.

## Thiết kế thành phần

### Tầng Mạng & Cân Bằng Tải (Network & Ingress Layer - Bước 2 & 5)
- **Amazon VPC:** Cấu hình dải mạng `10.0.0.0/16` trải dài trên 2 Availability Zones (`ap-southeast-1a`, `ap-southeast-1b`).
- **Tầng Public Subnets:** Chứa Internet Gateway (IGW) tiếp nhận traffic Internet, NAT Gateway cung cấp Internet một chiều (Egress) cho Private Subnets, và Application Load Balancer (ALB).
- **Application Load Balancer:** Tiếp nhận request qua cổng 80/443, dùng Path-based Routing để điều hướng lưu lượng:
  - `/api/auth*` -> Target Group `tg-gateway` (Port 3000)
  - `/api/products*` -> Target Group `tg-worker` (Port 3001)
  - `/api/orders*` -> Target Group `tg-order` (Port 3002)

### Tầng Dịch Vụ Ứng Dụng (Container & Auto Scaling Layer - Bước 4 & 6)
- **Amazon ECS Cluster (AWS Fargate):** Khởi chạy 3 microservices độc lập trong Private App Subnets:
  - *Gateway Service:* Xử lý xác thực người dùng, sinh JWT token và điều hướng giao tiếp.
  - *Worker Service:* Cung cấp API quản lý danh mục sản phẩm, xử lý các truy vấn nghiệp vụ.
  - *Order Service:* Quản lý đơn hàng, giỏ hàng và trạng thái giao dịch.
- **Amazon ECR:** 3 repositories riêng biệt (`gateway-repo`, `worker-repo`, `order-repo`) lưu trữ Docker Images có gắn thẻ `IMAGE_TAG` và `latest`.
- **ECS Service Auto Scaling:** Cấu hình Target Tracking Scaling Policy (CPUUtilization duy trì ở mức 50%), thiết lập Min Tasks = 1, Desired Tasks = 1-2, Max Tasks = 5 cho từng service.

### Tầng Dữ Liệu & Bảo Mật (Database & Security Layer - Bước 2 & 3)
- **Chuỗi Security Groups Least Privilege:** `Internet` -> `alb-sg` (Port 80/443) -> `ecs-tasks-sg` (Port 3000, 3001, 3002) -> `rds-sg` (Port 3306).
- **Amazon RDS MySQL:** Khởi tạo trong DB Subnet Group cô lập nằm hoàn toàn trong Private Database Subnets.
- **AWS Secrets Manager:** Lưu trữ an toàn mật khẩu database (`project/mysql/credentials`) và truyền vào container ECS qua thuộc tính `ValueFrom` ARN lúc task khởi động.

### Tầng Tự Động Hóa CI/CD & Giám Sát (DevOps & Observability - Bước 7)
- **GitHub Actions Workflows:** 3 file workflow độc lập nằm tại `.github/workflows/` (`deploy-gateway.yml`, `deploy-worker.yml`, `deploy-order.yml`) sử dụng bộ lọc `paths` để chỉ build và deploy đúng service có thay đổi mã nguồn.
- **Quy trình Runner:** Tự động đăng nhập AWS qua IAM Access Key lưu trong GitHub Secrets, thực thi `docker build`, đẩy image lên ECR và phát lệnh `aws ecs update-service --force-new-deployment`.
- **Amazon CloudWatch & SNS:** Thu thập tập trung log (`awslogs`), theo dõi metrics trên CloudWatch Dashboard và kích hoạt cảnh báo qua SNS tới Email quản trị viên khi CPU 80%.

### Quy trình triển khai dữ liệu & CI/CD

Client Request

↓

Application Load Balancer _(Phân tích Path: `/api/auth*`, `/api/products*`, `/api/orders*`)_

↓

Target Groups (IP Mode) -> ECS Services (Fargate Tasks chạy trong Private Subnets)

↓

Backend Databases _(Amazon RDS MySQL / DynamoDB trong Private DB Subnet)_

---

*(Song song với luồng CI/CD: Git Push -> GitHub Actions -> Amazon ECR -> ECS Force New Deployment / Rolling Update)*

---

# 4. Triển Khai Kỹ Thuật (Quy trình 7 bước chuẩn hóa)

Dự án được triển khai toàn diện theo quy trình 7 bước kỹ thuật chuẩn:

### Bước 1: Chuẩn bị mã nguồn từ GitHub & Docker hóa (Local/Repository)
- Tổ chức kho mã nguồn GitHub Monorepo gồm 3 thư mục độc lập: `gateway/`, `worker/`, `order/`.
- Viết và chuẩn hóa `Dockerfile` độc lập cho từng service, mở đúng các cổng giao tiếp (Port 3000, 3001, 3002) và bổ sung các endpoint Health Check (`/api/auth/health`, `/api/products/health`, `/api/orders/health`).
- Kiểm tra build và chạy thử nghiệm container cục bộ thành công bằng Docker CLI.

### Bước 2: Thiết lập hạ tầng mạng an toàn (VPC & Security Groups)
- Khởi tạo Custom VPC Multi-AZ (dải CIDR `10.0.0.0/16`) trên 2 Availability Zones.
- Tạo 2 Public Subnets gắn với Internet Gateway và NAT Gateway.
- Tạo các Private Subnets dành cho ECS Tasks và Database.
- Cấu hình phân tầng Security Groups nghiêm ngặt: `alb-sg` (cho phép 80/443 từ 0.0.0.0/0), `ecs-tasks-sg` (chỉ nhận traffic từ `alb-sg` vào các cổng 3000-3002), và `rds-sg` (chỉ nhận cổng 3306 từ `ecs-tasks-sg`).

### Bước 3: Khởi tạo tầng dữ liệu (Database Tier)
- Tạo DB Subnet Group gồm các Private Subnets.
- Khởi tạo Amazon RDS MySQL (hỗ trợ Multi-AZ hoặc mở rộng bản sao), gắn `rds-sg`.
- Lưu trữ username/password cơ sở dữ liệu trên AWS Secrets Manager, loại bỏ hoàn toàn việc lưu mật khẩu cứng trong mã nguồn.

### Bước 4: Tạo kho chứa Container (Amazon ECR) & Cụm Amazon ECS (Fargate)
- Khởi tạo 3 kho lưu trữ ECR Repositories: `gateway-repo`, `worker-repo`, `order-repo`.
- Build và đẩy (Push) phiên bản container image ban đầu (`v1` / `latest`) lên các kho chứa ECR để sẵn sàng cho lần chạy đầu tiên.
- Khởi tạo Amazon ECS Cluster trên môi trường AWS Fargate.
- Tạo các ECS Task Definitions cho từng service: khai báo CPU/RAM, cổng container, cấu hình `awslogs` và tiêm chuỗi bí mật DB từ Secrets Manager qua IAM Execution Role.

### Bước 5: Cấu hình Cân bằng tải (ALB) & Path-based Routing
- Tạo 3 Target Groups độc lập (Target type: IP Mode) với đường dẫn Health Check tương ứng cho từng service.
- Khởi tạo Application Load Balancer trên các Public Subnets, gán `alb-sg`.
- Thiết lập quy tắc Listener Rules (Path-based Routing): rẽ nhánh `/api/auth*` về Target Group Gateway, `/api/products*` về Target Group Worker, và `/api/orders*` về Target Group Order.
- Tạo ECS Services gắn với các Target Groups tương ứng trên ALB và cho chạy trong Private Subnets.

### Bước 6: Cấu hình ECS Service Auto Scaling
- Bật tính năng Service Auto Scaling trên từng ECS Service.
- Thiết lập ngưỡng: Min Tasks = 1, Desired Tasks = 1-2, Max Tasks = 5.
- Cấu hình Target Tracking Scaling Policy dựa trên chỉ số `ECSServiceAverageCPUUtilization` (mục tiêu 50%) và thời gian Cooldown phù hợp để tự động tăng/giảm container khi tải thay đổi.

### Bước 7: Thiết lập đường ống tự động CI/CD (GitHub Actions) & Giám sát (Amazon CloudWatch)
- **Cấu hình IAM & GitHub Secrets:** Cấp quyền IAM CLI (`AmazonEC2ContainerRegistryPowerUser`, `AmazonECS_FullAccess`), lưu `AWS_ACCESS_KEY_ID` và `AWS_SECRET_ACCESS_KEY` vào GitHub Secrets.
- **Xây dựng GitHub Actions Workflows:** Thiết lập 3 file workflow `.github/workflows/deploy-*.yml` với bộ lọc `paths` riêng biệt. Mỗi khi có commit mới, workflow tự động: login ECR, build & push Docker image mới, và thực thi lệnh `aws ecs update-service --force-new-deployment` để triển khai Rolling Update không downtime.
- **Thiết lập Observability:** Tạo CloudWatch Dashboard giám sát tập trung CPU/Memory của ECS và HTTP request của ALB; cấu hình CloudWatch Alarm gửi cảnh báo về email cá nhân thông qua Amazon SNS khi CPU 80%.
- **Kiểm thử nghiệm thu:** Kiểm tra luồng CI/CD, gửi curl kiểm tra phân phối định tuyến ALB, và thực hiện kiểm thử tải (Stress Test) bằng lệnh `ab` (Apache Bench) để kích hoạt Auto Scaling.

---

# 5. Lộ Trình Triển Khai

Dự án được phân bổ thực hiện theo lộ trình 8 tuần:

| Tuần | Nội Dung Công Việc |
| :--- | :--- |
| **Tuần 1 – Quản trị nền tảng & IAM** | Làm quen với AWS; thiết lập tài khoản an toàn với IAM (MFA, Admin Group/User, Least Privilege); cấu hình theo dõi ngân sách AWS Budgets. |
| **Tuần 2 – Hạ tầng mạng an toàn (VPC)** | Thiết kế và triển khai Custom VPC Multi-AZ; cấu hình Public Subnet, Private Subnet, Internet Gateway, NAT Gateway; thiết lập bảng định tuyến và Security Groups phân tầng (Bước 2). |
| **Tuần 3 – Điện toán cơ bản & Lưu trữ tĩnh** | Tìm hiểu Amazon EC2 và Amazon S3; kiểm thử môi trường mạng nội bộ; tạo S3 bucket lưu trữ assets và gán IAM Role truy cập an toàn. |
| **Tuần 4 – Cơ sở dữ liệu phân tán** | Triển khai Amazon RDS (MySQL) trong Private DB Subnet Group; tìm hiểu Amazon DynamoDB; lưu trữ an toàn mật khẩu database trên AWS Secrets Manager (Bước 3). |
| **Tuần 5 – Cân bằng tải & Mô hình co giãn** | Cấu hình Application Load Balancer (ALB) trên Public Subnets; cấu hình Target Groups (IP Mode) và kiểm thử quy tắc Path-based Routing Rules (Bước 5). |
| **Tuần 6 – Đóng gói Container & Microservices** | Chuẩn hóa Dockerfile cho 3 services (Bước 1); tạo Amazon ECR Repositories; khởi tạo ECS Cluster Fargate, cấu hình Task Definitions và triển khai ECS Services (Bước 4 & 6). |
| **Tuần 7 – Tự động hóa CI/CD (GitHub Actions) & Giám sát** | Thiết lập GitHub Secrets; viết 3 workflows GitHub Actions tự động build/push ECR và Rolling Update lên ECS; thiết lập CloudWatch Dashboard và SNS Alarms (Bước 7). |
| **Tuần 8 – Bảo mật nâng cao & Hoàn thiện dự án** | Rà soát bảo mật IAM; chạy Stress Test tải cao bằng Apache Bench (`ab`) để kiểm chứng Auto Scaling; hoàn thiện tài liệu kỹ thuật, slide báo cáo và tổng kết đồ án. |

---

# 6. Ước Tính Chi Phí

## Ước tính chi phí hạ tầng

Chi phí được tối ưu hóa tối đa dựa trên gói AWS Free Tier, tính toán Fargate Pay-as-you-go, và sử dụng GitHub Actions (tiết kiệm chi phí so với việc duy trì AWS CodePipeline/CodeBuild).

| Dịch vụ | Mô tả chi phí | Chi phí dự kiến |
| :--- | :--- | :--- |
| **Amazon ECS (AWS Fargate)** | 3 services chạy demo với mức cấu hình tối thiểu (0.25 vCPU / 0.5 GB RAM) | ~$10.00 - $12.00/tháng |
| **Application Load Balancer** | Giờ hoạt động ALB và LCU xử lý dữ liệu test | ~$16.00/tháng |
| **Amazon RDS (db.t4g.micro/db.t3.micro)** | Vận hành MySQL (Nằm trong 750 giờ Free Tier cho tài khoản mới) | ~$0.00 - $13.00/tháng |
| **NAT Gateway** | 1 NAT Gateway phục vụ kết nối Private Subnet (chỉ bật trong thời gian thực hành) | ~$8.00/tháng (bật linh hoạt) |
| **Amazon ECR & S3** | Lưu trữ Docker Images và assets nhỏ (< 5GB) | ~$0.50/tháng |
| **GitHub Actions** | Máy chủ Runner chạy build & deploy (2.000 phút miễn phí/tháng của GitHub) | **$0.00/tháng** (Free) |
| **Amazon CloudWatch & SNS** | Metrics, logs container cơ bản và email thông báo cảnh báo | ~$0.50/tháng |
| **Tổng chi phí dự kiến** | **Chi phí vận hành thử nghiệm đồ án hàng tháng** | **~$20.00 - $35.00 USD/tháng** |

### Hướng dẫn tối ưu chi phí

- **AWS Budgets:** Đặt ngưỡng cảnh báo tự động qua Email khi chi phí vượt mức **$20.00/tháng**.
- **Bật/Tắt NAT Gateway linh hoạt:** NAT Gateway tính phí theo giờ ngay cả khi không có lưu lượng. Xóa hoặc tạm ngắt NAT Gateway/RDS ngoài khung giờ thực hành và tạo lại bằng script khi cần demo.
- **Tận dụng GitHub Actions:** Sử dụng GitHub Actions thay thế AWS CodeBuild giúp tiết kiệm hoàn toàn chi phí build minutes trên AWS và tránh lỗi giới hạn hạn mức tài khoản (CodeBuild AccountLimitExceededException).
- **ECR Lifecycle Policy:** Đặt chính sách tự động xóa các image cũ, chỉ giữ lại 2–3 image tags gần nhất để tránh tốn dung lượng lưu trữ ECR.

---

# 7. Đánh Giá Rủi Ro

## Rủi ro & Giải pháp

- **Rủi ro 1 - Lỗi hạn mức CodeBuild / Chi phí CI/CD:** Các tài khoản AWS mới thường bị đặt hạn ngạch (quota) CodeBuild bằng 0 hoặc phát sinh phí pipeline.
  - _Giải pháp:_ Chuyển sang dùng GitHub Actions Runner hoàn toàn miễn phí, độc lập hạ tầng và không phụ thuộc vào quota build của AWS.
- **Rủi ro 2 - Quá trình Rolling Update bị treo do Task mới crash:** Service phiên bản mới liên tục fail Health Check từ ALB dẫn đến ECS không thể hoàn tất deployment và giữ nguyên bản cũ.
  - _Giải pháp:_ Kiểm tra kỹ cấu hình biến môi trường kết nối DB từ Secrets Manager; kiểm tra log dừng task (`Stopped reason`) trong CloudWatch Logs; cấu hình Health Check Grace Period hợp lý (60–120 giây).
- **Rủi ro 3 - Gián đoạn kết nối Database do sai Security Groups:** Các microservice trong Private Subnet bị từ chối kết nối tới MySQL RDS.
  - _Giải pháp:_ Cấu hình Security Group theo logic tham chiếu (Inbound của `rds-sg` chỉ trỏ nguồn đích danh tới `ecs-tasks-sg`, mở cổng 3306; không gán IP cứng).
- **Rủi ro 4 - Lỗi rẽ nhánh sai trên ALB:** Đường dẫn request gửi lên không khớp với cấu hình Path Pattern dẫn đến lỗi HTTP 404 hoặc 502.
  - _Giải pháp:_ Kiểm thử độc lập từng Target Group bằng curl/Postman trước khi gắn Listener Rule tổng thể; chuẩn hóa prefix route API (`/api/auth/*`, `/api/products/*`, `/api/orders/*`) ngay từ mã nguồn.

---

# 8. Kết Quả Kỳ Vọng

## Kết quả kỹ thuật

- Vận hành thành công hệ thống Web Microservices 3 tầng gồm 3 services độc lập (`Gateway`, `Worker`, `Order`) trên nền tảng Serverless Container Amazon ECS Fargate.
- Tiếp nhận và điều hướng lưu lượng chính xác, bảo mật qua Application Load Balancer sử dụng Path-based Routing.
- Cơ chế ECS Service Auto Scaling tự động tăng/giảm task theo tải CPU thực tế, đảm bảo độ ổn định khi có lưu lượng tăng cao.
- Hoàn thiện 100% đường ống CI/CD bằng GitHub Actions: lập trình viên chỉ cần chạy `git push origin main`, hệ thống tự động build, đẩy image lên ECR và thực hiện Rolling Update mượt mà không downtime.
- Cơ sở dữ liệu RDS MySQL được bảo vệ nghiêm ngặt trong Private Subnets, tích hợp quản lý mật khẩu an toàn qua AWS Secrets Manager.
- Dashboard CloudWatch trực quan giám sát hiệu năng container, đi kèm hệ thống cảnh báo tức thời qua Amazon SNS về email quản trị viên.

## Giá trị thực tiễn

- Minh chứng năng lực ứng dụng thực tế các tiêu chuẩn **Cloud Architect** và văn hóa **DevOps** hiện đại vào xây dựng hạ tầng phần mềm.
- Loại bỏ hoàn toàn sự can thiệp thủ công trong phát hành phần mềm, rút ngắn thời gian đưa tính năng mới ra thị trường.
- Đáp ứng trọn vẹn mục tiêu kiến thức và kỹ năng thực hành của chương trình thực tập AWS: từ quản trị IAM, mạng VPC, cơ sở dữ liệu, container ECS Fargate cho đến tự động hóa CI/CD và vận hành hệ thống đám mây.