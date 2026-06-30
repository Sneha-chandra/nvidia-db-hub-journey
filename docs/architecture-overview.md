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
│   Datadog          DBInfo         Helios        ServiceNow      │
│  (metrics &      (inventory    (infra &        (ITSM &          │
│  monitoring)     registry)     ownership)      workflows)       │
└──────┬──────────────┬───────────────┬────────────────┬──────────┘
       │              │               │                │
       └──────────────┴───────────────┴────────────────┘
                              │
                    ┌─────────▼──────────┐
                    │   DB-Hub Backend   │
                    │   (Python)         │
                    │                   │
                    │  • Data ingestion  │
                    │  • Normalization   │
                    │  • Staleness logic │
                    │  • Owner resolution│
                    │  • Decommission    │
                    │    workflow engine │
                    └─────────┬──────────┘
                              │
              ┌───────────────┼───────────────┐
              │               │               │
    ┌─────────▼──────┐ ┌──────▼──────┐ ┌─────▼────────┐
    │  Reporting &   │ │  Jira        │ │  ServiceNow  │
    │  Dashboards    │ │  Automation  │ │  Tickets &   │
    │                │ │  (tickets,   │ │  Workflows   │
    │  Exec summaries│ │   tasks)     │ │              │
    └────────────────┘ └─────────────┘ └──────────────┘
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

## What I Personally Built

- End-to-end design of the data ingestion and normalization pipeline
- Staleness detection logic and classification rules
- Decommission workflow design (process + automation)
- Jira and ServiceNow integration scripts
- Reporting templates and exec dashboard structure
- Cross-functional delivery coordination across 3+ teams
