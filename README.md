# 🌍 Azure Multi-Region Web Infrastructure

## 📌 Project Overview

This project demonstrates how to build a highly available multi-region web infrastructure in Microsoft Azure. The infrastructure is deployed across two Azure regions and uses Virtual Networks, VNet Peering, Linux Virtual Machines, NGINX Web Server, Azure Load Balancer, and Azure Storage Static Website.

The project is designed to demonstrate Azure Cloud Administration, Networking, Linux Administration, and Load Balancing concepts commonly used in enterprise environments.

---

#  Architecture Diagram

> Replace the image below with your architecture diagram.

![Architecture](Architecture/Azure%20Multi-Region%20Web%20Infrastructure%20Architecture.png)

---

# ☁️ Azure Services Used

| Service | Purpose |
|----------|----------|
| Resource Groups | Organize Azure resources |
| Virtual Network (VNet) | Private network for Azure resources |
| VNet Peering | Communication between VNets |
| Linux Virtual Machines | Host web applications |
| Network Security Groups (NSG) | Control inbound and outbound traffic |
| Public IP Addresses | Internet access |
| Azure Load Balancer | Distribute traffic across virtual machines |
| Azure Storage Account | Store static website files |
| Static Website | Host HTML website |
| NGINX | Web server running on Linux |

---

# 📋 Prerequisites

- Azure Subscription
- Azure Portal
- Basic Linux Knowledge
- Azure CLI (Optional)
- Git & GitHub Account

---

# 🚀 Step-by-Step Deployment

## Step 1

Created Resource Groups.

---

## Step 2

Created two Azure Regions.

- Central India
- South India

---

## Step 3

Created two Virtual Networks.

- VNet-1
- VNet-2

---

## Step 4

Configured VNet Peering between both VNets.

---

## Step 5

Created three Linux Virtual Machines.

- VM1
- VM2
- VM3

---

## Step 6

Configured Network Security Groups.

Allowed:

- SSH (22)
- HTTP (80)

---

## Step 7

Installed NGINX Web Server.

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
```

---

## Step 8

Uploaded custom HTML webpage.

Copied index.html to:

```
/var/www/html/
```

---

## Step 9

Created Azure Load Balancer.

Configured:

- Backend Pool
- Health Probe
- Load Balancing Rule

---

## Step 10

Created Azure Storage Account.

Enabled:

- Static Website

Uploaded:

- index.html

---

# ✅ Testing

Verified the following:

- Resource Groups created successfully.
- VNet Peering connected successfully.
- Virtual Machines accessible.
- NGINX service running.
- Custom HTML webpage displayed.
- Azure Load Balancer distributed traffic.
- Static Website accessible.

---

# 📷 Screenshots

## Resource Groups

![Resource Groups](Screenshots/Resource%20Groups.png)

---

## Virtual Networks

![Virtual Networks](Screenshots/Virtual%20Networks.png)

---

## VNet Peering

![VNet Peering](Screenshots/Vnet%20peerings.png)

---

## VM1

![VM1](Screenshots/Vm1.png)

---

## VM2

![VM2](Screenshots/Vm2.png)

---

## VM3

![VM3](Screenshots/Vm3.png)

---

## NGINX Running

![NGINX](Screenshots/Nginx%20Running%20Successfully%20with%20permissions.png)

---

## Azure Load Balancer

![Load Balancer](Screenshots/Azure%20LB%20-%20IP.png)

---

## Static Website

![Static Website](Screenshots/Static%20website%20html%20files%20upload.png)

---

## Public IP Addresses

![Public IP](Screenshots/Public%20IP%20Addresses.png)

---

## NSG Rules

![NSG](Screenshots/inbound%20access%20on%20NSG.png)

---

# 📁 Project Folder Structure

```
azure-multi-region-web-infrastructure/
│
├── Architecture/
│   └── Azure Multi-Region Web Infrastructure Architecture.png
│
├── Documentation/
│
├── Screenshots/
│
├── Scripts/
│
├── Source/
│   └── index.html
│
└── README.md
```

---

# 💡 Skills Demonstrated

- Microsoft Azure
- Azure Networking
- Azure Virtual Machines
- Azure Load Balancer
- Azure Storage Account
- Static Website Hosting
- Virtual Network Peering
- Linux Administration
- Ubuntu
- NGINX
- Network Security Groups
- Git
- GitHub
- Cloud Infrastructure

---

# 🚀 Future Enhancements

- Azure Traffic Manager
- Azure Application Gateway
- Azure Bastion
- Azure Monitor
- GitHub Actions CI/CD
- Azure DevOps Pipeline
- Terraform Automation
- Infrastructure as Code (IaC)

---

# 👨‍💻 Author

**N R Yashwanth Krishna**

Azure Cloud | Azure DevOps Engineer (Learning)

GitHub:
https://github.com/yashwanthkrishna245-debug