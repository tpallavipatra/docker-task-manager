# Docker Task Manager

A production-style Task Manager API built with FastAPI, PostgreSQL, Docker Compose, and Nginx.

## Tech Stack

- FastAPI
- PostgreSQL
- SQLAlchemy
- Docker
- Docker Compose
- Nginx
- Adminer

## Features

- REST API for task management
- PostgreSQL database
- Persistent Docker volume
- Health checks
- Reverse proxy using Nginx
- Non-root Docker container
- Environment variables using `.env`

## Project Structure

```
docker-task-manager/
├── app/
├── nginx/
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .gitignore
└── README.md
```
