This project is designed so that you only change basic values in `terraform.tfvars` and just run:

```bash
terraform init
terraform plan
terraform apply
```

---

# ✅ Architecture Overview

We will provision:

* 🔐 **TLS Private Key (RSA 4096)**
* 🔑 **AWS Key Pair (using generated public key)**
* 🖥 **EC2 Ubuntu 22.04 (t2.micro)**
* 🔥 **Security Group (22, 80, 8055)**
* 🐳 **Docker + Docker Compose via user_data**
* 📤 Outputs including sensitive private key

---

# 📁 Project Structure

```
terraform/
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
└── versions.tf
```

---

# 1️⃣ versions.tf

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    tls = {
      source  = "hashicorp/tls"
      version = "~> 4.0"
    }
  }
}
```

---

# 2️⃣ variables.tf

```hcl
variable "region" {
  description = "AWS Region"
  type        = string
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t2.micro"
}

variable "key_name" {
  description = "Name of AWS key pair"
  type        = string
}

variable "my_ip" {
  description = "Your public IP for SSH access"
  type        = string
}
```

---

# 3️⃣ main.tf

## Provider Configuration

```hcl
provider "aws" {
  region = var.region
}
```

---

## 🔐 TLS Private Key (RSA 4096)

```hcl
resource "tls_private_key" "ssh_key" {
  algorithm = "RSA"
  rsa_bits  = 4096
}
```

---

## 🔑 Register Public Key as AWS Key Pair

```hcl
resource "aws_key_pair" "generated_key" {
  key_name   = var.key_name
  public_key = tls_private_key.ssh_key.public_key_openssh
}
```

---

## 🖥 Get Latest Ubuntu 22.04 AMI

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}
```

---

## 🔥 Security Group

```hcl
resource "aws_security_group" "app_sg" {
  name        = "directus-app-sg"
  description = "Allow SSH, HTTP, Directus"

  ingress {
    description = "SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.my_ip]
  }

  ingress {
    description = "HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "Directus"
    from_port   = 8055
    to_port     = 8055
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

---

## 🐳 EC2 Instance (Docker Preinstalled)

```hcl
resource "aws_instance" "app_server" {
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = var.instance_type
  key_name               = aws_key_pair.generated_key.key_name
  vpc_security_group_ids = [aws_security_group.app_sg.id]

  user_data = <<-EOF
              #!/bin/bash
              apt update -y
              apt install -y docker.io
              systemctl enable docker
              systemctl start docker

              curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
              chmod +x /usr/local/bin/docker-compose
              EOF

  tags = {
    Name = "directus-app-server"
  }
}
```

---

# 4️⃣ outputs.tf

```hcl
output "instance_id" {
  value = aws_instance.app_server.id
}

output "public_ip" {
  value = aws_instance.app_server.public_ip
}

output "directus_url" {
  value = "http://${aws_instance.app_server.public_ip}:8055"
}

output "private_key" {
  value     = tls_private_key.ssh_key.private_key_pem
  sensitive = true
}
```

---

# 5️⃣ terraform.tfvars (Only Edit This)

```hcl
region        = "ap-south-1"
instance_type = "t2.micro"
key_name      = "directus-key"
my_ip         = "YOUR_PUBLIC_IP/32"
```

👉 Replace YOUR_PUBLIC_IP with:

```bash
curl ifconfig.me
```

Example:

```
my_ip = "49.204.10.25/32"
```

---

# 🚀 How to Execute

```bash
cd terraform
terraform init
terraform validate
terraform plan
terraform apply -auto-approve
```

---

# 📤 Example Output After Apply

```
instance_id = "i-0abc123456"
public_ip = "13.233.45.10"
directus_url = "http://13.233.45.10:8055"
private_key = (sensitive value)
```

To view private key:

```bash
terraform output -raw private_key > directus.pem
chmod 400 directus.pem
```

SSH:

```bash
ssh -i directus.pem ubuntu@13.233.45.10
```

---

# 🏆 Best Practices (For Interview / Production)

✅ Restrict SSH to your IP
✅ Store private key in CI/CD secret manager
✅ Use IAM role instead of access keys
✅ Add EBS encryption
✅ Use Elastic IP if production
✅ Use remote backend (S3 + DynamoDB)

---
