# NVIDIA Internship — DB-Hub Personal Learning & Journey

> **Personal documentation repo** — a structured record of what I built, what I learned, and the journey I took as a TPM Intern at NVIDIA (Jan – July 2026).  
> No proprietary code, internal endpoints, credentials, or confidential data is included.

---

## What is DB-Hub?

DB-Hub is an **internal database governance and discovery platform** I designed and built at NVIDIA as a Technical Program Manager Intern.

The problem it solved: NVIDIA's engineering org had databases spread across global infrastructure with no single source of truth — unknown owners, stale databases accumulating costs, no automated decommission workflow.

DB-Hub became that source of truth.

---

## Impact

| Metric | Result |
|---|---|
| Databases tracked org-wide | **122,000+** |
| Database ownership resolved | **100,000+** |
| Stale databases decommissioned | **90,000+** |
| Databases reviewed (KR1 audit) | **80,000+** |
| Database records corrected | **4,000+** |
| KR1 schema coverage achieved | **100%** |
| KR2 schema coverage achieved | **95%** |
| KR3 schema coverage achieved | **95%** |
| Project Launch Review outcome | **"Good to Go"** — approved by IT-SPEED leadership (Apr 22, 2026) |

---

## Project Scope — Three Key Results (KRs)

### KR1 — Database Schema Audit & Inventory (Jan–Mar 2026)
Audited and corrected database records across MySQL, MSSQL, and MongoDB systems. Built Python scripts to query schema metadata, generate correction CSVs, and produce SQL fix scripts. Used DBeaver for validation. Achieved **99% coverage** (from <60% baseline) — MSSQL unknowns reduced from 2,000+ to 19.

### KR2 — Ownership Enrichment & Utilization Scoring (Mar 2026)
Integrated Datadog Metrics v2 REST API (30-day session activity window) to classify databases as Active / Stale. Used Helios REST API to resolve Org3-level database owners. Delivered Excel workbook outputs consumed by engineering leads.

### KR3 — DB-Hub Web Platform (Apr 2026 →)
Full-stack internal tool: Python + FastAPI backend, SQLite for state management, NVIDIA-themed HTML/CSS/JS frontend. Features: tabbed views (Inventory / Decom Suggestions / Decom Requests); owner action dropdowns (Decom Now / After Backup / In Use / Temporary / Self-Decom); ServiceNow ticket creation hooks; escalation logic. REST integrations: DBINFO (MySQL), Datadog, Helios, ServiceNow.

---

## Alongside DB-Hub

- **MoM Assist** — LLM-powered meeting summarizer → structured action items + Jira tickets (org-wide adoption)
- **T5T** — Automated executive report generation from sprint and Jira data
- Public version: [github.com/Sneha-chandra/mom-assist-lite](https://github.com/Sneha-chandra/mom-assist-lite)
- → Full docs: [docs/mom-assist-and-t5t.md](./docs/mom-assist-and-t5t.md)

---

## Recognition & Highlights

- **NVIDIA's first India-based Intern Ambassador** — campus talks, employer branding, global UR team partnership
- **Featured by NVIDIA University Recruiting** — "Day in the Life of a Technical PM Intern":  
  [NVIDIA UR LinkedIn Reel](https://www.linkedin.com/posts/nvidia-university-recruiting_day-in-the-life-of-a-technical-pm-intern-activity-7455239470477496320-vmHd)
- **Project Launch Review** — DB-Hub received "Good to Go" from IT-SPEED leadership (Apr 22, 2026)
- **3× SCOPUS-published researcher** in cybersecurity and embedded systems

---

## Repo Structure

```
nvidia-db-hub-journey/
├── README.md                          # Project overview, impact, highlights
├── docs/
│   ├── architecture-overview.md       # High-level system design (KR1–KR3)
│   ├── tech-stack.md                  # Languages, libraries, frameworks, tools
│   ├── pm-framework.md                # Agile process, roadmap, PLR, reporting
│   ├── skills-and-learnings.md        # Technical + PM + soft skills learned
│   ├── weekly-journey.md              # Week-by-week learning journal (Weeks 1–11)
│   ├── nvidia-values-reflection.md    # Personal reflection on NVIDIA's core values
│   └── mom-assist-and-t5t.md          # LLM side projects built during internship
```

---

## Quick Links

| Doc | What's inside |
|---|---|
| [Architecture Overview](./docs/architecture-overview.md) | System design, data flow, KR1–KR3 breakdown |
| [Tech Stack](./docs/tech-stack.md) | Languages, libraries, frameworks, tools, DB types |
| [PM Framework](./docs/pm-framework.md) | Agile process, roadmap, PLR, stakeholder comms |
| [Skills & Learnings](./docs/skills-and-learnings.md) | What I grew technically and as a PM |
| [Weekly Journey](./docs/weekly-journey.md) | Week-by-week log, Jan–Apr 2026 |
| [NVIDIA Values Reflection](./docs/nvidia-values-reflection.md) | How I lived NVIDIA's values in this project |
| [MoM Assist & T5T](./docs/mom-assist-and-t5t.md) | LLM productivity suite details |

---

## Context

**Role:** Technical Program Manager Intern  
**Team:** IT-SPEED (Software Project Engineering and Execution Division)  
**Company:** NVIDIA  
**Location:** Bengaluru, India  
**Duration:** January 2026 – July 2026  
**Primary Project:** Database Discovery & Insights (DB-Hub, KR1–KR3)  
**Side Projects:** MoM Assist, T5T

---

*This repo is a personal learning journal and portfolio artifact. It contains no proprietary NVIDIA code, credentials, internal system endpoints, database schemas, or confidential organizational data.*
