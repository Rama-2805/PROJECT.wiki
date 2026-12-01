# Setup & Deployment

## Prerequisites

- **Node.js:** `v20.x` or higher
- **Python:** `3.10` – `3.12`
- **Docker & Docker Compose:** Installed and running

## Local Development Quickstart

### 1. Clone & Configure Environment
```bash
git clone https://github.com/Rama-2805/PROJECT.git
cd PROJECT
cp .env.example .env
```

### 2. Start Core Infrastructure Containers
Starts PostgreSQL 16, Redis 7, Eclipse Mosquitto MQTT, and MinIO:
```bash
docker compose -f docker-compose.dev.yml up -d postgres redis mqtt minio
```
*(Or via npm: `npm run docker:dev`)*

### 3. Install Dependencies
```bash
# Install Node workspace dependencies (root, apps/api, apps/web)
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
# Or use the interactive cross-platform launcher:
node run.js
```

Local Endpoints:
- **Web Portal:** `http://localhost:3000`
- **NestJS API Gateway:** `http://localhost:4000`
- **FastAPI AI Engine:** `http://localhost:8000` (OpenAPI docs at `http://localhost:8000/docs`)

## Production Docker Compose (`docker-compose.yml`)

The production compose stack includes `postgres`, `redis`, `mqtt`, `minio`, `api`, `web`, `ai-engine`, `ai-worker` (Celery), plus optional `edge-simulator` and `monitoring` (`prometheus`, `grafana`) profiles, fronted by `deploy/Caddyfile`:

```bash
# Validate configuration
docker compose --env-file .env -f docker-compose.yml config --quiet

# Launch core production stack
docker compose --env-file .env up -d --build
```

## Pre-Seeded Staging Accounts

| Role | Staging Email | Password | Dashboard |
| :--- | :--- | :--- | :--- |
| **Campus Admin** | `admin@vemanait.edu.in` | `admin@123` | `/dashboard` |
| **Department Head (CSE)** | `ramakrishna@vemanait.edu.in` | `csehod@vemana` | `/dashboard` |
| **Faculty / Instructor** | `kalaiselvis@vemanait.edu.in` | `teacher@vemana` | `/teacher/dashboard` |
| **Student** | `manjunathar.cs2023@vemanait.edu.in` | `1VI23CS058@VEMANA` | `/student/dashboard` |
