# 🚀 AWS EC2 Instance Setup & Deployment Guide

## 📘 Project Overview
This project demonstrates the process of **launching, configuring, and managing an EC2 instance** on Amazon Web Services (AWS).  
It helps you understand how virtual servers work in the cloud and how to deploy and manage applications securely.

---

## 🎯 Project Objectives
- Launch an EC2 instance using AWS Management Console.
- Configure SSH access using key pairs.
- Install required software (e.g., Apache, Nginx, Python, Node.js).
- Deploy a simple web application.
- Manage instance security using Security Groups.
- Automate server setup using user data scripts.

---

## 🧰 Tools & Technologies Used
| Category | Tools / Services |
|-----------|------------------|
| **Cloud Platform** | AWS (Amazon Web Services) |
| **Compute Service** | EC2 (Elastic Compute Cloud) |
| **OS** | Ubuntu / Amazon Linux |
| **Networking** | VPC, Subnet, Security Group, Elastic IP |
| **Storage** | EBS (Elastic Block Store) |
| **Monitoring** | CloudWatch |
| **Automation** | User Data Script / Shell Script |
| **Access** | SSH (via .pem key) |

---

## ⚙️ Step-by-Step Setup Guide

### 1️⃣ Launch EC2 Instance
1. Go to AWS Management Console → EC2.
2. Click **Launch Instance**.
3. Choose an AMI: Ubuntu 22.04 LTS or Amazon Linux 2.
4. Choose Instance Type: `t2.micro` (Free Tier Eligible).
5. Create / select Key Pair for SSH login.
6. Configure network (default VPC, subnet, enable Auto-assign Public IP).
7. Add storage (default 8 GB or more if needed).
8. Configure **Security Group**:
   - Allow SSH (port 22)
   - Allow HTTP (port 80)
   - Allow HTTPS (port 443)

9. Launch instance 🎉

---

### 2️⃣ Connect to EC2 Instance
```bash
chmod 400 your-key.pem
ssh -i your-key.pem ubuntu@<EC2-Public-IP>
```

---

### 3️⃣ Install and Configure Web Server
```bash
sudo apt update -y
sudo apt install apache2 -y
sudo systemctl start apache2
sudo systemctl enable apache2
```
Then open your browser at `http://<EC2-Public-IP>`

---

### 4️⃣ Deploy Your Application
```bash
sudo apt install git -y
git clone https://github.com/username/repo.git
cd repo
```
Run your app (Node.js, Python, etc.)

---

### 5️⃣ Configure Firewall / Security
- Use Security Groups for inbound/outbound rules.
- Use IAM Roles for limited permissions.
- Enable HTTPS using Certbot or AWS Certificate Manager.

---

### 6️⃣ Stop / Start / Terminate Instance
- Stop → Keeps data safe.
- Terminate → Deletes instance permanently.

---

## 📊 Architecture Diagram (Conceptual)
```
User → Internet → AWS EC2 (Public IP)
                  └──> Apache/Nginx Web Server
                        └──> Application Files
```

---

## 💡 Common Use Cases
- Host websites or apps.
- Deploy backend servers (APIs, Flask/Django apps).
- Set up Jenkins, Docker, or CI/CD pipelines.
- Create testing or staging environments.
- Run cron jobs or automation scripts.

---

## 🧩 EC2 User Data Script Example
```bash
#!/bin/bash
sudo apt update -y
sudo apt install apache2 -y
sudo systemctl start apache2
echo "Hello from EC2 User Data Script" > /var/www/html/index.html
```

---

## 📈 Monitoring & Optimization
- Use CloudWatch to track CPU, memory, and disk usage.
- Use Auto Scaling Groups (ASG) for scaling.
- Assign Elastic IP for a fixed public IP.
- Create Snapshots for backup.

---

## 📋 Interview Questions on AWS EC2

### 🧠 Basic Questions
1. What is EC2 in AWS?
2. What are the different instance types in EC2?
3. What is an AMI (Amazon Machine Image)?
4. What is the default storage used in EC2?
5. How do you connect to an EC2 instance?
6. What is a key pair and why is it important?

---

### ⚙️ Intermediate Questions
7. Difference between Stop and Terminate an EC2 instance?
8. What is the use of Elastic IP?
9. How do you make your instance secure?
10. What happens when an instance is rebooted?
11. Can you change the instance type after launch?
12. Difference between On-Demand, Reserved, and Spot instances?

---

### 🔒 Advanced / Practical Questions
13. How would you deploy a web app on EC2 automatically?
14. How do you troubleshoot if EC2 is not accessible via SSH?
15. How do you configure load balancing for EC2?
16. What are User Data and Metadata in EC2?
17. What is Auto Scaling and how does it work with EC2?
18. How do you monitor EC2 instance performance?
19. How would you migrate EC2 data to another region?
20. How do you attach and mount an EBS volume to EC2?

---

## 🧾 Conclusion
This project covers **end-to-end EC2 setup**, from launching instances to hosting web apps securely.  
It’s a must-have foundational skill for **AWS Cloud Engineers, DevOps, and System Administrators.**

---

## 🌐 Author
**👤 Mahesh Sanjay Shelke**  
AWS & Linux Enthusiast | Cloud Engineer  
📧 msshelke0505@gmail.com 
🔗 [LinkedIn](https://www.linkedin.com/in/mahesh-shelke-7497a7315/) | [GitHub](https://github.com/Maheshshelke05)

