# DevOps Project – Docker Volumes & Docker Compose

## 📌 Project Overview
This project demonstrates the use of Docker Volumes and Docker Compose to deploy and manage an Nginx web server in a clean and automated way.

## 🛠 Tools & Technologies
- Linux (Ubuntu)
- Docker
- Docker Compose (v2)
- Nginx

## 🚀 What I Learned
- Difference between Docker volumes and bind mounts
- Data persistence using Docker volumes
- Running containers using Docker Compose
- Managing container lifecycle using docker compose up/down
- Understanding Compose v2 plugin architecture

## 📂 Project Files
- `docker-compose.yml` – Defines the Nginx service and port mapping
- `README.md` – Project documentation

## ▶️ How to Run the Project

```bash
docker compose up -d

Access in browser:
http://localhost:8085

Stop the services:
docker-compose down

