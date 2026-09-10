---
title : "Project Structure"
date : 2026-08-30
weight : 2
chapter : false
pre : " <b> 5.3.2. </b> "
---

## 1. Create the Project Directory Structure

Create the root directory for the project:

```text
aws-microservices-project/
```

Inside the project directory, create three directories for the three microservices:

```text
aws-microservices-project/
├── gateway/
├── worker/
├── order/
└── README.md
```

---

## 2. Gateway Service Structure

The **Gateway** service uses port **3000** and the following Health Check Endpoint:

```text
/api/auth/health
```

Directory structure:

```text
gateway/
├── Dockerfile
├── buildspec.yml
├── package.json
└── src/
    └── index.js
```

---

## 3. Worker Service Structure

The **Worker** service uses port **3001** and the following Health Check Endpoint:

```text
/api/products/health
```

Directory structure:

```text
worker/
├── Dockerfile
├── buildspec.yml
├── package.json
└── src/
    └── index.js
```

---

## 4. Order Service Structure

The **Order** service uses port **3002** and the following Health Check Endpoint:

```text
/api/orders/health
```

Directory structure:

```text
order/
├── Dockerfile
├── buildspec.yml
├── package.json
└── src/
    └── index.js
```

---

## 5. Complete Project Structure

After creating all required directories and files, the project structure should be:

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

---

## 6. Expected Results

After completing this section, you should have:

- A project directory organized according to the microservices architecture.
- Three separate services: **Gateway**, **Worker**, and **Order**.
- A separate `src` directory for each service.
- A separate `Dockerfile` and `buildspec.yml` for each service.
- A `package.json` and `src/index.js` for each service.
- The port and Health Check Endpoint defined for each service.
- A project structure ready for the detailed source code preparation steps.