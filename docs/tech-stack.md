# Tech Stack — DB-Hub

A record of all languages, libraries, tools, and platforms I worked with during this project.

---

## Languages

| Language | Used For |
|---|---|
| **Python** | Core backend — data ingestion, processing, automation scripts, API integrations |
| **SQL** | Database querying, metadata extraction, staleness analysis |
| **Markdown** | Documentation, process docs, runbooks |
| **JSON / YAML** | Configuration files, API payloads, data interchange |
| **Bash / Shell** | Automation scripts, scheduled jobs, deployment |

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

### Automation & Integrations
| Library | Purpose |
|---|---|
| `jira` (Python SDK) | Jira ticket creation, issue tracking, sprint management |
| `requests` + ServiceNow REST API | ServiceNow incident/task creation, workflow triggers |
| Datadog API client | Fetching metrics, utilization data, alerts |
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

### Development & Collaboration
| Tool | How I Used It |
|---|---|
| **Git** | Version control for scripts and automation code |
| **VS Code** | Primary IDE |
| **Postman** | API testing for ServiceNow and Datadog REST APIs |
| **Excel / Google Sheets** | Data analysis, tracking, reporting drafts |
| **Slack** | Cross-team communication and async updates |
| **Zoom / Teams** | Stakeholder meetings, sprint reviews |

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
| LLM prompt engineering | MoM Assist & T5T — structured output, reliability |
| Cross-functional program delivery | Working across engineering, infra, PM teams simultaneously |
| Datadog API | Pulling utilization metrics programmatically |
| ServiceNow REST API | Automating ITSM workflows from Python |
| Executive reporting | Weekly/sprint-level summaries for senior stakeholders |
| Intern Ambassador program | First India-based NVIDIA Intern Ambassador |
