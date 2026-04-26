# Express App (Dockerized)

> This application is based on the TurboVets DevOps assessment starter project and has been extended with Docker, CI/CD, and production deployment capabilities.

## Overview

This is a simple Express.js + TypeScript application used to demonstrate containerization and local development setup.

The application exposes a health check endpoint:

/health

---

## Features

- Express.js server written in TypeScript
- Dockerized for consistent runtime
- Multi-stage Docker build for smaller image size
- Docker Compose for local development
- Health check endpoint

---

## Project Structure

app/
├── src/
│   └── index.ts
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── package.json
└── tsconfig.json

---

## Prerequisites

- Docker
- Docker Compose

---

## Running Locally

From the app/ directory:

docker compose up --build

---

## Access the Application

curl http://localhost:3000/health

Expected response:

{
  "status": "ok",
  "service": "tv-devops-assessment"
}

---

## Dockerfile

The Dockerfile uses a multi-stage build:

Stage 1 (Build):
- Install dependencies
- Compile TypeScript

Stage 2 (Production):
- Copy compiled output only
- Install production dependencies
- Smaller and secure image

---

## docker-compose.yml

Used for local development:
- Builds the image
- Runs container
- Exposes port 3000

---

## .dockerignore

Excludes unnecessary files such as:
- node_modules
- logs
- local files

---

## Development Notes

- App runs on port 3000
- Stateless design
- Ready for container platforms like ECS

---

## CI Integration

Validated using GitHub Actions:
- Dependency install
- Build verification
- Docker build
- Security scan (Trivy)

---

## Design Decisions

- TypeScript for maintainability
- Docker for consistency
- Multi-stage build for efficiency
- Health endpoint for monitoring
