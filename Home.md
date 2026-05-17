# NotifyEngine

***

<div align="center">
  <img src="https://raw.githubusercontent.com/htmw/2026S-Algo-Rhythms/main/assets/images/branding/notify-engine-logo.jpg" alt="NotifyEngine Logo" width="200" />
  <h1>NotifyEngine</h1>
  <p><strong>ML-Powered Notification Delivery Service with Adaptive Channel Routing</strong></p>
</div>

---

# Project Description

NotifyEngine is an intelligent notification routing service that learns from user behavior to automatically choose the best delivery channel (email, SMS, WebSocket, or webhook) for every message. Designed for developers and product teams sending high‑volume notifications, it replaces static routing rules with an XGBoost ML model that adapts per‑user in real time.

[Project Description as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-0/Project_Description.pdf) | [Download Project Description as DOCX](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-0/Project_Description.docx)

***

# Team Members
<div align="center">
<table>
  <tr>
    <td align="center" colspan="3">
      <img src="https://github.com/user-attachments/assets/57029626-49f5-4fa8-88ea-2a3534c949db" width="250">
      <br /><strong>Henry Wong</strong>
      <br />AI/ML Advisor
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/htmw/2026S-Algo-Rhythms/main/assets/images/team/Zeeya.png" width="250">
      <br /><strong>Zeeya Ramani</strong>
      <br />Data Analyst / Developer
    </td>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/htmw/2026S-Algo-Rhythms/main/assets/images/team/Salvatore.png" width="250">
      <br /><strong>Salvatore Ardisi</strong>
      <br />AI Engineer / Developer
    </td>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/htmw/2026S-Algo-Rhythms/main/assets/images/team/Rhythm.jpeg" width="250">
      <br /><strong>Rhythm Patel</strong>
      <br />AI Engineer / Developer
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/htmw/2026S-Algo-Rhythms/main/assets/images/team/Dhawal.jpg" width="250">
      <br /><strong>Dhawalshree Mengane</strong>
      <br />Data Analyst / Developer
    </td>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/htmw/2026S-Algo-Rhythms/main/assets/images/team/Mohammed.jpg" width="250">
      <br /><strong>Mohammed Nazir Yusif</strong>
      <br />Security Engineer / Project Manager
    </td>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/htmw/2026S-Algo-Rhythms/main/assets/images/team/Krish.png" width="250">
      <br /><strong>Krish Dhorajiya</strong>
      <br />AI Engineer / Tester
    </td>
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
                     │  ML Service       │                    │  Delivery Channels  |
                     │                   |                    |  Email              |
                     │  FastAPI + XGBoost│                    │  SMS (mock)         │
                     │  Epsilon-Greedy   │                    │  Websocket          │
                     └───────────────────┘                    │  Webhook            │
                                                              └─────────────────────┘
