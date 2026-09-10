---
title : "Configure ECS Service Auto Scaling"
date : 2026-09-01
weight : 1
chapter : false
pre : " <b> 5.8.1. </b> "
---

## PART 1: Enable Service Auto Scaling on ECS Console

Perform the following steps for all three ECS Services created in Step 5:

1. Go to **Amazon ECS** → select **Clusters** → select the project cluster:

```text
project-ecs-cluster
```

2. Open the **Services** tab → select the first service:

```text
gateway-service
```

Then click **Update** in the upper-right corner.

3. Scroll down to the **Service auto scaling** section.

Enable:

**Use service auto scaling**

Configure:

- **Minimum number of tasks:** `1`

  This ensures that the Service always has at least one running Task available to receive traffic.

- **Maximum number of tasks:** `5`

  This limits the maximum number of Tasks to control resource usage and cost.

---

## PART 2: Configure the Target Tracking Scaling Policy

Immediately below the Task capacity settings, under **Scaling policy**, perform the following steps:

1. Select the Policy type:

**Target tracking**

2. For **Policy name**, enter:

```text
gateway-cpu-scaling-policy
```

3. For **ECS service metric**, select:

**ECSServiceAverageCPUUtilization**

4. For **Target value**, enter:

```text
50
```

This means that ECS attempts to maintain the Service's average CPU utilization around `50%`.

When CPU utilization increases, ECS can automatically increase the number of Tasks (**Scale-out**).

When CPU utilization decreases, ECS can automatically reduce the number of Tasks (**Scale-in**).

5. For **Scale-out cooldown period**, enter:

```text
60 seconds
```

This is the waiting period between Scale-out operations, allowing newly launched Tasks enough time to start and begin serving traffic.

6. For **Scale-in cooldown period**, enter:

```text
60 seconds
```

This is the waiting period before ECS performs another Scale-in operation, helping prevent continuous Task increases and decreases when the workload changes.

7. Verify the configuration:

```text
Minimum number of tasks: 1
Maximum number of tasks: 5
Target tracking: ECSServiceAverageCPUUtilization
Target value: 50%
Scale-out cooldown: 60 seconds
Scale-in cooldown: 60 seconds
```

8. Click **Update service** to save the configuration.

![Create Secret](/images/5-Workshop/5.8-Auto-Scaling/gw.png)

---

## PART 3: Configure the Worker Service

After completing the configuration for `gateway-service`, perform the same procedure for:

```text
worker-service
```

Go to:

**Amazon ECS** → **Clusters** → `project-ecs-cluster` → **Services** → `worker-service` → **Update**

Follow **exactly the same steps described in Part 1 and Part 2**.

Only change the Policy name to:

```text
worker-cpu-scaling-policy
```

Keep all other settings unchanged:

```text
Minimum number of tasks: 1
Maximum number of tasks: 5
ECS service metric: ECSServiceAverageCPUUtilization
Target value: 50%
Scale-out cooldown: 60 seconds
Scale-in cooldown: 60 seconds
```

Then click **Update service**.

![Create Secret](/images/5-Workshop/5.8-Auto-Scaling/worker.png)

---

## PART 4: Configure the Order Service

Next, perform the same procedure for:

```text
order-service
```

Go to:

**Amazon ECS** → **Clusters** → `project-ecs-cluster` → **Services** → `order-service` → **Update**

Follow **exactly the same steps described in Part 1 and Part 2**.

Only change the Policy name to:

```text
order-cpu-scaling-policy
```

Keep all other settings unchanged:

```text
Minimum number of tasks: 1
Maximum number of tasks: 5
ECS service metric: ECSServiceAverageCPUUtilization
Target value: 50%
Scale-out cooldown: 60 seconds
Scale-in cooldown: 60 seconds
```

Then click **Update service**.

![Create Secret](/images/5-Workshop/5.8-Auto-Scaling/order.png)

---

## PART 5: Verify the Auto Scaling Configuration

After completing the configuration for all three Services, go to:

**Amazon ECS** → **Clusters** → `project-ecs-cluster` → **Services**

Check the following Services:

- `gateway-service`
- `worker-service`
- `order-service`

Under **Service auto scaling**, verify that Auto Scaling is enabled and that the Task capacity settings are configured correctly.

The final configuration should be:

```text
Minimum: 1
Desired: 2
Maximum: 5
CPU Target: 50%
```

When the system experiences high workload, ECS can automatically perform **Scale-out**.

When the workload decreases, ECS can automatically perform **Scale-in**.

The number of Tasks remains within the configured range:

```text
1 <= Tasks <= 5
```

After completing this configuration, the system is ready for the next stage: **Automated CI/CD**.

## PART 6: Expected Results

After completing the configuration:

- `gateway-service` has **ECS Service Auto Scaling** enabled.
- `worker-service` has **ECS Service Auto Scaling** enabled.
- `order-service` has **ECS Service Auto Scaling** enabled.
- Each Service has **Minimum number of tasks = 1**.
- Each Service has **Desired number of tasks = 2**.
- Each Service has **Maximum number of tasks = 5**.
- All three Services use a **Target Tracking Scaling Policy**.
- The selected metric is **ECSServiceAverageCPUUtilization**.
- The CPU Target is set to **50%**.
- The **Scale-out cooldown** is set to `60 seconds`.
- The **Scale-in cooldown** is set to `60 seconds`.
- When the workload increases, ECS can automatically increase the number of Tasks.
- When the workload decreases, ECS can automatically reduce the number of Tasks.
- The number of Tasks for each Service remains within the range of `1` to `5`.
- ECS Auto Scaling activity can be monitored through **Amazon CloudWatch**.
- The system is ready to proceed to the next stage: **Automated CI/CD**.