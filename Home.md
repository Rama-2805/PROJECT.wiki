# SmartCampus AI — Project Wiki

**SmartCampus AI** is a self-contained, edge-native platform for automated facial biometric attendance, unsupervised student identity discovery, real-time classroom behavior analytics, IoT device telemetry, and 3D spatial digital twins.

## Why SmartCampus AI?

- **Eliminates Manual Roll Call:** Replaces 12–15 minute manual attendance sheets and entryway fingerprint queues with touchless, multi-face recognition from standard 1080p overhead classroom cameras.
- **Zero-Manual-Photo Enrollment:** Uses unsupervised HDBSCAN/DBSCAN clustering on ambient classroom footage to group recurring student face tracks into candidate profiles for one-click faculty assignment.
- **Privacy-First Edge Processing:** Executes all video decoding, face detection, alignment, and 512D metric embedding extraction locally on-premises; no raw student video leaves campus boundaries.
- **Mathematically Guaranteed Identity Integrity:** Enforces bijective identity-to-cluster assignment (`Card(S ∩ C) <= 1`), 1-to-1 frame spatial exclusivity, gender consistency gating, and confirmed-persistence WebSocket broadcasting.

## Monorepo Map

| Directory | Role | Primary Stack |
| :--- | :--- | :--- |
| `apps/web` | Multi-role web portal, live monitoring HUD, candidate studio, 3D digital twin | Next.js 16, React 19, TailwindCSS 4, Three.js, Zustand |
| `apps/api` | Enterprise API gateway, auth/RBAC, session lifecycle, reports, WebSockets | NestJS 11, TypeScript, Prisma 7, PostgreSQL 16, Socket.IO |
| `apps/ai-service` | Computer vision engine, FAISS vector search, HDBSCAN clustering, behavior detector | Python, FastAPI, InsightFace, PyTorch/YOLO, FAISS, Celery |
| `apps/edge-agent` | Edge camera/sensor agent, MQTT telemetry, offline SQLite buffering | Python, Paho MQTT |
| `packages/shared` | Shared TypeScript types, Zod schemas, and enums across JS/TS apps | TypeScript |
| `deploy` | Production reverse proxy & observability stack | Caddyfile, Mosquitto, Prometheus, Grafana |
| `scripts` | Database init SQL, backup shell, video enrollment & setup utilities | Bash, SQL, Python, Node.js |
| `vectors` | Active FAISS index (`face_index.faiss`) & USN mapping (`metadata.json`) | FAISS `IndexFlatIP`, JSON |

## Wiki Navigation

| Page | Contents |
| :--- | :--- |
| **[System Architecture](Architecture)** | 5-tier topology, communication matrix, NestJS modules, Edge Agent, and RBAC |
| **[Database Schema](Database-Schema)** | PostgreSQL + Prisma models across multi-tenancy, biometrics, attendance, behavior, IoT, and MLOps |
| **[AI Pipeline & Biometrics](AI-Pipeline-and-Biometrics)** | FastAPI routers, CV services, models (`buffalo_l`, `yolo26s-face.pt`, `yolov8n.pt`, `yunet.onnx`), invariants |
| **[Frontend Portals](Frontend-Portals)** | Admin/HOD, Teacher, and Student App Router pages, auth guards, and 3D digital twin |
| **[API & Integration](API-and-Integration)** | Gateway/AI REST contracts, WebSocket events, MQTT telemetry, and MinIO storage |
| **[Setup & Deployment](Setup-and-Deployment)** | Local dev (`run.js`), Docker Compose dev/prod profiles, Caddy, and staging accounts |
| **[Benchmarks & Validation](Benchmarks-and-Validation)** | Classroom 408 empirical benchmarks and automated test suites (API, Web, AI) |