```

| Component | Technology | Purpose |
|---|---|---|
| **API Server** | Node.js, Express, TypeScript | Request handling, auth, validation, enqueuing |
| **Worker** | Node.js, BullMQ, TypeScript | Feature extraction, ML routing, delivery execution |
| **ML Service** | Python, FastAPI, XGBoost | Engagement prediction, epsilon-greedy exploration |
| **Database** | PostgreSQL 16 | Multi-tenant storage with row-level security |
| **Cache/Queue** | Redis 7 + BullMQ | Async job processing, rate limiting, dashboard event pub/sub |
| **Dashboard** | React, Vite, Tailwind, shadcn/ui | Real-time analytics, routing intelligence, notification explorer |
| **Real-time** | Socket.IO | In-app delivery channel + live dashboard updates |
| **Observability** | Pino | Structured JSON logging |
| **CI/CD** | Docker, GitHub Actions | Containerized deployment, automated testing, secret scanning |

***

## Core Algorithms

| Algorithm | Role | How It Works |
|---|---|---|
| **XGBoost** | Channel Prediction | Decision trees trained on delivery outcomes. Each tree corrects the previous tree's errors. Outputs per-channel engagement probability-highest wins. |
| **Epsilon-Greedy** | Exploration Strategy | Configurable per tenant (default 10% explore). Exploit uses model's best prediction, explore tries alternative channels. Prevents the model from getting stuck on old data. |
| **Circuit Breaker** | Reliability | Monitors provider failure rates in real-time. Opens on threshold -> reroutes to next-best channel -> auto-recovers utilizing a half-open test after cooldown. |

***

## Diagrams

### Architecture Diagram
```mermaid
graph LR
    CLIENT["Developer / Client App"]
    DASHUSER["Dashboard User<br/>(Tenant Admin)"]

    subgraph HOST["Host Machine - Node.js Services"]
        direction TB
        DASH["Dashboard<br/>React + Vite<br/>Port 5173"]
        API["API Server<br/>Express + TypeScript<br/>Port 3000<br/>Socket.IO /dashboard"]
        WORKER["Delivery Worker<br/>BullMQ + TypeScript<br/>4 Priority Queues<br/>Feature Extraction"]
    end

    subgraph DOCKER["Docker Compose - Infrastructure"]
        direction TB
        REDIS["Redis 7<br/>Port 6379<br/>BullMQ + Pub/Sub"]
        PG["PostgreSQL 16<br/>Port 5432<br/>Multi-tenant RLS"]
        ML["ML Service<br/>Python FastAPI<br/>Port 8000<br/>XGBoost"]
        MAILPIT["Mailpit<br/>SMTP 1025<br/>UI 8025"]
    end

    CLIENT -->|"POST /v1/notifications"| API
    CLIENT -->|"GET /v1/notifications/:id"| API
    DASHUSER --> DASH
    DASH -->|"REST API"| API
    DASH -.->|"Socket.IO /dashboard"| API

    API -->|"SHA-256 auth<br/>RLS context"| PG
    API -->|"Enqueue jobs"| REDIS
    API -.->|"SUBSCRIBE<br/>dashboard:events"| REDIS

    WORKER -->|"Pick up jobs"| REDIS
    WORKER -->|"Record attempts<br/>Update status"| PG
    WORKER -->|"POST /predict"| ML
    WORKER -->|"SMTP send"| MAILPIT
    WORKER -.->|"PUBLISH<br/>dashboard:events"| REDIS

    ML -->|"Training data<br/>Model metadata"| PG

    style DOCKER fill:#1a1a2e,color:#e0e0e0
    style HOST fill:#16213e,color:#e0e0e0
    style CLIENT fill:#0f3460,color:#e0e0e0
    style DASHUSER fill:#0f3460,color:#e0e0e0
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
```mermaid
erDiagram
    TENANTS ||--o{ API_KEYS : "authenticates via"
    TENANTS ||--o{ CHANNELS : "delivers through"
    TENANTS ||--o{ NOTIFICATIONS : "sends"
    TENANTS ||--o{ RECIPIENT_CHANNEL_STATS : "tracks engagement for"
    TENANTS ||--o{ MODEL_METADATA : "trains models for"
    TENANTS ||--o{ USAGE_RECORDS : "meters usage for"
    NOTIFICATIONS ||--o{ DELIVERY_ATTEMPTS : "attempted via"
    CHANNELS ||--o{ DELIVERY_ATTEMPTS : "delivered through"

    TENANTS {
        uuid id PK
        string name
        string slug UK
        string plan
        boolean adaptive_routing_enabled
        float exploration_rate
    }

    API_KEYS {
        uuid id PK
        uuid tenant_id FK
        string key_hash UK
        string key_prefix
        string scopes
    }

    CHANNELS {
        uuid id PK
        uuid tenant_id FK
        string type
        string label
        int priority
        boolean is_enabled
        string circuit_state
    }

    NOTIFICATIONS {
        uuid id PK
        uuid tenant_id FK
        string recipient
        string routing_mode
        string priority
        string status
        jsonb routing_decision
    }

    DELIVERY_ATTEMPTS {
        uuid id PK
        uuid tenant_id FK
        uuid notification_id FK
        uuid channel_id FK
        string status
        boolean engaged
        jsonb feature_vector
    }

    RECIPIENT_CHANNEL_STATS {
        uuid id PK
        uuid tenant_id FK
        string recipient
        string channel_type
        int attempts_30d
        int engagements_30d
    }

    MODEL_METADATA {
        uuid id PK
        uuid tenant_id FK
        string version
        float auc_roc
        boolean is_active
        jsonb feature_importance
    }

    USAGE_RECORDS {
        uuid id PK
        uuid tenant_id FK
        date period_start
        int notifications_sent
    }
```

