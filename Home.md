# NotifyEngine - Pace University Capstone Project

***

<div align="center">
  <img src="https://raw.githubusercontent.com/htmw/2026S-Algo-Rhythms/main/assets/images/branding/notify-engine-logo.jpg" alt="NotifyEngine Logo" width="200" />
  <h1>NotifyEngine</h1>
  <p><strong>ML-Powered Notification Delivery Service with Adaptive Channel Routing</strong></p>
  <p>
    <a href="https://notifyengine.io">Website</a> · 
    <a href="https://github.com/htmw/2026S-Algo-Rhythms">Repository</a>
  </p>
</div>

---

## Project Description

NotifyEngine is an intelligent notification routing service that learns from user behavior to automatically choose the best delivery channel (email, SMS, push, or in‑app) for every message. Designed for developers and product teams sending high‑volume notifications, it replaces static routing rules with an XGBoost ML model that adapts per‑user in real time.

Unlike developer tools like Courier, Knock, or Novu that rely on fixed priority rules, and enterprise platforms like Braze or MoEngage that cost $50K+/year and aren't developer-first, NotifyEngine offers a simple API with per‑user ML routing that continuously improves with every notification sent.

**Key outcomes:** Higher engagement rates, lower SMS spending, circuit breaker during provider outages, and no manual routing logic to maintain.

***

## Team Members

<div align="center">
<table>
  <tr>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/htmw/2026S-Algo-Rhythms/main/assets/images/team/Zeeya.png" width="250"><br /><strong>Zeeya Ramani</strong><br />Data Analyst / Developer</td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/htmw/2026S-Algo-Rhythms/main/assets/images/team/Salvatore.png" width="250"><br /><strong>Salvatore Ardisi</strong><br />Technical Lead & Architect / Scrum Master</td>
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
_See Architecture at a Glance above. Detailed component diagram coming Sprint 1._

### ER Diagram
_Coming Sprint 1_

### Context Diagram
_Coming Sprint 1_

### Sequence Diagram
_Coming Sprint 1_

***

## Languages and Tools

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

## NotifyEngine Final Application Artifacts

### Final MVP Demo
_Coming Sprint 3_

### Application Manuals

**User Manual**-_Coming Sprint 3_

**Deployment Manual**-_Coming Sprint 3_

**API Documentation**-_Coming Sprint 3_

### Technical Paper
_Draft coming Sprint 2 · Final coming Sprint 3_

***

## CS691 - Spring 2026 Deliverables

### Product User Stories and Acceptance Criteria

_View User Stories and Acceptance Criteria Spreadsheet as PDF | Download Product Backlog as Excel Workbook-Coming Sprint 1_

***

### Sprint 0

#### Presentations

