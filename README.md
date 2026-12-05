# SuperMarketBot (SMB) — Cloud Backend & AI Microservice Showcase

<div align="center">

[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![EF Core 10](https://img.shields.io/badge/EF_Core-10-512BD4)](https://learn.microsoft.com/en-us/ef/)
[![Python FastAPI](https://img.shields.io/badge/FastAPI-Python_AI_Service-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![SignalR](https://img.shields.io/badge/SignalR-Realtime_Hubs-2B579A)](https://learn.microsoft.com/en-us/aspnet/core/signalr/introduction)
[![MQTT HiveMQ](https://img.shields.io/badge/MQTT-HiveMQ_Broker-FF9900)](https://www.hivemq.com/)
[![ROS 2 Companion](https://img.shields.io/badge/ROS_2-Companion_Repo-22314E?logo=ros&logoColor=white)](https://github.com/SuperMarketBot-SU26/SuperMarketBot-ROS2)

**High-performance cloud backend & AI microservice architecture powering the SuperMarketBot autonomous retail robot platform.**

[Overview](#-overview) •
[Architecture](#-system-architecture) •
[AI & Vision Pipeline](#-ai--computer-vision-microservice) •
[Realtime & MQTT](#-realtime--iot-communication) •
[Companion ROS 2 Repo](https://github.com/SuperMarketBot-SU26/SuperMarketBot-ROS2)

</div>

---

<div align="center">
  <table>
    <tr>
      <td align="center" width="50%">
        <img src="https://raw.githubusercontent.com/SuperMarketBot-SU26/SuperMarketBot-ROS2/main/docs/assets/smb_robot_hardware.png" alt="SuperMarketBot Physical Robot Chassis" width="100%" />
        <br />
        <b>Physical AMR Chassis</b> — Controlled via ROS 2 &amp; MQTT Bridge
      </td>
      <td align="center" width="50%">
        <img src="https://raw.githubusercontent.com/SuperMarketBot-SU26/SuperMarketBot-ROS2/main/docs/assets/smb_robot_front.jpg" alt="SuperMarketBot Sensor & AI Camera Stack" width="100%" />
        <br />
        <b>Sensor &amp; AI Camera Stack</b> — Linked to Cloud Backend &amp; AI Service
      </td>
    </tr>
  </table>
</div>

---

## 📌 Overview

**SuperMarketBot** is a Smart Supermarket System integrating autonomous navigation robots ([SuperMarketBot-ROS2](https://github.com/SuperMarketBot-SU26/SuperMarketBot-ROS2)), real-time shelf inventory auditing, dynamic ad campaigns, and personalized member recognition.

- **My Role:** **Backend & AI Microservice Developer** *(Capstone Team Project — SEP490: 8.5/10)*
- **Why this is a Showcase Repository:** The full team backend repository (`SuperMarketBot-SU26/SuperMarketBot-BE`) remains private under our team organization to protect multi-member coursework and deployment history. This public repository documents the architecture, service boundaries, communication contracts, and secret-free configuration templates.

---

## 🏗 System Architecture

The cloud platform separates transactional business logic (**.NET 10 Clean Architecture**) from GPU/CV/LLM workloads (**Python FastAPI**), connected to the physical robot fleet via **MQTT (HiveMQ)** and to live web/mobile clients via **SignalR Hubs**.

```mermaid
flowchart LR
    subgraph EDGE["Edge Robot (SuperMarketBot-ROS2)"]
        ROS["ROS 2 / Nav2 / 3D SLAM\n+ Edge Camera"]
        MQTTB["smb_mqtt_bridge.py"]
        ROS --> MQTTB
    end

    subgraph CLOUD["Cloud Backend (.NET 10 — 4-Layer Clean Architecture)"]
        API["API & Presentation Layer\n(REST + SignalR Hubs)"]
        APP["Application Layer\n(Use Cases, DTOs, Interfaces)"]
        DOM["Domain Layer\n(Entities, Enums, Rules)"]
        INF["Infrastructure Layer\n(EF Core 10, MQTT Client, AI HTTP Client)"]
        DB[("Azure SQL")]

        API --> APP --> DOM
        INF --> APP
        INF --> DB
    end

    subgraph AI["AI Microservice (Python FastAPI — ai-service)"]
        FACE["DeepFace (Facenet + OpenCV)\n128D Face Embeddings"]
        CV["YOLOv8 / Vision Pipeline\nShelf Density & Product Analysis"]
        LLM["Gemini 2.5 Flash\nPersonalized Greetings & Meal Ideas"]
    end

    subgraph CLIENTS["Realtime Clients"]
        STAFF["Staff Dashboard\n(/hubs/staff)"]
        MEMBER["Member App\n(/hubs/member)"]
        ROBOTUI["Robot Fleet Monitor\n(/hubs/robot)"]
    end

    MQTTB <-->|"HiveMQ MQTT Broker\n(Commands / Telemetry / Shelf Audit)"| INF
    INF <-->|"Internal HTTP / REST"| AI
    API <-->|"WebSockets"| STAFF
    API <-->|"WebSockets"| MEMBER
    API <-->|"WebSockets"| ROBOTUI
```

---

## 🧠 Core Engineering Components

### 1. 4-Layer Clean Architecture (`.NET 10 + EF Core 10 + Azure SQL`)
- **Domain:** Core business entities (robots, patrol missions, shelves, products, ad campaigns, member profiles) with zero external framework dependencies.
- **Application:** Service contracts, mission validation, DTO mapping, and orchestration workflows.
- **Infrastructure:** **EF Core 10** persistence on **Azure SQL**, **HiveMQ MQTT** publisher/subscriber worker, and typed HTTP clients communicating with `ai-service`.
- **API / Presentation:** REST endpoints and real-time **SignalR** hubs, deployed with CI/CD workflows (`.github/workflows`).

### 2. AI Microservice (`Python FastAPI — ai-service`)
- **Face Recognition:** Uses **DeepFace (Facenet + OpenCV)** to extract **128-dimensional face embeddings** for member identification and personalized store interactions.
- **Computer Vision:** **YOLOv8** custom model training/inference and shelf-density / out-of-stock analysis workflows.
- **Generative AI:** Calls **Gemini 2.5 Flash** to generate context-aware customer greetings and personalized meal recommendations based on member preferences and product context.

### 3. Realtime & IoT Communication (`SignalR + MQTT HiveMQ`)
- **SignalR Hubs:**
  - `/hubs/robot` — Real-time robot pose, battery, navigation state, and emergency stop events.
  - `/hubs/staff` — Live out-of-stock (OOS) shelf alerts and mission status updates for store operators.
  - `/hubs/member` — Personalized greeting triggers and campaign/recommendation delivery.
- **MQTT Interface (`HiveMQ Broker`):**
  - **Inbound to Robot:** `NAVIGATE_WAYPOINTS`, `CANCEL_NAV`, `TRIGGER_AUDIT`, `EMERGENCY_STOP`
  - **Outbound from Robot:** `smartmarketbot/robot/{id}/telemetry`, `smartmarketbot/robot/{id}/shelf_audit` *(aligned with [SuperMarketBot-ROS2](https://github.com/SuperMarketBot-SU26/SuperMarketBot-ROS2/blob/main/README.md#-communication-contracts))*

---

## 📂 Repository Contents

```text
SmartMarketBot-Showcase/
├── README.md                        # System overview & architecture
├── LICENSE                          # MIT License
├── .gitignore                       # Blocks .env, secrets, and build outputs
├── docs/
│   └── architecture.md              # Detailed service boundaries & data flows
└── examples/
    ├── .env.example                 # Sanitized Python ai-service environment template
    └── appsettings.Example.json     # Sanitized .NET 10 configuration template
```

---

## 🔗 Related Links

- **Autonomous Robot & ROS 2 Stack (Public):** [SuperMarketBot-SU26/SuperMarketBot-ROS2](https://github.com/SuperMarketBot-SU26/SuperMarketBot-ROS2)
- **Author GitHub:** [github.com/nguyenanhhung403](https://github.com/nguyenanhhung403)
- **Author LinkedIn:** [Nguyen Anh Hung](https://www.linkedin.com/in/anh-h%C3%B9ng-nguy%E1%BB%85n-637a722b9/)
