# NotifyEngine

***

<div align="center">
  <img src="https://raw.githubusercontent.com/htmw/2026S-Algo-Rhythms/main/assets/images/branding/notify-engine-logo.jpg" alt="NotifyEngine Logo" width="200" />
  <h1>NotifyEngine</h1>
  <p><strong>ML-Powered Notification Delivery Service with Adaptive Channel Routing</strong></p>
  <p>
    <a href="https://notifyengine.io">Website</a>
  </p>
</div>

---

# Project Description

NotifyEngine is an intelligent notification routing service that learns from user behavior to automatically choose the best delivery channel (email, SMS, push, or in‑app) for every message. Designed for developers and product teams sending high‑volume notifications, it replaces static routing rules with an XGBoost ML model that adapts per‑user in real time.

Unlike developer tools like Courier, Knock, or Novu that rely on fixed priority rules, and enterprise platforms like Braze or MoEngage that cost $50K+/year and aren't developer-first, NotifyEngine offers a simple API with per‑user ML routing that continuously improves with every notification sent.

**Key outcomes:** Higher engagement rates, lower SMS spending, circuit breaker during provider outages, and no manual routing logic to maintain.

[Project Description as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-0/Project_Description.pdf) | [Download Project Description as DOCX](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-0/Project_Description.docx)

***

# Team Members

<div align="center">
<table>
  <tr>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/htmw/2026S-Algo-Rhythms/main/assets/images/team/Zeeya.png" width="250"><br /><strong>Zeeya Ramani</strong><br />Data Analyst / Developer</td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/htmw/2026S-Algo-Rhythms/main/assets/images/team/Salvatore.png" width="250"><br /><strong>Salvatore Ardisi</strong><br />AI Engineer / Developer</td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/htmw/2026S-Algo-Rhythms/main/assets/images/team/Rhythm.jpeg" width="250"><br /><strong>Rhythm Patel</strong><br />AI Engineer / Developer</td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/htmw/2026S-Algo-Rhythms/main/assets/images/team/Dhawal.jpg" width="250"><br /><strong>Dhawalshree Mengane</strong><br />Data Analyst / Developer</td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/htmw/2026S-Algo-Rhythms/main/assets/images/team/Mohammed.jpg" width="250"><br /><strong>Mohammed Nazir Yusif</strong><br />Security Engineer / Project Manager</td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/htmw/2026S-Algo-Rhythms/main/assets/images/team/Krish.png" width="250"><br /><strong>Krish Dhorajiya</strong><br />AI Engineer / Tester</td>
  </tr>
</table>
</div>

***
# Project Design

## Architecture at a Glance

```
                                         ┌───────────────────┐
                                         │   React Dashboard │
                                         │  (Vite + Tailwind)│
                                         └────────┬──────────┘
                                                  │ HTTP + WebSocket
                                                  ▼
┌──────────┐    POST notifications       ┌──────────────────┐     ┌──────────────┐
│ Developer│ ──────────────────────────► │  API Server      │────►│ PostgreSQL   │
│  Client  │ ◄── 202 Accepted            │  Express + TS    │     │ (Multi-tenant│
└──────────┘                             └────────┬─────────┘     │  + RLS)      │
                                                  │ Enqueue       └──────────────┘
                                                  ▼                      ▲
                                         ┌─────────────────┐             │
                                         │  Redis + BullMQ │             │
                                         │  (Job Queue)    │             │
                                         └────────┬────────┘             │
                                                  │ Dequeue              │
                                                  ▼                      │
                                         ┌────────────────┐              │
                                         │   Worker       │──────────────┘
                                         │  (Delivery +   │
                                         │ Feature Ext.)  │
                                         └───┬────────┬───┘
                                             │        │
                              ┌──────────────┘        └──────────────────┐
                              ▼                                          ▼
                     ┌───────────────────┐                    ┌─────────────────────┐
                     │  ML Service       │                    │  Delivery Channels  │
                     │  FastAPI + XGBoost│                    │  Email              │
                     │  Epsilon-Greedy   │                    │  Push               │
                     └───────────────────┘                    │  SMS                │
                                                              │  In-App             │
                                                              └─────────────────────┘
```