### Context Diagram
```mermaid
graph TB
    DEV["Developer / Client Application<br/>(Tenant)"]
    ADMIN["Dashboard User<br/>(Tenant Admin)"]

    subgraph SYSTEM["NotifyEngine"]
        CORE["Notification Delivery Service<br/>with ML-Powered Adaptive Routing"]
    end

    EMAIL_PROV["Email Provider<br/>(Mailpit / SES)"]
    SMS_PROV["SMS Provider<br/>(Webhook-based)"]
    RECIPIENT["Notification Recipient<br/>(End User)"]

    DEV -->|"POST /v1/notifications<br/>API Key Authentication<br/>JSON payload"| SYSTEM
    DEV -->|"GET /v1/notifications/:id<br/>Check delivery status"| SYSTEM
    DEV -->|"POST /v1/tenants/register<br/>Create account + API key"| SYSTEM

    ADMIN -->|"View dashboard<br/>Monitor notifications<br/>Check delivery stats"| SYSTEM

    SYSTEM -->|"SMTP email delivery<br/>HTML + plain text"| EMAIL_PROV
    SYSTEM -->|"HTTP POST webhook<br/>HMAC-signed payload"| SMS_PROV
    SYSTEM -.->|"WebSocket push<br/>Socket.IO real-time"| RECIPIENT

    EMAIL_PROV -->|"Email arrives<br/>in inbox"| RECIPIENT
    SMS_PROV -->|"SMS delivered<br/>to phone"| RECIPIENT

    RECIPIENT -.->|"Opens email<br/>(tracking pixel)"| SYSTEM
    RECIPIENT -.->|"Acknowledges WebSocket<br/>(ws_ack event)"| SYSTEM

    style SYSTEM fill:#1a1a2e,stroke:#334155,color:#e0e0e0
    style DEV fill:#0f3460,stroke:#1e3a5f,color:#e0e0e0
    style ADMIN fill:#0f3460,stroke:#1e3a5f,color:#e0e0e0
    style EMAIL_PROV fill:#4a1d6a,stroke:#5b2d7a,color:#e0e0e0
    style SMS_PROV fill:#4a1d6a,stroke:#5b2d7a,color:#e0e0e0
    style RECIPIENT fill:#1b4332,stroke:#2d6a4f,color:#e0e0e0
    style CORE fill:#16213e,stroke:#1e3a5f,color:#e0e0e0
```

