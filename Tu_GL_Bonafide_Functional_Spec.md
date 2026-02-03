([Past chat][1])([Past chat][1])([Past chat][1])([Past chat][1])([Past chat][1])

# Bonafide – PeopleSoft GL Functional Specification (Questionnaire-Driven)

> **Copy/paste into Wiki as-is.**
> Scope: **PeopleSoft 9.2 General Ledger** for the Bonafide acquisition integration into the TransUnion standard stack (finance-first), including multi-currency, allocations, approvals, inquiry/reporting, and security controls, with explicit attention to Bonafide entities in United Kingdom, Austria, Portugal and Netherlands.

---

## Assumptions

1. **Baseline = “TU Standard”** wherever the questionnaire indicates “TU Standard,” unless explicitly overridden in this document.
2. Bonafide will be onboarded to the standard finance stack: PeopleSoft (financial system of record), Coupa (procure-to-pay), Kyriba (treasury), Salesforce (CRM) where applicable.
3. **Tax/VAT** is handled by a **standalone tax solution initially** (day-1), but GL must support postings, reporting attributes, and audit requirements.
4. Where entity setup is unclear (e.g., which new BUs are required), developers will implement **parameterized/config-driven** designs and load templates so codes can be finalized without code changes.

---

## 1. Purpose and Objectives

### 1.1 Purpose

Implement Bonafide General Ledger requirements in PeopleSoft in a way that:

* Enables **day-1 operational posting**, close, and reporting for acquired entities.
* Aligns with the TU standard model for journals, approvals, security, and controls.
* Supports **multi-currency**, **allocations**, **drill-down**, and **reporting hierarchies**.
* Minimizes manual Excel/CSV usage by enabling standard imports/interfaces and controls.

### 1.2 Outcomes (Acceptance Criteria)

* All questionnaire items GL 1.02–GL 1.91 are addressed with:
  **(a)** delivered configuration, **(b)** required customizations (if any), **(c)** security/controls, **(d)** runbooks and test cases.
* Developers can build without additional functional clarifications beyond named “Open Inputs” tables in this document.

---

## 2. Business Context (Bonafide Integration)

Bonafide is being integrated onto the standard enterprise stack to align:

* **Legal entities / BUs**, banking, and month-end processes
* Finance data flows and interfaces (procurement, billing usage feeds, treasury)
* Like-for-like PeopleSoft finance footprint with targeted enhancements (e.g., improved journal governance, reporting alignment)

**Specific Bonafide considerations captured in the questionnaire notes**

* **Allocations**: confirm whether allocations are self-contained within the Mobile division; if yes, simplify intercompany handling.
* **Entity creation**: concern is mainly for **Austria/Portugal**; other asset purchases may be taken by existing TU legal entities.
* **Statutory ledger**: determine whether acquired entities maintain a statutory ledger and replicate into PeopleSoft (esp. Austria/Portugal).
* **TSA/transition**: recurring and reversing JEs may exist under TSA; reversing entries could occur post legal day-1.

---

## 3. Scope

### 3.1 In Scope

* GL configuration and operations:

  * Reporting year/calendar & period setup
  * Business units / ledger groups / ledgers
  * Journal entry controls (sources, types, numbering, document sequencing, control totals)
  * Approval workflow (AWE)
  * Budget journals / budgeting level (if applicable)
  * Multi-currency, FX rates, revaluation/translation and audit
  * Allocations processing
  * Recurring/accrual & auto-reversal
  * Inquiry, drill-down, reporting hierarchies, standard financial reports
  * Security & data entry restrictions by company/department
* Interfaces required for:

  * Journal import (upload/interface)
  * FX rate maintenance feeds (if not manual)
  * (Optional) statutory ledger replication load

### 3.2 Out of Scope (Day-1)

* AP/AR/Billing functional builds (except drill-down enablement and reference configuration)
* Tax engine integration (calculation), except GL postings/attributes to support VAT reporting
* New chartfield redesign (assume existing standard chartfield string unless documented otherwise)

---

## 4. Functional Design Overview (What Developers Must Deliver)

### 4.1 Deliverables Checklist (Developer-Facing)

