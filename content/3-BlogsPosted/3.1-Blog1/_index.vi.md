---
title: "Blog 1: Thiết kế hạ tầng mạng an toàn và tối ưu chi phí NAT Gateway trên AWS"
date: 2026-08-24
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

Trong hành trình xây dựng nền tảng Cloud-Native cho hệ thống Web Microservices, thiết kế hạ tầng mạng ảo (Amazon Virtual Private Cloud - VPC) đóng vai trò nền móng quyết định tính sẵn sàng, an toàn dữ liệu và tối ưu chi phí vận hành. Một sai lầm phổ biến khi mới tiếp cận AWS là xây dựng mạng phẳng (flat network), mở public IP bừa bãi hoặc lạm dụng NAT Gateway dẫn đến thâm hụt ngân sách tài khoản.

Bài viết này tổng hợp chi tiết tư duy thiết kế, các bước cấu hình thực tế và giải pháp kiểm soát chi phí hiệu quả khi triển khai Custom VPC đa vùng (Multi-AZ) trên AWS.

---

### 1. Yêu cầu kiến trúc và tư duy thiết kế Multi-AZ

Để hệ thống Web Microservices hoạt động ổn định trên container serverless (Amazon ECS Fargate), kết hợp cân bằng tải qua Application Load Balancer (ALB) và lưu trữ dữ liệu tại Amazon RDS MySQL, hạ tầng mạng cần đáp ứng đầy đủ các tiêu chuẩn kỹ thuật sau:

* **Tính sẵn sàng cao (High Availability - HA):** Toàn bộ tài nguyên mạng được phân bổ đồng đều trên tối thiểu 2 Availability Zones (AZs) độc lập (cụ thể là `ap-southeast-1a` và `ap-southeast-1b`) nhằm đảm bảo khả năng chịu lỗi khi một trung tâm dữ liệu gặp sự cố.
* **Tiêu chuẩn mạng của Application Load Balancer:** ALB bắt buộc phải liên kết với tối thiểu 2 Public Subnets nằm ở 2 AZ khác nhau để tự động phân giải DNS và điều phối lưu lượng dự phòng.
* **Cách ly tải ứng dụng (Private Isolation):** Toàn bộ container tác vụ (ECS Tasks) và cụm cơ sở dữ liệu (RDS Instance) phải nằm hoàn toàn trong Private Subnets, tắt tính năng tự động gán địa chỉ IP công khai (`Auto-assign public IP: DISABLED`).
* **Kết nối Internet một chiều (Outbound Egress):** Các dịch vụ bên trong Private Subnet cần đi ra Internet để kéo Docker Image từ Amazon ECR hoặc tải thư viện cài đặt, nhưng tuyệt đối chặn toàn bộ chiều truy cập trực tiếp từ Internet vào bên trong.

---

### 2. Kế hoạch phân bổ dải mạng Subnet (Subnet Planning)

Hệ thống VPC sử dụng dải địa chỉ CIDR `10.0.0.0/16` (cung cấp 65,536 địa chỉ IP nội bộ), được chia thành 4 Subnets chuyên biệt đáp ứng nhu cầu mở rộng linh hoạt:

| Phân vùng Subnet | Availability Zone | CIDR Block | Vai trò kiến trúc | Thành phần triển khai |
| :--- | :--- | :--- | :--- | :--- |
| **Public-Subnet-1** | `ap-southeast-1a` | `10.0.1.0/24` | Cửa ngõ kết nối Internet trực tiếp | Internet Gateway route, ALB Node 1, NAT Gateway & Elastic IP |
| **Public-Subnet-2** | `ap-southeast-1b` | `10.0.2.0/24` | Cửa ngõ kết nối Internet dự phòng | Internet Gateway route, ALB Node 2 (Multi-AZ routing target) |
| **Private-Subnet-1** | `ap-southeast-1a` | `10.0.11.0/24` | Vùng mạng riêng cô lập chính | ECS Tasks (Gateway, Worker, Order), Primary RDS MySQL Database |
| **Private-Subnet-2** | `ap-southeast-1b` | `10.0.12.0/24` | Vùng mạng riêng cô lập dự phòng | ECS Auto-scaled Tasks, DB Subnet Group Standby target |

#### Cấu hình bảng định tuyến (Route Tables)
* **Public Route Table:** Cấu hình dòng định tuyến `0.0.0.0/0 -> project-igw` (gắn kết đồng thời với Public Subnet 1 và Public Subnet 2).
* **Private Route Table:** Cấu hình dòng định tuyến `0.0.0.0/0 -> project-nat-public1-ap-southeast-1a` (gắn kết đồng thời với Private Subnet 1 và Private Subnet 2).

---

### 3. Phân tầng bảo mật: Chuỗi Security Groups (Least Privilege)

Để ngăn ngừa tối đa nguy cơ tấn công leo thang, hệ thống thiết lập cơ chế bảo vệ nhiều tầng (Defense in Depth) bằng cách xâu chuỗi Security Groups thông qua ID định danh thay vì mở dải địa chỉ IP:

**Internet (0.0.0.0/0) ──[Port 80/443]──> alb-sg ──[Port 3000, 3001, 3002]──> ecs-tasks-sg ──[Port 3306]──> rds-sg**

