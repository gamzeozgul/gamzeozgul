# Gamze Özdemir

## Automation & Backend Developer
Building rule-driven systems, SQL-centered data pipelines, and operational workflows.

I design backend systems where:

- Rules make decisions
- Data is the source of truth
- Automation executes actions
- AI explains outcomes (never replaces core logic)

I focus on practical, auditable, production-minded engineering.

---

## Featured Projects

### [lead-followup](https://github.com/gamzeozgul/lead-followup) — n8n lead capture with human approval
Form/webhook → Google Sheets → Gemini draft reply → Telegram **Send / Don't send** → Gmail only after a human clicks.

- Idempotent writes (no duplicate leads / double emails)
- Structured LLM JSON + safe fallback when the model fails
- Error path notifies the owner; actions never auto-fire to the customer

**Tech:** n8n, Google Sheets, Gemini, Telegram, Gmail

### [Willow & Comb](https://github.com/gamzeozgul/willow-and-comb) — booking system for a fictional salon
One-page booking site on Google Apps Script, a Google Sheet as the owner's back office, and n8n for salon notifications, next-day reminders and review requests.

- Lock + re-check so two people cannot take the same slot
- Time-zone and daylight-saving correct (America/Chicago)
- Every mail stamped on the row, so nothing is sent twice
- Error workflow mails the owner when a scheduled run fails
- 39 automated tests, including the n8n Code nodes

**Tech:** JavaScript, Google Apps Script, Google Sheets, n8n, Gmail

---

## Live AI agents (demo links)

- **ShineWagon booking assistant** — mobile detailing quotes from a Sheets price list, collect details, hand off to book. [Live demo](https://zhzerax8oxrc.run.agentplace.io/)
- **Andean Ridge Adventures** — Cusco tour catalog agent (Agent Games): pick a trek/day tour, card with From price, Enquire / Book. Concept brand, not affiliated with the operator. [Live demo](https://pi3rwuwbanzi.run.agentplace.io/)

---

## What I Build

- Automation workflows (n8n, webhooks, async processing, CRM integrations)
- Rule-based decision engines with severity scoring & thresholds
- SQL-centered systems with reporting and audit trails
- API integrations with retry logic, normalization & deduplication
- Backend services designed for operational reliability

---

## Other projects

### [n8n Lead Enrichment & CRM Sync](https://github.com/gamzeozgul/n8n-lead-enrichment-crm)
Automated lead scoring and CRM synchronization workflow with conditional routing and notifications.

### [n8n E-commerce Order Notification](https://github.com/gamzeozgul/n8n-ecommerce-order-notification)
Automated order processing workflow with HTML email notifications and structured logging.

### [n8n Lead Generator](https://github.com/gamzeozgul/n8n-lead-generator)
Earlier portfolio piece: Overpass API lead discovery with normalization, dedupe, and a small dashboard. Stronger recent work is lead-followup and Willow.

---

## Open Source
Merged contributions to [express-rate-limit](https://github.com/express-rate-limit/express-rate-limit/pull/496) (tests), [simplefeatures](https://github.com/peterstace/simplefeatures/pull/653) (Go geometry API) and [dontbemichael](https://github.com/agentvivekkumar/dontbemichael/pull/431) (i18n).

---

## Background

**Oracle BI Consultant (2017-2019)**  
Enterprise dashboards, advanced SQL reporting, performance-focused query development

**Freelance Software & Data Work (2012-Present)**

---

## Current Focus

Open to junior / entry-level roles in:

- Automation Engineering
- Backend Development
- SQL-heavy Data / Operations

**Currently learning:** Python · LLM APIs · RAG (building small agents)

📍 Istanbul (UTC+3)  
🌍 Open to Remote & Relocation
