---
title : "Configure Amazon CloudWatch and SNS"
date : 2026-09-01
weight : 3
chapter : false
pre : " <b> 5.9.3. </b> "
---

## 1. Create an SNS Topic for Email Alerts

- Go to **Amazon SNS** → **Topics** → **Create topic**.
- Select **Standard** and set the topic name:

```text
microservices-alerts-topic
```

![Create Secret](/images/5-Workshop/5.9-CICD-and-Monitoring/tp.png)

- Go to **Subscriptions** → **Create subscription**.
- Select the **Email** protocol and enter your email address.
- Open your mailbox and click **Confirm subscription**.

![Create Secret](/images/5-Workshop/5.9-CICD-and-Monitoring/sub.png)


---

## 2. Create a Centralized CloudWatch Monitoring Dashboard

- Go to **CloudWatch** → **Dashboards** → **Create dashboard**.
- Set the dashboard name:

```text
Microservices-Overview
```

- Add chart widget:

  - **AWS/ECS** metrics: monitor `CPUUtilization` for all three services:
    - `gateway-service`
    - `worker-service`
    - `order-service`

![Create Secret](/images/5-Workshop/5.9-CICD-and-Monitoring/cw1.png)
![Create Secret](/images/5-Workshop/5.9-CICD-and-Monitoring/cw2.png)

---

## 3. Configure CloudWatch Alarm

- Go to **CloudWatch** → **Alarms** → **Create alarm**.
- Select the `CPUUtilization` metric of `gateway-service`.
![Create Secret](/images/5-Workshop/5.9-CICD-and-Monitoring/al.png)
- Set the condition to **Static**, greater than or equal to:

```text
>= 80%
```
![Create Secret](/images/5-Workshop/5.9-CICD-and-Monitoring/al1.png)

- Configure the notification to be sent to the SNS Topic:

```text
microservices-alerts-topic
```

when the alarm state changes to **In alarm**.
![Create Secret](/images/5-Workshop/5.9-CICD-and-Monitoring/al2.png)
