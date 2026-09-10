---
title : "Create VPC"
date : 2026-08-30
weight : 1
chapter : false
pre : " <b> 5.4.1. </b> "
---

## 1. Access the VPC Service

Sign in to the **AWS Management Console**.

Search for and open the **VPC** service.

From the left navigation pane, select **Your VPCs**.

Click **Create VPC** to start creating the VPC.

Make sure the correct AWS Region is selected for the project:

```text
ap-southeast-1 (Singapore)
```

---

## 2. Select the VPC Creation Method

Under **Resources to create**, select:

```text
VPC and more
```

This option allows AWS to automatically create the VPC together with basic networking resources such as Subnets, Route Tables, and an Internet Gateway.

---

## 3. Configure the VPC

Configure the following parameters:

| Parameter | Value |
|---|---|
| Name tag auto-generation | `project-vpc` |
| IPv4 CIDR block | `10.0.0.0/16` |
| Number of Availability Zones | `2` |
| Number of public subnets | `2` |
| Number of private subnets | `2` |
| NAT gateways | `In 1 AZ` or `None` |
| VPC endpoints | `None` |

### 3.1. VPC Name

For **Name tag auto-generation**, enter:

```text
project-vpc
```

This name is used as the prefix for the automatically created networking resources.

### 3.2. IPv4 CIDR Block

For **IPv4 CIDR block**, enter:

```text
10.0.0.0/16
```

This CIDR provides the private IP address space for the project's Networking layer.
![Create Secret](/images/5-Workshop/5.4-Networking/create-vpc-1.png)
### 3.3. Availability Zones

For **Number of Availability Zones**, select:

```text
2
```

Using two Availability Zones allows the networking resources to be distributed across two AZs.

### 3.4. Public Subnets

For **Number of public subnets**, select:

```text
2
```

The two Public Subnets will be used for components that require Internet-facing access, such as the Application Load Balancer.

### 3.5. Private Subnets

For **Number of private subnets**, select:

```text
2
```

The two Private Subnets will be used for application and database components that should remain in the private network.
![Create Secret](/images/5-Workshop/5.4-Networking/create-vpc-2.png)
### 3.6. NAT Gateway

For **NAT gateways**, select:

```text
In 1 AZ
```

This option creates one NAT Gateway in a single Availability Zone to reduce costs.

According to the deployment document, the following option can also be selected:

```text
None
```

if the NAT Gateway will be created manually at a later stage.

### 3.7. VPC Endpoints

For **VPC endpoints**, select:

```text
None
```
![Create Secret](/images/5-Workshop/5.4-Networking/create-vpc-3.png)
---

## 4. Review the Configuration

Before creating the VPC, verify the configuration:

```text
VPC Name          : project-vpc
IPv4 CIDR         : 10.0.0.0/16
Availability Zones: 2
Public Subnets    : 2
Private Subnets   : 2
NAT Gateway       : In 1 AZ / None
VPC Endpoints     : None
```

After confirming the configuration, click:

**Create VPC**

Wait for AWS to finish creating the resources.

---

## 5. Verify the Result

After the creation process is complete, open **Your VPCs** and verify:

```text
project-vpc
```

Then verify the created Networking resources:

- VPC.
- Public Subnets.
- Private Subnets.
- Route Tables.
- Internet Gateway.
- NAT Gateway if `In 1 AZ` was selected.

Make sure the resources belong to the `project-vpc` VPC.

![Create Secret](/images/5-Workshop/5.4-Networking/create-vpc-4.png)
---

## 6. Expected Results

After completing this section:

- The `project-vpc` VPC is successfully created.
- The VPC IPv4 CIDR is `10.0.0.0/16`.
- The VPC uses 2 Availability Zones.
- 2 Public Subnets are created.
- 2 Private Subnets are created.
- The NAT Gateway is configured according to the selected option.
- VPC Endpoints are set to `None`.
- The basic Networking components are ready for the Security Group configuration step.