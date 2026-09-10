---
title : "Tạo Amazon ECS Cluster với Fargate"
date : 2026-08-30
weight : 4
chapter : false
pre : " <b> 5.6.4. </b> "
---

## 1. Mở Amazon ECS

Đăng nhập vào **AWS Management Console**.

Tìm kiếm:

```text
Elastic Container Service
```

Chọn:

```text
Elastic Container Service (ECS)
```

Đảm bảo AWS Region đang được chọn là:

```text
ap-southeast-1
```

Trong menu bên trái, chọn:

```text
Clusters
```

Sau đó chọn:

```text
Create cluster
```

---

## 2. Cấu hình ECS Cluster

Tại trang **Create cluster**, cấu hình Cluster như sau:

| Thuộc tính | Giá trị |
|---|---|
| Cluster name | `project-ecs-cluster` |
| Infrastructure | AWS Fargate |
| Container Insights | Có thể bật hoặc tắt |
| Region | `ap-southeast-1` |

Đặt Cluster name:

```text
project-ecs-cluster
```

AWS Fargate được sử dụng làm nền tảng chạy container. Với Fargate, không cần tự quản lý hoặc duy trì EC2 instances cho ECS Cluster.

---

## 3. Cấu hình AWS Fargate

Trong phần **Infrastructure**, chọn:

```text
AWS Fargate (serverless)
```

Fargate cho phép ECS chạy các container mà không cần provision hoặc quản lý EC2 instances.

Kiến trúc triển khai của hệ thống sẽ có dạng:

```text
Amazon ECS Cluster
        │
        └── AWS Fargate
                │
                ├── Gateway Task
                ├── Worker Task
                └── Order Task
```

Các Task Definition tương ứng sẽ được tạo ở bước **5.6.5 Tạo ECS Task Definitions**.

---

## 4. Tạo ECS Cluster

Sau khi kiểm tra các thông tin:

```text
Cluster name: project-ecs-cluster
Infrastructure: AWS Fargate
```

Chọn:

```text
Create
```

AWS ECS sẽ tạo Cluster.

Chờ cho đến khi quá trình tạo hoàn tất.

![Create Secret](/images/5-Workshop/5.6-ECR-and-ECS/clu1.png)

---

## 5. Kiểm tra ECS Cluster

Sau khi Cluster được tạo, truy cập:

```text
Amazon ECS
→ Clusters
→ project-ecs-cluster
```

Kiểm tra trạng thái Cluster.

Cluster phải có trạng thái:

```text
Active
```

Tại thời điểm này, Cluster có thể chưa có Service hoặc Running Tasks. Đây là trạng thái bình thường vì Task Definitions và ECS Services sẽ được tạo ở các bước tiếp theo.

---

## 6. Kiểm tra ECS Cluster bằng AWS CLI

Có thể sử dụng AWS CLI để kiểm tra Cluster:

```bash
aws ecs describe-clusters \
  --clusters project-ecs-cluster \
  --region ap-southeast-1
```

Kết quả trả về cần chứa thông tin Cluster:

```text
project-ecs-cluster
```

và trạng thái:

```text
ACTIVE
```

Có thể lấy riêng trạng thái Cluster bằng:

```bash
aws ecs describe-clusters \
  --clusters project-ecs-cluster \
  --region ap-southeast-1 \
  --query "clusters[0].status" \
  --output text
```

Kết quả mong đợi:

```text
ACTIVE
```

---

## 7. Kiểm tra thông tin Cluster

Có thể kiểm tra danh sách ECS Cluster bằng:

```bash
aws ecs list-clusters \
  --region ap-southeast-1
```

Cluster ARN có dạng:

```text
arn:aws:ecs:ap-southeast-1:<AWS_ACCOUNT_ID>:cluster/project-ecs-cluster
```

Lưu lại Cluster ARN nếu cần sử dụng trong các bước cấu hình ECS tiếp theo.

---

## 8. Kết quả mong đợi

Sau khi hoàn thành phần này:

- Amazon ECS Cluster `project-ecs-cluster` được tạo thành công.
- Cluster được triển khai tại Region `ap-southeast-1`.
- AWS Fargate được sử dụng làm nền tảng chạy container.
- Không cần tạo hoặc quản lý EC2 instances cho ECS Cluster.
- Cluster có trạng thái **Active**.
- ECS Cluster đã sẵn sàng để triển khai các Task Definition cho Gateway, Worker và Order.
- Các ECS Task Definitions sẽ được cấu hình trong phần **5.6.5 Tạo ECS Task Definitions**.