| Component | Technology | Purpose |
|---|---|---|
| **API Server** | Node.js, Express, TypeScript | Request handling, auth, validation, enqueuing |
| **Worker** | Node.js, BullMQ, TypeScript | Feature extraction, ML routing, delivery execution |
| **ML Service** | Python, FastAPI, XGBoost | Engagement prediction, epsilon-greedy exploration |
| **Database** | PostgreSQL 16 | Multi-tenant storage with row-level security |
| **Cache/Queue** | Redis + BullMQ | Async job processing, rate limiting, caching |
| **Dashboard** | React, Vite, Tailwind, shadcn/ui | Real-time analytics, routing intelligence, notification explorer |
| **Real-time** | Socket.IO | In-app delivery channel + live dashboard updates |
| **Observability** | Prometheus, Grafana, Pino | Metrics, dashboards, structured JSON logging |
| **CI/CD** | Docker, GitHub Actions | Containerized deployment, automated testing, secret scanning |

***

## Core Algorithms

| Algorithm | Role | How It Works |
|---|---|---|
| **XGBoost** | Channel Prediction | Decision trees trained on delivery outcomes. Each tree corrects the previous tree's errors. Outputs per-channel engagement probability-highest wins. |
| **Epsilon-Greedy** | Exploration Strategy | 90% exploit (use model's best prediction), 10% explore (try alternative channels). Prevents the model from getting stuck on old data. |
| **Circuit Breaker** | Reliability | Monitors provider failure rates in real-time. Opens on threshold -> reroutes to next-best channel -> auto-recovers utilizing a half-open test after cooldown. |

***

## Diagrams

### Architecture Diagram
```mermaid
graph TB
    subgraph Clients["CLIENTS / TENANTS"]
        APP1["App 1<br/>REST API Client"]
        APP2["App 2<br/>REST API Client"]
        APP3["App N<br/>REST API Client"]
    end

    subgraph API["API SERVER (Express + TypeScript)"]
        AUTH["API Key Auth<br/>SHA-256 Lookup"]
        VALID["Zod Validation<br/>Middleware"]
        RATE["Rate Limiter<br/>Token Bucket"]
        ROUTES["REST Endpoints<br/>/v1/notifications<br/>/v1/tenants<br/>/v1/channels"]
        SOCKETIO["Socket.IO Server<br/>Dashboard Events"]
    end

    subgraph Queue["MESSAGE QUEUE (Redis + BullMQ)"]
        CRIT["notifications:critical<br/>concurrency: 20"]
        HIGH["notifications:high<br/>concurrency: 10"]
        STD["notifications:standard<br/>concurrency: 5"]
        BULK["notifications:bulk<br/>concurrency: 2"]
        DLQ["notifications:dlq<br/>manual review"]
        RETRAIN["ml:retrain<br/>periodic"]
        ROLLUP["stats:rollup<br/>periodic"]
    end

    subgraph Worker["DELIVERY WORKER (Node.js + TypeScript)"]
        JOBPICK["Job Processor<br/>BullMQ Worker"]
        FEAT["Feature Extractor<br/>15-Feature Vector"]
        ROUTER["Channel Router<br/>Static / Adaptive / Forced"]
        CB["Circuit Breaker<br/>Per-Channel State"]
        EMAIL["Email Delivery<br/>Nodemailer / Mailtrap"]
        SMS["SMS Webhook<br/>Mock Provider"]
        WS["WebSocket Delivery<br/>Socket.IO"]
        WEBHOOK["Generic Webhook<br/>HMAC Signed"]
    end

    subgraph ML["ML SERVICE (Python + FastAPI)"]
        PREDICT["POST /predict<br/>XGBoost Inference"]
        TRAIN["POST /train<br/>Model Retraining"]
        SYNTH["Synthetic Data<br/>Generator"]
        MODEL["XGBoost Model<br/>.joblib Artifact"]
    end

    subgraph DB["POSTGRESQL 16"]
        TENANTS["tenants"]
        APIKEYS["api_keys<br/>SHA-256 Hashed"]
        CHANNELS["channels<br/>Circuit Breaker State"]
        NOTIF["notifications<br/>routing_decision JSONB"]
        DELIVERY["delivery_attempts<br/>feature_vector JSONB"]
        STATS["recipient_channel_stats<br/>Aggregated Metrics"]
        MODELMETA["model_metadata<br/>Accuracy + Importance"]
        USAGE["usage_records<br/>Per-Tenant Metering"]
        RLS["Row-Level Security<br/>app.current_tenant_id"]
    end

    subgraph Dashboard["DASHBOARD (React + Vite + TypeScript)"]
        DASH_UI["Admin Dashboard<br/>TanStack Query"]
        REALTIME["Real-Time Feed<br/>Socket.IO Client"]
        ROUTING_INT["Routing Intelligence<br/>Feature Importance"]
    end

    subgraph Observability["OBSERVABILITY"]
        PROM["Prometheus<br/>Metrics Collection"]
        GRAF["Grafana<br/>Dashboards"]
        PINO["Pino<br/>Structured JSON Logs"]
    end

    APP1 -->|"HTTPS + API Key"| AUTH
    APP2 -->|"HTTPS + API Key"| AUTH
    APP3 -->|"HTTPS + API Key"| AUTH

    AUTH --> VALID
    VALID --> RATE
    RATE --> ROUTES
    ROUTES -->|"Enqueue Job<br/>Return 202"| Queue
    ROUTES -->|"Read/Write"| DB

    API -->|"Pub/Sub Subscribe<br/>dashboard:events"| Queue
    SOCKETIO -->|"Broadcast Events"| Dashboard

    CRIT --> JOBPICK
    HIGH --> JOBPICK
    STD --> JOBPICK
    BULK --> JOBPICK

    JOBPICK --> FEAT
    FEAT -->|"Query Stats"| DB
    FEAT --> ROUTER
    ROUTER -->|"POST /predict"| PREDICT
    PREDICT --> MODEL
    ROUTER --> CB

    CB --> EMAIL
    CB --> SMS
    CB --> WS
    CB --> WEBHOOK

    EMAIL -->|"Record Attempt"| DB
    SMS -->|"Record Attempt"| DB
    WS -->|"Record Attempt"| DB
    WEBHOOK -->|"Record Attempt"| DB

    Worker -->|"Publish Events"| Queue

    TRAIN -->|"Read Training Data"| DB
    TRAIN --> MODEL
    TRAIN -->|"Store Metadata"| DB
    RETRAIN -->|"Trigger"| TRAIN
    ROLLUP -->|"Aggregate Stats"| DB

    DASH_UI -->|"REST API Only"| ROUTES
    REALTIME -->|"Socket.IO"| SOCKETIO

    Worker --> PINO
    API --> PINO
    ML --> PINO
    PROM -->|"Scrape Metrics"| API
    PROM -->|"Scrape Metrics"| Worker
    PROM -->|"Scrape Metrics"| ML
    PROM --> GRAF

    classDef apiStyle fill:#2563eb,stroke:#1d4ed8,color:#fff
    classDef workerStyle fill:#7c3aed,stroke:#6d28d9,color:#fff
    classDef mlStyle fill:#059669,stroke:#047857,color:#fff
    classDef dbStyle fill:#dc2626,stroke:#b91c1c,color:#fff
    classDef queueStyle fill:#d97706,stroke:#b45309,color:#fff
    classDef dashStyle fill:#0891b2,stroke:#0e7490,color:#fff
    classDef obsStyle fill:#4b5563,stroke:#374151,color:#fff

    class AUTH,VALID,RATE,ROUTES,SOCKETIO apiStyle
    class JOBPICK,FEAT,ROUTER,CB,EMAIL,SMS,WS,WEBHOOK workerStyle
    class PREDICT,TRAIN,SYNTH,MODEL mlStyle
    class TENANTS,APIKEYS,CHANNELS,NOTIF,DELIVERY,STATS,MODELMETA,USAGE,RLS dbStyle
    class CRIT,HIGH,STD,BULK,DLQ,RETRAIN,ROLLUP queueStyle
    class DASH_UI,REALTIME,ROUTING_INT dashStyle
    class PROM,GRAF,PINO obsStyle
```

## Service Boundaries

| Service | Technology | Responsibility | Does NOT |
|---------|-----------|----------------|----------|
| **API Server** | Express + TypeScript | Auth, validation, rate limiting, enqueue, REST endpoints, Socket.IO dashboard events | Deliver notifications, call ML service, process BullMQ jobs |
| **Worker** | Node.js + BullMQ | Job processing, feature extraction, ML routing calls, delivery execution, outcome recording | Serve HTTP endpoints, train ML models |
| **ML Service** | Python + FastAPI | XGBoost prediction, model training, synthetic data generation | Serve notifications, connect to queue |
| **Dashboard** | React + Vite | Admin UI, real-time feed, routing intelligence visualization | Connect to DB directly, call ML service |
| **PostgreSQL** | PostgreSQL 16 | All persistent data with Row-Level Security per tenant | - |
| **Redis** | Redis 7 + BullMQ | Job queuing, rate limiting, usage counters, pub/sub events | - |


### ER Diagram


### Context Diagram


### Sequence Diagram


***

# Languages and Tools

### Languages & Frameworks
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)

