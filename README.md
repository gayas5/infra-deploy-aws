# infra-deploy-aws
---
```markdown
# Infra-Deploy: Terraform + Ansible + Jenkins Pipeline

## Overview
This project demonstrates automated infrastructure deployment and configuration using **Terraform**, **Ansible**, and **Jenkins**. It provisions **AWS EC2 instances**, applies security groups, dynamically generates Ansible inventory, and installs/configures software using roles.

Below is a **complete, professional `README.md`** matching **exactly your folder structure** and including **ALB + HTTPS (ACM)**.
You can **copy-paste this directly** into `README.md`.

---

# 🚀 infra-deploy-aws

**End-to-End Infrastructure Automation using Terraform, Ansible & Jenkins on AWS**

---

## 📌 Project Overview

This project demonstrates a **real-world DevOps CI/CD pipeline** that provisions and configures infrastructure on **AWS** using:

* **Terraform** → Infrastructure provisioning (EC2, Security Groups, ALB, ACM)
* **Ansible** → Configuration management (Nginx, Netdata)
* **Jenkins** → CI/CD orchestration
* **AWS ALB + HTTPS** → Secure traffic using ACM SSL certificate

✅ Interview-ready
✅ College / institute submission-ready
✅ Production-style folder structure

---

## 🏗️ Architecture

```
Internet
   |
   | HTTPS (443)
   |
Application Load Balancer (ALB)
   |
   | HTTP (80)
   |
Frontend EC2 (Amazon Linux + Nginx)
   |
   | Internal HTTP (8080)
   |
Backend EC2 (Ubuntu + Netdata)
```

---

```md
## 📂 Project Folder Structure

infra-deploy/
├── Jenkinsfile
├── README.md
├── terraform/
│   ├── main.tf              # EC2, ALB, ACM resources
│   ├── variables.tf         # Input variables
│   ├── outputs.tf           # Public IPs & ALB DNS
│   ├── providers.tf         # AWS provider configuration
│   ├── security_groups.tf   # Security group rules
│   └── versions.tf          # Terraform & provider versions
│
├── ansible/
│   ├── frontend.yml         # Nginx installation & config
│   ├── backend.yml          # Netdata installation
│   └── roles/
│       ├── nginx/
│       │   ├── tasks/
│       │   │   └── main.yml
│       │   ├── handlers/
│       │   │   └── main.yml
│       │   └── templates/
│       │       └── nginx.conf.j2
│       │
│       └── netdata/
│           ├── tasks/
│           │   └── main.yml
│           └── handlers/
│               └── main.yml
│
└── .gitignore

```
---

## ⚙️ Tools & Versions

| Tool      | Purpose                  |
| --------- | ------------------------ |
| Terraform | Infrastructure as Code   |
| Ansible   | Configuration management |
| Jenkins   | CI/CD pipeline           |
| AWS EC2   | Compute                  |
| AWS ALB   | Load balancing           |
| AWS ACM   | HTTPS SSL certificates   |

---

## 🔐 Security & Networking

* **Security Groups**

  * SSH → Port 22 (restricted / Jenkins CIDR)
  * HTTP → Port 80
  * HTTPS → Port 443
  * Netdata → Port 19999
* **ALB**

  * Public-facing
  * HTTPS listener (443)
  * Redirect HTTP → HTTPS

---

## 🌍 Terraform Responsibilities

Terraform provisions:

* ✅ EC2 frontend (Amazon Linux)
* ✅ EC2 backend (Ubuntu)
* ✅ Application Load Balancer
* ✅ Target Groups
* ✅ HTTPS Listener (ACM Certificate)
* ✅ Security Groups
* ✅ Outputs public IPs & ALB DNS

Run manually:

```bash
cd terraform
terraform init
terraform apply
```

---

## 🔧 Ansible Responsibilities

### Frontend (`frontend.yml`)

* Install Nginx
* Configure reverse proxy
* Forward traffic to backend

### Backend (`backend.yml`)

* Install Netdata
* Expose Netdata on port `19999`

Run manually:

```bash
ansible-playbook -i inventory.yaml frontend.yml
ansible-playbook -i inventory.yaml backend.yml
```

---

## 🔁 Jenkins CI/CD Pipeline

**Jenkinsfile stages:**

1. Checkout GitHub repository
2. Terraform Init & Apply
3. Wait for EC2 readiness
4. Run Ansible frontend playbook
5. Run Ansible backend playbook
6. Post-deployment validation

✅ Fully automated
✅ No hardcoded IPs

---

## 🔐 HTTPS (ALB + ACM)

* SSL certificate created using **AWS ACM**
* ALB HTTPS listener on port **443**
* HTTP (80) redirected to HTTPS
* Secure access:

```
https://<ALB-DNS-NAME>
```

---

## 📤 Outputs

After successful deployment:

* ✅ ALB DNS name
* ✅ Frontend EC2 public IP
* ✅ Backend EC2 public IP
* ✅ Netdata accessible on:

```
http://<backend-ip>:19999
```

---

## 🧹 Cleanup

To destroy all resources:

```bash
terraform destroy
```

---

## ✅ Use Cases

* DevOps learning project
* AWS infrastructure automation
* Jenkins CI/CD demonstration
* Interview portfolio project
* College / institute submission

---

## 👨‍💻 Author

**Md Gayasuddin**
DevOps Engineer
GitHub: [https://github.com/gayas5](https://github.com/gayas5)

---

## ⭐ Final Notes

✔ Clean architecture
✔ Modular code
✔ Real-world DevOps workflow

---

If you want next:

* ✅ **ALB Terraform code**
* ✅ **ACM certificate block**
* ✅ **Complete Jenkinsfile**
* ✅ **ZIP download**

Just tell me 👌

## Requirements

- **Jenkins** (configured with AWS credentials)
- **Terraform >= 1.5**
- **Ansible >= 2.12**
- **AWS Account**
- **IAM User** with `EC2`, `VPC`, `IAM` privileges

---

## Setup Instructions

### 1. Configure Jenkins Credentials
- Add **AWS_ACCESS_KEY_ID** and **AWS_SECRET_ACCESS_KEY** in Jenkins.
- Install **Git**, **Terraform**, and **Ansible** on the Jenkins server.

### 2. Terraform Deployment
```bash
cd terraform/
terraform init
terraform validate
terraform plan -out=tfplan
terraform apply -auto-approve tfplan
````