1. **Configuration packages** (Data Mover scripts / project migrations) for:

   * BU / ledger group / ledger definitions
   * Calendar/periods
   * Journal sources, journal classes, templates
   * Journal ID numbering / auto-numbering rules
   * Document sequencing (if enabled)
   * Approval workflow configuration (AWE)
   * Allocation definitions (steps, trees, rules)
   * Multi-currency configuration (base currency, rate types, translation)
   * Security roles and row-level rules
2. **Interface assets**:

   * Journal import file layout(s), staging design, error logs
   * FX rate load mechanism (manual entry pages + optional batch load)
   * Statutory ledger replication load (if required)
3. **Reporting assets**:

   * nVision layouts / queries / Inquiry pages enablement
   * Tree structures for GL hierarchy
4. **Runbook**:

   * Daily/period-end operational steps and scheduling
   * Error handling procedures
5. **Test pack**:

   * Unit tests + SIT/UAT scripts mapped to requirement IDs

---

## 5. Requirements Traceability (Questionnaire → Build Items)

### 5.1 Traceability Matrix (GL 1.xx)

| Questionnaire # | Topic                                                                     | TU Ref                          | Spec Section     | Build Type       |
| --------------: | ------------------------------------------------------------------------- | ------------------------------- | ---------------- | ---------------- |
|               2 | Reporting year calendar/fiscal                                            | GL 1.02                         | §6.1             | Config           |
|               3 | Journal auto-numbering                                                    | GL 1.03                         | §6.2             | Config           |
|               4 | VAT/GST tracking                                                          | GL 1.04                         | §6.3             | Config/Reporting |
|               5 | Statistical accounts                                                      | GL 1.05                         | §6.4             | Config           |
|               6 | Document sequencing                                                       | GL 1.06                         | §6.5             | Config           |
|               7 | Source documents                                                          | GL 1.07                         | §6.6             | Process/Config   |
|               8 | Deletion vs gapless numbering                                             | GL 1.08                         | §6.7             | Policy/Security  |
|               9 | Journal entry method                                                      | GL 1.09, GL 1.52                | §6.8             | Interface/Config |
|              10 | Revaluation/translation audits                                            | GL 1.10, 1.47, 1.66, 1.68, 1.69 | §7.3             | Config/Process   |
|              11 | Allocations                                                               | GL 1.11–1.16                    | §8               | Config/Process   |
|           12–13 | Approval & amount-based levels                                            | GL 1.19, 1.20                   | §9               | AWE              |
|           14–16 | Journal types/inquiry, volume, control totals                             | GL 1.28, 1.29, 1.32             | §6.9–6.11        | Config/Process   |
|           17–18 | Budgets                                                                   | GL 1.33, 1.34                   | §10              | Config           |
|              19 | Companies to be created                                                   | GL 1.44                         | §6.12            | Config           |
|           20–21 | Currencies; closed period adjustments                                     | GL 1.45, 1.49                   | §7.1–7.2         | Config/Process   |
|           22–23 | Recurring/accrual; auto-reversal                                          | GL 1.30, 1.50, 1.51, 1.53       | §11              | Config/Process   |
|           24–28 | Edit errors; suspense; posting frequency; detail vs summary; FX ownership | GL 1.54–1.60, 1.65              | §6.13–6.16, §7.4 | Process/Config   |
|           29–33 | Inquiries, drill-down, hierarchies, reports                               | GL 1.78–1.83                    | §12              | Reporting        |
|           34–35 | Approval workflow automation; data entry restrictions                     | GL 1.90–1.91                    | §9, §13          | AWE/Security     |

---

## 6. Journal Entry and Core GL Configuration

### 6.1 Reporting Year (Calendar vs Fiscal) — GL 1.02

**Requirement**
Support Bonafide entities’ fiscal/calendar year reporting and month-end close.

**Design (TU Standard Default)**

* Use the corporate standard **Accounting Calendar ID** and **period definitions**.
* Create entity-specific calendars only if statutory requirements mandate different period structures.

**PeopleSoft Setup**

* Define calendar: GL > Ledgers > Maintain > Calendars (Accounting Calendar/Periods)
* Assign calendar to each GL BU and ledger group.

**Developer Deliverables**

