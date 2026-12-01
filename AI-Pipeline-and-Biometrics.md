# AI Pipeline & Biometrics

## 1. Live Attendance Pipeline

Implemented in `apps/ai-service/app/services/attendance_engine.py`:

1. **CLAHE & Blur Filtering:** Frames with Laplacian variance below `100` ($\sigma^2(\nabla^2 I) < 100$) are discarded to suppress motion blur before deep inference.
2. **Face Localization:** SCRFD-10G / YOLO26-S-Face detects bounding boxes and 5 facial landmarks (eyes, nose tip, mouth corners).
3. **Affine Alignment & Embedding:** Faces are affine-aligned to $112 \times 112$ pixels and encoded into L2-normalized 512-dimensional vectors using ArcFace ResNet.
4. **Section-Scoped FAISS Search:** Matching via FAISS `IndexFlatIP` is strictly restricted to the intersection of the active class roster and enrolled FAISS vectors:
   `candidates = section_usns ∩ faiss_enrolled_usns`
   If a session has an empty roster, all faces are rejected as unknown (no global fallback).
5. **Biometric Gender Gate:** InsightFace `genderage` attributes are cross-checked against student records to prevent cross-gender false positives.
6. **1-to-1 Frame Spatial Exclusivity:** Two bounding boxes in the same frame cannot claim the same student USN; the lower-confidence track is demoted.
7. **Confirmed Persistence Ordering:** `ATTENDANCE_MARKED` WebSocket broadcasts and session `marked_students` updates occur **only** after the NestJS `/api/attendance/ingest` endpoint confirms persistence (`200`/`201`).

## 2. Unsupervised Identity Clustering & Self-Enrollment

Implemented in `apps/ai-service/app/api/session_enrollment.py` and `apps/ai-service/app/services/face_clustering.py`:

- Unknown face tracks are harvested into an unassigned pool and clustered using **HDBSCAN / DBSCAN** based on cosine distance.
- Dense clusters are surfaced in the Teacher Candidate Review UI (`/teacher/candidates`) with quality-ranked representative crops.
- **Conflict Prevention Engine:** Enforces strict bijectivity (`Card(S ∩ C) <= 1`) so a student USN cannot be assigned to multiple active biometric clusters.
- **Zero-Downtime Sync:** Approved clusters are inserted directly into the running FAISS index without restarting the AI service.

## 3. Real-Time Behavioral Telemetry

Implemented in `apps/ai-service/app/behavior/`:

- **Attentive & Engaged:** Upright posture and forward gaze (`80%–98%` attention score).
- **Sustained Drowsiness:** Head-down resting posture sustained for `> 10 seconds` (`< 35%` attention score).
- **Mobile Phone Distraction:** Quantized YOLO object detection identifying phones held at desk level for `> 5 seconds`.
- **Alert Dispatch:** Real-time alerts are pushed over WebSockets to the active instructor HUD and aggregated for HOD/Admin analytics.
