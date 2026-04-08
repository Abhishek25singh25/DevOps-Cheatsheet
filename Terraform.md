# Terraform – Cheat Sheet  

---

# What is Terraform  

Terraform is an **Infrastructure as Code (IaC) tool** used to create and manage infrastructure using code.  

---

# Why Terraform  

* Automates infrastructure  
* Ensures consistency  
* Supports multi-cloud  
* Easy to scale  

---

# Basic Workflow  

terraform init → initialize  
terraform plan → preview  
terraform apply → create infra  
terraform destroy → delete infra  

---

# Providers  

Providers connect Terraform with platforms  

Example: AWS, Azure, GCP  

---

# Resources  

Resources define infrastructure  

Example: EC2, VPC, S3  

---

# Variables  

Used to make code dynamic  

---

# Outputs  

Display useful info  

Example: public IP  

---

# State File  

Tracks infrastructure state  

---

# Modules  

Reusable code blocks  

---

# Workspaces  

Manage multiple environments  

dev / staging / prod  

---

# Remote Backend  

Stores state remotely  

Example: S3  

---

# Data Sources  

Fetch existing resources  

---

# Lifecycle Rules  

prevent_destroy  
create_before_destroy  

---

# Dynamic Blocks  

Used for repeated configs  

---

# Provisioners  

Run scripts on resources  

---

# Commands  

terraform fmt → format code  
terraform validate → check config  

---

# Key Points to Remember  

Terraform is declarative  
State file is important  
Modules improve reuse  
Use remote backend  