* Calendar configuration migration objects
* Period open/close control (see §7.2)

**Testing**

* Validate period open/close by BU
* Validate adjusting periods if used

---

### 6.2 Journal Types Requiring Auto-Numbering — GL 1.03

**Requirement**
Auto-number journal IDs by journal source/type to support audit controls and usability.

**Design**

* Use delivered auto-numbering for journal IDs.
* Establish consistent **Journal ID mask rules**:

  * Prefix = BU or Region + Source/Class
  * Sequence = system-generated

**PeopleSoft Setup**

* GL > Journals > Journal Entry > Journal Sources (define sources)
* GL > Journals > Journal Entry > Journal Classes (define classes)
* GL > Journals > Journal Entry > Journal ID Mask / Auto numbering setup (depending on current TU standard design)

**Developer Deliverables**

* Source/Class setup
* Numbering configuration
* Templates (see §6.9)

**Testing**

* Create journals for each source/class; confirm IDs generated correctly.

---

### 6.3 VAT/GST Tracking & Reporting — GL 1.04

**Requirement**
Track VAT/GST impacts for reporting/audit, without necessarily calculating tax in PeopleSoft day-1.

**Design (Bonafide Day-1)**

* Tax calculation is external (standalone solution).
* GL must support:

  * Posting tax lines to correct accounts
  * Capturing VAT attributes if required for statutory reporting
  * Audit trails tying VAT postings back to source documents

**Implementation Options**

1. **Lightweight (recommended day-1)**

   * VAT postings come in as summarized journals (from AP/AR/tax solution) with reference fields populated.
2. **Full VAT framework (future)**

   * Enable PeopleSoft VAT reporting entities, VAT codes, transaction tax tables.

**Developer Deliverables**

* Confirm which option is enabled day-1 (default = option 1)
* Define required journal reference fields for VAT (see §6.6)

**Testing**

* VAT journal sample imported; verify reporting extract fields populated.

---

### 6.4 Statistical Accounts — GL 1.05

**Requirement**
Support statistical accounts if Bonafide uses them and if they impact reported results.

**Design**

* Default: **Do not enable** statistical ledgers unless confirmed required.
* If required:

  * Create STAT ledger(s)
  * Define stat account values and validation rules
  * Update reporting to include/exclude appropriately

**Developer Deliverables**

* Configuration toggle (enabled/disabled by BU)
* If enabled: ledger group update, account setup, report impacts

---

### 6.5 Document Sequencing — GL 1.06

**Requirement**
Support statutory/audit requirement for document sequencing where required.

**Design**

* Enable document sequencing only for entities requiring it (likely Austria/Portugal statutory).
* Maintain sequences by BU, journal source/class, fiscal year.

**PeopleSoft Setup**

* Set up Document Sequencing (delivered feature) and assign to journal sources/classes where required.

**Developer Deliverables**

* Document sequence definitions
* Security to prevent bypass
* Monitoring/reporting for missing sequences

---

### 6.6 Source Documents for Journals — GL 1.07

**Requirement**
Journals must carry source references (invoice, contract, usage batch, bank reference) for audit and drill-back.

**Design (TU Standard Default)**

* Mandatory population of:

  * Journal Header Reference (e.g., Batch ID / Source Document ID)
  * Long Description / Attachments link (if enabled)
  * Optional: custom fields or attachment framework use

**Implementation**

* For online journals: enforce via templates and/or page validation.
* For interface journals: enforce via staging validations.

**Developer Deliverables**

* Journal template fields and defaults
* Interface validations (reject/park records missing mandatory references)
* Error log table/report for rejected records

---

### 6.7 Journal Deletion vs Gapless Numbering — GL 1.08

**Requirement**
Define whether journals can be deleted and whether numbering must be gapless.

**Design (Recommended)**

* **No gapless guarantee** for journal IDs (system sequences may skip due to deletes/rollbacks).
* Enforce audit-friendly control instead:

  * Restrict delete to preparer role and only in “Not Edited” status
  * Prevent deletion after edit/approval
  * Maintain an audit report of deleted journals (who/when/why)

**Developer Deliverables**

* Security roles for delete permissions
* Audit query/report for deleted journals

---