0. [Watch Sprint 0 Presentation Video](https://www.youtube.com/watch?v=PkGLVmWrO-s) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-0/NotifyEngine_Sprint0_Presentation.mp4)
<br />0a. [View Sprint 0 Presentation Slides as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Sprint-0/NotifyEngine_Sprint0_Presentation.pdf)
<br />0b. [Download Sprint 0 Presentation Slides as PowerPoint](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-0/NotifyEngine_Sprint0_Presentation.pptx)

#### Completed Tasks
_0. [Sprint 0 Completed Tasks]()-Coming Soon_

#### Retrospective
0. [Watch Sprint 0 Retrospective Video](https://youtu.be/Gf7MKz1m--s?si=fUHoVWnGt7qbSsKJ) | [Click here to download mp4 File](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-0/NotifyEngine_Sprint0_Retrospective.mp4)

***

### Sprint 1

#### Planning
_1. Watch Sprint 1 Sprint Planning Video | Click here to download mp4 file-Coming Mar 26_

#### Presentations (Sprint Reviews)
_1. Watch Sprint 1 Presentation Video | Click here to download mp4 File-Coming Mar 26_
<br />_1a. View Sprint 1 Presentation Slides as PDF_
<br />_1b. Download Sprint 1 Presentation Slides as PowerPoint_

#### User Stories and Acceptance Criteria Sprintwise
_1a. View Sprint 1 User Stories and Acceptance Criteria Spreadsheet as PDF-Coming Mar 26_
<br />_1b. Download Sprint 1 User Stories and Acceptance Criteria as Excel Workbook_

#### Application Test Cases
_1a. View Sprint 1 Test Cases as PDF-Coming Mar 26_
<br />_1b. Download Sprint 1 Test Cases as Excel Workbook_

#### Prototype and Source Code
_1a. Link to Prototype-Coming Mar 26_
<br />_1b. Sprint 1 Source Code_

#### Sprint Burndown Chart and Completed Tasks
_1a. Sprint 1 Burndown Chart-Coming Mar 26_
<br />_1b. Completed Tasks_

#### Retrospective
_1. Watch Sprint 1 Retrospective Video | Click here to download mp4 File-Coming Mar 26_

***

### Sprint 2

#### Planning
_2. Watch Sprint 2 Sprint Planning Video | Click here to download mp4 file-Coming Apr 16_

#### Presentations (Sprint Reviews)
_2. Watch Sprint 2 Presentation Video | Click here to download mp4 File-Coming Apr 16_
<br />_2a. View Sprint 2 Presentation Slides as PDF_
<br />_2b. Download Sprint 2 Presentation Slides as PowerPoint_

#### User Stories and Acceptance Criteria Sprintwise
_2a. View Sprint 2 User Stories and Acceptance Criteria Spreadsheet as PDF-Coming Apr 16_
<br />_2b. Download Sprint 2 User Stories and Acceptance Criteria as Excel Workbook_

#### Application Test Cases
_2a. View Sprint 2 Test Cases as PDF-Coming Apr 16_
<br />_2b. Download Sprint 2 Test Cases as Excel Workbook_

#### Prototype and Source Code
_2a. Link to Prototype-Coming Apr 16_
<br />_2b. Sprint 2 Source Code_

#### Sprint Burndown Chart and Completed Tasks
_2a. Sprint 2 Burndown Chart-Coming Apr 16_
<br />_2b. Completed Tasks_

#### Retrospective
_2. Watch Sprint 2 Retrospective Video | Click here to download mp4 File-Coming Apr 16_

***

### Sprint 3

#### Planning
_3. Watch Sprint 3 Sprint Planning Video | Click here to download mp4 file-Coming May 14_

#### Presentations (Sprint Reviews)
_3. Watch Sprint 3 Presentation Video | Click here to download mp4 File-Coming May 14_
<br />_3a. View Sprint 3 Presentation Slides as PDF_
<br />_3b. Download Sprint 3 Presentation Slides as PowerPoint_

#### User Stories and Acceptance Criteria Sprintwise
_3a. View Sprint 3 User Stories and Acceptance Criteria Spreadsheet as PDF-Coming May 14_
<br />_3b. Download Sprint 3 User Stories and Acceptance Criteria as Excel Workbook_

#### Application Test Cases
_3a. View Sprint 3 Test Cases as PDF-Coming May 14_
<br />_3b. Download Sprint 3 Test Cases as Excel Workbook_

#### Prototype and Source Code
_3a. Link to Prototype-Coming May 14_
<br />_3b. Sprint 3 Source Code_

#### Sprint Burndown Chart and Completed Tasks
_3a. Sprint 3 Burndown Chart-Coming May 14_
<br />_3b. Completed Tasks_

#### Retrospective
_3. Watch Sprint 3 Retrospective Video | Click here to download mp4 File-Coming May 14_

***

## Team Working Agreement

[Team Working Agreement as PDF](https://github.com/htmw/2026S-Algo-Rhythms/blob/main/Documents/Team-Working-Agreement/Team_Working_Agreement.pdf) | [Download Team Working Agreement as DOCX](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Team-Working-Agreement/Team_Working_Agreement.docx)

***

## Additional Project Artifacts

### Product Personas

| | | |
|:---:|:---:|:---:|
| <img src="https://github.com/htmw/2026S-Algo-Rhythms/raw/main/assets/images/personas/sarah-kim.jpeg" width="250" height="300"> | <img src="https://github.com/htmw/2026S-Algo-Rhythms/raw/main/assets/images/personas/daniel-ross.jpeg" width="250" height="300"> | <img src="https://github.com/htmw/2026S-Algo-Rhythms/raw/main/assets/images/personas/amanda-lopez.jpeg" width="250" height="300"> |
| **Sarah Kim** | **Daniel Ross** | **Amanda Lopez** |
| [Backend Developer Persona PDF](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-0/Persona_Backend_Developer.pdf) | [Product Manager Persona PDF](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-0/Persona_Product_Manager.pdf) | [Growth Lead Persona PDF](https://github.com/htmw/2026S-Algo-Rhythms/raw/main/Documents/Sprint-0/Persona_Growth_Lead.pdf) |

***

### Monorepo Structure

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
│   ├── docker-compose.yml
│   ├── prometheus.yml
│   ├── grafana/dashboards/
│   └── migrations/       # PostgreSQL migrations
├── models/               # XGBoost model artifacts
├── .github/workflows/    # CI/CD + TruffleHog secret scanning
├── turbo.json
├── package.json
└── CLAUDE.md             # Project config with coding standards + security rules
```
