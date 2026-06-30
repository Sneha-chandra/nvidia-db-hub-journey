# Tech Stack — DB-Hub

A record of all languages, libraries, tools, and platforms I worked with during this project.

---

## Languages

| Language | Used For |
|---|---|
| **Python** | Core backend — data ingestion, processing, automation scripts, API integrations, FastAPI web server |
| **SQL** | Database querying, metadata extraction, staleness analysis, correction scripts (MySQL, MSSQL, MongoDB) |
| **HTML / CSS / JavaScript** | KR3 DB-Hub frontend — NVIDIA-themed UI, tabbed interface, owner action forms |
| **Markdown** | Documentation, process docs, runbooks |
| **JSON / YAML** | Configuration files, API payloads, data interchange |
| **Bash / Shell** | Automation scripts, scheduled jobs, deployment |

---

## Database Types Worked With (KR1)

| DB Type | What I did |
|---|---|
| **MySQL** | Schema metadata extraction via `information_schema`; correction script generation; DBINFO MySQL integration (KR3) |
| **MSSQL** | Schema audit — reduced unknown records from 2,000+ to 19; correction CSVs + SQL fix scripts |
| **MongoDB** | Metadata extraction and catalog reconciliation |

---

## Python Libraries & Frameworks

### Data & Processing
| Library | Purpose |
|---|---|
| `requests` | HTTP calls to internal APIs (Datadog, ServiceNow, etc.) |
| `pandas` | Data normalization, transformation, deduplication |
| `json` / `csv` | Parsing and exporting structured data |
| `datetime` | Staleness threshold calculations |
| `logging` | Structured logging across pipeline stages |
| `argparse` | CLI tooling for scripts |
| `dotenv` | Environment variable management |

### Web Framework (KR3)
| Library | Purpose |
|---|---|
| `fastapi` | KR3 backend HTTP server — REST endpoints for inventory, decom suggestions, owner actions |
| `sqlite3` | KR3 state management — persisting decom request status, owner responses, escalation state |
| `uvicorn` | ASGI server for FastAPI |

### Automation & Integrations
| Library | Purpose |
|---|---|
| `jira` (Python SDK) | Jira ticket creation, issue tracking, sprint management |
| `requests` + ServiceNow REST API | ServiceNow incident/task creation, decom ticket hooks, workflow triggers |
| Datadog Metrics v2 REST API | KR2 — 30-day session activity window, utilization classification (Active/Stale) |
| Helios REST API | KR2 — Org3-level owner enrichment and team mapping |
| `schedule` / cron | Scheduling periodic data refresh jobs |

### LLM Tooling (MoM Assist & T5T)
| Library | Purpose |
|---|---|
| `anthropic` | Claude API — meeting summarization, action item extraction |
| `openai` | GPT API — alternative LLM backend |
| Prompt engineering (no library) | Structured prompt design, JSON output enforcement |

---

## Platforms & Tools

### Program Management
| Tool | How I Used It |
|---|---|
| **Jira** | Sprint planning, backlog grooming, tracking DB-Hub milestones, creating automated tickets |
| **ServiceNow** | ITSM workflow integration — decommission approvals, incident tracking |
| **Confluence** | Documentation, runbooks, architecture diagrams |
| **Agile / Scrum** | 2-week sprints, daily standups, sprint reviews |

### Monitoring & Observability
| Tool | How I Used It |
|---|---|
| **Datadog** | Database utilization metrics, alerting, dashboards |
| Dashboards | Built custom metric views for DB-Hub reporting |

### Data Tooling
| Tool | How I Used It |
|---|---|
| **DBeaver** | GUI-based DB validation — visually verified schema corrections across MySQL and MSSQL instances |
| **Power BI** | Built and reviewed DB governance dashboards — KR1/KR2 metrics visualization for leadership reporting |
| **Excel / Google Sheets** | Data analysis, correction tracking, ownership workbooks |

### Development & Collaboration
| Tool | How I Used It |
|---|---|
| **Git / Perforce** | Version control — Git for scripts, Perforce for NVIDIA's internal infra (introductory training) |
| **VS Code** | Primary IDE |
| **Postman** | API testing and prototyping for ServiceNow, Datadog, Helios REST APIs |
| **Slack** | Cross-team communication and async updates |
| **Zoom / Teams** | Stakeholder meetings, sprint reviews |
| **NVBugs** | NVIDIA's internal bug tracking system — logging defects and tracking fixes in DB records |

### Program Management Tools
| Tool | How I Used It |
|---|---|
| **Jira SW** | Sprint planning, backlog management, DB-Hub milestone tracking, automated ticket creation |
| **Jira Align** | Program-level roadmap visibility (separate from Jira SW) — OKR and KR alignment at the program layer |
| **ServiceNow** | ITSM workflow integration — decommission approvals, incident tracking |
| **Confluence** | Documentation, runbooks, architecture diagrams, sprint notes |

---

## Infrastructure Concepts Worked With

- Database governance at scale (100K+ resources)
- REST API design and consumption
- Data pipeline architecture (ingest → normalize → process → report)
- Scheduled automation jobs
- Infrastructure decommissioning workflows
- ITSM process design (ServiceNow)
- LLM integration patterns (prompt → structured JSON output)
- Org-wide tooling adoption and change management

---

## Concepts I Got Hands-On With for the First Time

| Concept | Context |
|---|---|
| Database governance at org scale | DB-Hub — 122K+ databases across global engineering |
| FastAPI web framework | KR3 backend — REST API server, routing, request/response models |
| SQLite for application state | KR3 — persisting decom requests, owner responses, escalation tracking |
| LLM prompt engineering | MoM Assist & T5T — structured output, reliability |
| Cross-functional program delivery | Working across engineering, infra, PM teams simultaneously |
| Datadog Metrics v2 REST API | KR2 — session-based utilization classification at scale |
| Helios REST API | KR2 — programmatic owner enrichment from org directory |
| ServiceNow REST API | Automating ITSM workflows from Python |
| DBeaver | Schema-level DB validation — GUI querying across multiple DB types |
| Power BI | Dashboard creation for governance metrics reporting |
| Jira Align | Program-level OKR tracking (different from sprint-level Jira SW) |
| Perforce | NVIDIA's internal version control system (training context) |
| NVBugs | NVIDIA-internal bug tracking — logging and resolving schema defects |
| Executive reporting | Weekly/sprint-level summaries for senior stakeholders |
| Intern Ambassador program | First India-based NVIDIA Intern Ambassador |
