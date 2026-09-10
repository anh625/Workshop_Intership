---
title : "Configure IAM and GitHub Secrets for CI/CD"
date : 2026-09-01
weight : 1
chapter : false
pre : " <b> 5.9.1. </b> "
---

## 1. Create an IAM User for GitHub Actions

GitHub Actions requires access to AWS to perform operations such as:

- Log in to Amazon ECR.
- Push Docker Images to ECR.
- Access Amazon ECS.
- Trigger ECS Service deployments.
- Perform Rolling Updates for ECS Services.

Navigate to:

**AWS Console → IAM → Users → Create users**

Set the User name to:

```text
github-actions-user
```

Select **Provide user access to the AWS Management Console - Optional** as `No` if the User is only intended to be used by GitHub Actions.

Continue creating the User.

---

## 2. Configure Permissions for the IAM User

After creating the User, open:

**IAM → Users → `github-actions-user` → Permissions**

Select:

**Add permissions → Add permissions**

Choose **Attach policies directly**.

For this project, use the following policies:

```text
AmazonEC2ContainerRegistryPowerUser
AmazonECS_FullAccess
```

These policies provide the following permissions:

- `AmazonEC2ContainerRegistryPowerUser` allows GitHub Actions to perform the required operations on Amazon ECR.
- `AmazonECS_FullAccess` allows GitHub Actions to perform ECS deployment and service update operations.

Then select:

**Add permissions**

---

## 3. Create an Access Key for GitHub Actions

Navigate to:

**IAM → Users → `github-actions-user` → Security credentials**

In the **Access keys** section, select:

**Create access key**

Choose the use case for an application running outside AWS or for the AWS CLI.

Continue creating the Access Key.

AWS will provide:

```text
Access key ID
Secret access key
```

Example:

```text
AWS_ACCESS_KEY_ID=AKIAxxxxxxxxxxxxxxxx
AWS_SECRET_ACCESS_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

> **Note:** Never commit the Access Key ID or Secret Access Key to the GitHub Repository.

The Secret Access Key is displayed in full only when the Access Key is created. Store it securely.

---

## 4. Verify the IAM User Using AWS CLI

On the local computer, check whether AWS CLI is installed:

```powershell
aws --version
```

Configure the AWS credentials:

```powershell
aws configure
```

Enter:

```text
AWS Access Key ID: <ACCESS_KEY_ID>
AWS Secret Access Key: <SECRET_ACCESS_KEY>
Default region name: ap-southeast-1
Default output format: json
```

Verify the AWS account identity:

```powershell
aws sts get-caller-identity
```

If the configuration is successful, AWS CLI will return information similar to:

```json
{
    "UserId": "AIDAXXXXXXXXXXXXXXXX",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/github-actions-user"
}
```

This confirms that the Access Key can successfully authenticate with AWS.

---

## 5. Add AWS Credentials to GitHub Secrets

Open the GitHub Repository for the project.

Navigate to:

**Settings → Secrets and variables → Actions**

Select:

**New repository secret**

Create the first Secret:

```text
Name:
AWS_ACCESS_KEY_ID
```

Value:

```text
<ACCESS_KEY_ID>
```

Select **Add secret**.

Then create the second Secret:

```text
Name:
AWS_SECRET_ACCESS_KEY
```

Value:

```text
<SECRET_ACCESS_KEY>
```

Select **Add secret**.

After completing the configuration, the GitHub Repository will contain:

```text
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
```

GitHub Actions will use these Secrets to authenticate with AWS.

---

## 6. Use GitHub Secrets in the Workflow

In the GitHub Actions Workflow, do not directly write Access Keys into the YAML file.

Use:

```yaml
- name: Configure AWS credentials
  uses: aws-actions/configure-aws-credentials@v4
  with:
    aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    aws-region: ap-southeast-1
```

GitHub retrieves the values from the Repository Secrets when the Workflow is executed.

The credentials are therefore not stored directly in the source code.

---

## 7. Verify GitHub Secrets

Navigate to:

**GitHub Repository → Settings → Secrets and variables → Actions**

Check the list of Repository Secrets.

The following Secrets should be available:

```text
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
```

GitHub displays the Secret names but does not display their actual values.

---

## 8. Verify ECR and ECS Access

After configuring the IAM User, verify access to Amazon ECR:

```powershell
aws ecr describe-repositories `
  --region ap-southeast-1
```

Verify access to the ECS Cluster:

```powershell
aws ecs describe-clusters `
  --clusters project-ecs-cluster `
  --region ap-southeast-1
```

If both commands return the corresponding AWS resource information, the IAM User has the required access to Amazon ECR and Amazon ECS.

---

## 9. CI/CD Authentication Flow

After completing the configuration, the authentication process follows this flow:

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

GitHub Actions uses the credentials stored in GitHub Secrets to perform operations such as building Docker Images, pushing Images to ECR, and deploying ECS Services.

> **Security Note:** The IAM User + Access Key approach is suitable for the scope of this project. For production environments, **GitHub Actions OIDC + IAM Role** should be preferred over long-lived Access Keys, together with the **Least Privilege** principle.

---

## Expected Results

After completing the configuration:

- The IAM User `github-actions-user` is created.
- The IAM User has access to Amazon ECR.
- The IAM User has the required permissions to perform operations on Amazon ECS.
- An Access Key is created for GitHub Actions to authenticate with AWS.
- AWS CLI can successfully authenticate using the IAM User.
- The GitHub Repository contains two Secrets:
  - `AWS_ACCESS_KEY_ID`
  - `AWS_SECRET_ACCESS_KEY`
- GitHub Actions can use the Secrets to configure AWS Credentials.
- No AWS credentials are hardcoded in the source code.
- GitHub Actions is ready for the next steps: **Build Docker Image → Push to ECR → Deploy to ECS**.