### Sequence Diagram
```mermaid
sequenceDiagram
    autonumber
    participant Client as Developer
    participant API as API Server
    participant PG as PostgreSQL
    participant Redis as Redis / BullMQ
    participant Worker as Delivery Worker
    participant Email as Mailpit (SMTP)

    Note over Client,Email: Phase 1 - Send Notification

    Client->>API: POST /v1/notifications<br/>Authorization: Bearer ne_test_...
    API->>PG: SELECT from api_keys<br/>WHERE key_hash = SHA-256(token)
    PG-->>API: tenant_id, scopes
    API->>PG: SET tenant context (set_config)
    API->>PG: Validate with Zod, then<br/>INSERT notification (status: pending)
    PG-->>API: notification id
    API->>Redis: Enqueue to notifications-{priority}
    API->>PG: UPDATE status = 'queued'
    API-->>Client: 202 Accepted<br/>{ id, status: queued, status_url }

    Note over Client,Email: Phase 2 - Delivery

    Redis->>Worker: Job picked up
    Worker->>PG: SET tenant context (set_config)
    Worker->>PG: UPDATE status = 'processing'
    Worker->>PG: SELECT channels<br/>WHERE is_enabled<br/>ORDER BY priority DESC
    Worker->>Worker: classifyContent (LLM)<br/>urgency, category, sentiment
    Worker->>Worker: Filter channels via<br/>shouldAllowChannelProbe()

    alt Static Routing
        Note over Worker: Try channels in priority order
    else Adaptive Routing
        Worker->>Worker: Call ML Service /predict<br/>Epsilon-greedy channel selection
    end

    Worker->>Email: SMTP send to recipient
    Email-->>Worker: 250 OK

    Worker->>PG: INSERT delivery_attempt<br/>(status: success, duration_ms, tenant_id)

    alt Recipient is simulation persona
        Worker->>Worker: simulateEngagement (LLM)<br/>returns {engaged, reason}
        Worker->>PG: UPDATE delivery_attempt<br/>engaged, engagement_reason
    end

    Worker->>PG: UPDATE notification<br/>status = delivered, delivered_via = email
    Worker->>Redis: PUBLISH dashboard:events
    Worker->>PG: RESET tenant context

    Note over Client,Email: Phase 3 - Status Check

    Client->>API: GET /v1/notifications/:id<br/>Authorization: Bearer ne_test_...
    API->>PG: SELECT notification + delivery_attempts
    PG-->>API: Full notification with attempts array
    API-->>Client: 200 OK<br/>{ status: delivered, delivered_via: email,<br/>delivery_attempts: [...] }

    Note over Client,Email: Phase 4 - Failure Path (if all channels fail)

    Worker->>PG: UPDATE status = 'failed'
    Note over Worker,Redis: BullMQ retries with exponential backoff
    Worker->>Redis: After max retries: move to DLQ
    Worker->>PG: UPDATE status = 'dlq'
```

