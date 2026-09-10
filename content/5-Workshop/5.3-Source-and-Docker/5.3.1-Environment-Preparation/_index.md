---
title : "Environment Preparation"
date : 2026-08-30
weight : 1
chapter : false
pre : " <b> 5.3.1. </b> "
---

## 1. Check the Required Tools

Before building and testing the Docker Containers, verify the development tools required for the project.

Open **PowerShell** and run the following commands.

### Check Git

```powershell
git --version
```

Git is used to manage the source code and synchronize the project with the GitHub Repository.

### Check Docker

```powershell
docker --version
```

Check the Docker Engine:

```powershell
docker ps
```

If Docker is working correctly, `docker ps` will display the currently running containers.

### Check Node.js

```powershell
node -v
```

Check npm:

```powershell
npm -v
```

Node.js and npm are used to develop the microservices and install their dependencies.

### Check cURL

```powershell
curl.exe --version
```

`curl` is used to send HTTP requests to the APIs and Health Check Endpoints during testing.

---

## 2. Install and Check Docker Desktop

Docker Desktop is used to build and run Docker Containers on the local machine.

If WSL is not already installed on Windows, install it using PowerShell with Administrator privileges:

```powershell
wsl --install
```

After installing WSL, install **Docker Desktop**.

Once Docker Desktop has been installed and started, verify the Docker Engine:

```powershell
docker ps
```

If the command executes successfully, the Docker environment is ready.

---

## 3. Check the Node.js Image

The microservices in this project use Node.js.

Pull the `node:22-slim` image:

```powershell
docker pull node:22-slim
```

Verify the image:

```powershell
docker images node
```

---

## 4. Check Node.js Inside a Docker Container

Start a temporary container using the `node:22-slim` image:

```powershell
docker run -it --rm --entrypoint sh node:22-slim
```

After entering the container shell, check the Node.js version:

```bash
node -v
```

Check npm:

```bash
npm -v
```

After completing the verification, exit the container:

```bash
exit
```

The `--rm` option automatically removes the container after it stops.

---

## 5. Verify the Complete Environment

After completing the steps above, the development environment should contain:

| Tool | Purpose |
|---|---|
| Git | Source code management |
| Docker Desktop | Build and run Docker Containers |
| WSL | Backend support for Docker on Windows |
| Node.js | Microservice development |
| npm | Node.js dependency management |
| cURL | HTTP API testing |
| `node:22-slim` | Base Image for Docker Containers |

---

## 6. Expected Results

After completing the environment preparation:

- Git is installed and available from PowerShell.
- The Docker Engine is working correctly.
- Docker Desktop is installed and running.
- Node.js and npm are available on the local machine.
- cURL can send HTTP requests.
- The `node:22-slim` Docker Image has been successfully downloaded.
- Node.js and npm work correctly inside a Docker Container.
- The environment is ready to build and test the three microservices: **Gateway**, **Worker**, and **Order**.