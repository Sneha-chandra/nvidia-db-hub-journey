# Architecture Overview — DB-Hub

> High-level system design based on publicly shareable information only.  
> No internal endpoints, credentials, org-specific configs, or proprietary logic included.

---

## The Problem

Large-scale engineering organizations accumulate databases over years — from product launches, experiments, migrations, and team changes. Without a governance layer:

- Nobody knows **who owns** which database
- **Stale databases** (unused for months/years) keep incurring infrastructure costs
- **Decommissioning** is manual, slow, and error-prone
- **Discovery** (finding what databases exist) requires asking multiple teams

DB-Hub was built to solve all of this systematically.

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         DATA SOURCES                            │
│                                                                 │
│   Datadog (v2)     DBInfo (MySQL)   Helios          ServiceNow  │
│  session metrics   inventory        Org3 ownership  ITSM        │
└──────┬──────────────┬───────────────┬────────────────┬──────────┘
       │              │               │                │
       └──────────────┴───────────────┴────────────────┘
                              │
                    ┌─────────▼──────────────┐
                    │   DB-Hub Backend        │
                    │   Python + FastAPI      │
                    │   SQLite (state)        │
                    │                        │
                    │  • Data ingestion       │
                    │  • Normalization        │
                    │  • Staleness logic      │
                    │  • Owner resolution     │
                    │  • Decommission engine  │
                    │  • REST API endpoints   │
                    └─────────┬──────────────┘
                              │
         ┌────────────────────┼────────────────────┐
         │                    │                    │
┌────────▼────────┐  ┌────────▼────────┐  ┌────────▼────────┐
│  DB-Hub UI      │  │  Jira           │  │  ServiceNow     │
│  HTML/CSS/JS    │  │  Automation     │  │  Ticket hooks   │
│                 │  │  (tickets,      │  │  Decom          │
│  Tabs:          │  │   tasks)        │  │  approvals      │
│  • Inventory    │  └─────────────────┘  └─────────────────┘
│  • Decom Suggest│
│  • Decom Req    │
│  Owner actions  │
└─────────────────┘
```

---

## Key Components

### 1. Data Ingestion Layer
- Pulls database metadata from multiple internal systems
- Normalizes data into a unified schema
- Handles deduplication across sources (same database may appear in multiple systems)
- Runs on a scheduled cadence

### 2. Ownership Resolution Engine
- Cross-references database records against team/owner registries
- Flags databases with no identifiable owner
- Generates ownership reports for engineering leads

### 3. Staleness Detection
- Applies configurable thresholds (e.g. "no activity in 90 days")
- Classifies databases as: Active / Stale / Candidate for Decommission
- Feeds into the decommission workflow

### 4. Decommission Workflow Engine
- Automated pipeline: flag → notify owner → approval → decommission
- Integrated with ServiceNow for ticket creation and tracking
- Integrated with Jira for engineering task assignment
- Audit trail for every decommission action

### 5. Reporting & Exec Dashboards
- Summary metrics: total databases, stale count, resolved ownership, decommissioned
- Team-level breakdowns
- Exec-ready reporting format (used in sprint reviews and stakeholder updates)

---

## Design Principles

| Principle | How it was applied |
|---|---|
| **Single source of truth** | All database metadata normalized into one unified view |
| **Automation-first** | Every repetitive step (discovery, flagging, ticketing) automated |
| **Auditability** | Every action logged with timestamp, actor, and reason |
| **Scalability** | Designed to handle 100K+ database records |
| **Minimal friction** | Integrations into existing tools (Jira, ServiceNow) teams already use |

---

## Integration Points

| System | Role in DB-Hub |
|---|---|
| **Datadog** | Database performance metrics, utilization signals |
| **DBInfo** | Internal database inventory registry |
| **Helios** | Infrastructure ownership and team mapping |
| **ServiceNow** | ITSM ticket creation, decommission approvals, workflow tracking |
| **Jira** | Engineering task creation, sprint tracking, action items |

---

## KR Breakdown

### KR1 — Schema Audit & Inventory (Jan–Mar 2026)
- Python scripts querying `information_schema` (MySQL), system catalogs (MSSQL), and MongoDB metadata
- Generated correction CSVs and SQL fix scripts per database type
- DBeaver used for manual validation of corrections
- Achieved 99% schema coverage; MSSQL unknowns: 2,000+ → 19

### KR2 — Ownership Enrichment & Utilization (Mar 2026)
- Datadog Metrics v2 REST API: 30-day session activity window per database
- Helios REST API: Org3-level owner resolution from NVIDIA's infra directory
- Output: Excel workbooks with owner + utilization columns for engineering leads
- Classification: Active / Stale / Candidate for Decommission

### KR3 — DB-Hub Web Platform (Apr 2026 →)
- **Backend**: Python + FastAPI — REST endpoints for inventory data, decom suggestions, owner action submissions
- **State management**: SQLite — persisting owner responses, decom request status, escalation events
- **Frontend**: NVIDIA-themed HTML/CSS/JS — three-tab layout
  - *Inventory tab*: full DB catalog view with filters
  - *Decom Suggestions tab*: AI/heuristic-flagged stale DBs
  - *Decom Requests tab*: in-flight decom workflows with status tracking
- **Owner action dropdowns**: Decom Now / After Backup / In Use / Temporary / Self-Decom
- **ServiceNow hooks**: Ticket auto-created on Decom Now; escalation path for no-response
- **Escalation logic**: Configurable window → auto-escalate to engineering lead if no owner response

---

## What I Personally Built

- End-to-end design of the data ingestion and normalization pipeline (KR1–KR3)
- KR1 schema audit scripts — MySQL, MSSQL, MongoDB metadata extraction and correction
- KR2 ownership enrichment — Datadog + Helios REST API integrations
- KR3 FastAPI backend — REST endpoints, SQLite state management, ServiceNow ticket hooks
- KR3 frontend — NVIDIA-themed tabbed UI, owner action forms, escalation workflow
- Staleness detection logic and classification rules
- Decommission workflow design (process + automation)
- Reporting templates and exec dashboard structure
- Cross-functional delivery coordination across 3+ teams
