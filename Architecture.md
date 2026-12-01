# System Architecture

SmartCampus AI is built as a modular monorepo organized across five functional tiers:

1. **Perception Tier:** Overhead 1080p surveillance video feeds capturing continuous classroom scenes at 25–30 FPS (35° downward perspective).
2. **Edge Vision Engine (`apps/ai-service`):** Python FastAPI microservice (Port `8000`) performing Laplacian blur filtering, SCRFD / YOLO26-Face detection, 5-landmark affine alignment, 512D ArcFace embedding extraction, FAISS search, HDBSCAN clustering, and YOLO behavioral inference.
3. **Enterprise API Gateway (`apps/api`):** NestJS 11 + TypeScript gateway (Port `4000`) providing JWT authentication, RBAC guards, Prisma 7 ORM, attendance session lifecycle management, report generation, and Socket.IO WebSocket broadcasting.
4. **Persistence Tier:** PostgreSQL 16 (relational rosters, sessions, audit logs), Redis 7 (cache, pub/sub, Celery queues), Eclipse Mosquitto MQTT (IoT telemetry), MinIO (object storage), and in-memory FAISS `IndexFlatIP`.
5. **Web Application (`apps/web`):** Next.js 16 (React 19, Tailwind CSS, Three.js) dashboard offering portals for Admins, HODs, Teachers, and Students (Port `3000`).

## Microservice Communication Matrix

| Service | Port | Technology | Protocol | Responsibility |
| :--- | :--- | :--- | :--- | :--- |
| **Web Client Portal** | `3000` | Next.js 16, React 19, TailwindCSS | HTTP / WSS | Role-based dashboards, live HUD, candidate review, 3D digital twin |
| **Enterprise API Gateway** | `4000` | NestJS 11, TypeScript, Prisma 7 | HTTP REST / Socket.IO | Auth, RBAC, attendance ingestion, PDF/Excel reports |
| **Computer Vision Engine** | `8000` | Python, FastAPI, PyTorch, FAISS | HTTP REST / MJPEG | Face detection, tracking, 512D vector search, behavior telemetry |
| **Primary Database** | `5432` | PostgreSQL 16 | TCP SQL | Multi-tenant schema: institutions, users, attendance, audit logs |
| **Cache & Broker** | `6379` | Redis 7 | RESP | Session state, rate limiting, Celery task queue |
| **IoT Broker** | `1883` | Eclipse Mosquitto | MQTT | Classroom sensor telemetry & edge device heartbeats |

## Enterprise Multi-Tier RBAC

- **SUPER_ADMIN:** Global multi-tenant platform oversight and provisioning.
- **CAMPUS_ADMIN:** Institution settings, camera bindings, rosters, and RBAC policies.
- **DEPT_HEAD (HOD):** Section-wide attendance compliance, multi-classroom ledgers, and CSV/PDF/Excel exports.
- **INSTRUCTOR / TEACHER:** Live attendance sessions, classroom HUD, distraction alerts, and candidate identity approval.
- **STUDENT:** Read-only personal attendance history, compliance percentages, and face profile status.
