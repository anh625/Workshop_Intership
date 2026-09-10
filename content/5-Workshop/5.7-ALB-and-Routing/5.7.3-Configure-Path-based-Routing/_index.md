---
title : "Configure Path-based Routing"
date : 2026-09-01
weight : 3
chapter : false
pre : " <b> 5.7.3. </b> "
---

## 1. Overview

In this step, configure **Listener Rules** on the `project-alb` Application Load Balancer to route requests to the appropriate microservice based on the URL path.

The listener uses:

```text
HTTP : 80
```

Requests are routed as follows:

| Path | Target Group | Service | Priority |
|---|---|---|---:|
| `/api/products*` | `tg-worker` | Worker | `10` |
| `/api/orders*` | `tg-order` | Order | `20` |
| `/api/auth*` | `tg-gateway` | Gateway | Default |
| `/` | `tg-gateway` | Gateway | Default |

The `tg-gateway` Target Group is configured as the **Default Target Group** of the listener from step `5.7.2`.

---

## 2. Open Listener Rules

Navigate to:

**AWS Console → EC2 → Load Balancing → Load Balancers**

Select:

```text
project-alb
```

Then select:

**Listeners and rules → HTTP:80**

Under Rules, select:

**Manage rules → Add rule**

The rules will be added to the HTTP port `80` listener.

---

## 3. Create the Worker / Products Rule

### 3.1. Create the Rule

Select:

**Add rule**

Set the name:

```text
route-products
```

### 3.2. Configure the Condition

Under **Conditions**:

Select:

**Add condition → Path**

Enter:

```text
/api/products*
```

This condition applies to requests whose path starts with `/api/products`.

Examples:

```text
/api/products
/api/products/
/api/products/123
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/path1.png)

### 3.3. Configure the Action

Under **Actions**:

Select:

**Forward to**

Target Group:

```text
tg-worker
```

Request flow:

```text
/api/products*
       |
       v
route-products
       |
       v
tg-worker
       |
       v
Worker Service : 3001
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/path2.png)

### 3.4. Priority

Set:

```text
Priority: 10
```

Then select **Next** and **Save**.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/path3.png)

---

## 4. Create the Order Rule

### 4.1. Create the Rule

Select:

**Add rule**

Set the name:

```text
route-orders
```

### 4.2. Configure the Condition

Select:

**Add condition → Path**

Enter:

```text
/api/orders*
```

This condition applies to requests whose path starts with `/api/orders`.

Examples:

```text
/api/orders
/api/orders/
/api/orders/123
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/path4.png)

### 4.3. Configure the Action

Select:

**Forward to**

Target Group:

```text
tg-order
```

Request flow:

```text
/api/orders*
       |
       v
route-orders
       |
       v
tg-order
       |
       v
Order Service : 3002
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/path5.png)

### 4.4. Priority

Set:

```text
Priority: 20
```

Then select **Next** and **Save**.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/path6.png)

---

## 5. Verify the Gateway Default Rule

After creating the two rules, check the listener:

**HTTP:80 → Manage rules**

The configuration should contain:

| Priority | Condition | Action |
|---:|---|---|
| `10` | Path `/api/products*` | Forward → `tg-worker` |
| `20` | Path `/api/orders*` | Forward → `tg-order` |
| Default | Default rule | Forward → `tg-gateway` |

The default rule handles requests that do not match `/api/products*` or `/api/orders*`.

Because `tg-gateway` is the default Target Group, Gateway requests can use the default rule.

For example:

```text
/api/auth
/api/auth/health
/
```

are forwarded to:

```text
tg-gateway
      |
      v
Gateway Service : 3000
```

---

## 6. Verify Rule Priority

The ALB processes Listener Rules according to their priority.

The configuration should be:

```text
Priority 10
/api/products*
      |
      v
tg-worker

Priority 20
/api/orders*
      |
      v
tg-order

Default
      |
      v
tg-gateway
```

Priority `10` is processed before Priority `20`.

Requests that do not match the configured rules are handled by the **Default Rule**.

---

## 7. Verify the Listener Rules

After saving the rules, the **Listeners and rules** interface should show:

| Rule | Condition | Forward to |
|---|---|---|
| `route-products` | `/api/products*` | `tg-worker` |
| `route-orders` | `/api/orders*` | `tg-order` |
| Default | Default | `tg-gateway` |

Verify:

- `route-products` has Priority `10`.
- `route-orders` has Priority `20`.
- `/api/products*` forwards to `tg-worker`.
- `/api/orders*` forwards to `tg-order`.
- The Default Rule forwards to `tg-gateway`.

---

## 8. Path-based Routing Architecture

After completing the configuration, traffic will follow this flow:

```text
                         Internet
                            |
                            v
                   +----------------+
                   |   project-alb   |
                   |    HTTP : 80    |
                   +----------------+
                            |
                     Listener HTTP:80
                            |
             +--------------+--------------+
             |              |              |
             v              v              v
     /api/products*   /api/orders*     Default
             |              |              |
             v              v              v
        tg-worker       tg-order       tg-gateway
             |              |              |
             v              v              v
       Worker :3001    Order :3002    Gateway :3000
```

---

## 9. Verify the Configuration

The Listener can be checked using the AWS CLI:

```powershell
aws elbv2 describe-listeners `
  --load-balancer-arn <ALB_ARN> `
  --region ap-southeast-1
```

Check the Listener Rules:

```powershell
aws elbv2 describe-rules `
  --listener-arn <LISTENER_ARN> `
  --region ap-southeast-1
```

The output should contain the following path conditions:

```text
/api/products*
/api/orders*
```

and the corresponding Target Groups:

```text
tg-worker
tg-order
```

---

## 10. Expected Results

After completing this step:

- The `HTTP:80` listener of `project-alb` has Path-based Routing Rules.
- Requests to `/api/products*` are forwarded to `tg-worker`.
- Requests to `/api/orders*` are forwarded to `tg-order`.
- Requests to `/api/auth*` are handled by the Default Rule and forwarded to `tg-gateway`.
- Requests to `/` are handled by the Default Rule and forwarded to `tg-gateway`.
- The `route-products` rule has Priority `10`.
- The `route-orders` rule has Priority `20`.
- The ALB is ready to route traffic to the three microservices.
- The next step will create the **ECS Services** and associate the ECS Tasks with the Target Groups.