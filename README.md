# 🌐 VPC Architecture with Bastion Host

> AWS Networking — Two-Subnet VPC with Secure Private Access

---

## 📌 Overview

This project demonstrates a **secure AWS VPC architecture** with public and private subnets. A bastion host (jump server) in the public subnet acts as the only entry point into the private subnet, following AWS security best practices for network segmentation.

---

## 🛠️ Technologies Used

- **AWS VPC** — Virtual Private Cloud with custom subnets
- **Amazon EC2** — Bastion host (Amazon Linux 2023) + private Ubuntu instance
- **SSH Tunneling** — Key-based access through bastion into private subnet
- **AWS Security Groups** — Network-level access controls
- **Linux (Ubuntu 24.04 LTS + Amazon Linux 2023)**

---

## 🏗️ Architecture

```
Internet
    │
    ▼
┌─────────────────────────────────┐
│         Public Subnet           │
│   Bastion Host (Amazon Linux)   │
│   Public IP:  54.82.3.56        │
│   Private IP: 172.16.8.22       │
└────────────┬────────────────────┘
             │ SSH Tunnel
             ▼
┌─────────────────────────────────┐
│         Private Subnet          │
│   Ubuntu Instance               │
│   Private IP: 172.16.10.142     │
│   (No public IP)                │
└─────────────────────────────────┘
```

---

## ⚙️ How It Works

1. **Public subnet** hosts the bastion host (Amazon Linux 2023) with a public IP
2. **Private subnet** hosts the Ubuntu server with no direct internet access
3. SSH into the bastion using a key pair from your local machine
4. From the bastion, SSH into the private instance using its private IP
5. All traffic to the private instance must pass through the bastion — no direct external access

---

## 🔑 Access Pattern

```bash
# Step 1 — SSH into bastion host (public subnet)
ssh -i your-key.pem ec2-user@54.82.3.56

# Step 2 — From bastion, SSH into private instance
ssh ubuntu@172.16.10.142
```

---

## 📁 Files

| File | Description |
|------|-------------|
| `vpc-test.jpg` | VPC setup screenshot from AWS Console |
| `ec2-bastion.png` | Bastion host EC2 instance configuration |
| `ec2-ubuntu-inst.png` | Private Ubuntu instance configuration |
| `private.png` | Private subnet configuration |
| `putty.log` | Terminal session log showing successful SSH tunnel |
| `Final.txt` | IP summary — bastion public/private IPs and private instance IP |

---

## 🔐 Security Design

- Bastion host is the **single entry point** into the private network
- Private instance has **no public IP** — unreachable directly from the internet
- SSH restricted by **key-based authentication** only (no passwords)
- Follows AWS **least-privilege networking** principles

---

## 📚 Key Concepts Demonstrated

- ✅ VPC design with public and private subnets
- ✅ Bastion host / jump server pattern
- ✅ SSH key-based tunneling
- ✅ Network segmentation and security
- ✅ EC2 instance management across subnets
- ✅ AWS routing and internet gateway configuration

---

## 👩‍💻 Author

**Jyothika Vempatapu**
M.S. Cybersecurity — University of South Florida
[LinkedIn](https://linkedin.com/in/jyothika--v) • [GitHub](https://github.com/jyothikavempatapu)
