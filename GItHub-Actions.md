# GitHub Actions – Cheat Sheet  

---

# What is GitHub Actions  

GitHub Actions is a **CI/CD tool** used to automate workflows like build, test, and deploy.  

---

# Why GitHub Actions  

* Automates development workflow  
* Integrates directly with GitHub  
* Supports CI/CD pipelines  

---

# Workflow  

Workflow is a YAML file that defines automation.  

Location:  
.github/workflows/  

---

# Basic Structure  

name: CI Pipeline  

on: [push]  

jobs:  
  build:  
    runs-on: ubuntu-latest  
    steps:  
      - name: Checkout code  
        uses: actions/checkout@v2  

---

# Key Components  

Workflow → complete automation  
Event → trigger (push, pull_request)  
Job → group of steps  
Step → single task  
Runner → machine executing job  

---

# Events  

push → on code push  
pull_request → on PR  
schedule → cron jobs  

---

# Jobs  

Jobs run tasks in sequence or parallel  

---

# Steps  

Each step performs a specific action  

---

# Actions  

Reusable code blocks  

Example:  
actions/checkout  

---

# Environment Variables  

Used to store values  

env:  
  NAME: value  

---

# Secrets  

Store sensitive data securely  

* API keys  
* Passwords  

---

# Matrix Strategy  

Run jobs with multiple configurations  

---

# Artifacts  

Used to store build outputs  

---

# Caching  

Speeds up workflows  

---

# Key Points to Remember  

GitHub Actions = CI/CD  
Workflows written in YAML  
Triggered by events  
Jobs run on runners  
Use secrets for security  