### ML & Data Science
![XGBoost](https://img.shields.io/badge/XGBoost-FF6600?style=for-the-badge&logo=xgboost&logoColor=white)
![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

### Databases & Infrastructure
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![BullMQ](https://img.shields.io/badge/BullMQ-E34F26?style=for-the-badge&logoColor=white)

### UI
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn/ui-000000?style=for-the-badge&logo=shadcnui&logoColor=white)

### Validation
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)

### Observability
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Pino](https://img.shields.io/badge/Pino_Logger-687634?style=for-the-badge&logoColor=white)

### Testing
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

### DevOps & CI/CD
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

### Tools
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white)
![Slack](https://img.shields.io/badge/Slack-4A154B?style=for-the-badge&logo=slack&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_AI-D4A574?style=for-the-badge&logo=anthropic&logoColor=white)
![ChatGPT](https://img.shields.io/badge/ChatGPT-74aa9c?style=for-the-badge&logo=openai&logoColor=white)

***
# CS691 - Spring 2026 Deliverables
***
## Presentations (Sprint Reviews)
### Sprint 0
0. [Watch Sprint 0 Presentation Video](https://www.youtube.com/watch?v=PkGLVmWrO-s) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-0/NotifyEngine_Sprint0_Presentation.mp4)
<br />0a. [View Sprint 0 Presentation Slides as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-0/NotifyEngine_Sprint0_Presentation.pdf)
<br />0b. [Download Sprint 0 Presentation Slides as PowerPoint](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-0/NotifyEngine_Sprint0_Presentation.pptx)

### Sprint 1
1. [Watch Sprint 1 Presentation Video](https://www.youtube.com/watch?v=PLACEHOLDER) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-1/NotifyEngine_Sprint1_Presentation.mp4)
<br />1a. [View Sprint 1 Presentation Slides as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-1/NotifyEngine_Sprint1_Presentation.pdf)
<br />1b. [Download Sprint 1 Presentation Slides as PowerPoint](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-1/NotifyEngine_Sprint1_Presentation.pptx)
<br />1c. [Prototype](https://github.com/htmw/2026S-Algo-Rhythms/tree/main/notifyengine)
<br />1d. [Watch Sprint 1 Demo Video](https://www.youtube.com/watch?v=PLACEHOLDER) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-1/NotifyEngine_Sprint1_Demo.mp4)
<br />1e. [Sprint 1 Source Code](https://github.com/htmw/2026S-Algo-Rhythms/tree/main/notifyengine)
***
## Sprint Burndown Charts and Completed Tasks
0. [Sprint 0 Completed Tasks](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-0/Sprint0_Completed_Tasks.pdf)
1. [Sprint 1 Burndown Chart and Completed Tasks](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-1/Sprint1_Burndown_Chart.pdf)
***
## Sprint Planning
0. [Watch Sprint 1 Planning Recording](https://youtu.be/mc5oxSX0uAY?si=c62jI08V63TeXmqV)
1. [Watch Sprint 2 Planning Recording](https://www.youtube.com/watch?v=PLACEHOLDER)
***
## Retrospectives
0. [Watch Sprint 0 Retrospective Video](https://youtu.be/Gf7MKz1m--s?si=fUHoVWnGt7qbSsKJ) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-0/NotifyEngine_Sprint0_Retrospective.mp4)
1. [Watch Sprint 1 Retrospective Video](https://www.youtube.com/watch?v=PLACEHOLDER) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-1/NotifyEngine_Sprint1_Retrospective.mp4)
***
## Team Working Agreement
[Team Working Agreement as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Team-Working-Agreement/Team_Working_Agreement.pdf) | [Download Team Working Agreement as DOCX](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Team-Working-Agreement/Team_Working_Agreement.docx)
***
## Architecture Diagrams
- [Conceptual Diagram](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Diagrams/Conceptual_Architecture_Diagram.pdf)
- [Sequence Diagram](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Diagrams/Sequence_Diagram.pdf)
***

# Additional Project Artifacts
***
## Product Personas

| | | |
|:---:|:---:|:---:|
| <img src="https://github.com/htmw/2026S-Algo-Rhythms/raw/main/assets/images/personas/sarah-kim.jpeg" width="250" height="300"> | <img src="https://github.com/htmw/2026S-Algo-Rhythms/raw/main/assets/images/personas/daniel-ross.jpeg" width="250" height="300"> | <img src="https://github.com/htmw/2026S-Algo-Rhythms/raw/main/assets/images/personas/amanda-lopez.jpeg" width="250" height="300"> |
| **Sarah Kim** | **Daniel Ross** | **Amanda Lopez** |
| [Backend Developer Persona PDF](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-0/Persona_Backend_Developer.pdf) | [Product Manager Persona PDF](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-0/Persona_Product_Manager.pdf) | [Growth Lead Persona PDF](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-0/Persona_Growth_Lead.pdf) |
***
## User Stories w/ Acceptance Criteria
- [View User Stories Spreadsheet as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/User-Stories/User_Stories.pdf)
- [View User Stories Spreadsheet as Excel Workbook](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/User-Stories/User_Stories.xlsx)
***
## Acceptance Criteria
- [View Acceptance Criteria Spreadsheet as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Acceptance-Criteria/Acceptance_Criteria.pdf)
- [View Acceptance Criteria Spreadsheet as Excel Workbook](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Acceptance-Criteria/Acceptance_Criteria.xlsx)
***
## Application Test Cases
- [View Test Cases Spreadsheet as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Test-Cases/Test_Cases.pdf)
- [View Test Cases Spreadsheet as Excel Workbook](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Test-Cases/Test_Cases.xlsx)
***
## Monorepo Structure
```
notifyengine/
├── apps/
│   ├── api/              # Node.js Express API server (TypeScript)
│   ├── worker/           # BullMQ queue workers (TypeScript)
│   ├── ml-service/       # Python FastAPI ML prediction + training
│   └── dashboard/        # React admin dashboard (Vite + Tailwind)
├── packages/
│   └── shared/           # Shared TypeScript types + constants
├── infra/
│   ├── migrations/       # PostgreSQL migrations (numbered, sequential)
│   ├── seed/             # Database seed scripts
│   └── migrate.ts        # Migration runner
├── scripts/              # Dev setup and utility scripts
├── .github/workflows/    # CI/CD + TruffleHog secret scanning
├── docker-compose.yml    # Dev infrastructure (Postgres, Redis, Mailpit, ML)
├── turbo.json            # Turborepo pipeline config
├── .env.example          # Environment variable template
├── package.json          # Root workspace config
├── README.md
└── CLAUDE.md             # Project config with coding standards + security rules
```