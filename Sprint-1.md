# Odoo Multi-Format Data Importer

> **integrative project 2** · deliverable Sprint 1 · MVP Version 1
> **Team:** Samuel Echeverri, Sara Vásquez, Adyuer Ojeda, Tomás Gañán, Victor Infante, Samuel Serpa
> **Repository:** [ODOO-PARCER-0](https://github.com/AdyuerHack/ODOO-PARCER-0/tree/main)
> **Project Board:** [Project](https://github.com/users/AdyuerHack/projects/12)
> **Interactive prototype:** [Figma — Odoo Multi-Format Data Importer](https://www.figma.com/make/MCmEDQaFmW6N3b7zelX7W4/Odoo-Multi-Format-Data-Importer?fullscreen=1&t=jeZzGKqGgUmoVkgC-1&code-node-id=0-6)
> **Sprint window:** <!-- TODO: start date --> → <!-- TODO: end date -->
> **Deadline:** <!-- TODO -->

---

## index

1. [Repositories, Ceremonies and Backlog Status](#1-repositories-ceremonies-and-backlog-status)
2. [Requirements Update](#2-requirements-update)
3. [Business Case — Version 1](#3-business-case--version-1)
   - [3.1 Business Description](#31-business-description)
   - [3.2 Market Analysis](#32-market-analysis)
   - [3.3 Product or Service](#33-product-or-service)
4. [Functional Test Design and Execution](#4-functional-test-design-and-execution)
5. [Software Quality](#5-software-quality)
6. [MVP V1 Development](#6-mvp-v1-development)
7. [Interface Prototype — Interaction Flow](#7-interface-prototype--interaction-flow)
8. [Sprint 2 Planning and Requirement Owners](#8-sprint-2-planning-and-requirement-owners)
9. [Sprint Review and Retrospective](#9-sprint-review-and-retrospective)
---

# 1. Repositories, Ceremonies and Backlog Status

## 1.1 Repositories and Resources

| Resource | URL | Description |
|---|---|---|
| Repository | https://github.com/AdyuerHack/ODOO-PARCER-0 | Odoo 19 module `smart_data_importer` |
| Module path in the repo | `smart_data_importer/` | Sprint 1 code |
| Project Board | https://github.com/users/AdyuerHack/projects/12 | Backlog, sprints and tasks |
| Wiki | <!-- TODO --> | Project documentation (this wiki) |
| Interactive prototype (Figma) | [Figma Make prototype](https://www.figma.com/make/MCmEDQaFmW6N3b7zelX7W4/Odoo-Multi-Format-Data-Importer?fullscreen=1&t=jeZzGKqGgUmoVkgC-1&code-node-id=0-6) | Clickable flow of the whole import wizard |
| Prototype flow recording | `odoo-importer-figma-flow.mp4` | Screen recording of the Figma flow — see [section 7](#7-interface-prototype--interaction-flow) |
| Story Mapping (Miro/Canva) | <!-- TODO --> | User story map |
| Evidence folder | <!-- TODO --> | Minutes, recordings and photos of ceremonies |

> **Note on the repository:** besides `smart_data_importer/`, the repo also contains `pgm_osaka_loyalty/`, `pgm_extended_fields_osaka/`, `pgm_wms_progress/` and `rules/`, which belong to a different Odoo context and are **not** part of this project's MVP. Only `smart_data_importer/` is graded. Consider moving the rest to another repository or documenting them here as out of scope so the reviewer does not get confused.

## 1.2 Sprint 1 Goal and Result

> *"A user can upload a file, view the detected headers, and obtain a deterministic and approximate pre-mapping on `res.partner`, within Odoo."*

| Metric | Value |
|---|---|
| Committed | 23 points (US-01, US-02, US-03, US-04, US-05, US-28) |
| Delivered | **21 points** — US-28, US-01, US-02, US-04, US-05 |
| Not delivered | US-03 (2 points) — preview of the first rows |
| Goal status | Met in its core (upload + detection + cascading pre-mapping levels 1–2); the visual preview of rows was not completed |

## 1.3 Ceremony Evidence

> Fill in the link column with the recording, minutes or photo of each ceremony. Every row needs evidence — it is graded.

| Ceremony | Date | Duration | Participants | Meeting link / Evidence |
|---|---|---|---|---|
| Sprint 1 Planning | <!-- TODO --> | <!-- TODO --> | Full Team | <!-- TODO: paste meeting link --> |
| Weekly with PO (week 1) | <!-- TODO --> | <!-- TODO --> | Team + PO | <!-- TODO: paste meeting link --> |
| Weekly with PO (week 2) | <!-- TODO --> | <!-- TODO --> | Team + PO | <!-- TODO: paste meeting link --> |
| Daily Standups (log) | <!-- TODO --> | <!-- TODO --> | Team | <!-- TODO: paste link to standup notes --> |
| Backlog Refinement | <!-- TODO --> | <!-- TODO --> | Team | <!-- TODO: paste meeting link --> |
| Technical / Architecture session | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO: paste meeting link --> |
| Test design session (QA) | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO: paste meeting link --> |
| Prototype walkthrough (Figma) | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO: paste meeting link --> |
| Sprint 1 Review (with client) | <!-- TODO --> | <!-- TODO --> | Team + PO | <!-- TODO: paste meeting link --> |
| Sprint 1 Retrospective | <!-- TODO --> | <!-- TODO --> | Team | <!-- TODO: paste meeting link --> |
| Sprint 2 Planning | <!-- TODO --> | <!-- TODO --> | Full Team | <!-- TODO: paste meeting link --> |

**Evidence folder (recordings, minutes, photos):** <!-- TODO: link -->

## 1.4 Pending Evidence Carried Over from Sprint 0

| Item | Section in Sprint 0 wiki | Status | Link |
|---|---|---|---|
| Signed agreements minutes (A1–A7) | 1.2 Agreements | <!-- TODO --> | <!-- TODO: paste meeting link --> |
| Story Mapping session | 1.3 Ceremonies | <!-- TODO --> | <!-- TODO: paste meeting link --> |
| Sprint 0 Review with client | 1.3 Ceremonies | <!-- TODO --> | <!-- TODO: paste meeting link --> |
| Sprint 0 Retrospective | 1.3 Ceremonies | <!-- TODO --> | <!-- TODO: paste meeting link --> |
| Elicitation evidence (interview, shadowing, doc analysis) | 2.2 Needs assessment | <!-- TODO --> | <!-- TODO: link --> |
| Figma prototype public link | 4.1 Prototype | **Closed** | [Figma prototype](https://www.figma.com/make/MCmEDQaFmW6N3b7zelX7W4/Odoo-Multi-Format-Data-Importer?fullscreen=1&t=jeZzGKqGgUmoVkgC-1&code-node-id=0-6) |
| Repository link in the wiki | 1.1 Repositories | **Closed** | https://github.com/AdyuerHack/ODOO-PARCER-0 |
| Miro/Canva Story Map public link | 2.3 Story Mapping | <!-- TODO --> | <!-- TODO: link --> |
| Prototype acceptance minutes (PO signature) | 4.2 Prototype Testing | <!-- TODO --> | <!-- TODO: link --> |

## 1.5 Backlog Status

**Link to backlog in the management tool:** https://github.com/users/AdyuerHack/projects/12

| Metric | Value |
|---|---|
| Total stories in backlog | 28 |
| Stories closed in Sprint 1 | 5 (US-01, US-02, US-04, US-05, US-28) |
| Stories carried over | 1 (US-03) |
| Points committed / delivered | 23 / 21 |
| Velocity of Sprint 1 | 21 points |
| Bugs opened in Sprint 1 | <!-- TODO: see section 4.5 --> |
| Sprint 1 formally closed in the tool | <!-- TODO: Yes / No --> · <!-- TODO: screenshot link --> |

> **Screenshot of the closed sprint / burndown:** <!-- TODO: image -->

---

# 2. Requirements Update

> Only what **changed** with respect to Sprint 0 is recorded here. Everything not listed remains valid as documented in the Sprint 0 wiki.

## 2.1 Change Log

| # | Type | Affected item | Change | Reason / Source | Date | Approved by |
|---|---|---|---|---|---|---|
| CH-01 | Deferred | US-03 / FR-03 (row preview) | Moved from Sprint 1 to Sprint 2 | The backend method `get_preview_rows()` exists in `import.session`, and `preview_table.js` / `preview_table.xml` are in the repo, but the OWL assets are **commented out** in `__manifest__.py`, so the component does not load. The story is not demonstrable. | <!-- TODO --> | <!-- TODO --> |
| CH-02 | Reduced scope | FR-02 (header detection) | Header-row detection was implemented only as "the first row is the header", for both CSV and Excel. The heuristic for files whose header is not on row 1 is postponed. | Implementation decision recorded in `services/file_reader.py` ("assume first row is header for CSV for MVP"). The third acceptance criterion of US-02 is therefore not met yet. | 2026-08-26 | <!-- TODO --> |
| CH-03 | Confirmed | FR-04 (conflict detection) | The conflict case (two columns targeting the same Odoo field) is implemented with the `is_conflict` flag in `import.column.mapping` and detected in the orchestrator. | Third acceptance criterion of US-04. | 2026-08-26 | Team |
| CH-04 | Added | Configuration parameters | `smart_data_importer.max_file_size_mb` (50) and `smart_data_importer.fuzzy_threshold` (85) are exposed in *Settings* through `res.config.settings`. This partially anticipates FR-24, which originally only covered LLM provider and chunk size. | Needed to satisfy the third acceptance criterion of US-05 (configurable threshold). | 2026-08-26 | Team |
| CH-05 | New (technical) | Session numbering | `import.session.create()` calls `ir.sequence.next_by_code('import.session')`, but no `ir.sequence` record is defined in the module data. Every session falls back to the name "New". A data record must be added. | Detected in code review. See BUG-02. | <!-- TODO --> | <!-- TODO --> |
| CH-06 | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | | |

## 2.2 Updated Functional Requirements Catalog

> Status legend: `Done` = implemented and accepted in Sprint 1 · `Partial` = implemented with reduced scope · `Pending` = still in backlog

| ID | Requirement | Priority | Epic | Sprint | Status | Evidence in the repo |
|---|---|---|---|---|---|---|
| FR-01 | Upload `.xlsx`, `.xls`, `.csv` files from the Odoo interface. | Must | Ingestion | 1 | Done | `models/import_session.py` (`_check_file_validity`), `views/import_session_views.xml`, `views/menus.xml` |
| FR-02 | Automatically detect header row, delimiter and encoding. | Must | Ingestion | 1 | **Partial** | `services/file_reader.py` — `chardet` + `csv.Sniffer` working; header row fixed to index 0 |
| FR-03 | Preview the first N rows before processing. | Should | Ingestion | **2** | Pending | `get_preview_rows()` exists; OWL assets commented out in the manifest |
| FR-04 | Map columns using a deterministic synonym dictionary. | Must | Mapping Engine | 1 | Done | `services/mapper_hash.py`, `models/mapping_registry.py`, `data/mapping_registry_data.xml` (23 seeded synonyms ES/EN) |
| FR-05 | Apply fuzzy matching (Levenshtein) to unresolved headers. | Must | Mapping Engine | 1 | Done | `services/mapper_fuzzy.py` (`rapidfuzz`, `WRatio`, configurable threshold) |
| FR-25 | Restrict access with Odoo security groups and `ir.model.access`. | Must | Security | 1 | Done | `security/security.xml` (2 groups + 2 record rules), `security/ir.model.access.csv` |
| FR-24 | Configure LLM provider, API key and chunk size. | Must | Configuration | 2 | **Partial** | `models/res_config_settings.py` — max file size and fuzzy threshold done; LLM provider and chunk size pending |
| FR-06 | Query an LLM agent for ambiguous columns. | Must | Mapping Engine | 2 | Pending | — |
| FR-07 | Display the level that resolved each mapping and its confidence score. | Must | Transparency | 2 | Pending (data ready) | `import.column.mapping` already stores `source` and `confidence`; only the UI is missing |
| FR-08 | Manually correct any assignment before confirming. | Must | Human-in-the-loop | 2 | Pending | — |
| FR-09 | Mark a column as "ignore". | Must | Human-in-the-loop | 2 | Pending (data ready) | `is_ignored` field already exists |
| FR-10 | Show original and transformed data side by side. | Must | Human-in-the-loop | 2 | Pending | `sample_values` already persisted per column |
| FR-11 | Normalize and validate email, phone, document, country, casing. | Must | Cleansing | 3 | Pending | — |
| FR-12 | Detect duplicates within the file and against Odoo. | Must | Cleansing | 3 | Pending | — |
| FR-13 | Choose duplicate policy: skip, update, create. | Should | Cleansing | 3 | Pending | — |
| FR-14 | Split large files into chunks processed as async jobs. | Must | Scalability | 3 | Pending | — |
| FR-15 | Publish real-time progress via Odoo Bus, without polling. | Must | Monitoring | 3 | Pending | — |
| FR-16 | Control Tower with active/queued/completed sessions, rate and ETA. | Must | Monitoring | 3 | Pending | — |
| FR-17 | Pause, resume or cancel an ongoing load. | Should | Monitoring | 4 | Pending | — |
| FR-18 | Isolate errors per record inside a chunk. | Must | Robustness | 3 | Pending | — |
| FR-19 | Automatic retry of jobs failing for transient causes. | Should | Robustness | 4 | Pending | — |
| FR-20 | Downloadable report of failed rows with reason. | Must | Robustness | 3 | Pending | — |
| FR-21 | Save a validated mapping as a reusable template. | Should | Templates | 4 | Pending | — |
| FR-22 | Auto-apply an existing template on a known header structure. | Should | Templates | 4 | Pending | — |
| FR-23 | Traceability log per session. | Must | Audit | 4 | Pending (partial) | `import.session` already stores `user_id`, `create_date`, file and mapping |
| FR-26 | Dry run without writing to the database. | Could | Human-in-the-loop | 4 | Pending | — |

## 2.3 Domain Model Actually Implemented

> Compared with the Sprint 0 architecture, only two of the seven planned models exist so far. The rest arrive with the queues (Sprint 3).

| Entity planned in Sprint 0 | Implemented | Notes |
|---|---|---|
| `import.session` | Yes | Fields: `name`, `file`, `filename`, `state` (draft/analyzing/mapped), `user_id`, `encoding`, `delimiter`, `header_row_index`, `total_rows`, `column_mapping_ids`. The states `queued`, `processing`, `done`, `error` are still missing. |
| `import.column.mapping` | Yes | `source_header`, `source_header_normalized`, `sample_values`, `target_field_id`, `confidence`, `source` (hash/fuzzy/llm/manual), `is_ignored`, `is_conflict`. `llm_reasoning` still missing. |
| `mapping.registry` | Yes | `synonym`, `model_id`, `field_id`, `language` (es/en), `priority`, with a uniqueness SQL constraint. |
| `import.job` | No | Sprint 3 (queues) |
| `import.row.error` | No | Sprint 3 (robustness) |
| `import.template` | No | Sprint 4 (templates) |

## 2.4 Non-functional Requirements Touched in Sprint 1

| ID | Requirement | Status in Sprint 1 | Evidence |
|---|---|---|---|
| NFR-09 | Access controlled by groups and record rules | **Met** — groups *User* / *Administrator*, personal record rule on `import.session` and a full-access rule for administrators | `security/security.xml` |
| NFR-15 | `ruff` / `pylint-odoo` clean, ≥ 70 % coverage in services | **Not met** — no linter configuration in the repo and no CI running it | See section 5 |
| NFR-16 | Installs as a standard addon on a clean database | **Not verified** — no automated install check | See section 5.4 |
| NFR-08 | Credentials never in code or repository | Not applicable yet: no LLM integration in Sprint 1 | — |
| NFR-02 | No UI operation blocks the HTTP thread > 2 s | Not measured. Note that `action_analyze` currently runs **synchronously**; acceptable at Sprint 1 volumes, but it is exactly what the queues in Sprint 3 must remove. | <!-- TODO: measurement --> |

---

# 3. Business Case — Version 1

> Per the Sprint 1 master document, only sections 1, 2 and 3 of the Business Case are developed in this delivery.

## 3.1 Business Description

### Business Description

We are building a **native Odoo module** aimed at companies that are implementing or migrating to Odoo, and at the consultancies that support them through that process. This is not a standalone product: it is an extension installed **inside** the ERP that solves one specific, expensive problem present in every implementation project — the manual homologation of data coming from external files (CSV/Excel) into Odoo's data model.

**Business model (draft):**

| Item | Definition |
|---|---|
| Type of business | Software product — Odoo addon (module) |
| Distribution channel | <!-- TODO: Odoo Apps Store / implementation partners / direct with the PO --> |
| Revenue model | <!-- TODO: one-time license per database, per-implementation fee, support plan --> |
| Main cost drivers | LLM token consumption, maintenance across Odoo versions, support |
| Key partners | Odoo S.A., Odoo implementation partners, LLM provider |

### Mission

Eliminate the manual, repetitive work of data homologation in Odoo implementations, so that analysts with no technical background can load external information reliably and transparently **without leaving the ERP**.

### Vision

That this module becomes the normal way to load data into Odoo: whenever someone needs to import data into Odoo, this is the module they think of.

### Coherence with the Proposed Solution

The core benefit is that data can be imported **directly from within Odoo**, with no dependency on external platforms. This reduces implementation complexity, improves data privacy, and keeps the user working in an environment they already know — which in turn lowers the adoption barrier for the tool.

### Value Proposition (statement)

Living *inside* Odoo is what makes the mission possible: there is no integration problem to solve, no company data has to be shipped out to a third party, and the user never abandons the tool they already work in. On top of that residency, the cascading mapping engine proposes and the human validates — never the other way around — turning a task that takes hours into one that takes minutes, without giving up control over customer data.

---

## 3.2 Market Analysis

### Market Research

The research focused on the data migration and loading process inside Odoo, approached from the real experience of people who work with Odoo in companies that receive information from many external sources, including direct conversations with our **Product Owner, Jesús Alberto Pérez de la Hoz (Odoo)**.

We also studied solutions such as **Flatfile** and **OneSchema**, which do offer intelligent data mapping, but require external integrations and create a dependency on third-party platforms. That finding is precisely what pushed us toward a solution integrated within Odoo itself, reducing complexity for the end user.

**Research methods used**

| # | Method | Who | Date | Evidence |
|---|---|---|---|---|
| 1 | Conversations / requirement sessions with the Product Owner | Team + PO | <!-- TODO --> | <!-- TODO: link to minutes or recording --> |
| 2 | Experience of practitioners who run Odoo migrations today | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| 3 | Benchmarking of existing solutions (Flatfile, OneSchema, Talend, Alteryx, native importer) | Team | <!-- TODO --> | See table below |

**Competitive landscape**

| Solution | What it is | What it lacks compared to ours |
|---|---|---|
| **Odoo native importer** (`base_import`) | Included in the license, no extra cost. | Infers nothing on its own: if columns do not match exactly they must be fixed by hand, and if something goes wrong the whole process stops. |
| **Flatfile / OneSchema** | Specialised external tools, paid by subscription. | Not integrated with Odoo; data has to leave the ERP toward a third party. |
| **Talend / Alteryx** | Professional data-management suites, paid. | Too complex and too expensive for many projects, and still not integrated with Odoo. |

> **Our main differentiator:** a solution that is simple for the functional user and perfectly integrated with Odoo.

**Figures to back the problem in the presentation** — the master document explicitly requires statistics and *reliable, up-to-date sources with a consultation date*. This table is still the weakest part of the section:

| # | Figure | Value | Source | Consulted on |
|---|---|---|---|---|
| 1 | Manual homologation time per file today | 2–5 h | PO interview / Sprint 0 elicitation | <!-- TODO --> |
| 2 | Odoo users worldwide | <!-- TODO --> | <!-- TODO: odoo.com official --> | <!-- TODO --> |
| 3 | Odoo partners in Colombia / LATAM | <!-- TODO --> | <!-- TODO: Odoo partner directory --> | <!-- TODO --> |
| 4 | Share of an ERP project spent on data migration | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| 5 | Annual cost of poor data quality | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |

### Market Segmentation

| Segment | What they need | Priority for us |
|---|---|---|
| **S1. Companies migrating to Odoo for the first time** | Load their entire historical customer base in one go, accurately and quickly. | High |
| **S2. Consultancies implementing Odoo for others** | Run this same process over and over with different clients, without reinventing the wheel every time. | High |
| **S3. Companies already running Odoo** | Occasionally receive external files (a trade fair, a distributor, a chamber of commerce) without calling a developer every time a new one arrives. | High |

### Target Customers

The **primary target customer** is the **data analyst or administrative assistant** who performs data homologation manually today. This user is typically comfortable with Excel and with basic use of business systems, but does not necessarily have advanced technical knowledge.

**Secondary customers:**

| Customer | Need | Insight |
|---|---|---|
| **Odoo implementation consultant** | Reuse configurations across projects and cut the time spent on repetitive tasks. | Value comes from the second load onward: templates are what make the tool pay off. |
| **System administrator / IT** | Guarantee the quality and traceability of the loaded data. | Does not operate the module; cares about permissions, configuration and audit trail. |

---

## 3.3 Product or Service

### Product / Service Description

**Odoo Multi-Format Data Importer** is a native **Odoo 19** module that replaces the manual data homologation process. Today an analyst receives an Excel or CSV file whose columns are named differently in every company (`NIT`, `Nit Cliente`, `Identificación`) and has to rename them by hand before Odoo's native importer will accept them — a process that takes between **2 and 5 hours per file** and that fails at the first error.

The module automates that homologation with a **cascading mapping engine**:

1. **Exact match** against a synonym dictionary (for example, `NIT → vat`).
2. **Approximate match** by Levenshtein distance, to tolerate typos and diacritics.
3. **AI agent** for the ambiguous cases that no rule resolves *(planned for a later stage)*.

The user never loses control: every proposed mapping shows **where it came from** (exact rule, approximate rule or AI) and **how confident** the system is in that decision, before anything is written to the database.

### How It Solves the Customer's Problem

| User | What the product removes |
|---|---|
| **Data analyst / Administrative assistant** | The repetitive work of renaming columns by hand on every load. |
| **Odoo implementation consultant** | The need to start from scratch: mapping templates are reusable across clients with similar file structures. |
| **Odoo administrator / IT** | Blind spots: gives visibility and control over configuration, permissions and cost, without having to operate the module directly. |
| **Commercial manager / Data owner** | The doubt: lets them trust that the customer base ended up clean and free of duplicates. |

### Value Proposition

Living **inside** Odoo — rather than being an external tool you have to upload data to and pay for separately, like Flatfile or OneSchema — means the module already knows the real `res.partner` schema, inherits Odoo's permissions and security, and does not require moving company information out to a third party.

Against Odoo's native importer, which forces you to map every column by hand and breaks on the first error, the central difference is that here **the AI proposes and the human only validates — never the other way around**, which turns a task of hours into one of minutes without sacrificing control over customer data.

### Key Benefits for the Customer

- Cuts homologation time per file from hours to minutes.
- **Zero additional subscription cost:** it is an installed module, not an external service.
- **Full transparency:** never a black box — the origin and confidence of every decision are always visible.
- Customer data never leaves their own Odoo toward a third party, except for the controlled, anonymised sampling sent to the AI for ambiguous columns (**agreement A5**).
- Reduces the manual work involved in data homologation.
- Reduces errors during the import process.
- Allows mapping templates to be reused across different clients.
- Keeps the user inside Odoo throughout the whole process.

---

# 4. Functional Test Design and Execution

**Owner:** Samuel Serpa (QA / Testing Engineer)
**Test cases in the management tool:** <!-- TODO: link to the Test / Issue view -->
**Test design session evidence:** <!-- TODO: paste meeting link -->
**Automated tests in the repo:** `smart_data_importer/tests/test_import_session.py` (2 tests: extension validation and analyze + mapping)

## 4.1 Test Strategy

| Item | Definition |
|---|---|
| Scope | Manual functional testing of the 5 stories delivered in Sprint 1 (US-01, US-02, US-04, US-05, US-28) |
| Technique | Black-box, derived directly from each acceptance criterion (Given–When–Then) |
| Environment | Odoo 19 + PostgreSQL 15, clean database, module `smart_data_importer` installed from `main` |
| Python dependencies | `pandas`, `openpyxl`, `chardet`, `rapidfuzz` (declared in `external_dependencies` of the manifest) |
| Test data | 3 real anonymized client files provided by the PO (agreement A2) + synthetic edge-case files |
| Entry criterion | Story marked *ready for test* in the board, module installed in the test environment |
| Exit criterion | 100 % of applicable test cases executed; no open blocking/critical bugs |
| Bug traceability | Every failure opens an issue labelled `bug` linked to its story and test case |

## 4.2 Traceability Matrix (Story → Acceptance Criterion → Test Case)

| Story | Acceptance Criterion | Test Case | Result | Bug |
|---|---|---|---|---|
| US-01 | AC1: valid `.xlsx` creates session in `draft` | CP-01 | <!-- TODO --> | |
| US-01 | AC2: unsupported extension is rejected | CP-02 | <!-- TODO --> | |
| US-01 | AC3: oversized file is rejected indicating the limit | CP-03 | <!-- TODO --> | |
| US-02 | AC1: `latin-1` CSV with `;` reads without corrupt characters | CP-04 | <!-- TODO --> | |
| US-02 | AC2: header on row 3 is detected | CP-05 | **Expected to fail** | BUG-03 |
| US-02 | AC3: empty file reports the issue without unhandled exception | CP-06 | <!-- TODO --> | |
| US-04 | AC1: `NIT` → `vat`, confidence 1.0, source `hash` | CP-09 | <!-- TODO --> | |
| US-04 | AC2: `Correo electrónico` → `email` | CP-10 | <!-- TODO --> | |
| US-04 | AC3: two columns to the same field flags a conflict | CP-11 | <!-- TODO --> | |
| US-05 | AC1: `direcion` → `street`, source `fuzzy`, visible score | CP-12 | <!-- TODO --> | |
| US-05 | AC2: below threshold stays *unresolved* | CP-13 | <!-- TODO --> | |
| US-05 | AC3: changing the threshold changes the result | CP-14 | <!-- TODO --> | |
| US-28 | AC1: user without groups sees no menu and is blocked by URL | CP-15 | <!-- TODO --> | |
| US-28 | AC2: *User* group sees only its own sessions | CP-16 | <!-- TODO --> | |
| US-28 | AC3: *Administrator* group sees all and reaches configuration | CP-17 | <!-- TODO --> | |
| ~~US-03~~ | ~~AC1 / AC2 (preview)~~ | ~~CP-07 / CP-08~~ | Not applicable — story moved to Sprint 2 (CH-01) | |

**Applicable cases in Sprint 1: 15** (17 designed, 2 deferred with US-03).

## 4.3 Test Case Detail

> Template — replicate for CP-01 … CP-17. Each one must also exist as an item linked to its story in the management tool.

### CP-01 — Create a session from a valid XLSX

| Field | Content |
|---|---|
| Related story | US-01 |
| Acceptance criterion | Given I am authenticated with import permissions, when I select an `.xlsx` file, then an `import.session` is created in `draft` and the file name is shown |
| Preconditions | User in group *Smart Importer / User*; module installed; file `Example_data.xlsx` available |
| Steps | 1. Log into Odoo · 2. *Smart Importer → Sessions → New* · 3. Attach `Example_data.xlsx` · 4. Save |
| Test data | `Example_data.xlsx` |
| Expected result | Session created in state `draft`; file name visible; *Analyze* button enabled; no error dialog |
| Actual result | The session was created in draft with the file name visible and no error dialogs |
| Status | Passed |
| Executed by / date | Samuel Serpa -- 11/09/2026 |
| Evidence | <img alt="image" src="https://github.com/user-attachments/assets/5297d469-7c8e-4e5e-81aa-669f906820c4" />|
| Bug | - |

### CP-02 — Reject an unsupported extension

| Field | Content |
|---|---|
| Related story | US-01 |
| Acceptance criterion | Given I upload an unsupported extension, when I save, then a clear error is shown and no session is created |
| Preconditions | Same as CP-01; files: `Test_Wrong_Format.txt` `Test_Wrong_Format.pdf`|
| Steps | 1. New session · 2. Attach `Test_Wrong_Format.txt` · 3. Analyse |
| Expected result | `ValidationError`: "Only CSV and Excel files (.csv, .xls, .xlsx) are supported."; no `import.session` created |
| Actual result | Oops! something went wrong... if you really are stuck, share the report with your friendly support service |
| Status | Failed -> Passed |
| Executed by / date | Samuel Serpa -- 11/09/2026 |
| Evidence | <img alt="image" src="https://github.com/user-attachments/assets/6f81d101-3055-4ccb-b550-b469ae6606db" /> |
| Bug | #101 Does not check types |

### CP-03 — Reject an oversized file

| Field | Content |
|---|---|
| Related story | US-01 |
| Acceptance criterion | Given a file above the configured maximum, when I save, then the system rejects it indicating the limit |
| Preconditions | - |
| Steps | 1. Create a session with a file above 67MB · 2. Save |
| Expected result | Error stating the maximum in MB; no session created |
| Actual result | notification about the maximum file size|
| Status | Passed |
| Executed by / date | Samuel Serpa -- 11/09/2026|
| Evidence | <img alt="image" src="https://github.com/user-attachments/assets/fc58994b-bdf9-49ba-8cdb-79acc54c2988" />|
| Bug | - |

### CP-09 — Deterministic mapping of `NIT`

| Field | Content |
|---|---|
| Related story | US-04 |
| Acceptance criterion | Given a column named `NIT`, when I run the pre-mapping, then it maps to `vat` with confidence 1.0 and source `hash` |
| Preconditions | Seed data `mapping_registry_data.xml` loaded (23 synonyms) |
| Steps | 1. Upload "NIT_Data.csv" with the header `NIT` · 2. Press *Analyze* · 3. Open the *Column Mappings* tab |
| Expected result | Line `NIT` → field `vat`, confidence 100%, source *Hash*; session state changes to `mapped` |
| Actual result | Confidence of 100% |
| Status | Passed |
| Executed by / date | Samuel Serpa |
| Evidence | <img width="1361" height="645" alt="image" src="https://github.com/user-attachments/assets/54bd522e-96be-45b3-9f97-8e17bcc8d083" /> |
| Bug | - |

### CP-14 — Fuzzy threshold is configurable

| Field | Content |
|---|---|
| Related story | US-05 |
| Acceptance criterion | Given the administrator changes the threshold, when I re-run the pre-mapping, then the result reflects the new threshold |
| Preconditions | Administrator in *Smart Importer / Administrator*; a header that scores between two thresholds (e.g. `direcion`) |
| Steps | 1. *Settings → Fuzzy Threshold = 95* · 2. Analyze the file · 3. Set the threshold back to 85 · 4. Re-run *Analyze* |
| Expected result | With 95 the column stays unresolved; with 85 it is proposed as `street` with source *Fuzzy* |
| Actual result | <!-- TODO --> |
| Status | <!-- TODO --> |
| Executed by / date | <!-- TODO --> |
| Evidence | <!-- TODO --> |
| Bug | <!-- TODO --> |

<!-- TODO: replicate the block above for CP-04, CP-05, CP-06, CP-10, CP-11, CP-12, CP-13, CP-15, CP-16, CP-17 -->

## 4.4 Execution Summary

| Story | Cases designed | Executed | Passed | Failed | Blocked | Bugs opened |
|---|---|---|---|---|---|---|
| US-01 | 3 | <!-- TODO --> | | | | |
| US-02 | 3 | | | | | |
| US-04 | 3 | | | | | |
| US-05 | 3 | | | | | |
| US-28 | 3 | | | | | |
| **Total** | **15** | | | | | |

**Execution evidence:** <!-- TODO: link to test run, screenshots or recording -->

## 4.5 Bug Report

> Every bug must exist as an issue in the management tool, labelled `bug` and linked to its story and test case. The four below were detected during the code review of the Sprint 1 commit; confirm each one when executing the cases and attach the evidence.

| Bug ID | Test case | Story | Description | Severity | Priority | Status | Assignee | Link |
|---|---|---|---|---|---|---|---|---|
| BUG-01 | Automated test | US-04 | `tests/test_import_session.py` asserts `nit_map.target_field_name`, but `import.column.mapping` only defines `target_field_id`. The automated test fails with `AttributeError`. Either add a related field `target_field_name` or change the assertion. | Major | High | Open | <!-- TODO --> | <!-- TODO: issue link --> |
| BUG-02 | CP-01 | US-01 | `create()` calls `ir.sequence.next_by_code('import.session')` but no `ir.sequence` record is defined in `data/`. Every session is named "New" instead of a sequential code. | Minor | Medium | Open | <!-- TODO --> | <!-- TODO --> |
| BUG-03 | CP-05 | US-02 | The header row is always assumed to be row 0, for both CSV and Excel. A file with a title in the first two rows is read with wrong headers. Third acceptance criterion of US-02 not met. | Major | High | Open | <!-- TODO --> | <!-- TODO --> |
| BUG-04 | CP-07 / CP-08 | US-03 | The OWL assets `preview_table.js` / `preview_table.xml` are commented out in `__manifest__.py`, so the preview component never loads. Cause of the deferral in CH-01. | Major | Medium | Open | Sara Vásquez | <!-- TODO --> |
| BUG-05 | <!-- TODO --> | | | | | | | |

**HU ↔ CP ↔ Bug logical connection:** every test case derives from one acceptance criterion of one story, and every bug references the case that revealed it. No test exists that is not traceable to a requirement.

---

# 5. Software Quality

> **Current state, stated honestly:** the repository has no linter configuration, no CI pipeline, no `.gitignore` and a single branch. This section documents both the standard the team adopts and the gap that must be closed. Closing it before the presentation is the cheapest way to recover points in this deliverable.

## 5.1 Naming Standards

| Scope | Standard | Convention | Applied in the repo | Reference |
|---|---|---|---|---|
| Python (Odoo) | OCA Guidelines + PEP 8 | `snake_case` for methods/variables/fields, `PascalCase` for classes, private methods prefixed `_` | Yes — `ImportSession`, `_check_file_validity`, `action_analyze` | <!-- TODO: link OCA guidelines --> |
| Odoo models | Odoo convention | dot-separated lowercase | Yes — `import.session`, `import.column.mapping`, `mapping.registry` | <!-- TODO --> |
| File structure | OCA structure | `models/`, `services/`, `views/`, `security/`, `data/`, `static/`, `tests/` | Yes — matches the architecture defined in Sprint 0 | — |
| Python file names | Named after the model | `import_session.py`, `mapping_registry.py`, `mapper_hash.py` | Yes | — |
| XML ids | `<model>_<type>_<purpose>` | `view_import_session_form`, `action_import_session`, `group_smart_importer_user` | Yes | — |
| JavaScript / OWL | Odoo JS guidelines + ES6 | `camelCase` for variables, `PascalCase` for components | Partial — only `preview_table.js` exists and it is disabled | <!-- TODO --> |
| Branches | <!-- TODO: strategy chosen in 5.3 --> | `feat/US-01-file-upload`, `fix/BUG-03-header-detection` | **Not applied** — only `main` exists | — |
| Commits | Conventional Commits | `feat(importer): implement Sprint 1 skeleton, models, and pre-mapping` | Partial — the Sprint 1 commit follows the convention, earlier ones do not | <!-- TODO --> |

**Justification:** <!-- TODO: 3–5 lines. Why OCA/PEP 8 rather than an in-house convention: the module must be readable by any Odoo developer, publishable to the Apps Store, and lintable by existing tooling. -->

## 5.2 Static Code Analysis

**Current state:** the repository contains `rules/.pylintrc`, a `pylint-odoo` configuration that delegates style (C/R/W) to `ruff` and keeps Odoo-specific and error-level checks, with `max-line-length = 120`. Two caveats to fix: the file was inherited from another project (its header refers to Odoo 18 and a different module) and there is **no `ruff` configuration** in the repo, so half of the declared division of responsibilities is not actually running.

| Tool | Purpose | Configuration | Config file | In the repo | Enforces naming? | Auto-fix? |
|---|---|---|---|---|---|---|
| `pylint-odoo` | Odoo-specific checks (manifest, XML ids, ORM misuse, SQL injection) | C/R/W disabled, delegated to ruff; line length 120 | `rules/.pylintrc` | Yes — needs updating to Odoo 19 and to this module | Partially | No |
| `ruff` | Linter + formatter for Python | Suggested rule set: `E, F, I, N, UP` | `pyproject.toml` | **Missing — to be added** | Yes (`N` rules) | Yes (`ruff format`) |
| `ESLint` + `Prettier` | JavaScript / OWL | <!-- TODO --> | <!-- TODO --> | **Missing** | Yes | Yes |
| Secret / dependency scanning | Prevent leaked keys, vulnerable deps | GitHub secret scanning + Dependabot | Repo settings | **Missing** | — | — |

**Justification of the choice:** <!-- TODO: why ruff over flake8 + isort + black (a single fast tool with one config), and why pylint-odoo is still needed (Odoo-specific rules ruff does not know). -->

**Action items before the presentation:**

- [ ] Add `pyproject.toml` with the `ruff` configuration at the root of the module.
- [ ] Move / adapt `.pylintrc` to the module and update the header to Odoo 19.
- [ ] Run `ruff format` over `smart_data_importer/` and commit the result.
- [ ] Add a `.gitignore` — `__pycache__/` and `*.pyc` files are currently committed (`pgm_osaka_loyalty/models/__pycache__/*.pyc`, among others).

**Current result:**

| Metric | Value | Evidence |
|---|---|---|
| `ruff` errors | Not measured (tool not configured) | — |
| `pylint-odoo` score | <!-- TODO: run and paste --> | <!-- TODO --> |
| Formatter applied to the whole codebase | No | — |
| Test coverage (service layer) | Not measured; 2 automated tests exist and one of them fails (BUG-01) | `tests/test_import_session.py` |

## 5.3 Branching Strategy

**Current state:** the repository has a single branch, `main`, and all Sprint 1 work landed in one direct commit (`94e9323`). There are no pull requests and therefore no peer review, which breaks points 1 and 3 of the Definition of Done agreed in Sprint 0.

**Chosen strategy:** <!-- TODO: GitHub Flow is the natural fit for this team size and cadence -->

| Branch | Purpose | Merges into | Protection |
|---|---|---|---|
| `main` | Always deployable | — | To configure: PR + 1 approval + green pipeline |
| `feat/US-xx-...` | One story | `main` | — |
| `fix/BUG-xx-...` | One bug | `main` | — |

**Justification:** <!-- TODO: why this fits a 6-person team on a 2-week cadence with a single deployable module. -->

**Action items:** enable branch protection on `main`, and work Sprint 2 story by story through PRs so the evidence exists for the next delivery.

## 5.4 Continuous Integration Pipeline

**Current state:** there is no `.github/workflows/` directory in the repository. No pipeline runs on push or pull request.

**Pipeline to implement:**

| Stage | What it runs | Blocks merge? |
|---|---|---|
| Lint | `ruff check` + `ruff format --check` | Yes |
| Odoo lint | `pylint-odoo` over `smart_data_importer/` | Yes |
| Tests | `odoo-bin -i smart_data_importer --test-enable --stop-after-init` on a clean database | Yes |
| Install check | Module installs on a fresh DB (NFR-16) | Yes |
| Security | Secret scanning / dependency audit | No (report only) |

**Branch protection rules configured:** No — to be enabled together with the pipeline.

**Evidence:** <!-- TODO: screenshot of a green run and of a blocked PR, once implemented -->

## 5.5 Security and Vulnerability Analysis

| Tool | Scope | Status | Findings |
|---|---|---|---|
| Dependabot | Python/JS dependencies | Not enabled | — |
| GitHub secret scanning | Repository history | Not enabled | No credentials found in manual review of `smart_data_importer/`; configuration lives in `ir.config_parameter`, which is the correct pattern (NFR-08) |
| `bandit` / CodeQL | Source code | Not enabled | — |

---

# 6. MVP V1 Development

**Repository:** https://github.com/AdyuerHack/ODOO-PARCER-0 · **Branch:** `main`
**Main Sprint 1 commit:** `94e9323` — *feat(importer): implement Sprint 1 skeleton, models, and pre-mapping* (2026-08-26, 23 files, 924 insertions)
**Demo recording:** <!-- TODO: paste link -->

## 6.1 Functional Compliance

| Story | Description | Points | Assignee | Status | Evidence in the repo |
|---|---|---|---|---|---|
| US-28 | Security groups and `ir.model.access` | 3 | Samuel Echeverri | **Done** | `security/security.xml`, `security/ir.model.access.csv`, groups applied in `menus.xml` |
| US-01 | Upload Excel/CSV file from Odoo | 3 | Adyuer Ojeda | **Done** | `models/import_session.py`, `views/import_session_views.xml`, `views/menus.xml` |
| US-02 | Automatic detection of headers, delimiter and encoding | 5 | Adyuer Ojeda | **Done (partial)** | `services/file_reader.py`; header row fixed at index 0 — see BUG-03 |
| US-04 | Deterministic mapping using synonym dictionary | 5 | Victor Infante | **Done** | `services/mapper_hash.py`, `models/mapping_registry.py`, `data/mapping_registry_data.xml` |
| US-05 | Fuzzy matching with Levenshtein distance | 5 | Victor Infante | **Done** | `services/mapper_fuzzy.py`, threshold in `res.config.settings` |
| US-03 | Preview of the first rows | 2 | Sara Vásquez | **Not delivered** | Backend method ready; OWL assets disabled — BUG-04, moved to Sprint 2 |
| | **Committed** | **23** | | **Delivered: 21** | |

**Definition of Done check** (per the Sprint 0 DoD):

| Story | PR approved | AC met | CI green | No lint warnings | Wiki updated | Accepted in review |
|---|---|---|---|---|---|---|
| US-28 | No — direct commit | <!-- TODO --> | No CI | Not measured | Yes | <!-- TODO --> |
| US-01 | No — direct commit | <!-- TODO --> | No CI | Not measured | Yes | <!-- TODO --> |
| US-02 | No — direct commit | 2 of 3 (BUG-03) | No CI | Not measured | Yes | <!-- TODO --> |
| US-04 | No — direct commit | <!-- TODO --> | No CI | Not measured | Yes | <!-- TODO --> |
| US-05 | No — direct commit | <!-- TODO --> | No CI | Not measured | Yes | <!-- TODO --> |

> The DoD was not fully honoured this sprint: there were no pull requests, no reviews and no CI. This is the first improvement action for Sprint 2 (see section 9.2).

## 6.2 What Was Built

Module `smart_data_importer` (Odoo 19, `19.0.1.0.0`, LGPL-3), depends on `base` and `web`, with Python dependencies `pandas`, `openpyxl`, `chardet` and `rapidfuzz`.

```text
smart_data_importer/
├── __manifest__.py
├── data/
│   ├── import_config_data.xml        # max_file_size_mb = 50 · fuzzy_threshold = 85
│   └── mapping_registry_data.xml     # 23 synonyms ES/EN → vat, email, phone, mobile, street, city, name
├── models/
│   ├── import_session.py             # session, validation, action_analyze, get_preview_rows
│   ├── import_column_mapping.py      # source, confidence, is_ignored, is_conflict
│   ├── mapping_registry.py           # synonym dictionary with priority and uniqueness constraint
│   └── res_config_settings.py        # max file size · fuzzy threshold
├── security/
│   ├── security.xml                  # 2 groups + 2 record rules
│   └── ir.model.access.csv           # 4 access lines
├── services/
│   ├── file_reader.py                # chardet + csv.Sniffer + pandas · normalize_header
│   ├── mapper_hash.py                # level 1, O(1), confidence 1.0
│   ├── mapper_fuzzy.py               # level 2, rapidfuzz WRatio, configurable threshold
│   └── orchestrator.py               # read → hash → fuzzy → mappings + conflict detection
├── static/src/                       # preview_table.js / .xml — present but disabled
├── tests/test_import_session.py      # 2 tests
└── views/                            # form, list, settings, menus
```

| Component (Sprint 0 architecture) | Status | Notes |
|---|---|---|
| C5 Pipeline Orchestrator | Implemented | `PipelineOrchestrator.run_premapping(session)`; state `draft → analyzing → mapped` |
| C6 File Reader / Sniffer | Implemented (partial) | Encoding via `chardet` with `latin-1` fallback; delimiter via `csv.Sniffer` with `,` fallback; header row not heuristic |
| C7 Hash Mapper | Implemented | Normalized lookup (trim, lowercase, no diacritics), respects `priority` |
| C8 Fuzzy Mapper | Implemented | Matches against both field `name` and `field_description` |
| C16 Security & Config | Implemented | Groups, ACL, record rules, `ir.config_parameter` |
| C1 Import Dashboard (UI) | Not delivered | Only the standard Odoo form/list; OWL preview disabled |
| C9 LLM Agent · C10 Cleaner · C11–C14 queues and bus · C15 Templates · C17 Audit | Not started | Sprints 2–4 |
| C18 CI/CD | Not started | See section 5.4 |

**Cascade actually running today:** `FileReader.read()` → `HashMapper.map()` over all headers → `FuzzyMapper.map()` over the unresolved ones → creation of `import.column.mapping` with `sample_values` (first 3 non-null values per column) → conflict detection when two columns target the same field.

## 6.3 Technical Management of the Development

| Item | State | Evidence |
|---|---|---|
| Repository contains all MVP code | Yes | `smart_data_importer/` |
| Sprint 1 commits | 1 main commit (`94e9323`) + `82f749d` (sprint/rules docs) + `07571c0` (README) | `git log` |
| Conventional Commits | Partial — the Sprint 1 commit complies; earlier ones do not | `git log --oneline` |
| Pull requests and peer review | **None** — direct commits to `main` | — |
| Branching strategy applied | **No** — single branch | — |
| Contribution attribution | **Problem:** commits are authored as `jmarmolejo_summa` and `Samuel serpa`, so GitHub does not attribute the work to the team members. Configure `git config user.name` / `user.email` with the institutional accounts. | `git log --pretty='%an'` |
| Repository hygiene | `__pycache__/*.pyc` files committed; no `.gitignore` | Repo root |
| Unrelated modules in the repo | `pgm_osaka_loyalty`, `pgm_extended_fields_osaka`, `pgm_wms_progress`, `rules/` | Repo root |

## 6.4 Technical Debt and Carry-over

| # | Item | Reason it was not finished | Moved to |
|---|---|---|---|
| 1 | US-03 row preview (BUG-04) | OWL assets never enabled in the manifest | Sprint 2 |
| 2 | Header-row heuristic (BUG-03) | Simplified for the MVP | Sprint 2 |
| 3 | `ir.sequence` for session naming (BUG-02) | Overlooked | Sprint 2 |
| 4 | Failing automated test (BUG-01) | No CI to catch it | Sprint 2 |
| 5 | CI pipeline, `ruff` config, `.gitignore`, branch protection | Not addressed this sprint | Sprint 2 (start of sprint) |
| 6 | Session states beyond `mapped` (`queued`, `processing`, `done`, `error`) | Depend on the queue layer | Sprint 3 |
| 7 | Split the repository or document the unrelated Odoo modules | — | Sprint 2 |

---

# 7. Interface Prototype — Interaction Flow

**Tool:** Figma (Figma Make)
**Interactive prototype:** https://www.figma.com/make/MCmEDQaFmW6N3b7zelX7W4/Odoo-Multi-Format-Data-Importer?fullscreen=1&t=jeZzGKqGgUmoVkgC-1&code-node-id=0-6
**Owner:** Tomás Gañán (UX/UI) · Sara Vásquez (Frontend)

## 7.1 Flow Recording

The video below walks through the complete import flow as designed in the prototype: upload, header detection, column mapping with source and confidence, validation and confirmation.



https://github.com/user-attachments/assets/599b788e-37bf-4059-9f33-f565fa2c0986



## 7.2 Flow Covered by the Video vs. Implemented

| # | Screen in the prototype | Shown in the video | Implemented in Sprint 1 |
|---|---|---|---|
| P1 | Import session list | <!-- TODO: timestamp --> | Yes — standard Odoo list view with state badge |
| P2 | File upload | <!-- TODO --> | Yes — form view with binary field and *Analyze* button |
| P3 | Row preview | <!-- TODO --> | No — Sprint 2 (BUG-04) |
| P4 | Human-in-the-loop mapping | <!-- TODO --> | Partial — the data (`source`, `confidence`, `sample_values`, `is_conflict`) is persisted and visible in the mappings tab, but not in the designed OWL screen |
| P5 | Load confirmation | <!-- TODO --> | No — Sprint 3 |
| P6 | Control Tower | <!-- TODO --> | No — Sprint 3 |
| P7 | Results and error report | <!-- TODO --> | No — Sprint 3 |
| P8 | Configuration (administrator) | <!-- TODO --> | Yes — *Settings* with max file size and fuzzy threshold |

## 7.3 Gap Between Prototype and Implementation

> This table is what the client will ask about in the review: the prototype shows more than the code does today.

| Gap | Impact | Planned for |
|---|---|---|
| The mapping screen is still Odoo's default form, not the designed dashboard | The value proposition of "not a black box" is stored but not yet visible in the promised form | Sprint 2 (US-08, US-09, US-10, US-11) |
| No preview before analyzing | The user cannot confirm they uploaded the right file | Sprint 2 (US-03) |
| No Control Tower | Not required yet: processing is still synchronous | Sprint 3 |

**Prototype validation with the user:** <!-- TODO: date, participants, outcome, evidence link -->

---

# 8. Sprint 2 Planning and Requirement Owners

**Sprint 2 Goal (draft):** <!-- TODO. Suggested: *"The analyst can preview the file, see the AI proposal with its source and confidence, and correct or ignore any column before confirming."* -->

**Sprint 2 window:** <!-- TODO --> → <!-- TODO! --> · **Reference velocity:** 21 points · **Commitment:** <!-- TODO --> points

## 8.1 Requirement Owners for Sprint 2

> This is the table the delivery asks for: **who resolves each upcoming requirement**. Carry-over items go first because they block the rest of the flow.

| Requirement | Story / Item | Description | Points | Owner (developer) | Support | Reviewer (PR) | Test owner |
|---|---|---|---|---|---|---|---|
| — | Quality setup | `ruff` config, `.gitignore`, CI pipeline, branch protection | 3 | Samuel Echeverri | Adyuer Ojeda | Victor Infante | Samuel Serpa |
| FR-03 | US-03 (carry-over) | Row preview: enable the OWL assets and finish the component (BUG-04) | 2 | Sara Vásquez | Tomás Gañán | Adyuer Ojeda | Samuel Serpa |
| FR-02 | BUG-03 | Header-row detection heuristic for files with a title above the header | 3 | Adyuer Ojeda | Victor Infante | Victor Infante | Samuel Serpa |
| — | BUG-01, BUG-02 | Fix the failing test and add the `ir.sequence` for session naming | 1 | Victor Infante | — | Adyuer Ojeda | Samuel Serpa |
| FR-06 | US-06 | LLM agent proposes a field for ambiguous columns using a value sample | 13 | Adyuer Ojeda | Victor Infante | Victor Infante | Samuel Serpa |
| FR-24 | US-07 | Configure LLM provider and API key (chunk size arrives in Sprint 3) | 3 | Samuel Echeverri | Adyuer Ojeda | Adyuer Ojeda | Samuel Serpa |
| FR-10 | US-08 | Original vs. mapped data side by side | 8 | Sara Vásquez | Tomás Gañán | Victor Infante | Samuel Serpa |
| FR-08 | US-09 | Manually correct a proposed assignment | 5 | Sara Vásquez | Tomás Gañán | Adyuer Ojeda | Samuel Serpa |
| FR-07 | US-10 | Show confidence score and deciding engine per column | 3 | Tomás Gañán | Sara Vásquez | Victor Infante | Samuel Serpa |
| FR-09 | US-11 | Mark a column as "ignore" | 2 | Sara Vásquez | — | Adyuer Ojeda | Samuel Serpa |
| — | QA | Test design and execution for Sprint 2 | — | Samuel Serpa | Full team | Samuel Echeverri | — |
| — | Process | Ceremony facilitation, evidence and PO liaison | — | Samuel Echeverri | — | — | — |
| — | Architecture | Component boundaries review for the LLM layer | — | Victor Infante | — | — | — |
| | | **Total** | **43** | | | | |

> **43 points against a velocity of 21 does not fit.** Recommended cut for the commitment: quality setup (3) + US-03 (2) + BUG fixes (1+3) + US-06 (13) = 22 points, leaving US-07 to US-11 for Sprint 3, or splitting US-06 into "provider integration" and "integration into the cascade" to bring part of the human-in-the-loop UI forward. Decide this in Sprint 2 Planning and record the decision here.

## 8.2 Story Detail for Sprint 2

> Same format as Sprint 0: tasks, acceptance criteria, estimate, assignee. Complete during Sprint 2 Planning.

### US-03 — Preview of the first rows (carry-over)

> **As** a data analyst, **I want** to see the first rows of the uploaded file, **so that** I can confirm I uploaded the correct file before processing it.

**Tasks**

- [ ] Uncomment and register `preview_table.xml` / `preview_table.js` in `web.assets_backend` (BUG-04).
- [ ] Wire the component to the existing `get_preview_rows()` method.
- [ ] Handle nulls, very long cells and files with fewer than 10 rows.
- [ ] Show the detected encoding and delimiter next to the table.
- [ ] Component test.

**Acceptance Criteria**

- **Given** a correctly uploaded file, **when** I open the session, **then** I see a table with the detected headers and the first 10 rows.
- **Given** a file with fewer than 10 rows, **when** I preview it, **then** I see all available rows without error.
- **Given** a file that cannot be read, **when** I open the session, **then** I see an explanatory message instead of an empty table.

**Estimate:** 2 points · **Owner:** Sara Vásquez

### US-06 — LLM agent for ambiguous columns

> **As** a data analyst, **I want** an AI agent to propose the correct field for ambiguous columns, **so that** I do not have to map them by hand.

**Tasks**

- [ ] Create `services/llm_providers/` with the Strategy interface and one concrete provider.
- [ ] Versioned prompt: column name + N sample values + Odoo fields not yet assigned.
- [ ] Parse the response into `target_field_id`, `confidence`, `llm_reasoning` (new field on `import.column.mapping`).
- [ ] Plug level 3 into `PipelineOrchestrator.run_premapping` after the fuzzy stage.
- [ ] Timeout, retry and degradation to *unresolved* if the provider fails (NFR-04).
- [ ] Log token consumption per session (NFR-17) and bound the sample sent (NFR-07).

**Acceptance Criteria**

- **Given** a column not resolved by hash or fuzzy, **when** the pre-mapping runs, **then** the agent proposes a field with `source = 'llm'`, a confidence score and a justification.
- **Given** the LLM provider is unavailable, **when** the pre-mapping runs, **then** the session still reaches state `mapped` with levels 1–2 and the column stays unresolved, without raising an error.
- **Given** a field already assigned by hash or fuzzy, **when** the agent is queried, **then** that field is not offered as a candidate.

**Estimate:** 13 points · **Owner:** Adyuer Ojeda

<!-- TODO: replicate for US-07 … US-11 -->

## 8.3 Requirement Owners Beyond Sprint 2 (indicative)

| Sprint | Requirements | Main owner |
|---|---|---|
| Sprint 3 | FR-11, FR-12, FR-14, FR-15, FR-16, FR-18, FR-20 — cleansing, chunking, queues, Control Tower, error isolation | Adyuer Ojeda (backend/queues) · Sara Vásquez (Control Tower UI) |
| Sprint 4 | FR-13, FR-17, FR-19, FR-21, FR-22, FR-23, FR-26 — duplicate policy, pause/cancel, retries, templates, audit, dry run | Victor Infante · Samuel Echeverri |

---

# 9. Sprint Review and Retrospective

## 9.1 Sprint Review (with the client)

| Item | Content |
|---|---|
| Date | <!-- TODO --> |
| Attendees | <!-- TODO --> |
| Meeting link | <!-- TODO: paste meeting link --> |
| Sprint goal presented | Met in its core: upload, detection and cascading pre-mapping levels 1–2 |
| Demonstrated | US-28, US-01, US-02, US-04, US-05 (21 of 23 points) |
| Pending / debt shown | US-03 (preview) and the header-row heuristic; no CI yet |
| PO feedback | <!-- TODO --> |
| PO acceptance | <!-- TODO: Yes / Yes with observations / No --> |
| Acceptance evidence (signature, email) | <!-- TODO: link --> |

## 9.2 Sprint 1 Retrospective

**Meeting link:** <!-- TODO: paste meeting link -->

| Team member | Role | What went well | What to improve | Actions for Sprint 2 |
|---|---|---|---|---|
| Samuel Echeverri | Scrum Master | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| Victor Infante | Architect | The mapping cascade was delivered with the Strategy separation planned in Sprint 0: `services/` is testable without the ORM | <!-- TODO --> | <!-- TODO --> |
| Samuel Serpa | QA / Testing | <!-- TODO --> | Only 2 automated tests, and one of them fails; no CI to catch it | <!-- TODO --> |
| Adyuer Ojeda | Backend | Ingestion and both mapping levels working end to end in a single sprint | Header-row detection simplified; work landed as one direct commit | <!-- TODO --> |
| Sara Vásquez | Frontend | <!-- TODO --> | The preview component was written but never enabled in the manifest | Enable the assets first thing in Sprint 2 |
| Tomás Gañán | UX / UI | Interactive Figma prototype and flow recording available | <!-- TODO --> | <!-- TODO --> |

**Agreed team actions:**

| # | Action | Owner | Due |
|---|---|---|---|
| 1 | Work through pull requests with at least one review, per the DoD | Full team | Start of Sprint 2 |
| 2 | Set up the CI pipeline and `ruff` before writing new features | Samuel Echeverri | <!-- TODO --> |
| 3 | Fix the git identity of every member so contributions are attributed | Full team | <!-- TODO --> |
| 4 | Add `.gitignore` and remove committed `__pycache__` files | Adyuer Ojeda | <!-- TODO --> |
| 5 | <!-- TODO --> | | |

---

## Appendix — Meeting Links Registry


| # | Meeting | Type | Date | Participants | Link |
|---|---|---|---|---|---|
| M-01 | Virtual | Weekly | 19/08/2026 | All team |[Link](https://eafit-my.sharepoint.com/:v:/g/personal/shecheverc_eafit_edu_co/IQCxLdIigZKyQJP-YSmeNIaqAd0-T9CMpN_14w9G_lXovzI)|
| M-02 | Virtual | Weekly | 26/08/2026|  Sara Vazquez, Samuel Echeverri, Adyuer Ojeda|[Link](https://eafit-my.sharepoint.com/:v:/g/personal/ajojedab_eafit_edu_co/IQDazyfqH_UpS4oNIBjNSXDoAUY8HUKTdDHMktrLEqhWHCs)|
| M-03 | |Weekly| | | |
| M-04 | | | | | |
| M-05 | | | | | |

