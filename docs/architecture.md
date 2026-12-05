# Architecture & Data Flow Notes

## 1. Why Split `.NET 10` and `Python FastAPI`?

| Concern | Chosen Runtime | Rationale |
|---|---|---|
| Core domain, transactions, auth, SignalR | **.NET 10 + EF Core 10 + Azure SQL** | Strong typing, Clean Architecture boundaries, high-throughput async I/O, native SignalR Hubs |
| Face embeddings, CV, LLM calls | **Python FastAPI (`ai-service`)** | Native ecosystem access to **DeepFace (Facenet)**, **OpenCV**, **YOLOv8**, and **Gemini 2.5 Flash** SDKs |
| Robot <-> Cloud messaging | **MQTT (HiveMQ Broker)** | Lightweight pub/sub protocol resilient over store Wi-Fi for **ROS 2** telemetry and mission commands |

## 2. End-to-End Flows

### A. Autonomous Patrol & Shelf Audit Flow
1. Staff triggers a patrol mission from the dashboard via REST / SignalR.
2. `.NET 10` Infrastructure layer publishes a `NAVIGATE_WAYPOINTS` command over **HiveMQ MQTT** to the robot.
3. The **ROS 2** robot navigates waypoints (`Nav2` / `SLAM`) and streams status to `smartmarketbot/robot/{id}/telemetry` and shelf audit findings to `smartmarketbot/robot/{id}/shelf_audit`.
4. The `.NET 10` backend persists mission/audit records in **Azure SQL** and broadcasts real-time updates to operators via `/hubs/robot` and `/hubs/staff`.

### B. Personalized Member Greeting & Recommendation Flow
1. Camera frame / face capture is sent to `ai-service` (**FastAPI**).
2. `ai-service` extracts a **128D Facenet embedding** via **DeepFace + OpenCV** to match registered members.
3. **Gemini 2.5 Flash** generates a concise personalized greeting and meal recommendation payload.
4. Results are pushed back to client interfaces in real time via `/hubs/member`.

## 3. Security Hygiene
All credentials (Azure SQL connection strings, HiveMQ credentials, and Gemini API keys) are injected via environment variables / secret stores—never hardcoded in source control. See `examples/.env.example` and `examples/appsettings.Example.json`.