### 6.8 Journal Entry Method (Online / Upload / Interface) — GL 1.09, GL 1.52

**Requirement**
Support journal creation via:

* Online entry (manual journals)
* Spreadsheet upload (if allowed)
* Automated interfaces (from procurement, billing usage, treasury, etc.)

**Design**

* Day-1:

  * Manual journals: online entry via templates
  * Interface journals: standard journal import into staging + Journal Edit/Post
  * Spreadsheet upload: allowed for controlled use only (limited roles)

**Interface Design (Functional)**

* Inbound file contains: BU, ledger group, date, source, class, lines, chartfields, amounts, currency, references.
* Validate:

  * BU/ledger validity
  * Chartfield combination edit
  * Balanced lines (unless suspense allowed)
  * Mandatory references (see §6.6)
* Load into staging; run:

  * Journal Edit (batch)
  * Approval (if required)
  * Post

**Developer Deliverables**

* File layout + sample files
* Staging table usage (delivered or custom, depending on current TU standard)
* Error handling and reprocess mechanism

---

### 6.9 Journal Types Separated for Inquiry — GL 1.28

**Requirement**
Users must filter and inquire by journal type/source/class.

**Design**

* Use journal **Source** and **Class** as primary categorization:

  * e.g., Manual, Accrual, Allocation, FX Reval, VAT, Interface-Coupa, Interface-Usage, Treasury, etc.

**Developer Deliverables**

* Standardized set of Sources/Classes for Bonafide BUs
* Security mapping by source/class if required

---

### 6.10 Monthly Volume per Journal Type — GL 1.29

**Requirement**
System must handle monthly volumes without performance degradation.

**Design**

* Use volume inputs to define batch strategy:

  * Journal edit/post scheduling frequency
  * Commit frequency and parallelization (if applicable)
  * Partitioning not in scope unless current environment requires it

**Developer Deliverables**

* Batch schedule proposal (run controls, recurrence)
* Performance test cases aligned to volumes

> Note: Volume values are operational inputs; build must be robust even if volumes increase 2–3x.

---

### 6.11 Control Totals — GL 1.32

**Requirement**
Support control totals to prevent incomplete data entry.

**Design (TU Standard Default)**

* Enable control totals for manual journals:

  * Total Debits, Total Credits, Line Count
* Interface journals enforce balanced validation in staging.

**Developer Deliverables**

* Template setup enforcing control totals
* Guidance in runbook for preparers

---

### 6.12 Companies / Business Units to be Created — GL 1.44

**Requirement**
Create required BUs/companies for acquired entities; account for note that Austria/Portugal are primary concern.

**Design**

* Implement BU creation in a **parameterized** fashion:

  * New BUs for Austria/Portugal (and others if confirmed)
  * Existing TU legal entities may absorb certain asset purchases (no new BU)
* Provide ability to map:

  * Selling entity vs acquiring entity
  * Transaction currency expectations (e.g., USD even if entity is EU-based)

**Developer Deliverables**

* BU template cloning approach
* BU setup package includes:

  * Base currency
  * Ledger group assignment
  * Interunit setup (if required)
  * Open period defaults
  * Chartfield inheritance

**Open Inputs (must be captured in a config table / spreadsheet, not code)**

* BU codes, base currencies, ledger group mapping
* Legal entity mapping for acquisitions (seller vs buyer)

---

### 6.13 Journal Edit Errors Handling — GL 1.54

**Requirement**
Provide standard process for resolving journal edit errors.

**Design**

* For manual journals:

  * Correct chartfields/amounts; re-run edit
* For interface journals:

  * Reject to error queue; correct upstream or fix staging and reprocess
* Provide standard error categories:

  * Chartfield invalid / combination edit
  * Out of balance
  * Invalid accounting period
  * Missing mandatory references
  * Currency/rate missing

**Developer Deliverables**

* Error log table/report (by batch ID)
* Reprocess mechanism
* Operational runbook steps

---

### 6.14 Suspense Journals — GL 1.55, GL 1.56

**Requirement**
Define whether suspense processing is allowed and how it posts.

**Design (Recommended)**

* Use suspense only in controlled cases:

  * For small rounding differences or known exceptions
  * Never for systematic interface balancing failures
