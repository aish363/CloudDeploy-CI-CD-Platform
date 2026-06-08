# 🚀 CloudDeploy CI/CD Platform

### Automated CI/CD Pipeline for a 2-Tier Flask Application on AWS

![AWS](https://img.shields.io/badge/AWS-EC2-orange?style=for-the-badge\&logo=amazonaws)
![Docker](https://img.shields.io/badge/Docker-Containerized-blue?style=for-the-badge\&logo=docker)
![Jenkins](https://img.shields.io/badge/Jenkins-CI/CD-red?style=for-the-badge\&logo=jenkins)
![Flask](https://img.shields.io/badge/Flask-Python-black?style=for-the-badge\&logo=flask)
![MySQL](https://img.shields.io/badge/MySQL-Database-blue?style=for-the-badge\&logo=mysql)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-orange?style=for-the-badge\&logo=ubuntu)
![GitHub](https://img.shields.io/badge/GitHub-Version_Control-black?style=for-the-badge\&logo=github)

---

## 📖 Project Overview

CloudDeploy CI/CD Platform is a hands-on DevOps project that demonstrates how modern applications can be automatically built, tested, and deployed using a complete CI/CD pipeline.

The project consists of a Flask web application and a MySQL database deployed as Docker containers on an AWS EC2 instance. Jenkins is used to automate the deployment workflow whenever changes are pushed to GitHub.

This project showcases practical experience with Cloud Computing, Containerization, Continuous Integration, Continuous Deployment, Linux Administration, and Infrastructure Automation.

---

## ✨ Features

* 🚀 Automated CI/CD Pipeline using Jenkins
* 🐳 Dockerized Flask Application
* 🗄️ MySQL Database Container
* ☁️ AWS EC2 Deployment
* 📦 Docker Compose Orchestration
* 🔄 Automatic Application Redeployment
* 💾 Persistent Database Storage
* ❤️ Container Health Checks
* 🔐 Secure SSH-Based Server Access
* 📋 Infrastructure as Code Approach
* 🔗 GitHub Integration
* 🖥️ Linux Server Management

---

## 🏗️ System Architecture

```text
Developer
    │
    ▼
GitHub Repository
    │
    ▼
Jenkins Pipeline
    │
    ├── Clone Latest Code
    ├── Build Docker Image
    └── Deploy Containers
    │
    ▼
AWS EC2 Instance
    │
    ├── Flask Container
    └── MySQL Container
```

---

## 🛠️ Tech Stack

| Category           | Technology     |
| ------------------ | -------------- |
| Cloud Platform     | AWS EC2        |
| Operating System   | Ubuntu Linux   |
| CI/CD              | Jenkins        |
| Containerization   | Docker         |
| Orchestration      | Docker Compose |
| Backend            | Flask          |
| Database           | MySQL          |
| Version Control    | Git            |
| Repository Hosting | GitHub         |

---

## 📂 Project Structure

```text
CloudDeploy-CI-CD-Platform/
│
├── Dockerfile
├── docker-compose.yml
├── Jenkinsfile
├── app.py
├── requirements.txt
├── message.sql
│
├── templates/
│   └── index.html
│
└── README.md
```

---

## ☁️ AWS Infrastructure Setup

For deployment, an Ubuntu 22.04 LTS EC2 instance was used.

### Security Group Configuration

| Port | Purpose           |
| ---- | ----------------- |
| 22   | SSH Access        |
| 5000 | Flask Application |
| 8080 | Jenkins Dashboard |

---

## ⚙️ Server Setup

The following dependencies were installed on the EC2 instance:

```bash
sudo apt update && sudo apt upgrade -y

sudo apt install git docker.io docker-compose-v2 -y

sudo systemctl enable docker

sudo systemctl start docker

sudo usermod -aG docker $USER
```

---

## 🧩 Jenkins Setup

Jenkins was installed on the same EC2 instance to automate deployment.

### Steps Performed

* Installed OpenJDK 17
* Added Jenkins Repository
* Installed Jenkins
* Started Jenkins Service
* Configured Jenkins Dashboard
* Installed Suggested Plugins
* Created Jenkins Admin User
* Granted Docker Access to Jenkins

---

## 📦 Application Containerization

### Dockerfile

The Flask application is containerized using a lightweight Python image.

Responsibilities:

* Creates Python Runtime Environment
* Installs Required Dependencies
* Copies Application Source Code
* Exposes Port 5000
* Launches Flask Application

---

### Docker Compose

Docker Compose is used to manage multiple containers.

Services:

* Flask Application Container
* MySQL Database Container

Benefits:

* Service Discovery
* Custom Docker Network
* Persistent Database Storage
* Automatic Restart Policies
* Health Monitoring

---

## 🚀 CI/CD Pipeline

A Jenkins Pipeline was implemented using a Jenkinsfile.

### Pipeline Workflow

```text
1. Pull Latest Code from GitHub

2. Build Docker Image

3. Stop Existing Containers

4. Rebuild Updated Containers

5. Deploy Application

6. Verify Successful Deployment
```

---

## 🔄 Deployment Workflow

Whenever code is pushed to the main branch:

```text
Developer Pushes Code
          │
          ▼
GitHub Repository
          │
          ▼
Jenkins Triggered
          │
          ▼
Clone Latest Code
          │
          ▼
Build Docker Image
          │
          ▼
Docker Compose Deployment
          │
          ▼
Application Updated on AWS
```

---

## 🧪 Testing & Verification

### Check Running Containers

```bash
docker ps
```

### View Container Logs

```bash
docker logs two-tier-app

docker logs mysql
```

### Stop Containers

```bash
docker compose down
```

### Start Containers

```bash
docker compose up -d
```

### Rebuild Application

```bash
docker compose up -d --build
```

---

## 🎯 Key Learning Outcomes

This project provided practical experience with:

* AWS EC2 Management
* Linux Administration
* Docker Containerization
* Docker Compose Orchestration
* Jenkins Automation
* Git & GitHub Workflows
* CI/CD Pipeline Design
* Application Deployment
* Infrastructure Management
* DevOps Best Practices

---

## 📈 Future Improvements

* Kubernetes Deployment
* Terraform Infrastructure Provisioning
* Nginx Reverse Proxy
* SSL/TLS Integration
* Prometheus Monitoring
* Grafana Dashboards
* GitHub Actions CI/CD
* AWS ECS Deployment
* Load Balancer Integration

---

## 👩‍💻 Author

### Aishwarya Verma

Aspiring Cloud & DevOps Engineer

Focused on building scalable cloud infrastructure, deployment automation, containerized applications, and CI/CD solutions.

---

## ⭐ If you found this project useful, consider giving it a star!