* Creates:

  * Key pair (`my-key`) automatically
  * Frontend and backend EC2 instances
  * Security Groups (SSH, HTTP, Netdata)
  * Local inventory (`inventory.yaml`) for Ansible

### 3. Run Ansible Playbooks

```bash
cd ansible/
ansible-playbook -i ../terraform/inventory.yaml frontend.yml
ansible-playbook -i ../terraform/inventory.yaml backend.yml
```

* **Frontend:** Installs Nginx
* **Backend:** Installs Netdata monitoring

---

## Jenkins Pipeline (Declarative)

**Stages:**

1. Checkout SCM
2. Terraform Init & Apply
3. Wait for Instances
4. Run Ansible - Frontend
5. Run Ansible - Backend
6. Post-checks

---

## Outputs

* `frontend_public_ip` – Access Nginx
* `backend_public_ip` – Access Netdata dashboard
* `inventory.yaml` – Dynamic inventory for Ansible

---

## Notes

* Key pair is **auto-generated** via Terraform to prevent `InvalidKeyPair.NotFound` errors.
* Inventory is generated dynamically and passed to Ansible playbooks.
* Netdata role is pre-configured to listen on port `19999`.

---

## Troubleshooting

* **Terraform Key Error:** Ensure AWS key pair creation is part of Terraform `main.tf`.
* **Jenkins Git Checkout Error:** Install Git on Jenkins and configure credentials.
* **Ansible Connection:** Ensure `ssh-agent` has the private key (`my-key.pem`) loaded.

---

## Trainer Sign-off

```
Name: _____________________
Date: _____________________
Signature: ________________
```

---

````

---

# **Option 3 – Add ALB + HTTPS (Terraform + Ansible)**

### 1. Terraform Changes
- Create **Application Load Balancer**:
```hcl
resource "aws_lb" "app_alb" {
  name               = "app-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.app_sg.id]
  subnets            = data.aws_subnets.default.ids
}

resource "aws_lb_target_group" "app_tg" {
  name     = "app-tg"
  port     = 80
  protocol = "HTTP"
  vpc_id   = data.aws_vpc.default.id
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.app_alb.arn
  port              = "80"
  protocol          = "HTTP"
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app_tg.arn
  }
}
````

* Attach EC2 instances to **Target Group**:

```hcl
resource "aws_lb_target_group_attachment" "frontend" {
  target_group_arn = aws_lb_target_group.app_tg.arn
  target_id        = aws_instance.frontend.id
  port             = 80
}
```

* Add **HTTPS listener** (requires ACM certificate):

```hcl
resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.app_alb.arn
  port              = "443"
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-2016-08"
  certificate_arn   = var.acm_certificate_arn
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app_tg.arn
  }
}
```

---

### 2. Security Group Updates

* Allow **443 HTTPS** in `security_groups.tf`:

```hcl
ingress {
  description = "HTTPS"
  from_port   = 443
  to_port     = 443
  protocol    = "tcp"
  cidr_blocks = ["0.0.0.0/0"]
}
```

---

### 3. Ansible Updates

* Update `frontend.yml` to use **ALB DNS** in templates (Nginx reverse proxy optional).

---