* Configure suspense account(s) by BU/ledger group if enabled.
* Add report to monitor suspense usage daily.

**Developer Deliverables**

* Suspense configuration (if enabled)
* Monitoring query/report and alerting instructions

---

### 6.15 Posting Frequency — GL 1.59

**Requirement**
Define how often journals are posted.

**Design (Default)**

* Daily posting for interface journals
* Manual journals posted at least daily during close window; otherwise scheduled cadence
* Month-end: increased frequency (e.g., multiple cycles/day)

**Developer Deliverables**

* Run controls and job schedule (edit → approve → post)
* Batch group definitions

---

### 6.16 Detail vs Summary Posting — GL 1.60

**Requirement**
Determine whether journals post in detail or summary for different sources.

**Design (Recommended)**

* Keep **detail** for audit-critical sources where drill-back is needed (e.g., allocations, FX, manual adjustments).
* Allow **summary** for very high-volume feeders (usage) **only if**:

  * Source system retains detail
  * Journal header reference ties to a retrievable detail report
  * Reconciliation process exists

**Developer Deliverables**

* Source-by-source policy matrix (manual/detail, feeder/summary)
* Ensure reference fields required for summary are mandatory

---

## 7. Multi-Currency and FX

### 7.1 Currencies Transacted — GL 1.45

**Requirement**
Support transactions in required currencies and correct base/reporting currency behavior.

**Design**

* Base currency per BU (expected: EUR for EU entities, GBP for UK entity, etc.)
* Support transaction currencies including USD where acquisitions are denominated in USD (per note).

**Developer Deliverables**

* Currency enablement per BU
* Ledger group currency options consistent with corporate standards

---

### 7.2 Adjustments to Closed Periods — GL 1.49

**Requirement**
Allow adjustments while preserving period control and audit.

**Design (Recommended)**

* Use delivered period open/close:

  * Only Accounting Ops can reopen periods
* Use adjusting periods for late entries where policy allows
* Require reference and approval for prior-period adjustments

**Developer Deliverables**

* Security roles for period control
* Workflow or enforced approvals for prior-period adjustments (if mandated by policy)

---

### 7.3 Revaluation / Translation Audits — GL 1.10, GL 1.47, GL 1.66, GL 1.68, GL 1.69

**Requirement**
Support FX revaluation/translation processes and provide audit evidence.

**Design**

* Rate types:

  * Spot (daily)
  * Average (monthly)
  * Period-end (month-end)
* Revaluation:

  * Run at month-end (and optionally mid-month for reporting)
* Translation:

  * If consolidation/reporting currency needed, translate to reporting currency ledger
* Audit:

  * Store run control IDs, rate sets, and output reports for each run

**Developer Deliverables**

* Define rate types and assign to processes
* Delivered processes configuration:

  * Revaluation setup
  * Translation setup
* Audit report pack:

  * Pre/post revaluation balance comparison
  * Rates used
  * Journals created by revaluation/translation

---

### 7.4 FX Rate Maintenance Ownership — GL 1.65

**Requirement**
Define who maintains FX rates and frequency; ensure system supports it.

**Design (Default)**

* Central Treasury maintains daily rates (spot); monthly averages and period-end at close.
* Provide either:

  * Manual entry pages with dual control
  * Batch load from approved rate provider feed

**Developer Deliverables**

* Rate table maintenance security
* Optional FX rate import layout + controls
* Missing-rate error handling (block posting if required rates absent)

---

## 8. Allocations — GL 1.11–GL 1.16 (Questionnaire #11)

### 8.1 Requirement

Enable allocations (types and frequency) with clarity on whether allocations cross organizational boundaries.

**Key Bonafide Note**

* Confirm whether allocations are **self-contained within the Mobile division**.

  * If self-contained: simpler allocation and fewer interunit/intercompany postings.
  * If cross-entity: must handle intercompany due-to/from and balancing.

**Design (Recommended Day-1)**

* Implement allocations using delivered Allocation functionality:

  * Allocation Groups and Steps
  * Driver data via ledger/statistics or tables
  * Output to standard journal source/class = ALLOC
* Frequency:

  * Monthly at close (default)
  * Additional frequencies only if mandated

**Developer Deliverables**

