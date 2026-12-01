# Benchmarks & Validation

## Empirical Performance Benchmarks (Classroom 408 Testbed)

Evaluated on 1080p overhead classroom video sequences (35° downward camera angle, 40 attendee profiles out of 59 enrolled, 131 master department profiles) on an 8-core CPU / 32 GB RAM / NVIDIA GeForce RTX 3060 (12 GB VRAM) workstation:

| Evaluation Metric | SmartCampus Measured | Target / Baseline |
| :--- | :--- | :--- |
| **Face Recognition Accuracy** | `98.6%` (avg cosine sim `0.81`) | `> 95.0%` |
| **FAISS Vector Search Latency (`IndexFlatIP`)** | `1.2 ms` | `< 10.0 ms` |
| **End-to-End Pipeline Latency** | `42 ms / frame` | `< 100 ms` |
| **Laplacian Blur Rejection Rate (`variance < 100`)** | `94.2%` | `> 90.0%` |
| **Runaway Ghost Detections** | `0 (100% Suppressed)` | Eliminated (139 phantom -> 14 actual visitors) |
| **Mobile Phone Usage Recall (`> 5 s`)** | `89.2%` | `> 80.0%` |
| **Posture / Drowsiness Recall (`> 10 s`)** | `91.5%` | `> 85.0%` |

## Automated Validation Commands

### Backend API (`apps/api`)
```bash
cd apps/api
npx tsc --noEmit
npx prisma validate
npm run build
npm test
```

### Frontend Web (`apps/web`)
```bash
cd apps/web
npx tsc --noEmit
npm test
npm run build
```

### AI Service (`apps/ai-service`)
Tests use isolated `test_vectors/` and `test_storage/` paths so active `vectors/` files are never modified during test runs:
```bash
cd apps/ai-service
.venv/bin/pytest app/tests/ tests/ -q
```

### Health Endpoints
```bash
curl -s http://localhost:8000/health
curl -s http://localhost:4000/api/health
curl -s http://localhost:8000/api/v1/attendance/live-session-status
```
