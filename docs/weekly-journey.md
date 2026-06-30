# Weekly Journey — DB-Hub Internship (Jan–Apr 2026)

A personal log of what happened each week — what I built, what I learned, and how the project evolved. This is written from memory and notes, not from internal system exports.

> Weeks 1–11 cover Jan 27 – Apr 10, 2026. The internship continues through July 2026.

---

## Week 1 — Onboarding & Orientation (Jan 27)

**What happened:**
- First week at NVIDIA Bengaluru. Set up workstation, access credentials, tools (DBeaver, Confluence, Jira, Slack).
- Introductory sessions with manager, mentor, and technical leads.
- Got introduced to the DB-Hub project concept and the problem it was solving.
- Reviewed existing documentation (very limited — the project was early-stage).
- Started understanding the DB landscape: what types of databases existed, how they were cataloged, what "unknown owner" meant at org scale.

**What I learned:**
- How large organizations accumulate technical debt in database infrastructure.
- The gap between what exists on paper (catalog) and what exists in reality.
- NVIDIA's internal tools ecosystem: Jira (Jira SW for sprints, Jira Align for program-level roadmap), Confluence, ServiceNow.
- The concept of OKRs and KRs — how DB-Hub mapped to measurable key results.

---

## Week 2 — KR1 Scoping & First Scripts (Feb)

**What happened:**
- KR1 formally scoped: audit and correct database schema records across MySQL, MSSQL, and MongoDB.
- Started writing first Python scripts to query database metadata via `information_schema` (MySQL).
- Mapped out the data model: what fields were missing, what was incorrect, what needed to be fixed.
- Set up local DBeaver connection to review query outputs visually.

**What I learned:**
- `information_schema` is the standard metadata layer in MySQL — didn't know this before.
- The scale of the problem: <60% of records were accurate at baseline.
- Writing Python for data extraction vs writing Python for web apps — very different patterns.
- How to design a correction script that's safe to run (idempotent, auditable, reversible).

---

## Weeks 3–4 — KR1 in Full Swing (Feb)

**What happened:**
- Expanded scripts to cover MSSQL (different metadata query syntax vs MySQL).
- MSSQL had the most "unknown" records — initially 2,000+ records with no identifiable owner or type.
- Began generating correction CSVs: one row per database record that needs a fix, with proposed values.
- Started SQL fix script generation — automated scripts that would apply the corrections.
- DBeaver used daily to validate queries before running at scale.

**What I learned:**
- MSSQL's system catalogs (`sys.databases`, `sys.tables`) work differently from MySQL's `information_schema`.
- The discipline of never running an untested correction at scale — always validate on a small sample first.
- Pandas for data wrangling: deduplication, null handling, type normalization across 80K+ rows.
- How to communicate technical progress to non-technical stakeholders in weekly reports.

---

## Week 5 — MongoDB & Cross-DB Normalization (Feb–Mar)

**What happened:**
- Extended KR1 scope to MongoDB — different paradigm (document store, no fixed schema).
- MongoDB metadata extraction required a different approach: querying collection stats, db.list_collection_names().
- Started cross-DB normalization: how do you represent MySQL, MSSQL, and MongoDB records in one unified CSV format?
- MSSQL unknowns reduced from 2,000+ to under 300 through targeted correction campaigns.

**What I learned:**
- MongoDB is structurally very different from relational DBs — "schema" is a fuzzy concept there.
- Data normalization across heterogeneous sources is harder than it looks — the same field can mean different things in different DB types.
- The value of a unified data model: once you have one, all downstream logic becomes much simpler.

---

## Week 6 — Coverage Push & MSSQL Breakthrough (Mar)

**What happened:**
- Intensive push on KR1 coverage. Focus shifted from MySQL to the remaining MSSQL unknowns.
- Applied targeted enrichment: cross-referencing against team directories, ServiceNow records, historical Jira tickets.
- MSSQL unknown records: 300+ → sub-100 range by end of week.
- Started producing weekly KPI snapshots: coverage %, records corrected, unknowns remaining.
- Began Jira Walkthrough session prep with the US engineering team for cross-timezone alignment.

**What I learned:**
- Manual enrichment has a ceiling — automation gets you to 80–90%, human judgment fills the last gap.
- KPI dashboards are only useful if the underlying data is accurate — learned to validate the metrics, not just report them.
- Working across timezones: Bengaluru + US overlap window is narrow. Async communication (Confluence + Slack) becomes critical.

---

## Week 7 — 80% Coverage Milestone (Mar)

**What happened:**
- **80% schema coverage achieved** — first major KR1 milestone.
- MSSQL unknowns: down to 19 (from 2,000+ at the start of KR1).
- 4,000+ database records corrected total by this point.
- First formal sprint review with senior stakeholders — presented KR1 progress with coverage metrics.
- Started scoping KR2: how do we go from "we know what exists" → "we know who owns it and whether it's being used"?