* Allocation rule catalog:

  * Name, purpose, source, basis, target, frequency
* Trees and nodes used for allocation pools
* Run controls + scheduling
* Reconciliation report: allocated total equals source total; balancing entries created

**Testing**

* At least one allocation scenario per allocation type:

  * cost center allocation
  * revenue-share (if applicable)
  * shared services chargeback

---

## 9. Journal Approvals & Workflow

### 9.1 Journal Approval Required + Levels — GL 1.19

**Requirement**
Journals require approval; levels must be defined.

**Design (TU Standard Default)**

* AWE-based approval workflow for:

  * Manual journals
  * Material adjustments
  * Prior-period adjustments
* Exemptions:

  * System-generated journals (allocations, FX) can be auto-approved if controlled and logged

**Developer Deliverables**

* AWE configuration:

  * Transaction registry for Journal Approval
  * Approval steps and paths by BU/source/class
  * Roles: Preparer, Approver L1, Approver L2, Accounting Manager, Controller

---

### 9.2 Amount-Based Approval Levels — GL 1.20

**Requirement**
Approval levels vary by amount thresholds.

**Design**

* Implement amount-based routing:

  * Thresholds in a configuration table or AWE criteria
  * Currency handling: convert to base currency or corporate currency for threshold comparison

**Developer Deliverables**

* Approval matrix table (config-driven) with:

  * BU
  * Source/class
  * Amount range
  * Required approver role(s)

**Testing**

* Create journals at boundary values and confirm routing.

---

### 9.3 Journal Approval Workflow Automation — GL 1.90

**Requirement**
Workflow must be automated and auditable.

**Design**

* Auto-trigger approval on journal edit valid status
* Notifications to approvers
* Audit log retained for approvals and rejections

**Developer Deliverables**

* Workflow triggers configuration
* Email/Worklist notifications as per standard
* Rework process (reject → correct → resubmit)

---

## 10. Budgets — GL 1.33, GL 1.34

### 10.1 Requirement

Support budget preparation cycles, number of budgets, timing, and budget level.

**Design (Default Day-1)**

* If Bonafide budgeting is performed outside PeopleSoft day-1:

  * Record budgets in GL via budget journals for reporting only (no commitment control)
* If commitment control is required:

  * Enable KK ledgers, control budgets at defined chartfield level

**Developer Deliverables**

* Budget ledger setup (if applicable)
* Budget journal templates
* Budget level definition:

  * account / department / product / project (as per standard chartfields)

**Testing**

* Load a budget journal and confirm reporting and inquiry.

---

## 11. Recurring / Accrual Journals and Auto-Reversal

### 11.1 Recurring or Accrual Journals — GL 1.50, GL 1.51, GL 1.30

**Requirement**
Support recurring journals and accrual patterns.

**Bonafide Note**

* Identify recurring JEs that run through TSA.
* Ensure no unintended postings post legal day-1.

**Design**

* Use delivered recurring journal functionality.
* Separate sources/classes for recurring vs manual.

**Developer Deliverables**

* Recurring journal definitions (template + schedule)
* TSA control approach:

  * Flag TSA journals; disable/enable by date
  * Cutover checklist to stop legacy recurring entries

---

### 11.2 Auto-Reverse Journals — GL 1.53

**Requirement**
Enable auto-reversal and define when it occurs.

**Design**

* Use reversal codes to reverse in next period
* Ensure reversal runs align with period control and close calendar

**Developer Deliverables**

* Reversal setup and test cases
* Report listing journals scheduled to reverse (monitoring)

---

## 12. Inquiry, Drill-Down, Hierarchies, and Reports

### 12.1 Standard GL Inquiries — GL 1.78, GL 1.79, GL 1.80

**Requirement**
Users need standard inquiry capability for journals and balances.

**Design**
Enable delivered inquiry pages and publish standard saved searches:

* Journal Inquiry by BU/source/class/date/status
* Ledger/account balance inquiry by period
* Journal line inquiry by chartfield

**Developer Deliverables**

* Security to inquiry components
* Saved searches / query prompts standardization

---

### 12.2 Drill-Down to Subledger Details — GL 1.81 (Questionnaire #30)

