# Setup & Deployment

## Prerequisites

- **Node.js:** `v20.x` or higher
- **Python:** `3.10` – `3.12`
- **Docker & Docker Compose:** Installed and running

## Quickstart (Local Development)

### 1. Clone & Configure Environment
```bash
git clone https://github.com/Rama-2805/PROJECT.git
cd PROJECT
cp .env.example .env
```

### 2. Start Core Infrastructure
Start PostgreSQL, Redis, MQTT, and MinIO:
```bash
docker compose -f docker-compose.dev.yml up -d postgres redis mqtt minio
```

### 3. Install Dependencies
```bash
# Install Node workspace dependencies (root, API, Web)
npm install

# Set up Python virtual environment for AI service
cd apps/ai-service
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cd ../..
```

### 4. Run All Services Concurrently
```bash
npm run dev:all
```

Service URLs:
- **Web Portal:** `http://localhost:3000`
- **NestJS API Gateway:** `http://localhost:4000`
- **FastAPI AI Engine:** `http://localhost:8000` (Swagger docs at `/docs`)

## Production Deployment

Validate and launch the full containerized stack (including Caddy reverse proxy, Celery AI worker, and optional Prometheus/Grafana monitoring):
```bash
docker compose --env-file .env -f docker-compose.yml config --quiet
docker compose --env-file .env up -d --build
```

## Pre-Seeded Staging Accounts

| Role | Staging Email | Password | Dashboard |
| :--- | :--- | :--- | :--- |
| **Campus Admin** | `admin@vemanait.edu.in` | `admin@123` | `/dashboard` |
| **Department Head (CSE)** | `ramakrishna@vemanait.edu.in` | `csehod@vemana` | `/dashboard` |
| **Faculty / Instructor** | `kalaiselvis@vemanait.edu.in` | `teacher@vemana` | `/teacher/dashboard` |
| **Student** | `manjunathar.cs2023@vemanait.edu.in` | `1VI23CS058@VEMANA` | `/student/dashboard` |
