---
title: "Blog 2: Triển khai kiến trúc Web Microservices chịu tải cao với Amazon ECS Fargate và ALB"
date: 2026-08-25
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

Khi ứng dụng web phát triển vượt qua giới hạn của mô hình khối nguyên bản (Monolithic), việc chuyển dịch sang kiến trúc Microservices trở thành lựa chọn tất yếu để cô lập sự cố, rút ngắn chu kỳ phát hành và mở rộng linh hoạt theo từng tính năng. Tuy nhiên, việc tự vận hành cụm máy chủ ảo EC2 cho từng container thường phát sinh gánh nặng bảo trì hệ điều hành, vá lỗi bảo mật và lãng phí tài nguyên khi ứng dụng ở trạng thái nhàn rỗi.

Bài viết này chia sẻ giải pháp triển khai hệ thống 3 Microservices độc lập theo mô hình Serverless Containers với Amazon Elastic Container Service (Amazon ECS Fargate), kết hợp Application Load Balancer (ALB) điều phối lưu lượng theo đường dẫn và cơ chế tự động co giãn (Auto Scaling) theo tải thực tế.

---

### 1. Phân tách kiến trúc 3 Microservices độc lập

Hệ thống được tổ chức theo cấu trúc đa dịch vụ (Monorepo), phân tách rõ ràng trách nhiệm nghiệp vụ và giao tiếp qua mạng nội bộ:

* **Gateway Service (Cổng tiếp nhận / Xác thực):** Lắng nghe cổng nội bộ TCP 3000. Đóng vai trò làm điểm tiếp nhận đầu vào cho người dùng, xử lý xác thực danh tính, điều hướng yêu cầu và cung cấp endpoint kiểm tra trạng thái tại `/api/auth/health`.
* **Worker Service (Nghiệp vụ sản phẩm):** Lắng nghe cổng nội bộ TCP 3001. Thực thi logic xử lý dữ liệu danh mục sản phẩm, kết nối trực tiếp đến cơ sở dữ liệu MySQL và cung cấp endpoint kiểm tra trạng thái tại `/api/products/health`.
* **Order Service (Quản lý đơn hàng & giao dịch):** Lắng nghe cổng nội bộ TCP 3002. Quản lý trạng thái giỏ hàng, nạp thông tin giao dịch vào cơ sở dữ liệu và cung cấp endpoint kiểm tra trạng thái tại `/api/orders/health`.

---

### 2. Đóng gói Container tối ưu và lưu trữ trên Amazon ECR

Để tối ưu hóa thời gian tải container trên AWS Fargate và giảm thiểu diện tích bề mặt tấn công, từng dịch vụ được đóng gói bằng Dockerfile chuẩn hóa:

* **Sử dụng Base Image tinh gọn:** Áp dụng `node:22-slim` hoặc `node:18-alpine` giúp giảm dung lượng image từ gần 1GB xuống dưới 150MB, giúp quá trình pull image diễn ra nhanh chóng.
* **Tách biệt phụ thuộc môi trường chạy:** Sử dụng tùy chọn `npm install --production` nhằm loại bỏ toàn bộ các gói công cụ kiểm thử hoặc phát triển cục bộ không cần thiết.
* **Lưu trữ tập trung trên Amazon ECR:** Khởi tạo 3 kho chứa riêng biệt (`gateway-repo`, `worker-repo`, `order-repo`) ở chế độ Private. Mỗi bản build khi đẩy lên đều được gắn đồng thời nhãn định danh Git Commit SHA để theo dõi phiên bản và nhãn `latest` phục vụ kiểm thử.

---

### 3. Cấu hình Cụm Amazon ECS Fargate và Phân quyền IAM

Khác với mô hình chạy trên máy chủ ảo EC2 truyền thống, AWS Fargate vận hành container ở chế độ Serverless hoàn toàn: người quản trị không cần quan tâm đến dung lượng máy chủ cơ sở, phân vùng ổ đĩa hay bản vá nhân Linux.

#### Định nghĩa quyền hạn IAM (Least Privilege)
Mỗi Task Fargate được phân bổ một IAM Execution Role chuyên biệt (`ecsTaskExecutionRole-custom`):
* Gắn quyền chuẩn `AmazonECSTaskExecutionRolePolicy` để container kéo được image từ ECR và truyền log hoạt động về CloudWatch.
* Bổ sung chính sách nội tuyến (Inline Policy) cho phép quyền truy cập `secretsmanager:GetSecretValue`. Cơ chế này cho phép container tự động lấy mật khẩu cơ sở dữ liệu từ AWS Secrets Manager thông qua thuộc tính `ValueFrom` lúc khởi động mà tuyệt đối không lưu mật khẩu cứng vào mã nguồn.

#### Khởi tạo Task Definitions
Cả 3 dịch vụ được khai báo với cấu hình tiết kiệm tài nguyên: 0.25 vCPU và 0.5 GB RAM cho mỗi task, kích hoạt `awslogs` driver để thu thập toàn bộ log tiêu chuẩn về Amazon CloudWatch Logs.