**Requirement**
From GL inquiry, drill to subledger/source transactions where available.

**Design**

* Enable delivered drill-down:

  * AP, AR, Billing, Projects, Asset Management where in use
* For external feeders (usage/billing outside PeopleSoft):

  * Provide “drill-back” via reference ID to external report/link (policy-defined)

**Developer Deliverables**

* Drill-down configuration
* Reference ID population rules in interfaces
* Drill-back report template for external feeders

---

### 12.3 Drill-Down for Account Balances — GL 1.81 (Questionnaire #31)

**Requirement**
Balance inquiries must allow drill to journal lines and source.

**Developer Deliverables**

* Confirm ledger inquiry pages enabled and indexed
* Performance test for high-volume accounts

---

### 12.4 GL Hierarchies for Reporting — GL 1.82

**Requirement**
Maintain hierarchies for reporting (account rollups, department rollups, product rollups).

**Design**

* Use Trees:

  * Account tree for financial statements
  * Department/Cost Center tree for management reporting
* Align to corporate reporting standards; include Bonafide nodes.

**Developer Deliverables**

* Tree structure updates
* Governance: who maintains trees and approval controls

---

### 12.5 Financial Reports Used — GL 1.83

**Requirement**
Support required financial reports.

**Design (Default Day-1)**

* Standard reports pack:

  * Trial Balance (by BU, by currency)
  * Income Statement / Balance Sheet (tree-based)
  * Journal listing (posted/unposted)
  * FX revaluation/translation reports (see §7.3)
* Use nVision / BI Publisher / Queries as per TU standard.

**Developer Deliverables**

* Report inventory list and delivery mechanism
* Security and scheduling
* Sample output validation

---

## 13. Security and Data Entry Restrictions

### 13.1 Data Entry Restricted by Company/Department — GL 1.91

**Requirement**
Restrict journal entry and maintenance by company (BU) and/or department.

**Design (Recommended)**

* Row-level security by BU for all GL components.
* Optional chartfield security by department/cost center for preparers.
* Segregation of duties:

  * Preparer cannot approve own journal
  * Limited users can post/unpost or reopen periods

**Developer Deliverables**

* Roles:

  * GL_PREPARER_BF
  * GL_APPROVER_L1_BF
  * GL_APPROVER_L2_BF
  * GL_POSTER_BF
  * GL_INQUIRY_BF
  * GL_ADMIN_BF
* Permission lists + row security rules
* Audit report: user access by BU and role

---

## 14. Statutory Ledger Replication (Austria/Portugal Focus)

### 14.1 Requirement (from notes)

Determine whether acquired legal entities maintain a statutory ledger and replicate into PeopleSoft; confirm statutory reporting cadence (noted as “as of March”).

**Design (Recommended)**

* If statutory ledger exists externally:

  * Replicate monthly balances/journals into a **STAT ledger** or separate ledger group in PeopleSoft, per BU.
  * Maintain mapping from statutory accounts to corporate accounts (config-driven).
* If statutory reporting is produced from PeopleSoft:

  * Ensure document sequencing and VAT attributes are enabled where required.

**Developer Deliverables**

* Statutory ledger approach selection implemented as config:

  * STAT ledger enabled per BU yes/no
* Data load template:

  * Period, account, amount, currency, source reference
* Reconciliation:

  * Statutory vs corporate ledger tie-out report

---

## 15. Operational Runbook (What Support Teams Will Do)

### 15.1 Daily Operations

* Import interfaces (if any) → Journal Edit → Approval → Post
* Monitor suspense usage
* Monitor missing FX rates
* Resolve interface rejects via error queue

### 15.2 Period Close Operations

* Close calendar checks (open/close)
* Run allocations
* Run FX revaluation/translation
* Post all journals
* Produce trial balance + financial statements
* Lock periods

**Developer Deliverables**

* Run controls created and migrated
* Job definitions and scheduling instructions
* Standard operating procedures documented

---

## 16. Testing Strategy and Test Cases (Mapped to GL 1.xx)

### 16.1 Minimum Test Scenarios

