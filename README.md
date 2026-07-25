# 🚀 Docker Task Manager

A production-style Task Manager REST API built with **FastAPI**, **PostgreSQL**, **Docker Compose**, and **Nginx**.

## 📌 Overview

This project demonstrates how to build, containerize, and orchestrate a backend application using modern DevOps practices.

The application provides REST APIs for managing tasks while using PostgreSQL as the database, Docker Compose for orchestration, and Nginx as a reverse proxy.

---

## 🛠️ Tech Stack

- Python 3.12
- FastAPI
- SQLAlchemy
- PostgreSQL
- Docker
- Docker Compose
- Nginx
- Adminer
- Git & GitHub

---

## ✨ Features

- REST API
- PostgreSQL database
- SQLAlchemy ORM
- Dockerized application
- Docker Compose orchestration
- Nginx reverse proxy
- Health checks
- Persistent Docker volume
- Custom Docker network
- Non-root Docker container
- Environment variables using `.env`

---

## 📁 Project Structure

```
docker-task-manager/
│
├── app/
│   ├── database.py
│   ├── main.py
│   ├── models.py
│   └── requirements.txt
│
├── nginx/
│   └── default.conf
│
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .gitignore
└── README.md
```

---

## 🚀 How to Run

### Clone the repository

```bash
git clone https://github.com/tpallavipatra/docker-task-manager.git
cd docker-task-manager
```

### Create the environment file

Create a `.env` file with:

```env
POSTGRES_USER=taskuser
POSTGRES_PASSWORD=taskpassword
POSTGRES_DB=taskdb
DATABASE_URL=postgresql://taskuser:taskpassword@db:5432/taskdb
```

### Start the application

```bash
docker compose up --build -d
```

---

## 🌐 Services

| Service | URL |
|---------|-----|
| FastAPI | http://localhost:8000 |
| Swagger UI | http://localhost:8082/docs |
| Adminer | http://localhost:8081 |

---

## 📚 Skills Demonstrated

- Docker
- Docker Compose
- FastAPI
- PostgreSQL
- SQLAlchemy
- Linux
- Nginx
- Git
- GitHub

---

## 👩‍💻 Author

**Pallavi Patra**

GitHub: https://github.com/tpallavipatra