#### Chi tiết quy tắc phân tầng bảo mật:
1. **Cửa ngõ công khai (alb-sg):**
   * Đặt tại Public Subnet, đóng vai trò tiếp nhận lưu lượng từ người dùng bên ngoài.
   * Inbound Rules: Mở cổng HTTP (80) và HTTPS (443) từ nguồn `0.0.0.0/0`.
   * Outbound Rules: Mặc định mở toàn bộ lưu lượng ra ngoài.
2. **Tầng dịch vụ ứng dụng (ecs-tasks-sg):**
   * Bảo vệ các container ECS Fargate hoạt động trong Private Subnet, chặn đứng mọi kết nối trực tiếp từ Internet.
   * Inbound Rules: Mở cổng TCP 3000 (Gateway Service), cổng TCP 3001 (Worker Service) và cổng TCP 3002 (Order Service) với nguồn duy nhất là `alb-sg`.
   * Outbound Rules: Cho phép toàn bộ traffic ra ngoài qua NAT Gateway để kéo image hoặc gọi API phụ trợ.
3. **Tầng cơ sở dữ liệu (rds-sg):**
   * Đặt trong nhóm DB Subnet Group cách ly an toàn nhất.
   * Inbound Rules: Mở cổng MySQL TCP 3306, giới hạn nguồn truy cập duy nhất xuất phát từ `ecs-tasks-sg`.
   * Outbound Rules: Giữ cấu hình mặc định.

---

### 4. Bài toán chi phí NAT Gateway: Môi trường Thực tập vs. Doanh nghiệp

NAT Gateway là dịch vụ được quản lý toàn diện giúp phiên dịch địa chỉ mạng ra bên ngoài, nhưng chi phí duy trì của nó thường là nguyên nhân hàng đầu gây phát sinh chi phí ngoài ý muốn trên tài khoản học tập.

#### Cơ chế tính phí dịch vụ của NAT Gateway
* **Phí vận hành theo giờ:** Khoảng `$0.045/giờ` trên mỗi cổng NAT (tương đương khoảng `$32.40/tháng`), tính phí liên tục theo thời gian khởi tạo ngay cả khi không phát sinh lưu lượng.
* **Phí xử lý dữ liệu:** Tính thêm khoảng `$0.045/GB` đối với toàn bộ dữ liệu đi qua NAT Gateway.
* **Phí Elastic IP không sử dụng:** Địa chỉ IP tĩnh (Elastic IP) khi cấp phát bắt buộc phải gắn với NAT Gateway đang chạy. Nếu xóa NAT Gateway mà quên giải phóng (release) Elastic IP, hệ thống sẽ tính phí phạt tài nguyên nhàn rỗi.

#### So sánh chiến lược triển khai giữa 2 môi trường:
* **Môi trường Sản xuất của Doanh nghiệp (Full High-Availability):** Triển khai **2 NAT Gateways** độc lập trên cả 2 Public Subnets (tùy chọn *1 per AZ*). Nếu một Availability Zone gặp sự cố gián đoạn kết nối, các tác vụ ở AZ còn lại vẫn duy trì đường truyền mạng ra Internet bình thường.
* **Môi trường Đồ án & Thực tập (Cost-Optimized):** Chỉ triển khai **1 NAT Gateway duy nhất** tại `Public-Subnet-1` (tùy chọn *In 1 AZ*). Cả 2 Private Subnets đều được định tuyến dùng chung một cổng NAT này. Khi kết thúc ca làm việc hoặc chạy nghiệm thu, tiến hành xóa ngay NAT Gateway và giải phóng Elastic IP để bảo toàn ngân sách.

---

### 5. Hướng dẫn thiết lập và quy trình dọn dẹp an toàn

#### Triển khai nhanh qua VPC Wizard ("VPC and more")
1. Truy cập dịch vụ **VPC** trên AWS Console > Chọn **Create VPC** > Chọn chế độ **VPC and more**.
2. Điền thông tin cơ bản: Đặt Name tag là `project-vpc`, dải CIDR IPv4 là `10.0.0.0/16`.
3. Cấu hình số lượng Subnet: Chọn **2 Availability Zones**, **2 Public subnets**, và **2 Private subnets**.
4. Cấu hình định tuyến: Tại mục `NAT gateways`, chọn **In 1 AZ**; tại mục `VPC Endpoints`, chọn **None**.
5. Đảm bảo tích chọn hai mục **Enable DNS hostnames** và **Enable DNS resolution** để hỗ trợ phân giải tên miền nội bộ cho container.
6. Bấm **Create VPC** để hoàn tất khởi tạo tự động toàn bộ hạ tầng mạng.

#### Quy trình dọn dẹp sạch tài nguyên (Tránh lỗi phụ thuộc)
Để tránh lỗi không thể xóa địa chỉ IP hoặc cổng mạng do còn ràng buộc (`Cannot be released with association IDs`), cần tiến hành hủy tài nguyên theo đúng trình tự ngược lại:
1. **Xóa NAT Gateway:** Vào mục `NAT gateways` > Chọn `project-nat-...` > Chọn **Actions** > Bấm **Delete NAT gateway** và chờ chuyển hẳn sang trạng thái *Deleted*.
2. **Giải phóng Elastic IP:** Vào mục `Elastic IPs` > Tích chọn địa chỉ EIP từng gắn với NAT Gateway > Chọn **Actions** > Bấm **Release Elastic IP addresses**.
3. **Xóa VPC:** Vào mục `Your VPCs` > Tích chọn `project-vpc` > Chọn **Actions** > Bấm **Delete VPC** (toàn bộ Subnets, Route Tables và Internet Gateway đi kèm sẽ được tự động xóa an toàn).