### Worker Lifecycle Diagram
```mermaid
flowchart LR
    START(["Job arrives"]) --> STEP1

    subgraph WORKER["Delivery Worker - per-job lifecycle"]
        direction LR
        STEP1["1 - Pick job<br/>from BullMQ"]
        STEP2["2 - SET tenant context<br/>in Postgres"]
        STEP3["3 - Query channels<br/>from Postgres"]
        STEP4["4 - Extract features<br/>19 per channel"]
        STEP5{"Routing mode?"}
        STEP6A["6a - Static fallback<br/>priority order"]
        STEP6B["6b - Call ML /predict<br/>epsilon-greedy"]
        STEP7["7 - Deliver<br/>Email / SMS / WebSocket / Webhook"]
        STEP8["8 - INSERT delivery_attempt<br/>with feature_vector"]
        STEP9["9 - UPDATE notification status<br/>delivered / failed"]
        STEP10["10 - PUBLISH dashboard:events<br/>to Redis"]
        STEP11["11 - RESET tenant context<br/>release DB client"]

        STEP1 --> STEP2 --> STEP3 --> STEP4 --> STEP5
        STEP5 -->|Adaptive| STEP6B
        STEP5 -->|Static| STEP6A
        STEP6A --> STEP7
        STEP6B --> STEP7
        STEP7 --> STEP8 --> STEP9 --> STEP10 --> STEP11
    end

    STEP11 --> FINISH(["Job complete"])

    style WORKER fill:#16213e,color:#e0e0e0
    style START fill:#0f3460,color:#e0e0e0
    style FINISH fill:#0f3460,color:#e0e0e0
    style STEP5 fill:#4a3a1a,color:#e0e0e0
```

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
![Pino](https://img.shields.io/badge/Pino_Logger-687634?style=for-the-badge&logoColor=white)

### Testing
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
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
# NotifyEngine Final Artifacts
***
## Application Manuals
### NotifyEngine Technical Paper
- [View Technical Paper as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-2/NotifyEngine-Technical-Paper.pdf) | [Download Technical Paper as docx](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-2/NotifyEngine-Technical-Paper.docx)

***
# CS691 - Spring 2026 Deliverables
***
## Application Manuals
### User Manual
  [View User Manual as PDF](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/User-Manual.pdf) | 
  [Download User Manual as Word Document](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/User-Manual)

### Deployment Manual
  [View Deployment Manual as PDF](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Deployment-Manual.pdf) | 
  [Download Deployment Manual as Word Document](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Deployment-Manual.docx)

### NotifyEngine Technical Paper
  [View Technical Paper as PDF](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Technical-Paper.pdf) | 
  [Download Technical Paper as Word Document](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Technical-Paper.docx)


## Presentations (Sprint Reviews)
### Sprint 0
<br />1a. [Watch Sprint 0 Presentation Video](https://www.youtube.com/watch?v=PkGLVmWrO-s) |   [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-0/NotifyEngine_Sprint0_Presentation.mp4)
<br />1b. [Sprint 0 Presentation Slides as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-0/NotifyEngine_Sprint0_Presentation.pdf) |
 [Sprint 0 Presentation Slides as PowerPoint](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-0/NotifyEngine_Sprint0_Presentation.pptx)

### Sprint 1
<br />2a. [Watch Sprint 1 Presentation Video](https://youtu.be/v91gCXOvUg0) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-1/NotifyEngine_Sprint1_Presentation.mp4)
<br />2b. [Sprint 1 Presentation Slides as PowerPoint](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-1/Sprint_1_NotifyEngine.pptx) |
 [Sprint 1 Presentation Slides as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-1/Sprint_1_NotifyEngine.pdf)
<br />2c. [Prototype](https://github.com/htmw/2026S-Algo-Rhythms/tree/main/notifyengine)
<br />2d. [Watch Sprint 1 Demo Video](https://youtu.be/ch7gy-WcUP8) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-1/NotifyEngine_Sprint1_Demo.mp4)
<br />2e. [View all Sprint 1 Source Code](https://github.com/htmw/2026S-Algo-Rhythms/tree/d6ca64ed6ae914eb467650693bd8e653bbbbcddb)

### Sprint 2
<br />3a.[Watch Sprint 2 Presentation Video](https://www.youtube.com/watch?v=V9Zw7Vz6aOE) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-2/Sprint-2-Presentation.mp4)
<br />3b. [Sprint 2 Presentation Slides as PowerPoint](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-2/Sprint-2-Presentation.pptx) |
 [Sprint 2 Presentation Slides as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-2/Sprint-2-Presentation.pdf)
<br />3c. [Watch Sprint 2 Demo Video](https://www.youtube.com/watch?v=PA02l6Y6SrI) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-2/Sprint-2-Demo.mp4)
<br />3d. [View all Sprint 2 Source Code](https://github.com/htmw/2026S-Algo-Rhythms/tree/32fc4e9305fda1bad0c970e255283e25e76cbc0d)

### Sprint 3
 <br />4a.[Watch Sprint 3 Presentation Video](https://www.youtube.com/watch?v=VTS8ogP30Wg) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-3/Sprint-3-Presentation.mp4)
<br />4b. [View Sprint 3 Presentation Slides as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-3/Sprint-3-Presentation.pdf)
<br />4b. [Download Sprint 3 Presentation Slides as PowerPoint](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-3/Sprint-3-Presentation.pptx)
<br />4c. [Watch Sprint 3 Demo Video](https://www.youtube.com/watch?v=F15W8qtWFwY) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-3/Sprint-3-Demo.mp4)
<br />4d. [View all Sprint 3 Source Code](https://github.com/htmw/2026S-Algo-Rhythms/tree/1559331652cdbd62da24b345f11c6bb3503aaa9d)
***
## Sprint Burndown Charts and Completed Tasks
0. [Sprint 0 Completed Tasks](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-0/Sprint0_Completed_Tasks.pdf)
1. [Sprint 1 Burndown Chart and Completed Tasks](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-1/Sprint1_Burndown_Chart.pdf)
2. [Sprint 2 Burndown Chart and Completed Tasks](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-2/Sprint-2-Burndown-Chart.pdf) 
3. [Sprint 3 Burndown Chart and Completed Tasks](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-3/Sprint-3-Burndown-Chart.pdf)
***
## Sprint Planning
1. [Watch Sprint 1 Planning Recording](https://youtu.be/mc5oxSX0uAY?si=c62jI08V63TeXmqV) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/develop/Documents/Sprint-1/Sprint%201%20Planning.mp4)
2. [Watch Sprint 2 Planning Recording](https://www.youtube.com/watch?v=JyItHEFeAZY) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/develop/Documents/Sprint-2/Sprint%202%20Planning.mp4)
3. [Watch Sprint 3 Planning Recording](https://www.youtube.com/watch?v=dJlBEzUAlFg) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/develop/Documents/Sprint-3/Sprint%203%20Planning.mp4)
***
## Retrospectives
0. [Watch Sprint 0 Retrospective Video](https://youtu.be/Gf7MKz1m--s?si=fUHoVWnGt7qbSsKJ) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-0/NotifyEngine_Sprint0_Retrospective.mp4)
1. [Watch Sprint 1 Retrospective Video](https://youtu.be/KVFJlrGfPdA) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-1/NotifyEngine_Sprint1_Retrospective.mp4)
2. [Watch Sprint 2 Retrospective Video](https://www.youtube.com/watch?v=drfcmuYVQUI) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-2/Sprint-2-Retrospective.mp4)
3. [Watch Sprint 3 Retrospective Video](https://www.youtube.com/watch?v=Mk3nqyV2XU4) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-3/Sprint-3-Retrospective.mp4)
***
## Team Working Agreement
[Team Working Agreement as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Team-Working-Agreement/Team_Working_Agreement.pdf) | [Download Team Working Agreement as DOCX](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Team-Working-Agreement/Team_Working_Agreement.docx)
***
## Architecture Diagrams
- [Conceptual Diagram](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Diagrams/Conceptual_Architecture_Diagram.pdf)
- [Sequence Diagram](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Diagrams/Sequence_Diagram.pdf)
- [Class Diagram](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Diagrams/UML-Diagram.png)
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
- [View Sprint 1 User Stories w/ Acceptance Criteria as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/User-Stories-and-Acceptance-Criteria/Sprint-1-User-Stories.pdf)
- [Download Sprint 1 User Stories w/ Acceptance Criteria as Excel Workbook](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/User-Stories-and-Acceptance-Criteria/Sprint-1-User-Stories.xlsx)
- [View Sprint 2 User Stories w/ Acceptance Criteria as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/User-Stories-and-Acceptance-Criteria/Sprint-2-User-Stories.pdf)
- [Download Sprint 2 User Stories w/ Acceptance Criteria as Excel Workbook](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/User-Stories-and-Acceptance-Criteria/Sprint-2-User-Stories.xlsx)
- [View Sprint 3 User Stories w/ Acceptance Criteria as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/User-Stories-and-Acceptance-Criteria/Sprint-3-User-Stories.pdf)
- [Download Sprint 3 User Stories w/ Acceptance Criteria as Excel Workbook](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/User-Stories-and-Acceptance-Criteria/Sprint-3-User-Stories.xlsx)
***
## Application Test Cases
- [View Sprint 1 Test Cases Spreadsheet as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-1/Test_Cases.pdf)
- [View Sprint 1 Test Cases Spreadsheet as Excel Workbook](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-1/Test_Cases.xlsx)
- [View Sprint 2 Test Cases Spreadsheet as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-2/Sprint-2-Test-Cases.pdf)
- [View Sprint 2 Test Cases Spreadsheet as Excel Workbook](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-2/Sprint-2-Test-Cases.xlsx)
- [View Sprint 3 Test Cases Spreadsheet as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-3/Sprint-3-Test-Cases.pdf)
- [View Sprint 3 Test Cases Spreadsheet as Excel Workbook](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-3/Sprint-3-Test-Cases.xlsx)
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