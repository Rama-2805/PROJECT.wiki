# AI Pipeline & Biometrics

The computer vision engine (`apps/ai-service`) is a FastAPI microservice responsible for real-time face detection, alignment, metric embedding extraction, FAISS matching, unsupervised clustering, and behavioral analysis.

## Models & Artifacts (`apps/ai-service/`)

| Asset | Purpose |
| :--- | :--- |
| `models/buffalo_l/` | InsightFace `buffalo_l` bundle: **SCRFD-10G** face detector, **ArcFace ResNet** 512D embedder, and **genderage** attribute model |
| `models/yolo26s-face.pt` | YOLO26-S-Face detector for hybrid/small-face classroom detection |
| `yolov8n.pt` / `yolo11n.pt` | Quantized YOLO object detectors for mobile phone detection & posture/person analysis |
| `yunet.onnx` | Lightweight YuNet face detector fallback |
| `vectors/face_index.faiss` | Active FAISS `IndexFlatIP` inner-product cosine similarity index (`d = 512`) |
| `vectors/metadata.json` | Maps FAISS integer IDs to student USNs |

## FastAPI Routers (`apps/ai-service/app/api/`)

- `attendance.py` — Start/stop attendance sessions, live session status, frame ingestion, roster binding
- `camera.py` & `websocket.py` — MJPEG live camera streams and WebSocket event broadcasting
- `enrollment.py`, `session_enrollment.py`, `video_enrollment.py` — Video-based enrollment, candidate cluster assignment, and live FAISS index sync
- `clusters.py`, `unknown_faces.py` — Unsupervised HDBSCAN clustering, representative crop inspection, unknown face pool
- `learning.py`, `optimizer.py` — Continuous learning candidate capture and weekly FAISS index optimization
- `analytics.py`, `health.py` — Pipeline diagnostics and `/health` readiness endpoint
- `behavior/routes.py`, `dashboard/routes.py`, `grounding/routes.py` — Behavioral alerts, dashboard stats, and visual grounding

## Core Services (`apps/ai-service/app/services/`)

| Service | Responsibility |
| :--- | :--- |
| `attendance_engine.py` | Orchestrates frame processing, quality gates, FAISS matching, gender gate, spatial exclusivity, 5.0 s visibility rule, and confirmed backend persistence |
| `faiss_service.py` | Manages atomic FAISS index persistence, L2-normalized `IndexFlatIP` top-K search, duplicate filtering, and `FACE_INDEX_PATH` test isolation |
| `combined_detector.py` / `face_detector.py` / `yolo26_detector.py` | Hybrid SCRFD + YOLO26 face localization with 5-point landmarks |
| `face_quality_service.py` / `mediapipe_face_quality.py` | Laplacian blur variance ($\sigma^2 \ge 100$), brightness, aspect ratio, and head pose filtering |
| `embedding_service.py` | 5-point affine face alignment ($112 \times 112$) and 512D ArcFace embedding generation |
| `face_tracker.py` | Spatial-temporal multi-object tracking across frames with confidence history |
| `face_clustering.py` | HDBSCAN/DBSCAN density clustering for unknown student discovery |
| `enrollment_service.py` / `student_learning_service.py` / `weekly_optimizer.py` | Candidate image harvesting, incremental enrollment, and index deduplication |
| `security_service.py` | AES/Fernet embedding encryption and internal API key verification |

## Safety & Accuracy Invariants

1. **Laplacian Blur Gate:** Discards frames/crops with $\sigma^2(\nabla^2 I) < 100$ before embedding extraction.
2. **Section-Scoped Matching:** Queries are restricted to `section_usns ∩ faiss_enrolled_usns`; empty rosters reject all faces with zero global fallback.
3. **1-to-1 Frame Spatial Exclusivity:** Prevents two bounding boxes in the same frame from claiming the same student USN.
4. **Biometric Gender Gate:** Rejects matches where InsightFace `genderage` conflicts with the student's database gender.
5. **Ambiguity Margin Rejection:** Rejects near-tie top-2 FAISS candidates when `score_1 - score_2 < margin_ambiguity_threshold` (`0.008`).
6. **5-Second Visibility & Confirmed Persistence:** Requires `track_duration >= 5.0` seconds; `marked_students` and `ATTENDANCE_MARKED` WebSocket events are emitted **only** after NestJS `/api/attendance/ingest` returns HTTP `200`/`201`.
7. **Monotonic Attendance Latch:** Once confirmed in a session, a student's presence never drops during transient occlusions.
