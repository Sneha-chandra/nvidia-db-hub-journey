# MoM Assist & T5T — LLM Productivity Suite

Side projects built alongside DB-Hub during my NVIDIA internship — both were adopted org-wide.

---

## MoM Assist — Meeting Summarizer

### What it does
Takes a meeting transcript (from Teams, Zoom, or manual notes) and produces:
- **Executive summary** (3-5 sentences)
- **Action items** with owner name, deadline, and priority
- **Decisions made**
- **Open questions / blockers**

Output is structured JSON → formatted for Confluence, email, or Jira.

### The problem it solved
After every meeting, someone had to manually write minutes, identify action items, and distribute them. This took 15-45 minutes per meeting. Multiply by the number of meetings across engineering teams → hours of overhead per sprint.

### How it works (high level)
```
Meeting ends
  → Transcript available (auto-generated or manual)
  → MoM Assist processes transcript through LLM
  → Structured output: summary + action items + decisions + blockers
  → Formatted and distributed via email / posted to Confluence
  → Action items auto-created as Jira tickets
```

### Key engineering challenges
- **Reliable structured output** — LLMs don't always return valid JSON. Built retry logic + output validation.
- **Action item attribution** — Getting the LLM to correctly identify WHO said they'd do WHAT.
- **Long transcripts** — Transcripts can exceed context windows. Implemented chunking + summarization strategy.
- **Jira integration** — Mapping extracted action items to the right Jira project, assignee, and sprint.

### Skills applied
- LLM prompt engineering (system prompts, output schema enforcement)
- Python — Anthropic/OpenAI SDK integration
- Jira API — automated ticket creation
- ServiceNow — workflow triggers
- JSON schema design
- Error handling for non-deterministic APIs

---

## T5T — Executive Reporting Automation

### What it does
Automates the generation of standardized executive reports from sprint data — pulling metrics from Jira, formatting them into a consistent template, and distributing to stakeholders.

*(T5T = internal codename — stands for a specific reporting format used by the team)*

### The problem it solved
Weekly and bi-weekly status reports were being manually compiled from Jira data, Confluence pages, and individual team updates. T5T automated the data collection and formatting, reducing report creation from ~1-2 hours to minutes.

### How it works (high level)
```
Jira sprint data → pulled via Jira API
Team updates     → collected from structured inputs
Metrics          → computed (velocity, completion rate, blockers)
        ↓
LLM generates narrative summary from structured data
        ↓
Report formatted → distributed to stakeholders
```

### Skills applied
- Jira API (sprint data, issue querying, velocity metrics)
- LLM integration (narrative generation from structured data)
- Template design (consistent exec reporting format)
- Python automation
- Stakeholder communication design

---

## Org-Wide Adoption

Both tools went from prototype → org-wide adoption during the internship. Key lessons from that process:

1. **Start with one team** — we piloted with our own team first, fixed issues, then expanded
2. **Make it zero-friction** — the tool had to work with existing workflows (Jira, ServiceNow, Teams) not replace them
3. **Documentation matters** — wrote a short user guide; adoption jumped after that
4. **Feedback loops** — weekly check-ins with early users, fast iteration on pain points

---

## Recognition

The internship work on MoM Assist was highlighted when I was featured by NVIDIA's University Recruiting team — as part of a "Day in the Life of a Technical PM Intern" reel. This was the first time an India-based NVIDIA intern was featured on the NVIDIA UR global platform.

→ [NVIDIA UR LinkedIn Reel](https://www.linkedin.com/posts/nvidia-university-recruiting_day-in-the-life-of-a-technical-pm-intern-activity-7455239470477496320-vmHd)

---

## Public Version

I built a simplified open-source version of MoM Assist for my portfolio:  
→ [github.com/Sneha-chandra/mom-assist-lite](https://github.com/Sneha-chandra/mom-assist-lite)

The public version uses the same core concept (transcript → LLM → structured output) without any NVIDIA-specific integrations.
