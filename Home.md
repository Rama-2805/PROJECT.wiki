# SmartCampus AI Wiki

Welcome to the **SmartCampus AI** documentation wiki — an edge-native biometric identity, unsupervised candidate clustering, and classroom behavior monitoring platform.

## Overview

SmartCampus AI modernizes classroom attendance and engagement monitoring using standard overhead 1080p surveillance cameras and on-premises edge compute. It replaces manual roll calls and physical fingerprint queues with zero-contact computer vision pipelines while keeping all biometric data strictly within campus boundaries.

## Core Capabilities

- **Real-Time Multi-Face Biometrics:** Concurrent identification of 60+ individuals at 25+ FPS using SCRFD / YOLO26-Face localization, 5-point affine alignment, and 512-dimensional ArcFace embeddings.
- **Sub-Millisecond Vector Search:** In-memory FAISS `IndexFlatIP` cosine similarity matching bounded to enrolled section rosters.
- **Unsupervised Identity Clustering:** HDBSCAN/DBSCAN clustering of unknown face tracks into candidate profiles for one-click faculty assignment.
- **Bijective Conflict Prevention:** Mathematical conflict engine ensuring no student USN maps to multiple active biometric clusters.
- **Behavioral Telemetry:** Real-time detection of sustained drowsiness (`> 10 s`) and unauthorized mobile phone usage (`> 5 s`) dispatched via WebSockets.
- **Multi-Tier RBAC & Reporting:** Role-isolated portals for Campus Admins, Department Heads (HODs), Instructors, and Students with PDF/Excel audit exports.

## Wiki Pages

| Page | Description |
| :--- | :--- |
| **[System Architecture](Architecture)** | Five-tier service topology, communication matrix, and RBAC hierarchy |
| **[AI Pipeline & Biometrics](AI-Pipeline-and-Biometrics)** | Detection, alignment, ArcFace, FAISS, HDBSCAN, and behavioral analytics |
| **[Setup & Deployment](Setup-and-Deployment)** | Local development, Docker Compose, environment configuration, and staging accounts |
| **[Benchmarks & Validation](Benchmarks-and-Validation)** | Classroom 408 empirical metrics and automated test suites |