---

### 4. Điều phối lưu lượng thông minh với ALB Path-based Routing

Để người dùng bên ngoài chỉ cần tương tác qua một địa chỉ domain duy nhất mà vẫn truy cập chính xác vào từng dịch vụ ngầm, Application Load Balancer được thiết lập cơ chế định tuyến thông minh:

#### Yêu cầu kỹ thuật với Fargate: Chế độ Target Type IP
Container chạy trên nền tảng AWS Fargate sử dụng trình điều khiển mạng `awsvpc`, nghĩa là mỗi task được cấp phát trực tiếp một địa chỉ IP riêng biệt trong dải Private Subnet. Do đó, các Target Groups gắn với ECS Fargate bắt buộc phải thiết lập Target Type là **IP addresses** (không chọn Instances).

#### Bảng cấu hình định tuyến và kiểm tra sức khỏe của ALB:

| Dịch vụ Container | Target Group | Cổng nội bộ | Đường dẫn Health Check | Quy tắc định tuyến ALB (Listener Rules) |
| :--- | :--- | :--- | :--- | :--- |
| **Gateway Service** | `tg-gateway` | TCP 3000 | `/api/auth/health` | Tiếp nhận mặc định (Default Rule) và đường dẫn `/api/auth*` |
| **Worker Service** | `tg-worker` | TCP 3001 | `/api/products/health` | Rẽ nhánh theo điều kiện Path `/api/products*` (Ưu tiên 10) |
| **Order Service** | `tg-order` | TCP 3002 | `/api/orders/health` | Rẽ nhánh theo điều kiện Path `/api/orders*` (Ưu tiên 20) |

Cả 3 dịch vụ trên đều sử dụng chung một Listener duy nhất tại cổng công khai 80 (HTTP) hoặc 443 (HTTPS) của ALB. Khi một yêu cầu gửi đến, ALB sẽ giải mã đường dẫn URL và tự động đẩy gói tin về đúng Target Group tương ứng mà không làm lộ các cổng nội bộ 3000, 3001 hay 3002 ra ngoài Internet.

---

### 5. Khả năng tự phục hồi và Co giãn tự động (ECS Auto Scaling)

Tính linh hoạt của hệ thống được bảo đảm bằng cơ chế kiểm tra sức khỏe chủ động và tự động điều chỉnh số lượng bản sao theo tải:

* **Cơ chế tự phục hồi (Self-Healing):** ALB liên tục gửi tín hiệu HTTP tới các endpoint kiểm tra sức khỏe của container sau mỗi chu kỳ cố định. Nếu một container bị lỗi ứng dụng hoặc ngừng phản hồi, ALB lập tức loại bỏ địa chỉ IP đó khỏi danh sách chuyển tiếp lưu lượng, đồng thời ECS Service tự động khởi tạo một Task mới trong Private Subnet để thay thế.
* **Chính sách co giãn Target Tracking:** Mỗi ECS Service được cấu hình chính sách co giãn bám sát ngưỡng CPU (`ECSServiceAverageCPUUtilization` đặt ở mức 50% đến 60%):
  * Giới hạn vận hành: Số lượng task tối thiểu là 1, số lượng mong muốn thông thường là 1 đến 2, và số lượng tối đa cho phép mở rộng là 5 tasks.
  * Thời gian làm nguội (Cooldown): Thiết lập thời gian chờ Scale-out và Scale-in là 60 giây. Khoảng thời gian này giúp hệ thống chờ container mới khởi động xong trước khi tính toán tiếp, ngăn chặn hiện tượng tăng giảm số lượng task liên tục (flapping) khi lưu lượng có biến động tức thời.

---

### 6. Nghiệm thu hoạt động và kiểm tra tải

Sau khi triển khai toàn diện, hệ thống được xác thực qua các bước nghiệm thu chuẩn:
1. **Kiểm tra trạng thái Target Groups:** Trên giao diện EC2 Console, cả 3 Target Groups đều phải chuyển sang trạng thái xanh `Healthy (1/1)`.
2. **Kiểm tra phản hồi qua ALB:** Thực hiện gửi request qua DNS của ALB đến từng endpoint `/api/auth/health`, `/api/products/health`, và `/api/orders/health`; toàn bộ đều trả về mã trạng thái HTTP 200 OK cùng dữ liệu JSON tương ứng.
3. **Kiểm thử tải (Stress Test):** Sử dụng công cụ Apache Bench gửi đồng thời 10,000 yêu cầu để đẩy mức sử dụng CPU của dịch vụ vượt ngưỡng 50%. Hệ thống ghi nhận biểu đồ tăng trưởng tải trên CloudWatch và ECS Service kích hoạt cơ chế mở rộng, tự động tăng số lượng task từ 1 lên 3 task để phục vụ lưu lượng mà không gây gián đoạn kết nối của người dùng.