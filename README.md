# Docker Nginx Website Deployment

## 📌 Project Overview

This project demonstrates how to containerize a static HTML website using Docker and deploy it with the Nginx web server. A custom Docker image is built from a Dockerfile and the website is accessed through a Docker container.

---

## 🚀 Architecture

HTML Website
↓
Dockerfile
↓
Docker Image
↓
Docker Container
↓
Nginx Web Server
↓
Browser

---

## 📂 Project Structure

docker-nginx-website/

├── index.html

├── style.css

├── Dockerfile

└── README.md

---

## 🛠️ Technologies Used

- AWS EC2 (Ubuntu)
- Docker
- Nginx
- HTML
- CSS

---

## 📋 Prerequisites

- Ubuntu EC2 Instance
- Docker Installed
- Port 8080 Allowed in Security Group

---

## ⚙️ Build Docker Image

```bash
docker build -t website:v1 .
```

## ▶️ Run Docker Container

```bash
docker run -d --name website -p 8080:80 website:v1
```

## 🔍 Verify Running Container

```bash
docker ps
```

## 📜 View Container Logs

```bash
docker logs website
```

## 💻 Access Container

```bash
docker exec -it website bash
```

## 🌐 Access Website

```
http://<EC2-Public-IP>:8080
```

---

## 📚 Skills Learned

- Dockerfile Creation
- Docker Image Build
- Docker Container Management
- Nginx Deployment
- Port Mapping
- Docker Logs
- Docker Exec
- AWS EC2 Deployment

---

## 🎯 Project Outcome

Successfully deployed a static website inside a Docker container using the Nginx web server on an AWS EC2 instance.
