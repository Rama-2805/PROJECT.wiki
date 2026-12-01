# Frontend Portals

The web client (`apps/web`) is built with **Next.js 16 (App Router)**, **React 19**, **Tailwind CSS 4**, **Zustand**, **Recharts**, and **React Three Fiber / Three.js**.

## Portal Routes (`apps/web/src/app/`)

### 1. Authentication & Role Routing
- `/login`, `/login/admin`, `/login/teacher`, `/login/microsoft`, `/login-success`
- `/auth/login`, `/auth/register`, `/auth/forgot-password`
- Role-based middleware (`src/middleware.ts`) isolates Admin, HOD, Teacher, and Student routes.

### 2. Admin & HOD Operations (`/dashboard/*`)
- **Overview & System:** `/dashboard`, `/dashboard/hod`, `/dashboard/system`, `/dashboard/settings`, `/dashboard/pricing`
- **Live Operations:** `/dashboard/live-monitoring`, `/dashboard/attendance`, `/dashboard/attendance/session`, `/dashboard/behavior-analytics`
- **Biometrics & Rosters:** `/dashboard/face-enrollment`, `/dashboard/students`, `/dashboard/students/[id]`, `/dashboard/students/import`, `/dashboard/teachers`
- **Academics & Spaces:** `/dashboard/departments`, `/dashboard/courses`, `/dashboard/subjects`, `/dashboard/classrooms`, `/dashboard/academic/timetable`
- **3D Digital Twin & IoT:** `/dashboard/digital-twin`, `/dashboard/autonomous-campus`, `/dashboard/devices`, `/dashboard/devices/[deviceId]`
- **Analytics & Reports:** `/dashboard/analytics`, `/dashboard/reports`
- **AI & MLOps Suite:** `/dashboard/ai-models`, `/dashboard/ai-datasets`, `/dashboard/ai-annotations`, `/dashboard/ai-evaluation`, `/dashboard/ai-feedback`, `/dashboard/ai-deployment`, `/dashboard/ai-edge-models`, `/dashboard/ai-monitoring`, `/dashboard/ai-governance`, `/dashboard/ai-research`, `/dashboard/ai-synthetic`, `/dashboard/ai-vision`, `/dashboard/ai-brain`

### 3. Instructor / Teacher Portal (`/teacher/*`)
- `/teacher/dashboard` — Active lecture summary and quick session launch
- `/teacher/live-monitoring` — Real-time classroom HUD with live attendee feed and distraction alerts
- `/teacher/attendance` — Session attendance ledger and manual verification overrides
- `/teacher/candidates` — Unsupervised HDBSCAN cluster review & one-click student assignment
- `/teacher/unknown-faces` — Unidentified visitor/face crop review
- `/teacher/students`, `/teacher/reports`, `/teacher/profile`

### 4. Student Self-Service Portal (`/student/dashboard/*`)
- `/student/dashboard` — Personal attendance overview
- `/student/dashboard/attendance` — Read-only monotonic attendance ledger & percentage tracking
- `/student/dashboard/face-profile` — Biometric enrollment status
- `/student/dashboard/notifications`, `/student/dashboard/profile`
