---
title : "Configure DB Subnet Group"
date : 2026-08-30
weight : 1
chapter : false
pre : " <b> 5.5.1. </b> "
---

## 1. Access Amazon RDS

Sign in to the **AWS Management Console**.

Use the service search bar to find and open **Amazon RDS**.

Make sure the selected Region is:

```text
ap-southeast-1 (Singapore)
```

From the left navigation menu, select:

```text
RDS > Subnet groups
```

Click **Create DB subnet group**.

---

## 2. Configure the DB Subnet Group

Under **Subnet group details**, enter the following information:

| Parameter | Value |
|---|---|
| Name | `project-db-subnet-group` |
| Description | `Subnet group for MySQL RDS in private subnets` |
| VPC | `project-vpc` |

Make sure the selected VPC is the same VPC created in **5.4.1 Create VPC**.

---

## 3. Select Availability Zones

Under **Add subnets**:

### Availability Zones

Select the two Availability Zones used for the Private Subnets.

For example:

```text
ap-southeast-1a
ap-southeast-1b
```

### Subnets

Select only the **two Private Subnets** created for the project.

According to the project configuration:

```text
10.0.11.0/24
10.0.12.0/24
```

Do not select the Public Subnets.

Final configuration:

| Availability Zone | Subnet | Type |
|---|---|---|
| `ap-southeast-1a` | `10.0.11.0/24` | Private |
| `ap-southeast-1b` | `10.0.12.0/24` | Private |

Using Private Subnets across two Availability Zones allows the DB Subnet Group to satisfy the networking requirements for Amazon RDS.

![Create Secret](/images/5-Workshop/5.5-Database-Tier/db.png)

---

## 4. Create the DB Subnet Group

Review the configuration:

- Name: `project-db-subnet-group`
- VPC: `project-vpc`
- Two Availability Zones are selected.
- Two Private Subnets are selected.
- No Public Subnets are selected.

Click **Create**.

---

## 5. Verify the DB Subnet Group

After creation, go to:

```text
RDS > Subnet groups
```

Find:

```text
project-db-subnet-group
```

Verify the following information:

| Check | Expected Value |
|---|---|
| Name | `project-db-subnet-group` |
| VPC | `project-vpc` |
| Availability Zones | 2 AZs |
| Subnets | `10.0.11.0/24`, `10.0.12.0/24` |
| Subnet type | Private |

This DB Subnet Group will be used when creating the **Amazon RDS MySQL Instance** in the next section.

---

## 6. Expected Results

After completing this section:

- The `project-db-subnet-group` DB Subnet Group is created successfully.
- The DB Subnet Group belongs to `project-vpc`.
- Two Private Subnets are configured:
  - `10.0.11.0/24`
  - `10.0.12.0/24`
- The two Private Subnets are located across two Availability Zones.
- Public Subnets are not used for the database.
- The DB Subnet Group is ready to be used when creating the Amazon RDS MySQL instance.