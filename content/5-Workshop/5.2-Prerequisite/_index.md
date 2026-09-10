---
title : "Preparation Requirements"
date : 2026-08-30
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---

### Objective

Ensure that readers have all the necessary accounts, development tools, and source code before starting the deployment of the **Automated CI/CD and Auto Scaling Web Microservices System on AWS**.

---

## 1. Required Accounts and Tools

This workshop uses **AWS Management Console (Web UI)** to create and manage AWS resources, combined with **GitHub and GitHub Actions** to implement automated CI/CD.

Prepare the following accounts and software:

- **AWS Account**: Used to create and manage AWS resources.
- **GitHub Account**: Used to store the source code and implement CI/CD.
- **Git**: Used to manage and download the project source code.
- **Docker Desktop**: Used to build and test Docker Images.
- **Node.js (v18+) or Python**: Depending on the technology used by the microservices.
- **Visual Studio Code (or another IDE)**: Used to edit and manage the source code.

---

## 2. Preparation Steps

**Log in to AWS Console:** Log in to the AWS Management Console and make sure the selected Region is **ap-southeast-1 (Singapore)**.

**Checkpoint:** Confirm that the current Region is **ap-southeast-1** before creating AWS resources.

**Check GitHub Account:** Make sure you have access to the repository containing the microservices source code and can fork, clone, or push the source code.

**Checkpoint:** The GitHub repository is working properly and ready for the CI/CD deployment process.

**Check Local Development Tools:** Make sure Git, Docker, and the runtime environment required by the source code are installed successfully.

```bash
node --version
npm --version
git --version
docker --version
```
**Checkpoint:** All commands return valid version information.

**Download the Project Source Code:** Clone the microservices source code from GitHub and open the project using Visual Studio Code.

**Checkpoint:** The source code is successfully downloaded and ready for the Dockerization and AWS deployment process.

---

## 3. Expected Results

- Successfully log in to the AWS Management Console.
- Confirm that the selected Region is **ap-southeast-1 (Singapore)**.
- Have a GitHub account and repository ready for use.
- Prepare all required development tools.
- Successfully download the microservices source code.
- Complete all preparation requirements before proceeding to the system deployment steps.