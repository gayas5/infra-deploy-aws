# infra-deploy-aws
---
```markdown
# Infra-Deploy: Terraform + Ansible + Jenkins Pipeline

## Overview
This project demonstrates automated infrastructure deployment and configuration using **Terraform**, **Ansible**, and **Jenkins**. It provisions **AWS EC2 instances**, applies security groups, dynamically generates Ansible inventory, and installs/configures software using roles.

---

## Folder Structure

```

infra-deploy/
├── Jenkinsfile
├── README.md
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── providers.tf
│   ├── security_groups.tf
│   └── versions.tf
├── ansible/
│   ├── frontend.yml
│   ├── backend.yml
│   └── roles/
│       ├── nginx/
│       └── netdata/
└── .gitignore

````

---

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
