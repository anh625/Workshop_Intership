---
title : "Push Source Code to GitHub"
date : 2026-08-30
weight : 7
chapter : false
pre : " <b> 5.3.7. </b> "
---

## 1. Check the Git Repository Status

From the project root directory, check the Git status:

```powershell
git status
```

If the project has not been initialized as a Git Repository, run:

```powershell
git init
```

Check again:

```powershell
git status
```

---

## 2. Create a GitHub Repository

Create a new GitHub Repository to store the project source code.

For example, use:

```text
aws-microservices-project
```

The Repository can be **Public** or **Private**, depending on the project requirements.

After creating the Repository, no additional source code needs to be created on GitHub because the source code will be pushed from the local machine.

---

## 3. Check the Git Remote

Check the current remote:

```powershell
git remote -v
```

If the project is connected to an old Repository, remove the existing remote:

```powershell
git remote remove origin
```

Check again:

```powershell
git remote -v
```

---

## 4. Connect to the Personal GitHub Repository

Add the new GitHub Repository as the `origin` remote:

```powershell
git remote add origin https://github.com/<YOUR_USERNAME>/aws-microservices-project.git
```

Verify:

```powershell
git remote -v
```

The configured GitHub Repository should be displayed.

> Replace `<YOUR_USERNAME>` with your GitHub username.

---

## 5. Check the Source Code Before Committing

Check the list of files:

```powershell
git status
```

The project should contain the main components:

```text
aws-microservices-project/
├── gateway/
│   ├── Dockerfile
│   ├── buildspec.yml
│   ├── package.json
│   └── src/
│       └── index.js
├── worker/
│   ├── Dockerfile
│   ├── buildspec.yml
│   ├── package.json
│   └── src/
│       └── index.js
├── order/
│   ├── Dockerfile
│   ├── buildspec.yml
│   ├── package.json
│   └── src/
│       └── index.js
└── README.md
```

Do not commit sensitive information such as:

- Database passwords.
- AWS Access Keys.
- AWS Secret Access Keys.
- Other credentials or secrets.

---

## 6. Add the Source Code

Add all source code to the Git Staging Area:

```powershell
git add .
```

Check again:

```powershell
git status
```

The files to be committed should appear under **Changes to be committed**.

---

## 7. Create a Commit

Create the first commit:

```powershell
git commit -m "Prepare microservices source code and Docker configuration"
```

Check the commit history:

```powershell
git log --oneline
```

The new commit should appear in the Git history.

---

## 8. Set the Main Branch to main

Rename the current branch to `main`:

```powershell
git branch -M main
```

Verify:

```powershell
git branch
```

Expected output:

```text
* main
```

---

## 9. Push the Source Code to GitHub

Push the `main` branch:

```powershell
git push -u origin main
```

If GitHub requests authentication, complete the authentication process using a method supported by GitHub.

After a successful push, the terminal should display a message similar to:

```text
branch 'main' set up to track 'origin/main'.
```

---

## 10. Verify the GitHub Repository

Open the newly created GitHub Repository and verify the source code.

The Repository should contain:

```text
gateway/
worker/
order/
README.md
```

Check each service to ensure that the following files have been pushed:

- `Dockerfile`
- `buildspec.yml`
- `package.json`
- `src/index.js`

In particular:

- Worker must contain the `mysql2` dependency.
- Order must contain the `mysql2` dependency.
- Gateway uses the `/api/auth` endpoint.
- Worker uses the `/api/products` endpoint.
- Order uses the `/api/orders` endpoint.

---

## 11. Verify the Commit on GitHub

Verify that the commit is available on the `main` branch.

Check using Git:

```powershell
git log --oneline --decorate -5
```

Check the remote:

```powershell
git remote -v
```

Check branch tracking:

```powershell
git branch -vv
```

The `main` branch should track `origin/main`.

---

## 12. Subsequent Updates

After modifying the source code, use the following workflow:

```powershell
git status
git add .
git commit -m "Update microservices source code"
git push
```

This workflow will be used throughout the project whenever the source code is updated.

Changes related to:

- Dockerfiles.
- `package.json`.
- `index.js`.
- `buildspec.yml`.
- GitHub Actions.
- CI/CD configuration.

should be committed and pushed to the Repository so that the deployment and CI/CD processes always use the latest source code.

---

## 13. Expected Results

After completing this section:

- The local Git Repository is connected to the personal GitHub Repository.
- The main branch is `main`.
- Gateway, Worker, and Order source code has been committed.
- Dockerfiles for all three services are stored on GitHub.
- `buildspec.yml` files for all three services are stored on GitHub.
- The latest `index.js` source code has been successfully pushed.
- `worker/package.json` and `order/package.json` contain the `mysql2` dependency.
- The GitHub Repository is ready to be used as the source for the subsequent AWS deployment and CI/CD steps.