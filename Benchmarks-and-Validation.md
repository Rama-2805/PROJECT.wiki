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

## Automated Test & Build Validation

### Backend API (`apps/api`)
- **TypeCheck & Prisma:** `cd apps/api && npx tsc --noEmit && npx prisma validate`
- **Build & Jest Unit Tests:** `cd apps/api && npm run build && npm test` (12 suites, 75 tests)

### Frontend Web (`apps/web`)
- **TypeCheck & Vitest Unit Tests:** `cd apps/web && npx tsc --noEmit && npm test` (6 files, 39 tests)
- **Production Build:** `cd apps/web && npm run build`

### AI Service (`apps/ai-service`)
- **Pytest Suites:** `cd apps/ai-service && .venv/bin/pytest app/tests/ tests/ -q` (132 passed, 3 skipped)
- **Vector Test Isolation:** Both `app/tests/conftest.py` and `tests/conftest.py` set `FACE_INDEX_PATH=test_vectors/face_index.faiss` and `METADATA_PATH=test_vectors/metadata.json` so active `vectors/` files are never overwritten by tests.

### Service Health Checks
```bash
curl -s http://localhost:8000/health
curl -s http://localhost:4000/api/health
curl -s http://localhost:8000/api/v1/attendance/live-session-status
```
