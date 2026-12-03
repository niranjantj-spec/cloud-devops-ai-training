# Module 1 — Day 1: Cloud Computing & Launching Your First AWS Server
**Slide Deck:** [Module1_Day1_Cloud_Fundamentals.pdf](./slides/Module1_Day1_Cloud_Fundamentals.pdf)

---

## 1. Cloud Service Models (Pizza Analogy)

| Model | Pizza Analogy | What You Manage | Real-World Example |
| :--- | :--- | :--- | :--- |
| **IaaS** | Make your own pizza | OS, applications, data, and configurations | **Amazon EC2** |
| **PaaS** | Prepare pizza using a supplied kitchen | Application code and data | **AWS Elastic Beanstalk** |
| **SaaS** | Order ready-made pizza | Mostly your data and settings | **Gmail / Netflix** |

---

## 2. The Shared Responsibility Model
* **Customer Responsibility (Security *IN* the Cloud):** Data, passwords/IAM, firewall/Security Groups, and OS updates.
* **AWS Responsibility (Security *OF* the Cloud):** Physical data centers, hardware, networking, power, and cooling.

---

## 3. Hands-On Lab: Launching Your First EC2 Server
1. **Select Region:** Choose **Mumbai (`ap-south-1`)** in the AWS Console.
2. **Choose OS:** Select **Ubuntu Linux AMI**.
3. **Pick Instance Size:** Select **`t2.micro`** (Free Tier eligible).
4. **Create Key Pair:** Download your **`.pem`** private key file and keep it safe.
5. **Launch & Verify:** Click **Launch Instance** and copy your server's **Public IPv4 address**.

> **Lab Rule:** **Stop** your instance after practice to pause compute charges; only **Terminate** when you want to permanently delete it.