**What I learned:**
- Sprint review is where the real PM work happens — translating raw data into a story leadership can act on.
- 80% is a milestone, not a destination. The last 20% often takes as long as the first 80%.
- Stakeholders ask very different questions than engineers — focused on "what does this mean for cost and risk?" not "how does the script work?"
- How to present work that's still in progress without underselling or overselling.

---

## Week 8 — 95% Coverage & KR2 Kickoff (Mar)

**What happened:**
- **95% schema coverage achieved** — second major KR1 milestone.
- KR2 formally started in parallel: Datadog Metrics v2 REST API integration.
- First Datadog API calls: pulling 30-day session activity window per database.
- Learning the Datadog API auth model, pagination, rate limits.
- Helios REST API scoped for Org3 owner enrichment.

**What I learned:**
- REST API integration pattern: read the docs → prototype in Postman → implement in Python → wrap in error handling. Repeated this pattern every time.
- Datadog's Metrics v2 API requires careful query construction — the metric names and tag filters are very specific.
- Rate limiting is real at scale — had to implement backoff and retry logic from the start.
- Running two KRs in parallel required careful time management and clear separation of concerns.

---

## Week 9 — KR2 Integrations & Ownership Data (Mar–Apr)

**What happened:**
- Helios REST API integration live — pulling Org3-level owner data for each database.
- Started joining Datadog utilization data with Helios ownership data: unified view (database + usage + owner).
- Excel workbook generation: structured output consumed by engineering leads to review and take action.
- Continued coverage push for KR1 — addressing edge cases and difficult records.

**What I learned:**
- Joining data from two different APIs (Datadog + Helios) on a common key (database identifier) — the key naming conventions didn't always match. Spent time on normalization.
- Excel as a communication tool: sometimes the most impactful "dashboard" is a well-structured spreadsheet.
- Ownership data is messy in real organizations. Teams get reorganized, people leave, projects get abandoned. You need heuristics, not just lookups.

---

## Week 10 — 99% Coverage & KR1 Completion (Apr)

**What happened:**
- **99% schema coverage achieved** — KR1 complete.
- Final correction pass on remaining edge cases.
- KR2 output delivered: ownership + utilization workbooks for engineering leads.
- Started KR3 design: what does the DB-Hub web platform need to do?
- Conversations with stakeholders on KR3 requirements: what view do engineers need, what actions should they be able to take?

**What I learned:**
- 99% is the realistic ceiling for a project like this — the last 1% are genuinely ambiguous records (no system of record, team disbanded, project archived years ago).
- Designing software from requirements conversations is different from building to a spec. You have to synthesize what people say they want into what they actually need.
- Writing a proper requirements doc before starting to code — a habit I built at NVIDIA.

---

## Week 11 — KR3 Development Begins (Apr 10)

**What happened:**
- KR3 development started: Python + FastAPI backend, SQLite for state management.
- Set up the project structure: separate modules for API endpoints, data access, ServiceNow integration, Helios/Datadog pulls.
- First FastAPI endpoints live: GET /inventory, GET /decom-suggestions.
- NVIDIA-themed HTML/CSS/JS frontend scaffolded: three-tab layout (Inventory / Decom Suggestions / Decom Requests).
- ServiceNow ticket hook designed (not yet wired up).
- **KR3 progress at end of Week 11: ~40%.**
- **Project Launch Review (PLR)** preparation ongoing — received "Good to Go" on Apr 22, 2026 from IT-SPEED leadership.

**What I learned:**
- FastAPI is significantly more ergonomic than Flask for building REST APIs — type annotations + auto-generated docs out of the box.
- SQLite is underrated for small-scale state management — no infra overhead, perfect for a single-instance tool.
- The PLR process: how NVIDIA gates projects before production deployment. Preparing the PLR forces you to answer every hard question about your design.
- Frontend for internal tools doesn't need to be complex — clarity and function matter more than aesthetics.

---

## Reflection: What Changed Week Over Week

Looking back across 11 weeks:

- **Weeks 1–2**: Learner mode — absorbing tools, context, codebase, team dynamics.
- **Weeks 3–6**: Builder mode — heads-down on KR1, iteration, debugging, data quality.
- **Weeks 7–8**: Presenter mode — sprint reviews, stakeholder communication, KPI tracking.
- **Weeks 9–10**: Integrator mode — connecting systems (Datadog + Helios), cross-KR coordination.
- **Week 11+**: Architect mode — designing KR3 from requirements to implementation.

Each mode required different skills. The internship taught me how to switch between them — and how to know which one a given situation calls for.
