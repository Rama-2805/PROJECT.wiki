# Database Schema

SmartCampus AI uses **PostgreSQL 16** managed by **Prisma 7** (`apps/api/prisma/schema.prisma`) as its authoritative relational store, paired with a local SQLite failover database (`smartcampus_dev.db`) in the AI service for edge resilience during network interruptions.

## Schema Domains (`apps/api/prisma/schema.prisma`)

### 1. Multi-Tenancy, Auth & RBAC
- `Institution`, `InstitutionSettings` — Tenant root, plan tier (`InstitutionPlan`), status (`InstitutionStatus`).
- `User`, `Role`, `UserRole`, `Permission`, `RolePermission`, `Session` — Argon2-hashed credentials, JWT refresh sessions, and fine-grained RBAC permissions.
- `AuditLog`, `Notification`, `DemoRequest` — Immutable security/audit trail and role-filtered notifications.

### 2. Academic & Spatial Hierarchy
- `Campus`, `Building`, `Room`, `Classroom` — Physical campus topology for 3D digital twin and camera mapping.
- `Department`, `Course`, `Subject`, `ClassSchedule`, `ClassSession` — Academic structure, timetables, and scheduled lectures.
- `Teacher`, `Student`, `Parent`, `StudentParent` — Faculty and student profiles (USN, department, semester, section, gender).

### 3. Biometrics & Unsupervised Enrollment
- `EnrollmentSession`, `EnrollmentVideo`, `EnrollmentJob`, `EnrollmentHistory`, `EnrollmentAudit` — Video upload tracking and job lifecycle.
- `FaceCluster`, `StudentCluster`, `ClusterImage`, `ClusterAssignment`, `UnknownCluster` — Unsupervised HDBSCAN clusters and instructor-to-USN assignments.
- `FaceProfile`, `FaceEmbedding`, `FaceImage`, `UnknownFace` — Enrolled biometric profiles, encrypted 512D embeddings, and unassigned unknown crops.

### 4. Attendance & Behavioral Telemetry
- `AttendanceSession`, `AttendanceRecord`, `AttendanceCorrection`, `FaceRecognitionEvent` — Session-scoped attendance ledgers with confidence scores, timestamps, and verification methods (`FACE_RECOGNITION`, manual overrides).
- `BehaviorEvent`, `EngagementRecord`, `BehaviorAlert` — Real-time drowsiness, mobile phone distraction, and posture/engagement metrics.

### 5. Edge IoT & MLOps
- `Device`, `DeviceLocation`, `DeviceHeartbeat`, `DeviceLog`, `DeviceCommand`, `DeviceAlert`, `EventStream` — Edge camera/sensor health, MQTT commands, and telemetry streams.
- `AIModel`, `AIDataset`, `DatasetVersion`, `AIExperiment`, `AITrainingJob`, `AIAnnotation`, `AIFeedback`, `ModelEvaluation` — Model registry, dataset versioning, evaluation metrics, and human-in-the-loop feedback.
- `AnalyticsSnapshot`, `StudentRiskProfile`, `DepartmentAnalytics`, `AIInsight`, `Report`, `AIAgent`, `AgentConversation` — Aggregated analytics and generated PDF/Excel reports.
