# Program Management Framework — DB-Hub

How I ran DB-Hub as a program, not just a project.

---

## Methodology

**Agile / Scrum** with 2-week sprints.

As the TPM, I was responsible for both the technical delivery AND the program management — which meant I was writing code AND running the sprint process simultaneously.

---

## Sprint Structure

```
Week 1, Monday     → Sprint Planning
                      - Define sprint goal
                      - Break down stories into tasks
                      - Assign owners and estimates

Daily              → Standup (async or sync)
                      - What did you do yesterday?
                      - What are you doing today?
                      - Any blockers?

Week 2, Friday     → Sprint Review + Retrospective
                      - Demo what was built
                      - Review metrics (databases discovered, decommissioned, etc.)
                      - Retro: what went well, what to improve
                      - Update roadmap based on learnings
```

---

## Roadmap Planning

I maintained a rolling roadmap with 3 horizons:

| Horizon | Timeframe | Focus |
|---|---|---|
| **Now** | Current sprint | What's in active development |
| **Next** | Next 1-2 sprints | Defined, ready to be picked up |
| **Later** | 1-3 months out | Directional, subject to change |

Key roadmap milestones for DB-Hub:
1. **KR1** — Schema audit scripts live; 99% database coverage achieved; 4K+ records corrected
2. **KR2** — Ownership enrichment working; Datadog + Helios integrations; Excel workbooks delivered
3. **KR3** — DB-Hub web platform launched; FastAPI backend; ServiceNow integration live
4. **KR4** — Exec dashboards; org-wide rollout (planned)

---

## Project Launch Review (PLR)

A significant PM milestone during the internship was driving the **Project Launch Review** — the formal gate where leadership evaluates whether a project is ready to proceed to production.

- **Outcome**: "Good to Go" — approved by IT-SPEED leadership (Apr 22, 2026)
- **What it involved**: Presenting DB-Hub's scope, architecture, KR tracking, risk assessment, and rollout plan
- **Key stakeholders**: IT-SPEED program leadership, senior engineering managers
- **Lesson**: PLR prep forced clarity on every open question — it's a forcing function for good documentation and stakeholder alignment

---

## Stakeholder Management

### Stakeholders involved
- Engineering leads (database owners, infra teams)
- Program managers (PM org for reporting and process alignment)
- Senior leadership (exec-level reporting, OKR tracking)
- Cross-functional teams (ServiceNow admins, Datadog team, Jira admins)

### Communication cadence
| Audience | Format | Frequency |
|---|---|---|
| Engineering team | Sprint standup + review | Daily / Bi-weekly |
| PM team | Status update doc | Weekly |
| Senior stakeholders | Exec summary | Bi-weekly / Monthly |
| US engineering team | Jira walkthrough + async updates | Bi-weekly (cross-timezone)

### Reporting artifacts I created
- Weekly progress reports
- Sprint review decks
- Database inventory snapshots (metrics: discovered, owned, stale, decommissioned)
- Mid-internship summary report
- Final internship progress report

---

## Process Design — Decommission Workflow

One of my key PM contributions was designing the end-to-end decommission process:

```
DISCOVERY
  DB-Hub flags database as stale (no activity > threshold)
        ↓
NOTIFICATION
  Automated notification sent to database owner
  (via ServiceNow + email)
        ↓
OWNER RESPONSE (14-day window)
  ┌─────────────────────────────────────┐
  │ Owner confirms active → mark active │
  │ Owner confirms stale → proceed      │
  │ No response → escalate              │
  └─────────────────────────────────────┘
        ↓
APPROVAL
  Engineering lead approval via ServiceNow
        ↓
DECOMMISSION
  Automated decommission workflow triggered
  Jira task created for infra team
        ↓
AUDIT
  Full audit trail logged — who approved, when, what was decommissioned
```

---

## Key PM Skills Applied

| Skill | How it was applied |
|---|---|
| **Roadmap planning** | Defined and maintained a rolling 3-horizon roadmap |
| **Stakeholder management** | Regular comms with eng leads, PM org, and senior leadership |
| **Cross-functional coordination** | Aligned 3+ teams with different priorities and timelines |
| **OKR/KR tracking** | Mapped DB-Hub milestones to measurable key results |
| **Risk management** | Identified blockers early, escalated, unblocked |
| **Documentation** | Process docs, runbooks, architecture notes, status reports |
| **Change management** | Drove org-wide adoption of DB-Hub workflows |
| **Executive communication** | Wrote exec-ready summaries and presented at sprint reviews |

---

## What I'd Do Differently

Honest retrospective notes for future reference:

1. **Earlier stakeholder alignment** — I spent time building features that needed to be redesigned after showing them to stakeholders. Earlier demos = faster feedback.
2. **More automation testing** — Some edge cases in the decommission workflow weren't caught until later sprints. A lightweight test suite from the start would have helped.
3. **Clearer ownership RACI** — With 3+ teams involved, a clearer RACI matrix at the start would have reduced some coordination overhead mid-sprint.
4. **Document as you build** — Retrospective documentation is harder than inline documentation. Start the runbook on day 1, not day 90.
