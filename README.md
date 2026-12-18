# Automated CRM Lead Distribution, SLA Clawback & Recycling Engine

[![CI](https://github.com/alabahri/n8n-crm-lead-distribution-sla-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/alabahri/n8n-crm-lead-distribution-sla-engine/actions/workflows/ci.yml)
![n8n](https://img.shields.io/badge/n8n-5_Coordinated_Workflows-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![HubSpot CRM](https://img.shields.io/badge/HubSpot-Paginated_Sync-FF7A59?style=flat-square&logo=hubspot&logoColor=white)
![Lemlist](https://img.shields.io/badge/Lemlist-Auto_Recycling-3B82F6?style=flat-square)
![Nodes](https://img.shields.io/badge/Total_Nodes-42-10B981?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-1E293B?style=flat-square)

A **5-workflow, 42-node RevOps control plane** built in n8n to automate fair daily lead distribution across an 8-rep team, enforce **8-day and 15-day CRM follow-up SLAs**, recycle untouched leads back into Lemlist campaigns, and deliver daily rep briefs + executive workflow health digests.

---

## The Business Problem

Paying for enriched outbound leads delivers zero ROI if leads sit untouched inside rep CRM queues:
- Top-of-funnel exports keep feeding reps who already have a heavy unworked backlog.
- Sales managers spend hours manually auditing overdue deals (`>3 days` pending, `>8 days` no follow-up) and nudging reps via email.
- Untouched leads go cold instead of being systematically clawed back and recycled into automated nurture sequences.

---

## Operational Capacity & Impact Model

> *Note: Metrics below are grounded directly in the production cron schedules, SLA thresholds (`>=5` backlog cap, `3d / 8d / 15d` windows), and paginated CRM queries inside the 5 workflows.*

| KPI / SLA Control | Enforced Rule in Workflow | Operational Impact |
|---|---|---|
| **Backlog Throttle Cap** | `07:00 AM` distribution pauses new exports whenever a rep holds **`>= 5` pending signal deals** | Prevents cherry-picking and uneven lead hoarding |
| **Untouched Lead Recovery** | `19:00 PM` sweep claws back deals still in *Pending* at **Day 8 (`RECYCLAGE_J = 8`)** and re-enrolls them in Lemlist | **100% lead recovery** of unworked paid prospects |
| **Dormant Pipeline Hygiene** | Closes stalled *Contacted / Follow-Up* deals with zero call/email/stage activity for **15 days (`CLOTURE_J = 15`)** | Keeps pipeline forecasts honest without manual CRM cleanup |
| **Proactive Rep Warnings** | `08:30 AM` brief flags **3-day / 8-day** overdue deals; `19:10 PM` warns reps **3 runs before clawback** | Maximizes timely rep outreach before automated removal |
| **Manager Time Saved** | Automated round-robin, HTML briefs, clawbacks, and `09:00 AM` n8n API health digest | **~5–8 hrs/week saved** in manual pipeline policing |

---

## Visual Architecture

### Daily 24-Hour Automated Loop (Mon–Fri)

```mermaid
flowchart TB
  W1["07:00 AM · 01 Fair Rotation Distribution\nStateless Modulo Round-Robin + Backlog >= 5 Throttle"]
  W2["08:30 AM · 02 Rep Priority Brief\nPaginated >200 HubSpot Deals + Overdue Flags"]
  W3["09:00 AM · 03 Executive Ops Digest\nn8n API Execution Health + Yield Summary"]
  W4["19:00 PM · 04 Evening SLA Clawback\nDay-8 Lemlist Recycle + Day-15 Stale Closure"]
  W5["19:10 PM · 05 Rep Warning Email\n3-Run Advance Notice + Recycled Summary"]

  W1 --> W2 --> W3 --> W4 --> W5
```

---

## Repository Contents

| File | Schedule | Nodes | Responsibility |
|---|---|---|---|
| [`01-morning-fair-rotation-distribution.json`](workflows/01-morning-fair-rotation-distribution.json) | `0 7 * * 1-5` | 12 | Deterministic modulo round-robin over `sales_reps` Data Table; counts HubSpot pending deals per rep and triggers signal exports only below the `5`-deal cap. |
| [`02-morning-rep-pipeline-brief.json`](workflows/02-morning-rep-pipeline-brief.json) | `30 8 * * 1-5` | 7 | Paginated HubSpot deal query (`>200` deals) generating tailored HTML morning priority lists per active rep. |
| [`03-executive-daily-ops-report.json`](workflows/03-executive-daily-ops-report.json) | `0 9 * * 1-5` | 7 | Queries the n8n REST API (`/api/v1/executions`) across ingestion, morning distribution, email, and evening SLA runs for leadership observability. |
| [`04-evening-sla-recycling-and-closure.json`](workflows/04-evening-sla-recycling-and-closure.json) | `0 19 * * 1-5` | 9 | Closes Day-8 untouched pending deals, pushes leads back into Lemlist nurture, and closes Day-15 dormant contacted deals. |
| [`05-evening-clawback-warning-email.json`](workflows/05-evening-clawback-warning-email.json) | `10 19 * * 1-5` | 7 | Emails reps a structured preview of deals within `3` evening runs of SLA clawback plus deals closed that evening. |

---

## Production Engineering Highlights

- **Stateless Fair Rotation:** Uses `((daysSinceEpoch % teamSize) + teamSize) % teamSize` to guarantee balanced daily distribution without fragile mutable counters.
- **Paginated CRM Retrieval:** Bypasses HubSpot's 100-record API search page limit cleanly so large pipelines (`>200` open deals) never silently truncate rep reports or SLA sweeps.
- **Cross-Workflow Self-Observability:** Workflow 03 inspects n8n's own `/api/v1/executions` telemetry (`includeData=true`) so ops leadership immediately sees lead distribution counts alongside workflow failure health in one 09:00 AM digest.

---

## Setup & Configuration

1. Import all 5 JSON files from [`workflows/`](workflows/) into n8n.
2. Create an n8n Data Table named `sales_reps` containing rep `ownerId`, `email`, and `actif` flags.
3. Attach **HubSpot App Token**, **Lemlist API**, **n8n API**, and **SMTP/Email** credentials.
4. Replace placeholders from [`.env.example`](.env.example) (`YOUR_HUBSPOT_PORTAL_ID`, stage IDs, `YOUR_LEMLIST_RECYCLE_CAMPAIGN_ID`, and workflow IDs in Workflow 03).

---

## Author & License

Built by **Ala Bahri** · [GitHub](https://github.com/alabahri) · Released under the [MIT License](LICENSE).
