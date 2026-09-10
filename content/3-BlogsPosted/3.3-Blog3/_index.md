---
title: "Blog 3: Automating Zero-Downtime CI/CD Continuous Delivery for ECS Fargate Using GitHub Actions"
date: 2026-08-26
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

In modern cloud engineering, maintaining an automated, resilient, and non-disruptive continuous integration and continuous delivery (CI/CD) pipeline is central to DevOps excellence. When deploying containerized microservices on Amazon ECS Fargate, engineering teams face a fundamental operational challenge: how to package and release changes for isolated services independently on every Git commit without impacting neighboring components or causing connection drops for active users (Zero-Downtime)?

This article details the end-to-end implementation of an automated CI/CD pipeline using GitHub Actions, seamless Task Rolling Updates on Amazon ECS Fargate, secure credential injection via AWS Secrets Manager, and real-time observability powered by Amazon CloudWatch and Amazon SNS.

---

### 1. Architectural Motivation: Leveraging GitHub Actions Over Traditional Pipelines

When provisioning infrastructure in sandbox accounts or new AWS environments, relying on AWS CodePipeline and AWS CodeBuild often encounters specific constraints:
* Build execution service quota ceilings (such as `AccountLimitExceededException`).
* Ongoing idle pipeline fees and complex external source repository integration workflows.

Migrating to GitHub Actions provides distinct architectural advantages:
* Utilizes hosted Ubuntu Runners that execute build jobs in parallel without incurring AWS compute charges.
* Implements Git Path Filtering: Pipelines only trigger builds and deployments for the specific microservice whose source directory has been modified, substantially cutting build durations.

---

### 2. IAM Security Hardening and GitHub Secrets Configuration

To grant the GitHub Actions Runner programmatic access to AWS services without exposing sensitive credentials, the Principle of Least Privilege is enforced:

#### Provisioning the Dedicated IAM User
Create a dedicated IAM User scoped strictly for automation tasks, attaching two managed policies:
1. `AmazonEC2ContainerRegistryPowerUser`: Grants privileges to authenticate, retrieve tokens, and push container images to Amazon ECR.
2. `AmazonECS_FullAccess`: Authorizes service updates (`update-service`) and deployment lifecycle inspections on Amazon ECS.

Generate programmatic CLI credentials (an Access Key ID and a Secret Access Key) for this user.

#### Encrypted Credential Management in GitHub Secrets
Navigate to the GitHub repository > `Settings` > `Secrets and variables` > `Actions` and configure two encrypted repository secrets:
* `AWS_ACCESS_KEY_ID`: Contains the IAM programmatic Access Key ID.
* `AWS_SECRET_ACCESS_KEY`: Contains the corresponding IAM Secret Access Key.

---

### 3. Independent GitHub Actions Workflows for Microservices

The application is structured as a Monorepo containing three segregated directories (`gateway/`, `worker/`, `order/`). Three distinct YAML workflow definitions are established under `.github/workflows/`.

#### Workflow Implementation for Gateway Service (`.github/workflows/deploy-gateway.yml`):

```yaml
name: Deploy Gateway to Amazon ECS

on:
  push:
    branches: [ "main" ]
    paths:
      - 'gateway/**'

env:
  AWS_REGION: ap-southeast-1
  ECR_REPOSITORY: gateway-repo
  ECS_SERVICE: gateway-service
  ECS_CLUSTER: project-ecs-cluster

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build, tag, and push image to Amazon ECR
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG -t $ECR_REGISTRY/$ECR_REPOSITORY:latest -f gateway/Dockerfile gateway/
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest

      - name: Deploy to Amazon ECS (Rolling Update)
        run: |
          aws ecs update-service --cluster ${{ env.ECS_CLUSTER }} --service${{ env.ECS_SERVICE }} --force-new-deployment
