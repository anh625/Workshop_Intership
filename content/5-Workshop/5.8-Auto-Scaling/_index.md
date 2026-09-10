---
title : "Auto Scaling"
date : 2026-09-01
weight : 8
chapter : false
pre : " <b> 5.8. </b> "
---

### Objective

Configure ECS Service Auto Scaling so that the system can automatically adjust the number of ECS Tasks for the microservices based on the actual workload, ensuring service availability and the ability to handle increasing traffic.

---

## 1. Overview

In this step, **ECS Service Auto Scaling** is configured independently for the three ECS Services:

- `gateway-service`
- `worker-service`
- `order-service`

Auto Scaling allows the system to automatically increase the number of Tasks when the workload increases (**Scale-out**) and decrease the number of Tasks when the workload decreases (**Scale-in**).

The Task capacity is configured as follows:

| Configuration | Value |
|---|---:|
| Minimum Tasks | `1` |
| Desired Tasks | `2` |
| Maximum Tasks | `5` |

The system uses a **Target Tracking Scaling Policy** based on the average CPU utilization of each ECS Service.

Primary metric:

```text
ECSServiceAverageCPUUtilization
```

Target value:

```text
50%
```

In addition to CPU Utilization, **ALBRequestCountPerTarget** can be configured for services that receive a high volume of traffic.

---

## 2. Practical Implementation

Complete the following sections in order:

- **5.8.1 Configure ECS Service Auto Scaling**

---

## 3. Configuration Parameters

| Component | Value |
|---|---|
| ECS Services | `gateway-service`, `worker-service`, `order-service` |
| Minimum Tasks | `1` |
| Desired Tasks | `2` |
| Maximum Tasks | `5` |
| Scaling Policy | Target Tracking |
| CPU Metric | `ECSServiceAverageCPUUtilization` |
| CPU Target | `50%` |
| Scale-out Cooldown | `60 seconds` |
| Scale-in Cooldown | `60 seconds` |
| Optional Metric | `ALBRequestCountPerTarget` |

Auto Scaling is configured independently for each ECS Service.

---

## 4. Expected Results

After completing this step:

- `gateway-service` is configured with ECS Service Auto Scaling.
- `worker-service` is configured with ECS Service Auto Scaling.
- `order-service` is configured with ECS Service Auto Scaling.
- The minimum number of Tasks is set to `1`.
- The desired number of Tasks is set to `2`.
- The maximum number of Tasks is set to `5`.
- A Target Tracking Scaling Policy is configured with a CPU target of `50%`.
- Scale-out and Scale-in cooldown periods are set to `60 seconds`.
- ECS can automatically increase the number of Tasks when the workload increases.
- ECS can automatically decrease the number of Tasks when the workload decreases.
- The system maintains at least one running Task for each Service.
- `ALBRequestCountPerTarget` can be additionally used for traffic-based Auto Scaling.
- The system is ready for the next stage: **Automated CI/CD**.