1. **Calendar/period**: open/close + prior period adjustment workflow
2. **Journal entry**: manual journal with control totals; approval routing; posting
3. **Interface journal**: file import; validation errors; reprocess; post
4. **Auto-numbering and deletion controls**: verify restrictions + audit query
5. **Multi-currency**: FX rates load; journal in foreign currency; revaluation; audit reports
6. **Allocations**: run allocation; reconcile totals; verify balancing
7. **Recurring & reversal**: recurring journal posts; reversal occurs in next period
8. **Inquiry & drilldown**: balance inquiry; drill to journal lines; drill to subledger (where applicable)
9. **Security**: preparer limited to BU/department; cannot approve own journals

### 16.2 Developer Deliverables

* Test scripts with:

  * Steps
  * Expected results
  * Evidence required (screenshots/reports)
* Defect triage and fix cycle procedure

---

## 17. Build Plan / Work Breakdown (Developer Tasks)

### 17.1 Configuration Build

* [ ] Create/clone BU(s) for Bonafide entities per template
* [ ] Assign calendar and open periods
* [ ] Configure ledger groups and ledgers (ACTUALS; optional STAT)
* [ ] Configure sources/classes/templates
* [ ] Configure auto-numbering and (if required) document sequencing
* [ ] Configure suspense (if enabled)
* [ ] Configure multi-currency and FX rate types
* [ ] Configure allocations definitions and run controls
* [ ] Configure recurring/reversal settings
* [ ] Enable inquiry components and reporting trees
* [ ] Configure security roles and row-level access

### 17.2 Interface Build (if applicable day-1)

* [ ] Journal import layout + staging validations
* [ ] Error logging + reprocess process
* [ ] FX rate import (optional) + security

### 17.3 Reporting Build

* [ ] Trial balance, financial statement layouts
* [ ] Suspense usage report
* [ ] Deleted journal audit report
* [ ] FX audit pack reports
* [ ] Allocation reconciliation report

---

## 18. Appendix A — Configuration Input Templates (Fillable Tables for Master Data)

### A1. Business Unit / Ledger Setup Inputs

| Field                      | Example     | Notes                                                         |
| -------------------------- | ----------- | ------------------------------------------------------------- |
| BU Code                    | BFUK        | Final code from master data                                   |
| BU Description             | Bonafide UK |                                                               |
| Base Currency              | GBP         | Per entity                                                    |
| Ledger Group               | ACTUALS     | Standard                                                      |
| STAT Ledger Required (Y/N) | N           | Likely Y for Austria/Portugal if statutory replication needed |

### A2. Journal Source/Class Catalog

| Source | Class  | Description          | Approval Required (Y/N) | Detail/Summary            |
| ------ | ------ | -------------------- | ----------------------: | ------------------------- |
| MANUAL | ADJ    | Manual Adjustments   |                       Y | Detail                    |
| IFACE  | USAGE  | Usage Feed           |            Y/N (policy) | Summary (with references) |
| FX     | REVAL  | FX Revaluation       |                N (auto) | Detail                    |
| ALLOC  | MTHEND | Month-end Allocation |                N (auto) | Detail                    |

### A3. Approval Threshold Matrix

| BU  | Source/Class | Amount From |     Amount To | Approver Role  |
| --- | ------------ | ----------: | ------------: | -------------- |
| BF* | MANUAL/ADJ   |           0 |        50,000 | GL_APPROVER_L1 |
| BF* | MANUAL/ADJ   |      50,001 |       250,000 | GL_APPROVER_L2 |
| BF* | MANUAL/ADJ   |     250,001 | 9,999,999,999 | CONTROLLER     |

---

## 19. Appendix B — Glossary

* **AWE**: Approval Workflow Engine
* **BU**: Business Unit
* **STAT ledger**: Statutory ledger (local statutory reporting)
* **TSA**: Transition Services Agreement
* **Revaluation/Translation**: FX processes for foreign currency balances and reporting currency consolidation

---

If you want this turned into a **single Confluence page with a {toc} macro structure** and consistent section numbering (including “Page Properties” tables for status/owner), tell me the target wiki template style you use (simple / TU standard / PRD-style) and I’ll format it accordingly.

[1]: https://chatgpt.com/c/68660deb-bcc0-8010-9744-ef8b862fc702 "Bonafide ERP Implementation Guide"
