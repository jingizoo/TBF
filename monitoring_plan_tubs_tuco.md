## High-level KPIs (post–go-live US Billing)

### Run reliability

* **Invoice run success rate (%)** = successful runs / total scheduled runs
* **On-time completion (%)** = runs completed within SLA window
* **Re-run rate (# / %)** = runs requiring restart/reprocess
* **Billing cycle time** = start-to-finish time for full cycle (rating → invoicing → delivery → posting)

### Interface health (per interface: AR/GL, tax, print/email, payments, CRM/customer master)

* **Interface success rate (%)**
* **Queue/backlog age (max hours)** = oldest unprocessed item
* **Control total match (count + amount)** = source vs target
* **Reprocess volume (# / day)**

### Financial/control KPIs

* **Invoice control totals** (count, gross, net, tax) vs expected band
* **AR/GL posting match (%)** = posted total / billed total (± tolerance)
* **Tax variance (top jurisdictions)** = expected vs actual
* **Credit memo/adjustment rate (%)** + approval compliance (%)

### Customer impact

* **Billing-related tickets (#/day) + trend**
* **Dispute rate (%)** = disputes / invoices
* **Invoice delivery failure rate (%)** (email bounces/print rejects)
* **Refund/chargeback rate (%)** (if applicable)

### Stability/ops

* **Sev1/Sev2 opened vs closed (daily)**
* **MTTA / MTTR** (acknowledge + restore)
* **Defect backlog aging** (# older than X days)

---

## What to say (talk track) for each objective

### 1) Objective & scope

“Today we’re aligning on how we’ll keep billing stable post go-live. Scope includes invoice generation, delivery, postings, and the critical interfaces. We’ll run hypercare with a daily cadence initially, then taper once KPIs stabilize.”

### 2) Stabilization KPIs

“We’ll measure success with a small set of KPIs: run success and on-time completion, interface success and backlog age, posting/control-total matches, and Sev1/Sev2 volume plus MTTR. If these stay green across two billing cycles, we exit hypercare.”

### 3) Daily control checks

“Every day we’ll validate invoice control totals (count/$/tax), confirm AR/GL totals match within tolerance, and review exceptions/backlogs. If a stop-the-line trigger hits—failed invoice run, stuck queues, posting failures—we escalate immediately.”

### 4) Dashboard & reporting

“We’ll publish one dashboard as the single source of truth: run status, interface health, control totals, incidents, and top defects. Each KPI has an owner and a threshold; red/amber/green is based on those thresholds.”

### 5) Incident & escalation model

“Sev1 is anything that blocks invoicing, delivery, or posting, or creates widespread incorrect bills. Sev1 gets an immediate bridge and updates every 30–60 minutes. Sev2 has a workaround but must have an owner, ETA, and daily updates.”

### 6) Actions & ownership

“Before we close, we’ll confirm owners for each KPI, interface, and runbook; finalize thresholds/tolerances; and agree the next-48-hour checklist. We leave with clear accountability and a predictable daily rhythm.”
