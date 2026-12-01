# API & Integration

## Service-to-Service Communication

1. **Web Client -> NestJS Gateway (`:4000/api/*`):**
   - Authenticated via `Authorization: Bearer <JWT>` (HTTP-only cookies / Passport JWT).
   - Real-time updates pushed over **Socket.IO** WebSockets.
2. **NestJS Gateway <-> FastAPI AI Service (`:8000/api/v1/*`):**
   - Authenticated via internal service header `x-api-key: <INTERNAL_API_KEY>`.
   - **Attendance Ingestion Contract:** When the AI engine confirms a student track (`>= 5.0 s`), it `POST`s to `${BACKEND_API_URL}/api/attendance/ingest` with:
     ```json
     {
       "sessionId": "<canonical_session_id>",
       "studentId": "<USN>",
       "studentName": "<name>",
       "confidence": 0.94,
       "cameraId": "<camera_id>",
       "method": "FACE_RECOGNITION"
     }
     ```
   - Only on HTTP `200`/`201` does the AI engine mark the student in `active_sess["marked_students"]` and broadcast `ATTENDANCE_MARKED` via WebSockets.
3. **Edge Agent -> Mosquitto MQTT (`:1883`):**
   - Publishes device heartbeats, camera status, and environmental sensor telemetry; buffers offline events to local SQLite if connectivity drops.
4. **Object & Vector Storage:**
   - **MinIO (`:9000`):** S3-compatible storage for uploaded enrollment videos and media assets.
   - **FAISS (`vectors/`):** Local `face_index.faiss` + `metadata.json` for sub-millisecond in-memory similarity search.

## WebSocket Events

| Event | Trigger | Payload Highlights |
| :--- | :--- | :--- |
| `STUDENT_RECOGNIZED` | Face matched above `rec_thresh` (`0.46`) | `usn`, `name`, `confidence`, `camera_id`, `track_id`, `match_status: "RECOGNIZED"` |
| `ATTENDANCE_MARKED` | Backend `/api/attendance/ingest` returns `200`/`201` | `attendance_id`, `usn`, `session_id`, `confidence`, `timestamp`, `match_status: "CONFIRMED"` |
| Behavior Alerts | Drowsiness (`> 10 s`) or phone usage (`> 5 s`) | Student USN (if identified), alert type, duration, camera ID |
