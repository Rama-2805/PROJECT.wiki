# System Architecture

SmartCampus AI follows a decoupled, multi-service architecture across five functional tiers:

```mermaid
graph TD
    subgraph Client Tier
        Web[Next.js 16 Web Client - Port 3000<br/>React 19 • TailwindCSS • Three.js • Zustand]
    end

    subgraph Gateway & Proxy Tier
        Caddy[Caddy Reverse Proxy - Port 80/443]
        NestAPI[NestJS 11 Enterprise API Gateway - Port 4000<br/>Passport JWT • Prisma 7 • Socket.IO]
    end

    subgraph AI Computer Vision Tier
        FastAPI[FastAPI AI Engine - Port 8000]
        Celery[Celery AI Worker]
        Edge[Edge Agent Simulator / Node]
    end

    subgraph Persistence & Messaging Tier
        Postgres[(PostgreSQL 16 + Prisma)]
        Redis[(Redis 7 Cache & Broker)]
        MQTT[Eclipse Mosquitto MQTT - Port 1883]
        MinIO[(MinIO Object Storage - Port 9000)]
        FAISS[(FAISS IndexFlatIP + metadata.json)]
    end

    Web -->|HTTP / WSS| Caddy
    Caddy -->|/api/*| NestAPI
    Web -->|/api/*| NestAPI
    Web -->|/api/v1/*, /storage/*| FastAPI
    NestAPI -->|Prisma ORM| Postgres
    NestAPI -->|Cache / PubSub| Redis
    NestAPI -->|REST + x-api-key| FastAPI
    FastAPI -->|Async Tasks| Celery
    Celery --> Redis
    FastAPI --> FAISS
    FastAPI --> MinIO
    Edge -->|MQTT Telemetry| MQTT
    NestAPI -->|IoT & Alerts| MQTT
```

## Service Inventory

| Service | Port | Technology | Responsibility |
| :--- | :--- | :--- | :--- |
| **Web Portal (`apps/web`)** | `3000` | Next.js 16, React 19 | Role-based UI for Admins, HODs, Teachers, and Students; live monitoring HUD; 3D digital twin |
| **API Gateway (`apps/api`)** | `4000` | NestJS 11, Prisma 7 | Auth, RBAC, academic rosters, session lifecycle, attendance ingestion, PDF/Excel reports |
| **AI Engine (`apps/ai-service`)** | `8000` | FastAPI, InsightFace, YOLO, FAISS | Face detection, 512D embedding extraction, FAISS matching, HDBSCAN clustering, behavior analysis |
| **AI Worker (`ai-worker`)** | — | Celery 5.4 + Redis | Asynchronous video enrollment & clustering jobs |
| **Edge Agent (`apps/edge-agent`)** | — | Python, Paho MQTT | Local camera pipeline, heartbeat service, offline SQLite buffer during network drops |
| **PostgreSQL** | `5432` | PostgreSQL 16 | Primary multi-tenant relational store |
| **Redis** | `6379` | Redis 7 | Session cache, rate-limit state, Celery broker |
| **Mosquitto** | `1883` / `9001` | Eclipse Mosquitto 2 | MQTT broker for IoT classroom sensors & edge device heartbeats |
| **MinIO** | `9000` / `9001` | MinIO | S3-compatible object storage for media and enrollment artifacts |

## Backend Gateway Modules (`apps/api/src/`)

The NestJS backend is organized into modular feature domains:
- **Core & Security:** `auth`, `users`, `institutions`, `security`, `privacy`, `common` (JWT & RBAC guards), `prisma`
- **Academics:** `campus`, `departments`, `courses`, `subjects`, `classrooms`, `teachers`, `students`
- **Biometrics & Attendance:** `attendance`, `enrollment`, `camera`, `videos`, `storage`
- **Telemetry & Analytics:** `behavior`, `analytics`, `dashboard`, `reports`, `iot`, `mlops`, `mobile`, `demo-requests`

## Multi-Tier RBAC Hierarchy

1. **SUPER_ADMIN** — Global multi-tenant platform provisioning and institution management.
2. **CAMPUS_ADMIN** — Institution settings, camera/room bindings, student/faculty rosters, and RBAC policies.
3. **DEPT_HEAD (HOD)** — Department/section attendance compliance, multi-classroom ledgers, and institutional exports.
4. **INSTRUCTOR / TEACHER** — Starting/stopping attendance sessions, live monitoring HUD, distraction alerts, and candidate cluster assignment.
5. **STUDENT** — Read-only personal attendance ledger, semester compliance metrics, and face profile status.
