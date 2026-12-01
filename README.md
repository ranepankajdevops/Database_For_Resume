# Highly Available & Secure 2-Tier AWS Architecture (EC2 + Multi-AZ RDS MySQL)

## 📌 Project Overview
This project demonstrates how to design and deploy a secure, fault-tolerant 2-tier cloud infrastructure on AWS using the AWS Management Console. The architecture isolates a **MySQL database** inside private subnets to prevent direct exposure to the public internet, while allowing a web/application server (**EC2**) in a public subnet to securely read and write data.

To ensure business continuity, the database is deployed across **Multiple Availability Zones (Multi-AZ)** with automated failover, and **NAT Gateways** are configured to provide secure outbound internet access for private subnet resources.

---

### Traffic Flow & Components:
1. **Custom VPC:** Segmented into public and private subnets across two Availability Zones (`ap-south-1a` and `ap-south-1b` — *update to your region*).
2. **Public Subnet:** Hosts the **Amazon EC2** instance (application tier) and **NAT Gateways**, routed through an **Internet Gateway (IGW)**.
3. **Private Subnet:** Hosts the **Amazon RDS (MySQL)** primary instance and its synchronous standby replica. No public IP addresses are assigned.
4. **Security Group Chaining:** The RDS Security Group restricts inbound traffic on port `3306` strictly to the EC2 instance's Security Group ID.

---

## 🛠️ AWS Services Used
* **Amazon VPC:** Custom subnets, Route Tables, Internet Gateway (IGW), and NAT Gateways.
* **Amazon EC2:** Linux instance acting as the client/application tier.
* **Amazon RDS:** Managed MySQL database configured with Multi-AZ deployment.
* **AWS IAM & Security Groups:** Stateful firewall rules enforcing the Principle of Least Privilege.

---

## 🚀 Implementation Steps

### 1. Network & VPC Setup
* Created a custom VPC with CIDR block `10.0.0.0/16`.
* Provisioned **2 Public Subnets** and **2 Private Subnets** across two Availability Zones.
* Attached an **Internet Gateway** to the VPC and configured the Public Route Table (`0.0.0.0/0 -> IGW`).
* Deployed **NAT Gateways** in the public subnets and updated the Private Route Table (`0.0.0.0/0 -> NAT Gateway`) so private resources can initiate outbound traffic without accepting inbound internet connections.

### 2. Security Configuration
* **EC2 Security Group:** Allowed inbound SSH (`Port 22`) from my IP and HTTP (`Port 80`) as needed.
* **RDS Security Group:** Allowed inbound MySQL/Aurora (`Port 3306`) **only** from the EC2 Security Group ID (eliminating open CIDR blocks).

### 3. Database & Compute Deployment
* Created a **DB Subnet Group** spanning both private subnets.
* Launched a **Multi-AZ Amazon RDS MySQL** instance with public accessibility set to **No**.
* Launched an **EC2 instance** in the public subnet and installed the MySQL client (`sudo dnf install mariadb105 -y` or `mysql-client`).

### 4. Connection & Data Verification
Connected to the EC2 instance via SSH and established a secure connection to the private RDS endpoint:

```bash
mysql -h <your-rds-endpoint>.rds.amazonaws.com -P 3306 -u admin -p
```

Executed SQL queries to verify data persistence from the EC2 instance to the private RDS database:
```sql
CREATE DATABASE project_db;
USE project_db;
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50), role VARCHAR(50));
INSERT INTO users (name, role) VALUES ('Cloud Admin', 'Architect');
SELECT * FROM users;
---

## 💡 Key Takeaways & Future Improvements
* **Lesson Learned:** Security Group chaining is far more scalable and secure than hardcoding IP addresses when connecting compute and database layers.
* **Next Steps:** Automate this entire infrastructure using **Terraform**, move the EC2 instance into a private subnet behind an **Application Load Balancer (ALB)**, and store database credentials in **AWS Secrets Manager**.
