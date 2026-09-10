---
title : "Create the Application Load Balancer"
date : 2026-09-01
weight : 2
chapter : false
pre : " <b> 5.7.2. </b> "
---

## 1. Overview

In this step, create an **Application Load Balancer (ALB)** to receive traffic from the Internet and forward requests to the ECS Services running in Private Subnets.

The ALB is deployed in the **Public Subnets** of `project-vpc` and uses the `alb-sg` Security Group.

ALB configuration:

| Component | Value |
|---|---|
| Load Balancer Name | `project-alb` |
| Load Balancer Type | Application Load Balancer |
| Scheme | Internet-facing |
| IP Address Type | IPv4 |
| VPC | `project-vpc` |
| Subnets | 2 Public Subnets |
| Security Group | `alb-sg` |
| Listener | HTTP : `80` |
| Default Target Group | `tg-gateway` |

---

## 2. Open the Load Balancer Creation Page

Sign in to the **AWS Management Console**.

Navigate to:

**EC2 → Load Balancing → Load Balancers → Create load balancer**

At the Load Balancer type selection page, choose:

**Application Load Balancer**

Then click **Create**.

---

## 3. Configure Basic Configuration

Under **Basic configuration**, configure:

### Load balancer name

Enter:

```text
project-alb
```

### Scheme

Select:

```text
Internet-facing
```

This allows the ALB to receive traffic from the Internet.

### IP address type

Select:

```text
IPv4
```

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg7.png)

---

## 4. Configure Network Mapping

Under **Network mapping**:

### VPC

Select:

```text
project-vpc
```

This is the VPC created in **5.4.1 Create VPC**.

### Availability Zones

Select **2 Availability Zones**.

For example:

- `ap-southeast-1a`
- `ap-southeast-1b`

Select the corresponding **Public Subnet** in each Availability Zone.

For example:

| Availability Zone | Subnet |
|---|---|
| `ap-southeast-1a` | `Public-Subnet-1` |
| `ap-southeast-1b` | `Public-Subnet-2` |

Do not select Private Subnets for the ALB in this configuration.

The purpose is to place the ALB in Public Subnets so that it can receive traffic from the Internet.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg8.png)

---

## 5. Configure the Security Group

Under **Security groups**:

Remove the default Security Group if AWS automatically selects it.

Select:

```text
alb-sg
```

The `alb-sg` Security Group was configured in **5.4.2 Configure Security Groups**.

The main inbound rules are:

| Type | Protocol | Port | Source |
|---|---|---:|---|
| HTTP | TCP | `80` | `0.0.0.0/0` |
| HTTPS | TCP | `443` | `0.0.0.0/0` |

For the current lab configuration, the ALB uses the HTTP listener on port `80`.

Traffic flow:

```text
Internet
    |
    v
project-alb
    |
    v
alb-sg
```

The ALB then forwards requests to the ECS Tasks through the Target Groups.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg9.png)

---

## 6. Configure the Listener

Under **Listeners and routing**, create the following listener:

| Protocol | Port |
|---|---:|
| HTTP | `80` |

### Default action

Select:

**Forward to**

Then select:

```text
tg-gateway
```

This Target Group corresponds to the Gateway Service running on port `3000`.

Configuration:

```text
HTTP : 80
      |
      v
tg-gateway
      |
      v
Gateway : 3000
```

The Worker and Order routing rules will be configured in **5.7.3 Configure Path-based Routing**.

![Create Secret](/images/5-Workshop/5.7-ALB-and-Routing/tg10.png)

---

## 7. Review the Configuration

Before creating the ALB, verify:

| Configuration | Value |
|---|---|
| Name | `project-alb` |
| Type | Application Load Balancer |
| Scheme | Internet-facing |
| IP Address Type | IPv4 |
| VPC | `project-vpc` |
| Availability Zones | 2 |
| Subnets | 2 Public Subnets |
| Security Group | `alb-sg` |
| Listener | HTTP : `80` |
| Default Target Group | `tg-gateway` |

If the configuration is correct, click:

**Create load balancer**

---

## 8. Wait for the ALB to Become Active

After creation, AWS will start initializing the ALB.

Navigate to:

**EC2 → Load Balancing → Load Balancers**

Select:

```text
project-alb
```

Check the **Status**.

Wait until:

```text
Status: Active
```

The initialization process may take a few minutes.

---

## 9. Get the ALB DNS Name

After the ALB reaches the `Active` state, open the details of `project-alb`.

Find:

**DNS name**

The DNS name will look similar to:

```text
project-alb-xxxxxxxx.ap-southeast-1.elb.amazonaws.com
```

Save this DNS Name for ALB testing in **5.7.5**.

---

## 10. Verify the Listener

In the ALB:

**Listeners and rules**

Verify:

```text
HTTP : 80
```

Default action:

```text
Forward → tg-gateway
```

At this stage, Worker and Order are not yet routed by path. The `/api/products*` and `/api/orders*` rules will be added in the next step.

---

## 11. Traffic Flow

After the ALB is created, the system network architecture will be:

```text
                    Internet
                       |
                       v
              +----------------+
              |   project-alb   |
              |    HTTP : 80    |
              +----------------+
                       |
                       v
                    alb-sg
                       |
                       v
              Target Groups
                       |
          +------------+------------+
          |            |            |
          v            v            v
    tg-gateway    tg-worker     tg-order
          |            |            |
          v            v            v
     Gateway       Worker        Order
      :3000         :3001         :3002
          \            |            /
           \           |           /
              ECS Fargate
             Private Subnets
```

---

## 12. Expected Results

After completing this step:

- The `project-alb` Application Load Balancer is created successfully.
- The ALB uses the **Internet-facing** scheme.
- The ALB uses IPv4.
- The ALB is deployed across 2 Public Subnets in `project-vpc`.
- The ALB uses the `alb-sg` Security Group.
- The HTTP listener on port `80` is active.
- The listener's default action forwards requests to `tg-gateway`.
- The ALB reaches the **Active** state.
- The ALB DNS Name is obtained and saved.
- The ALB is ready for **Path-based Routing** configuration for Worker and Order in the next step.