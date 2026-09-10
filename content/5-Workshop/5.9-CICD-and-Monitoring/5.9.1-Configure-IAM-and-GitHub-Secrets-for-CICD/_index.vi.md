---
title : "Cấu hình IAM và GitHub Secrets cho CI/CD"
date : 2026-09-01
weight : 1
chapter : false
pre : " <b> 5.9.1. </b> "
---

## 1. Tạo IAM User cho GitHub Actions

GitHub Actions cần quyền truy cập AWS để thực hiện các thao tác như:

- Đăng nhập Amazon ECR.
- Push Docker Image lên ECR.
- Truy cập Amazon ECS.
- Trigger ECS Service Deployment.
- Thực hiện Rolling Update cho các ECS Services.

Truy cập:

**AWS Console → IAM → Users → Create users**

Đặt tên User:

```text
github-actions-user
```

Chọn **Provide user access to the AWS Management Console - Optional** là `No` nếu User chỉ được sử dụng cho GitHub Actions.

Tiếp tục tạo User.

---

## 2. Cấu hình Permissions cho IAM User

Sau khi tạo User, mở:

**IAM → Users → `github-actions-user` → Permissions**

Chọn:

**Add permissions → Add permissions**

Chọn **Attach policies directly**.

Đối với phạm vi của project, sử dụng các policy:

```text
AmazonEC2ContainerRegistryPowerUser
AmazonECS_FullAccess
```

Trong đó:

- `AmazonEC2ContainerRegistryPowerUser` cho phép GitHub Actions thực hiện các thao tác cần thiết với Amazon ECR.
- `AmazonECS_FullAccess` cho phép GitHub Actions thực hiện các thao tác triển khai và cập nhật ECS Services.

Sau đó chọn:

**Add permissions**

![Create Secret](/images/5-Workshop/5.9-CICD-and-Monitoring/iam1.png)

---

## 3. Tạo Access Key cho GitHub Actions

Mở:

**IAM → Users → `github-actions-user` → Security credentials**

Tại phần **Access keys**, chọn:

**Create access key**

Chọn trường hợp sử dụng cho ứng dụng chạy bên ngoài AWS hoặc CLI.

Tiếp tục tạo Access Key.

AWS sẽ cung cấp:

```text
Access key ID
Secret access key
```

Ví dụ:

```text
AWS_ACCESS_KEY_ID=AKIAxxxxxxxxxxxxxxxx
AWS_SECRET_ACCESS_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

> **Lưu ý:** Không commit Access Key hoặc Secret Access Key vào GitHub Repository.

Secret Access Key chỉ được hiển thị đầy đủ khi tạo Access Key. Cần lưu trữ nó ở nơi an toàn.

---

## 4. Kiểm tra IAM User bằng AWS CLI

Trên máy tính local, kiểm tra AWS CLI:

```powershell
aws --version
```

Cấu hình credentials:

```powershell
aws configure
```

Nhập:

```text
AWS Access Key ID: <ACCESS_KEY_ID>
AWS Secret Access Key: <SECRET_ACCESS_KEY>
Default region name: ap-southeast-1
Default output format: json
```

Kiểm tra thông tin tài khoản:

```powershell
aws sts get-caller-identity
```

Nếu cấu hình thành công, AWS CLI sẽ trả về thông tin tương tự:

```json
{
    "UserId": "AIDAXXXXXXXXXXXXXXXX",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/github-actions-user"
}
```

Kết quả này xác nhận Access Key có thể xác thực thành công với AWS.

---

## 5. Thêm AWS Credentials vào GitHub Secrets

Truy cập GitHub Repository của project.

Chọn:

**Settings → Secrets and variables → Actions**

Chọn:

**New repository secret**

Tạo Secret thứ nhất:

```text
Name:
AWS_ACCESS_KEY_ID
```

Value:

```text
<ACCESS_KEY_ID>
```

Chọn **Add secret**.

Tiếp tục tạo Secret thứ hai:

```text
Name:
AWS_SECRET_ACCESS_KEY
```

Value:

```text
<SECRET_ACCESS_KEY>
```

Chọn **Add secret**.

Sau khi hoàn thành, GitHub Repository sẽ có:

```text
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
```

GitHub Actions sẽ sử dụng các Secret này để xác thực với AWS.

---

## 6. Sử dụng GitHub Secrets trong Workflow

Trong GitHub Actions Workflow, không ghi trực tiếp Access Key vào file YAML.

Sử dụng:

```yaml
- name: Configure AWS credentials
  uses: aws-actions/configure-aws-credentials@v4
  with:
    aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    aws-region: ap-southeast-1
```

GitHub sẽ lấy giá trị từ Repository Secrets khi Workflow được thực thi.

Credentials không được lưu trực tiếp trong source code.

---

## 7. Kiểm tra GitHub Secrets

Trong:

**GitHub Repository → Settings → Secrets and variables → Actions**

Kiểm tra danh sách Repository Secrets.

Cần có:

```text
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
```

GitHub chỉ hiển thị tên Secret và không hiển thị giá trị thực tế của Secret.

---

## 8. Kiểm tra quyền truy cập ECR và ECS

Sau khi IAM User được cấu hình, có thể kiểm tra quyền truy cập ECR:

```powershell
aws ecr describe-repositories `
  --region ap-southeast-1
```

Kiểm tra ECS Cluster:

```powershell
aws ecs describe-clusters `
  --clusters project-ecs-cluster `
  --region ap-southeast-1
```

Nếu các lệnh trả về thông tin tương ứng, IAM User đã có quyền truy cập cần thiết đối với ECR và ECS.

---

## 9. Luồng xác thực của CI/CD

Sau khi hoàn thành cấu hình, quá trình xác thực được thực hiện theo luồng:

```text
GitHub Actions
      ↓
GitHub Secrets
      ↓
AWS Access Key
      ↓
IAM User: github-actions-user
      ↓
Amazon ECR / Amazon ECS
```

GitHub Actions sử dụng credentials được lưu trong GitHub Secrets để thực hiện các thao tác build, push Docker Image và triển khai ECS.

> **Lưu ý bảo mật:** Cách sử dụng IAM User + Access Key phù hợp với phạm vi thực hành của project. Đối với môi trường production, nên sử dụng **GitHub Actions OIDC + IAM Role** thay cho long-lived Access Keys và áp dụng nguyên tắc **Least Privilege**.

---

## Kết quả mong đợi

Sau khi hoàn thành cấu hình:

- IAM User `github-actions-user` được tạo.
- IAM User có quyền truy cập Amazon ECR.
- IAM User có quyền thực hiện các thao tác cần thiết trên Amazon ECS.
- Access Key được tạo để GitHub Actions có thể xác thực với AWS.
- AWS CLI có thể xác thực thành công bằng IAM User.
- GitHub Repository có hai Secrets:
  - `AWS_ACCESS_KEY_ID`
  - `AWS_SECRET_ACCESS_KEY`
- GitHub Actions có thể sử dụng các Secrets để cấu hình AWS Credentials.
- Không có AWS credentials được hardcode trong source code.
- GitHub Actions sẵn sàng thực hiện các bước tiếp theo: **Build Docker Image → Push ECR → Deploy ECS**.