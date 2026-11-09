# Odoo Multi-Format Data Importer

> **integrative project 2** · deliverable Sprint 3 · Final Product
> **Team:** Samuel Echeverri, Sara Vásquez, Adyuer Ojeda, Tomás Gañán, Victor Infante, Samuel Serpa
> **Repository (current development):** [ODOO-PARSER-0-V3](https://github.com/Eafit-Par-0/ODOO-PARSER-0-V3) · **Original repository (Sprint 0–1):** [ODOO-PARCER-0](https://github.com/AdyuerHack/ODOO-PARCER-0)
> **Project Board:** [Project](https://github.com/users/AdyuerHack/projects/12)
> **Interactive prototype:** [Figma — Odoo Multi-Format Data Importer](https://www.figma.com/make/MCmEDQaFmW6N3b7zelX7W4/Odoo-Multi-Format-Data-Importer?fullscreen=1&t=jeZzGKqGgUmoVkgC-1&code-node-id=0-6)
> **Deployed application:** <!-- TODO: public URL --> · **Sprint window:** <!-- TODO --> → **Deadline:** <!-- TODO -->

---

## index

1. [Repositories, Ceremonies and Backlog Status](#1-repositories-ceremonies-and-backlog-status)
2. [Requirements Update](#2-requirements-update)
3. [Business Case — Final Version](#3-business-case--final-version)
   - [3.1 Business Description](#31-business-description)
   - [3.2 Market Analysis](#32-market-analysis)
   - [3.3 Product or Service](#33-product-or-service)
   - [3.4 Finance](#34-finance)
   - [3.5 Risks](#35-risks)
   - [3.6 Project Viability](#36-project-viability)
4. [Closing Report](#4-closing-report)
5. [Usability Test Results](#5-usability-test-results)
6. [User Manual](#6-user-manual)
7. [Application Deployment](#7-application-deployment)
8. [Functional Tests and Automated Tests (Sprint 3)](#8-functional-tests-and-automated-tests-sprint-3)
9. [Sprint 3 Development](#9-sprint-3-development)
10. [Sprint Review, Retrospective and Presentation](#10-sprint-review-retrospective-and-presentation)

---

# 1. Repositories, Ceremonies and Backlog Status

## 1.1 Repositories and Resources

| Resource | URL | Description |
|---|---|---|
| Repository (current) | <https://github.com/Eafit-Par-0/ODOO-PARSER-0-V3> | Odoo 19 module `smart_data_importer` — final development |
| Repository (Sprint 0–1) | <https://github.com/AdyuerHack/ODOO-PARCER-0> | Original repository and Wiki |
| Wiki | <https://github.com/AdyuerHack/ODOO-PARCER-0/wiki> | Project documentation (this wiki) |
| Project Board | <https://github.com/users/AdyuerHack/projects/12> | Backlog, sprints and tasks |
| Deployed application | <!-- TODO: public URL, also in the README --> | Public cloud deployment — see [section 7](#7-application-deployment) |
| Interactive prototype (Figma) | [Figma Make prototype](https://www.figma.com/make/MCmEDQaFmW6N3b7zelX7W4/Odoo-Multi-Format-Data-Importer?fullscreen=1&t=jeZzGKqGgUmoVkgC-1&code-node-id=0-6) | Clickable flow of the whole import wizard |
| User manual (video) | <!-- TODO: link --> | Walkthrough for each user type — see [section 6](#6-user-manual) |
| Evidence folder | <!-- TODO: link --> | Minutes, recordings and photos of ceremonies |
| Story Mapping (Miro/Canva) | <!-- TODO: link --> | User story map |

## 1.2 Sprint 3 Goal and Result

> *"A user can upload a file, confirm a validated mapping, and load it into `res.partner` as background jobs while following the progress in real time from the Control Tower, with invalid rows isolated and reported, on an application deployed in a public cloud."*

| Metric | Value |
|---|---|
| Committed | <!-- TODO: points --> |
| Delivered | <!-- TODO: points and stories --> |
| Not delivered (moved to hypothetical Sprint 4) | <!-- TODO --> |
| Goal status | <!-- TODO: Met / Partially met / Not met --> |

### Starting point: what Sprint 2 left ([Sprint 2 wiki](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/Sprint-2))

| Item | State at the end of Sprint 2 |
|---|---|
| Sprint 2 goal and commitment | Not formally recorded. Sprint 1 recommended a 22-point commitment (quality setup 3, US-03 2, bug fixes 4, US-06 13) against a reference velocity of 21. |
| Points delivered and validated | Not confirmed; Sprints 1 and 2 were not formally closed in the tool. |
| Scope vs. plan | The code in `main` goes beyond the plan: cleansing, deduplication, chunks, templates, OWL preview and an AI template flow were brought forward from Sprints 3–4 (CH-06, CH-07). |
| Sprint 2 delivery date | 2026-10-20 |

| Sprint 2 deliverable | Weight | Status at the end of Sprint 2 | What Sprint 3 must close |
|---|---|---|---|
| Automated tests | 30 | Strategy documented; 4 tests exist, insufficient | Tests for cleansing, duplicates, chunks, templates, security and preview; CI; coverage ≥ 70 % in services |
| Usability protocol | 20 | Drafted; execution planned for Sprint 3 | Run it with real users ([section 5](#5-usability-test-results)) |
| MVP V2 development | 30 | Substantial progress in `main` | Asynchronous processing, real-time monitoring, failed rows report, defects in [9.4](#94-technical-debt-and-hypothetical-sprint-4) |
| Presentation (defense) | 20 | Checklist ready; date pending | [Section 10.3](#103-presentation-pitch--sprint-3) |
| Test cases | — | Designed; execution mostly pending | [Section 8](#8-functional-tests-and-automated-tests-sprint-3) |
| Backlog | — | Out of date relative to the code | [1.5](#15-backlog-status) |
| Ceremony evidence | — | Partial (Teams screenshots of one weekly) | [1.3](#13-ceremony-evidence) |

## 1.3 Ceremony Evidence

> Every row needs evidence — it is graded. The dates marked "window" were reported by the team as falling between 2026-09-21 and 2026-10-12; the exact day was not recorded and must not be presented as a precise date.

| Ceremony | Date | Duration | Participants | Evidence |
|---|---|---|---|---|
| Sprint 1 Review and Retrospective | Window 2026-09-21 → 2026-10-12 | <!-- TODO --> | <!-- TODO --> | <!-- TODO: minutes or recording not yet attached --> |
| Sprint 2 Planning | Window 2026-09-21 → 2026-10-12 | <!-- TODO --> | Full Team | <!-- TODO: minutes or recording not yet attached --> |
| Weekly with PO — Saturdays 1 pm UTC-5 (agreement A3), week 1 | Window 2026-09-21 → 2026-10-12 | <!-- TODO --> | Team + PO | [Teams capture 1](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/evidencias/weekly-2026-10-20-captura-1.png) |
| Weekly with PO, week 2 | Window 2026-09-21 → 2026-10-12 | <!-- TODO --> | Team + PO | [Teams capture 2](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/evidencias/weekly-2026-10-20-captura-2.png) |
| **Weekly "PROYECTO 2 GRUPO 7 WEEKLY" (Microsoft Teams)** | **2026-10-20** (visible in the capture) | At least 53 min 49 s (call timer) | Adyuer Ojeda Badel, Samuel Serpa Zapa, Tomás Gañán Rivera, Samuel Echeverri Castrillón (the PO and the other members are not visible in the captures) | Captures: [1](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/evidencias/weekly-2026-10-20-captura-1.png) · [2](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/evidencias/weekly-2026-10-20-captura-2.png) · [3](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/evidencias/weekly-2026-10-20-captura-3.png) |
| Daily Standups (log) | Window 2026-09-21 → 2026-10-12 | — | Team | <!-- TODO: log not yet attached --> |
| Test design session (QA) | Window 2026-09-21 → 2026-10-12 | <!-- TODO --> | QA + team | <!-- TODO --> |
| Usability protocol planning | Window 2026-09-21 → 2026-10-12 | <!-- TODO --> | UX + QA | <!-- TODO --> |
| Sprint 2 Review (with client) | <!-- TODO --> | <!-- TODO --> | Team + PO | <!-- TODO: no evidence yet --> |
| Sprint 2 Retrospective | <!-- TODO --> | <!-- TODO --> | Team | <!-- TODO: no evidence yet --> |
| Sprint 3 Planning | <!-- TODO --> | <!-- TODO --> | Full Team | <!-- TODO: no evidence yet --> |
| Backlog Refinement | <!-- TODO --> | <!-- TODO --> | Team | <!-- TODO --> |
| Technical / Architecture session (queues, Control Tower) | <!-- TODO --> | <!-- TODO --> | Team | <!-- TODO --> |
| Usability test sessions | <!-- TODO --> | <!-- TODO --> | Team + users | <!-- TODO --> |
| Deployment session | <!-- TODO --> | <!-- TODO --> | Team | <!-- TODO --> |
| Sprint 3 Review (with client) | <!-- TODO --> | <!-- TODO --> | Team + PO | <!-- TODO --> |
| Sprint 3 Retrospective | <!-- TODO --> | <!-- TODO --> | Team | <!-- TODO --> |

**Meeting links registry (from previous sprints)**

| # | Meeting | Type | Date | Participants | Link |
|---|---|---|---|---|---|
| M-01 | Virtual | Weekly | 19/08/2026 | All team | [Link](https://eafit-my.sharepoint.com/:v:/g/personal/shecheverc_eafit_edu_co/IQCxLdIigZKyQJP-YSmeNIaqAd0-T9CMpN_14w9G_lXovzI) |
| M-02 | Virtual | Weekly | 26/08/2026 | Sara Vásquez, Samuel Echeverri, Adyuer Ojeda | [Link](https://eafit-my.sharepoint.com/:v:/g/personal/ajojedab_eafit_edu_co/IQDazyfqH_UpS4oNIBjNSXDoAUY8HUKTdDHMktrLEqhWHCs) |
| M-03 | Virtual (Teams) | Weekly | 2026-10-20 | Adyuer Ojeda, Samuel Serpa, Tomás Gañán, Samuel Echeverri (visible) | [Capture](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/evidencias/weekly-2026-10-20-captura-1.png) |
| M-04 | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |

## 1.4 Pending Evidence Carried Over from Previous Sprints

| Item | Origin | Status | Link |
|---|---|---|---|
| Signed agreements minutes (A1–A7) | Sprint 0 §1.2 | <!-- TODO --> | <!-- TODO --> |
| Story Mapping session | Sprint 0 §1.3 | <!-- TODO --> | <!-- TODO --> |
| Sprint 0 Review / Retrospective | Sprint 0 §1.3 | <!-- TODO --> | <!-- TODO --> |
| Elicitation evidence (interview, shadowing, document analysis) | Sprint 0 §2.2 | <!-- TODO --> | <!-- TODO --> |
| Miro/Canva Story Map public link | Sprint 0 §2.3 | <!-- TODO --> | <!-- TODO --> |
| Prototype acceptance minutes (PO signature) | Sprint 0 §4.2 | <!-- TODO --> | <!-- TODO --> |
| Sprint 1 ceremony evidence (planning, review, retro) | Sprint 1 §1.3 | <!-- TODO --> | <!-- TODO --> |
| Figma public link | Sprint 0 §4.1 | **Closed** | [Figma prototype](https://www.figma.com/make/MCmEDQaFmW6N3b7zelX7W4/Odoo-Multi-Format-Data-Importer?fullscreen=1&t=jeZzGKqGgUmoVkgC-1&code-node-id=0-6) |

## 1.5 Backlog Status

**Link to backlog in the management tool:** <https://github.com/users/AdyuerHack/projects/12>

| Metric | Value |
|---|---|
| Total stories in backlog | 28 (164 points, 9 epics) |
| Stories closed in Sprint 1 | 5 — US-01, US-02, US-04, US-05, US-28 (21 points) |
| Issues closed as of 2026-10-12 (Sprint 2 wiki) | 15 (14 stories + bug #29) · 14 open — in repository ODOO-PARCER-0 |
| Open stories whose code is already complete | 6 — candidates to close once validated |
| Stories closed in Sprint 3 | <!-- TODO --> |
| Stories still open at the end of Sprint 3 | <!-- TODO --> |
| Bugs opened / closed (all sprints) | 4 opened (BUG-01 – BUG-04) / 2 closed or fixed <!-- TODO: update with Sprint 3 --> |
| Sprints formally closed in the tool | <!-- TODO: Sprint 1 · Sprint 2 · Sprint 3 (Sprint 2 wiki: not confirmed) --> |

> The backlog was out of date with respect to the code at the end of Sprint 2: update the board before the presentation so the status below matches it.

**Backlog by epic (code status according to the Sprint 2 review of `main`; "complete" does not mean validated)**

| Epic | Stories | Points | Planned sprint | Status |
|---|---|---|---|---|
| E1. Ingestion | US-01, US-02, US-03 | 10 | 1–2 | US-01, US-03 complete in code; US-02 partial (header fixed at row 0) |
| E2. Mapping Engine | US-04, US-05, US-06, US-07 | 26 | 1–2 | US-04, US-05, US-07 complete; US-06 complete in function but data sent to the LLM is not anonymized |
| E3. Human-in-the-loop | US-08, US-09, US-10, US-11, US-12 | 23 | 2 (US-12 in 4) | US-08 – US-11 complete in code; US-12 (dry run) not evidenced |
| E4. Cleansing | US-13, US-14, US-15, US-16 | 24 | 3 (brought forward to 2, CH-06) | All four complete in code |
| E5. Scalability | US-17, US-18 | 21 | 3 | Partial: chunks exist but run synchronously by default |
| E6. Monitoring | US-19, US-20, US-21 | 21 | 3 (US-21 in 4) | US-19/20 partial (no Odoo Bus, no ETA); US-21 not evidenced |
| E7. Robustness | US-22, US-23, US-24 | 18 | 3 (US-24 in 4) | US-22 complete; US-23 partial (no download); US-24 not evidenced |
| E8. Templates | US-25, US-26 | 13 | 4 (brought forward to 2, CH-07) | Complete in code |
| E9. Audit & Security | US-27, US-28 | 8 | 1 / 4 | US-27 basic; US-28 partial (custom group not used by the record rules, CH-09) |

**Assignment by GitHub account (as of 2026-10-12)** — the mapping of each account to a team member is <!-- TODO: confirm -->

| GitHub account | Stories |
|---|---|
| `AdyuerHack` | US-01, US-02, US-06, US-07 |
| `sara-ivasquez` | US-03, US-13, US-14, bug #29 |
| `Vinfante06` | US-04, US-05, US-10 |
| `depcito` | US-08, US-22, US-28 |
| `chainchair` | US-09, US-11, US-12 |
| `triveraEafit` | US-15, US-16 |
| No assignee | US-17 – US-21, US-23 – US-27 |

> **Screenshot of the closed sprints / burndown:** <!-- TODO: image -->

---

# 2. Requirements Update

> Only what **changed** with respect to Sprint 1 is recorded here. Everything not listed remains valid as documented in the Sprint 0 and Sprint 1 wikis.

## 2.1 Change Log

> CH-06 to CH-13 come from the [Sprint 2 wiki](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/Sprint-2); the Sprint 2 page states that all of them need team and PO approval, so the "Approved by" column must be completed. CH-14 onward are new in Sprint 3.

| # | Type | Affected item | Change | Reason / Source | Date | Approved by |
|---|---|---|---|---|---|---|
| CH-06 | Brought forward | FR-11, FR-12, FR-13, FR-14, FR-18 | Cleansing, duplicates, duplicate policy, chunking and error isolation were implemented in Sprint 2 instead of Sprint 3. | Sprint 2 code review | <!-- TODO --> | <!-- TODO --> |
| CH-07 | Brought forward | US-25, US-26 | Mapping templates (manual and automatic) implemented in Sprint 2 instead of Sprint 4. | Sprint 2 code review | <!-- TODO --> | <!-- TODO --> |
| CH-08 | Changed | US-06 / US-07 | LLM agent delivered with a universal (multi-provider) connector; no anonymization of the sample sent; API key stored in plain text. | Sprint 2 code review | <!-- TODO --> | <!-- TODO --> |
| CH-09 | Changed | US-28 / FR-25 | Custom security groups replaced by Odoo base groups; the menu-visibility acceptance criterion needs review. | Sprint 2 code review | <!-- TODO --> | <!-- TODO --> |
| CH-10 | Changed | Chunk size | Default chunk size is 500 (Sprint 0 target: 5,000). | Sprint 2 code review | <!-- TODO --> | <!-- TODO --> |
| CH-11 | Changed | Asynchrony | `queue_job` was removed from the manifest, so chunks run synchronously; conflicts with NFR-01 and NFR-02. | Sprint 2 code review | <!-- TODO --> | <!-- TODO --> |
| CH-12 | New | AI template flow | New flow that generates a template with the LLM; not in the backlog. | Sprint 2 code review | <!-- TODO --> | <!-- TODO --> |
| CH-13 | Changed | Repositories | Code reference moved to ODOO-PARSER-0-V3; the backlog and wiki stay in ODOO-PARCER-0. | Team decision | <!-- TODO --> | <!-- TODO --> |
| CH-14 | Decision | Asynchronous processing | Restore `queue_job` as a documented dependency (NFR-16) or implement a cron-based queue. | Resolves CH-11 | <!-- TODO --> | <!-- TODO --> |
| CH-15 | Decision | Privacy of the LLM payload | Mask or anonymize the values sent to the provider and protect the API key, or change the privacy message of the value proposition. | Agreement A5, NFR-07, NFR-08, NFR-19 | <!-- TODO --> | <!-- TODO --> |
| CH-16 | Decision | Chunk size | Keep 500 or return to 5,000; record the measured effect on throughput. | CH-10, NFR-01 | <!-- TODO --> | <!-- TODO --> |
| CH-17 | <!-- TODO --> | <!-- TODO --> | <!-- TODO: changes coming from the usability tests --> | Usability test findings | <!-- TODO --> | <!-- TODO --> |

## 2.2 Functional Requirements Status at the End of Sprint 3

> "Sprint 2 code review" = state of `main` in ODOO-PARSER-0-V3 according to the Sprint 2 wiki (module not run; "complete" does not mean validated). Fill the last column with the final state.

| ID | Requirement | Priority | Epic | Sprint 2 code review | Final (Sprint 3) | Evidence in the repo |
|---|---|---|---|---|---|---|
| FR-01 | Upload `.xlsx`, `.xls`, `.csv` files | Must | Ingestion | Complete | <!-- TODO --> | `models/import_session.py`, `views/` |
| FR-02 | Detect header row, delimiter and encoding | Must | Ingestion | **Partial** — header fixed at row 0 (BUG-03) | <!-- TODO --> | `services/file_reader.py` |
| FR-03 | Preview the first N rows | Should | Ingestion | Complete (OWL assets enabled, BUG-04 fixed); widget is read-only | <!-- TODO --> | `static/src/components/preview_table.*` |
| FR-04 | Deterministic synonym mapping | Must | Mapping Engine | Complete | <!-- TODO --> | `services/mapper_hash.py` |
| FR-05 | Fuzzy matching (Levenshtein) | Must | Mapping Engine | Complete | <!-- TODO --> | `services/mapper_fuzzy.py` |
| FR-06 | LLM agent for ambiguous columns | Must | Mapping Engine | Complete in function; **no anonymization** (conflicts with A5) | <!-- TODO --> | `services/mapper_llm.py` |
| FR-07 | Show level and confidence per column | Must | Transparency | Complete (US-10) | <!-- TODO --> | <!-- TODO --> |
| FR-08 | Manually correct any assignment | Must | Human-in-the-loop | Complete (US-09) | <!-- TODO --> | <!-- TODO --> |
| FR-09 | Mark a column as "ignore" | Must | Human-in-the-loop | Complete (US-11) | <!-- TODO --> | <!-- TODO --> |
| FR-10 | Original vs. transformed data side by side | Must | Human-in-the-loop | Complete (US-08) | <!-- TODO --> | <!-- TODO --> |
| FR-11 | Normalize and validate email, phone, document, country, casing | Must | Cleansing | Complete (US-13) | <!-- TODO --> | `services/rules_engine/` |
| FR-12 | Detect duplicates within the file and against Odoo | Must | Cleansing | Complete (US-14, US-15) | <!-- TODO --> | `services/rules_engine/` |
| FR-13 | Duplicate policy: skip, update, create | Should | Cleansing | Complete (US-16); the AI flow returns different policy names (finding 16) | <!-- TODO --> | `import_session.py` |
| FR-14 | Split large files into chunks, process as async jobs | Must | Scalability | **Partial** — chunks run synchronously by default (CH-11) | <!-- TODO --> | `models/import_job.py` |
| FR-15 | Real-time progress via Odoo Bus, no polling | Must | Monitoring | **Pending** — no bus | <!-- TODO --> | `websocket_listener.js` (to create) |
| FR-16 | Control Tower: sessions, progress bar, rate, ETA | Must | Monitoring | **Partial** — no real-time bus, no ETA | <!-- TODO --> | `control_tower.*` |
| FR-17 | Pause, resume or cancel a load | Should | Monitoring | Pending | <!-- TODO --> | — |
| FR-18 | Isolate errors per record inside a chunk | Must | Robustness | Complete (US-22), with the defects in 9.4 | <!-- TODO --> | `models/import_job.py` |
| FR-19 | Automatic retry of transient failures | Should | Robustness | Not evidenced | <!-- TODO --> | — |
| FR-20 | Downloadable report of failed rows with reason | Must | Robustness | **Partial** — no download | <!-- TODO --> | <!-- TODO --> |
| FR-21 / FR-22 | Save and auto-apply mapping templates | Should | Templates | Complete (US-25, US-26) + AI template flow | <!-- TODO --> | `models/import_template.py` |
| FR-23 | Traceability log per session | Must | Audit | Basic (US-27) | <!-- TODO --> | `import.session` |
| FR-24 | Configure LLM provider, API key, chunk size | Must | Configuration | Complete; API key in plain text | <!-- TODO --> | `models/res_config_settings.py` |
| FR-25 | Security groups and access rules | Must | Security | **Partial** — base groups, custom group unused by rules (CH-09) | <!-- TODO --> | `security/` |
| FR-26 | Dry run without writing to the database | Could | Human-in-the-loop | Not evidenced | <!-- TODO --> | — |

## 2.3 Domain Model Implemented at the End of Sprint 3

| Entity planned in Sprint 0 | Implemented | Notes |
|---|---|---|
| `import.session` | Yes | Includes chunking, duplicate policy and AI template actions. Session counters are updated from Python (finding 2 in [9.4](#94-technical-debt-and-hypothetical-sprint-4)). |
| `import.column.mapping` | Yes | Stores source, confidence, `is_ignored`, `is_conflict`, `sample_values`. <!-- TODO: confirm `llm_reasoning` --> |
| `mapping.registry` | Yes | 23 seeded synonyms (ES/EN). |
| `import.job` | Yes (Sprint 2) | One record per chunk (`models/import_job.py`); runs synchronously unless the queue is restored. |
| `import.row.error` | <!-- TODO: confirm --> | Errors store the full row in `raw_data` (finding 6: personal data in the errors table). |
| `import.template` | Yes (Sprint 2) | `models/import_template.py`; the domain of `target_field_id` is fixed to `res.partner` (finding 10). |

## 2.4 Non-functional Requirements Verified in Sprint 3

| ID | Requirement | Verification | Result | Evidence |
|---|---|---|---|---|
| NFR-01 | ≥ 5,000 records/min per worker | Load test with a 100,000-row dataset | <!-- TODO --> | <!-- TODO --> |
| NFR-02 | No UI operation blocks the HTTP thread > 2 s | DevTools over the 5 main actions | <!-- TODO --> | <!-- TODO --> |
| NFR-03 | Horizontal scaling by adding workers | Run with 2 and 4 workers and compare total time | <!-- TODO --> | <!-- TODO --> |
| NFR-04 | LLM outage does not block the import | Disable the LLM API and run the pre-mapping | <!-- TODO --> | <!-- TODO --> |
| NFR-05 | One invalid row does not roll back its chunk | Chunk with 3 invalid rows out of 5,000 → 4,997 persist | <!-- TODO --> | <!-- TODO --> |
| NFR-11 | Guided import < 10 min for a non-technical analyst | Usability test, success rate ≥ 80 % | <!-- TODO --> | [Section 5](#5-usability-test-results) |
| NFR-12 | Source and confidence always visible | Visual inspection | <!-- TODO --> | <!-- TODO --> |
| NFR-15 | `ruff` / `pylint-odoo` clean, ≥ 70 % coverage in services | CI report | <!-- TODO --> | [Section 8.7](#87-quality-gates) |
| NFR-16 | Installs as a standard addon on a clean database | Install on a fresh DB | <!-- TODO --> | [Section 7](#7-application-deployment) |
| NFR-07 | No personal data sent to the LLM without anonymization | Review of the payload logged by the module | <!-- TODO --> — **not met in the Sprint 2 code** (header names and up to 5 sample values are sent unmasked) | <!-- TODO --> |
| NFR-08 | Credentials never in code; stored securely | Code and settings review | <!-- TODO --> — **not met in the Sprint 2 code** (key in plain text in `ir.config_parameter`; Gemini call puts it in the URL) | <!-- TODO --> |
| NFR-19 | Law 1581 of 2012: minimization and traceability | Review of the processing policy | <!-- TODO --> — `raw_data` stores full rows in the error table | <!-- TODO --> |

---

# 3. Business Case — Final Version

> Sections 1–3 were delivered in [Sprint 1](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/Sprint-1#3-business-case--version-1). They are summarized here, with the items that were left open now completed. Sections 4–6 are new in this delivery.

## 3.1 Business Description

We are building a **native Odoo module** for companies that implement or migrate to Odoo, and for the consultancies that support them. It is an extension installed **inside** the ERP that removes one expensive step of every implementation project: the manual homologation of data coming from external CSV/Excel files into Odoo's data model.

**Mission:** eliminate the manual, repetitive work of data homologation in Odoo implementations, so that analysts with no technical background can load external information reliably and transparently without leaving the ERP.

**Vision:** that this module becomes the normal way to load data into Odoo.

**Business model (proposal, completes the draft from Sprint 1)**

| Item | Definition |
|---|---|
| Type of business | Software product — Odoo addon (module) |
| Distribution channel | Direct sale to Odoo implementation partners and to companies migrating to Odoo; listing in the Odoo Apps store <!-- TODO: confirm with PO --> |
| Revenue model | Annual license per Odoo database (see [3.4](#34-finance)) with optional paid onboarding. <!-- TODO: confirm price with PO --> |
| Main cost drivers | LLM token consumption, maintenance across Odoo versions, support, hosting of demo environments |
| Key partners | Odoo S.A., Odoo implementation partners, LLM provider |

## 3.2 Market Analysis

The research combined sessions with the Product Owner (Jesús Alberto Pérez de la Hoz, Odoo), the experience of practitioners who run Odoo migrations, and a benchmark of Flatfile, OneSchema, Talend/Alteryx and Odoo's native importer. The full competitive table is in [Sprint 0 §2.2](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/Sprint-0) and [Sprint 1 §3.2](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/Sprint-1).

| Segment | What they need | Priority |
|---|---|---|
| **S1.** Companies migrating to Odoo for the first time | Load their historical customer base in one go, accurately and quickly. | High |
| **S2.** Consultancies implementing Odoo for others | Repeat the same process for many clients without starting from scratch. | High |
| **S3.** Companies already running Odoo | Process occasional external files without calling a developer. | High |

**Primary customer:** the data analyst / administrative assistant who homologates data by hand today. **Secondary:** Odoo consultants and system administrators.

**Figures that back the problem** (required for the presentation — each needs a reliable source and a consultation date)

| # | Figure | Value | Source | Consulted on |
|---|---|---|---|---|
| 1 | Manual homologation time per file today | 2–5 h | PO interview / Sprint 0 elicitation | <!-- TODO --> |
| 2 | Odoo users worldwide | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| 3 | Odoo partners in Colombia / LATAM | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| 4 | Share of an ERP project spent on data migration | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| 5 | Annual cost of poor data quality | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| 6 | Record rejection rate of the native importer on the 3 PO files | <!-- TODO: measure --> | Test with PO files | <!-- TODO --> |

## 3.3 Product or Service

**Odoo Multi-Format Data Importer** is a native Odoo 19 module that replaces the manual homologation process with a cascading mapping engine (deterministic hash → fuzzy/Levenshtein → LLM agent), a human-in-the-loop validation screen, vectorized cleansing, and asynchronous chunked processing monitored in real time through the Control Tower.

| User | What the product removes |
|---|---|
| **Data analyst / Administrative assistant** | Renaming columns by hand on every load. |
| **Odoo implementation consultant** | Starting from scratch on every client (reusable templates — Sprint 4). |
| **Odoo administrator / IT** | Blind spots: visibility over configuration, permissions, queues and cost. |
| **Commercial manager / Data owner** | The doubt about whether the customer base is clean and duplicate-free. |

**Key benefits:** hours reduced to minutes per file · no additional subscription · never a black box (source and confidence always visible) · reusable mapping templates across customers, including templates generated with AI · one invalid row does not lose the whole load · fewer import errors · the user never leaves Odoo.

**Privacy message — to be consistent with the code:** the value proposition says customer data stays in the customer's Odoo except for a controlled, anonymized sample sent to the AI (agreement A5). The Sprint 2 code review found that the sample is **not** anonymized yet, so either the masking is implemented in Sprint 3 (CH-15) or this message must be changed before presenting it. <!-- TODO: record the final decision -->

## 3.4 Finance

> All amounts are in Colombian pesos (COP). They are **estimates** built on the stated assumptions; replace them with real figures where the team has them.

### 3.4.1 Pre-operation Budget (cost of developing the product)

**Assumptions:** 14 weeks of development (Sprints 0–3) · 6 team members · 8 h/week each = 112 h per person · valued at COP 25,000/h (junior developer rate) · laptops are owned by the students and valued as depreciation · education licenses are free.

| Rubric | Item | Unit | Unit cost (COP) | Quantity | Subtotal (COP) |
|---|---|---|---|---|---|
| **PERSONNEL** | Backend developer | hour | 25,000 | 112 | 2,800,000 |
| | Frontend developer | hour | 25,000 | 112 | 2,800,000 |
| | UX/UI designer | hour | 25,000 | 112 | 2,800,000 |
| | QA / testing engineer | hour | 25,000 | 112 | 2,800,000 |
| | Architect | hour | 25,000 | 112 | 2,800,000 |
| | Scrum Master | hour | 25,000 | 112 | 2,800,000 |
| **EQUIPMENT** | Laptops (depreciation, 6 units × 4 months) | unit-month | 150,000 | 24 | 3,600,000 |
| **LICENSES** | Odoo Community, PostgreSQL, OWL, Figma (education), GitHub (education), Teams (university) | — | 0 | — | 0 |
| | LLM API credits for development and testing | month | 200,000 | 4 | 800,000 |
| **DIGITAL ASSETS** | Cloud VM for the public deployment (4 vCPU / 8 GB) | month | 150,000 | 4 | 600,000 |
| | Domain name | year | 60,000 | 1 | 60,000 |
| **TRANSPORT** | Local trips for usability sessions and demos | trip | 12,000 | 12 | 144,000 |
| **INTELLECTUAL PROPERTY** | Software copyright registration and legal advice | service | 300,000 | 1 | 300,000 |
| **ADVERTISING** | Demo video and launch material | package | 400,000 | 1 | 400,000 |
| **TOTAL** | | | | | **22,704,000** |

### 3.4.2 Operation Budget

**Fixed costs (monthly)**

| Rubric | Monthly value (COP) |
|---|---|
| Cloud hosting (demo / reference environment) | 150,000 |
| Backups and monitoring | 50,000 |
| Maintenance across Odoo versions (20 h × 25,000) | 500,000 |
| Customer support (10 h × 20,000) | 200,000 |
| Domain (60,000 / 12) | 5,000 |
| **Total fixed** | **905,000** |

**Variable costs**

| Rubric | Value per unit (COP) | Assumption |
|---|---|---|
| LLM consumption per import session | 500 | ≤ 10 unresolved columns × ~1,500 tokens; to be replaced with the real per-session cost logged by the module (NFR-17) |
| Onboarding support per new customer | 40,000 | 2 h × 20,000 |

### 3.4.3 Revenue and Break-even (proposal)

| Item | Value |
|---|---|
| Proposed price | COP 1,200,000 per Odoo database per year <!-- TODO: validate with PO --> |
| Variable cost per license-year | COP 65,000 (50 sessions × 500 + onboarding 40,000) |
| Contribution margin per license | COP 1,135,000 |
| Annual fixed costs | COP 10,860,000 (905,000 × 12) |
| **Operating break-even** | **10 licenses per year** (10,860,000 / 1,135,000 = 9.6) |
| Break-even including the full pre-operation budget (year 1) | 30 licenses (33,564,000 / 1,135,000 = 29.6) |

**Benefit for the customer:** at 20,000 COP/h for an analyst and a saving of about 3 h per file (from the 2–5 h measured today to under 30 min), one file saves ≈ COP 60,000. A customer loading 4 files per month saves ≈ COP 240,000 per month and recovers the license in about 5 months.

## 3.5 Risks

### 3.5.1 Risk Inventory

| Code | Risk | Description |
|---|---|---|
| R1 | LLM provider outage or rate limit | The external API fails or throttles during pre-mapping; in the AI template flow an LLM failure leaves the session stuck in `analyzing` (finding 14). |
| R2 | Personal data exposure to the LLM | Header names and up to 5 sample values per column are sent to the provider without masking, which breaks agreement A5, NFR-07 and Law 1581 of 2012. |
| R3 | Wrong mapping written to production | A mapping error corrupts customer data after confirmation; re-running a chunk already `done` can insert duplicates with the `create` policy (finding 15). |
| R4 | Synchronous processing / queue failure | `queue_job` was removed, so each chunk runs inside the user's request; large files (up to 50 MB) can time out; sessions can be marked `done` while chunks are in `error`. |
| R5 | Performance below target | A 100,000-row load exceeds the 20-minute target (NFR-01); each chunk re-reads the whole file (finding 4). |
| R6 | Team capacity / schedule slip | A member is unavailable near the deadline; one absence from the presentation means 0.0 for the sprint. |
| R7 | Dependency incompatibility with Odoo 19 | `queue_job` or Python libraries lag behind the Odoo version. |
| R8 | Deployment downtime | The cloud VM or the Odoo process goes down during the demo. |
| R9 | Low adoption / poor usability | Analysts cannot complete the guided flow in the target time (NFR-11). |
| R10 | Secret leakage | The LLM API key is stored in plain text in `ir.config_parameter` and, for Gemini, sent in the URL (logs). |
| R11 | Incomplete evidence and documentation | Missing ceremony evidence, unclosed sprints, an out-of-date backlog or a README without content reduce the grade. |
| R12 | No review, no CI, minimal tests | 0 pull requests, no GitHub Actions, 4 automated tests: breaks the Definition of Done; tests are worth a large share of the Sprint 2 grade. |

### 3.5.2 Probability and Impact Matrix

| Probability \ Impact | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|---|---|---|---|---|---|
| **Seguro** | Riesgo Bajo | Riesgo Moderado | Riesgo Alto | Riesgo Extremo | Riesgo Extremo |
| **Muy Probable** | Riesgo Mínimo | Riesgo Bajo | **R4, R5, R11, R12** — Riesgo Moderado | **R6** — Riesgo Moderado | Riesgo Extremo |
| **Posible** | Riesgo Mínimo | **R1, R8** — Riesgo Bajo | **R7** — Riesgo Moderado | **R3, R10** — Riesgo Moderado | **R2** — Riesgo Alto |
| **Poco Probable** | Riesgo Mínimo | Riesgo Bajo | **R9** — Riesgo Bajo | Riesgo Moderado | Riesgo Alto |
| **Raro** | Riesgo Mínimo | Riesgo Mínimo | Riesgo Bajo | Riesgo Moderado | Riesgo Alto |

| Code | Probability | Impact | Level |
|---|---|---|---|
| R1 | Posible | Marginal | Bajo |
| R2 | Posible | Catastrófico | **Alto** |
| R3 | Posible | Crítico | Moderado |
| R4 | Muy Probable | Moderado | Moderado |
| R5 | Muy Probable | Moderado | Moderado |
| R6 | Muy Probable | Crítico | Moderado |
| R7 | Posible | Moderado | Moderado |
| R8 | Posible | Marginal | Bajo |
| R9 | Poco Probable | Moderado | Bajo |
| R10 | Posible | Crítico | Moderado |
| R11 | Muy Probable | Moderado | Moderado |
| R12 | Muy Probable | Moderado | Moderado |

### 3.5.3 RACI Matrix

*R = Responsible · A = Accountable · C = Consulted · I = Informed*

| Risk-management activity | Product Owner | Scrum Master | Architect | Backend Dev | Frontend Dev | UX/UI | QA |
|---|---|---|---|---|---|---|---|
| 1. Identify risks | C | A | R | R | R | R | R |
| 2. Assess probability and impact | C | A | R | C | C | C | R |
| 3. Define mitigation strategies | C | A | R | R | R | C | R |
| 4. Implement technical mitigations (retries, degradation, savepoints) | I | I | A | R | C | I | C |
| 5. Verify mitigations with tests | I | C | C | C | C | I | A/R |
| 6. Deployment and backup of the application | I | C | A | R | I | I | C |
| 7. Privacy and secret management | C | C | A | R | I | I | R |
| 8. Usability risk follow-up | C | C | I | I | C | A/R | R |
| 9. Evidence and documentation control | I | A/R | C | C | C | C | C |
| 10. Monitor risks every sprint and report to the PO | A | R | C | I | I | I | C |

### 3.5.4 Mitigation Strategies

| Code | Strategy | Owner | Status |
|---|---|---|---|
| R1 | Timeout + retry + degradation to unresolved columns (NFR-04); error handling around the LLM call in the AI template flow so the session never stays in `analyzing`; provider behind a Strategy interface. Verified by a chaos test with the API disabled. | Adyuer Ojeda | <!-- TODO --> |
| R2 | Mask or anonymize the sample values before the call, bound the sample, explicit consent setting, log the payload for audit (NFR-07), documented data flow under Law 1581; stop storing the full row in `raw_data` (finding 6). | Victor Infante | <!-- TODO --> |
| R3 | Mandatory human confirmation (agreement A4); confirmation screen with records to create/update; per-record savepoints; guard so a chunk already `done` cannot run again (finding 15); dry run planned. | Victor Infante | <!-- TODO --> |
| R4 | Decide CH-14: restore `queue_job` with documented installation, or a cron-based queue; fix findings 1–3 and 7 (state transitions, atomic counters); retries with backoff (NFR-06). | Adyuer Ojeda | <!-- TODO --> |
| R5 | Re-read the file once per session (finding 4), vectorized `pandas` cleansing, `create_multi` batch writes, indexes on `vat` and `email`; load test with 2 and 4 workers; decide chunk size (CH-16). | Adyuer Ojeda | <!-- TODO --> |
| R6 | Pair assignments (owner + support per story), weekly capacity check, scope tiers agreed with the PO, rehearsed presentation with every member speaking. | Samuel Echeverri | <!-- TODO --> |
| R7 | Pin dependency versions in `requirements.txt` (`requests` was added in Sprint 2); install test on a clean database in CI; fallback to a cron queue if `queue_job` has no stable 19.0 release. | Victor Infante | <!-- TODO --> |
| R8 | Documented redeploy runbook, daily database backup, health check, a recorded demo as a fallback. | Adyuer Ojeda | <!-- TODO --> |
| R9 | Usability tests with real users in [section 5](#5-usability-test-results); simple fixes applied before delivery, complex ones planned as Sprint 4 stories. | Tomás Gañán | <!-- TODO --> |
| R10 | Protect the API key field (password-type field, admin-only access), send it in a header and never in the URL, GitHub secret scanning, `.gitignore` for env files. | Samuel Echeverri | <!-- TODO --> |
| R11 | Evidence checklist reviewed in each weekly; sprints closed in the tool; backlog updated to match the code; wiki review before every presentation; fix the README title and content. | Samuel Echeverri | <!-- TODO --> |
| R12 | Feature branches + reviewed PRs, branch protection on `main`, `ruff` + GitHub Actions running the tests, at least two tests per functionality (Sprint 2 table 6.2). | Samuel Echeverri · Samuel Serpa | <!-- TODO --> |

## 3.6 Project Viability

### Technical viability

The architecture reuses components that already exist in the Odoo ecosystem — ORM, `res.partner`, security groups, `bus.bus` WebSockets and the OCA `queue_job` engine — instead of building new infrastructure. The mapping engine is implemented as independent services (`services/`) that can be tested without the ORM, and the Sprint 1 delivery already demonstrated the first two cascade levels working end to end. As of the Sprint 2 code review, `queue_job` was removed from the manifest and chunks run synchronously inside the user's request, so restoring asynchronous processing (CH-14) is the main pending technical decision (R4, R7). The other uncertainty is the throughput target of 5,000 records per minute per worker (R5), which is verified in [section 2.4](#24-non-functional-requirements-verified-in-sprint-3). <!-- TODO: add the measured result -->

### Operational viability

The module runs inside the customer's own Odoo and needs only a PostgreSQL 15+ database, at least one Odoo worker for the job runner, and outbound HTTPS to the LLM provider (optional: without it the system degrades to deterministic and fuzzy mapping). The target user is already an Odoo user, so the adoption barrier is low; this is checked with the usability tests in [section 5](#5-usability-test-results). The runbook in [section 7](#7-application-deployment) documents installation and recovery.

### Economic viability

With the assumptions in [3.4](#34-finance), operation breaks even with 10 licenses per year and the customer recovers the license price in about 5 months of use. The weakest point is that these figures are estimates: the price, the real LLM cost per session and the willingness to pay still have to be validated with the PO and with real implementation partners.

### Conclusion

<!-- TODO: confirm after the final tests. Draft conclusion below. -->
The project is **technically and operationally viable** for the scope defined with the Product Owner (`res.partner`, Excel/CSV, Odoo 19). The cost-benefit analysis is **positive under the stated assumptions**: a low operating cost, a short payback for the customer and a differentiator no competitor combines — native residency in Odoo, a cascading mapping engine with visible explanation, mandatory human validation, and asynchronous processing with real-time monitoring. Viability is conditional on three points to validate before commercialization: stable `queue_job` support for Odoo 19, the measured throughput and cost per session, and PO confirmation of the pricing model.

---

# 4. Closing Report

## 4.1 Executive Summary of Final Functionality

> "Sprint 2" column = code status in `main` according to the Sprint 2 review; update the "Final" column after the Sprint 3 validation.

| Capability | Sprint 2 (code review) | Final | Stories |
|---|---|---|---|
| Upload of XLSX/XLS/CSV with size and extension validation | Complete | <!-- TODO --> | US-01 |
| Detection of encoding, delimiter and header row | Partial (header fixed at row 0) | <!-- TODO --> | US-02 |
| Preview of the first rows | Complete (read-only widget) | <!-- TODO --> | US-03 |
| Cascading mapping: hash → fuzzy → LLM (multi-provider) | Complete; LLM payload not anonymized | <!-- TODO --> | US-04 – US-07 |
| Human-in-the-loop screen (source, confidence, edit, ignore, side by side) | Complete | <!-- TODO --> | US-08 – US-11 |
| Cleansing, duplicate detection and duplicate policy | Complete | <!-- TODO --> | US-13 – US-16 |
| Mapping templates (manual and AI-generated) | Complete | <!-- TODO --> | US-25, US-26 |
| Chunking and background processing | Partial (synchronous) | <!-- TODO --> | US-17, US-18 |
| Control Tower with real-time progress, rate and ETA | Partial (no bus, no ETA) | <!-- TODO --> | US-19, US-20 |
| Error isolation and failed rows report | Isolation complete; no download | <!-- TODO --> | US-22, US-23 |
| Security groups and record rules | Partial (base groups) | <!-- TODO --> | US-28 |

**Not delivered / moved to a hypothetical Sprint 4:** <!-- TODO: US-12 (dry run), US-21 (pause/cancel), US-24 (retries) and any item from section 9.4 -->

## 4.2 Test and Quality Evidence

| Type of test | Summary | Link |
|---|---|---|
| Manual functional tests | <!-- TODO: N cases designed, N executed, N passed, N failed, N bugs --> | [Section 8.4](#84-execution-summary) |
| Automated tests | <!-- TODO: N tests, coverage in the service layer --> | [Section 8.6](#86-automated-tests) |
| Usability tests | <!-- TODO: N users, success rate, average time, SUS score --> | [Section 5](#5-usability-test-results) |
| Static analysis and CI | <!-- TODO: ruff / pylint-odoo / pipeline status --> | [Section 8.7](#87-quality-gates) |
| Load / performance tests | <!-- TODO: records/min per worker, total time for 100,000 rows --> | [Section 2.4](#24-non-functional-requirements-verified-in-sprint-3) |

## 4.3 Final Risk Report

| Code | Risk | Initial level | Current state | Residual level | Tolerated? |
|---|---|---|---|---|---|
| R1 | LLM provider outage | Bajo | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| R2 | Personal data exposure to the LLM | Alto | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| R3 | Wrong mapping written to production | Moderado | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| R4 | Queue infrastructure failure | Moderado | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| R5 | Performance below target | Moderado | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| R6 | Team capacity / schedule slip | Moderado | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| R7 | Dependency incompatibility with Odoo 19 | Moderado | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| R8 | Deployment downtime | Bajo | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| R9 | Low adoption / poor usability | Bajo | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| R10 | Secret leakage | Moderado | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| R11 | Incomplete evidence | Moderado | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| R12 | No review, no CI, minimal tests | Moderado | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |

## 4.4 Metrics

| Metric | Value |
|---|---|
| Total story points delivered per sprint | Sprint 1: 21 · Sprint 2: <!-- TODO --> · Sprint 3: <!-- TODO --> |
| Average velocity | <!-- TODO --> |
| Stories delivered / total | <!-- TODO --> / 28 |
| Bugs found / fixed | <!-- TODO --> / <!-- TODO --> |
| Test coverage (service layer) | <!-- TODO --> % (target ≥ 70 %) |
| Pull requests merged with review | <!-- TODO --> |
| Records processed per minute per worker | <!-- TODO --> (target ≥ 5,000) |
| Time to import a 20,000-row file, end to end | <!-- TODO --> |
| Usability: success rate / average task time / SUS | <!-- TODO --> / <!-- TODO --> / <!-- TODO --> |

## 4.5 Recommendations

| # | Recommendation | Why |
|---|---|---|
| 1 | Complete Sprint 4 scope: duplicate policy, pause/cancel, automatic retries, templates, audit history, dry run. | These items are what make the product pay off for consultants (second load onward). |
| 2 | Validate the pricing model and the LLM cost per session with the PO and 2–3 Odoo partners. | The economic viability rests on estimates. |
| 3 | Extend the synonym dictionary and the mapping to other Odoo models once the `res.partner` flow is stable. | The architecture is prepared through `mapping.registry`. |
| 4 | Add learning from user corrections to improve future proposals. | Out of the MVP scope; requires the history that the module now generates. |
| 5 | Keep CI, branch protection and PR review mandatory. | Quality gates were the main process gap identified in the Sprint 1 retrospective. |

---

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>5. Usability Test Results</h1>
<p><strong>Owner:</strong> Tomás Gañán (UX/UI) · <strong>Facilitator (moderator):</strong> Tomás Gañán · <strong>Observer:</strong> Samuel Serpa
<strong>Protocol reference (Sprint 2):</strong> <a href="https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/Sprint-2">Sprint 2 wiki, section 7 — Usability testing protocol</a></p>
<blockquote>
<p><strong>Scope of this round:</strong> 3 users (systems engineering students, none had used Odoo before), moderated sessions held on 2026-11-05 covering the <strong>first part of the flow</strong> (enter the module → create a session → upload the file → analyze the file). The preview, mapping correction, load confirmation, progress and failed-rows tasks (T2–T8 of the protocol) were <strong>not executed</strong> in this round; see 5.1 and 5.9.</p>
</blockquote>
<h2>5.1 Protocol Applied</h2>
<p>The protocol was drafted in Sprint 2 (<a href="https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/Sprint-2">Sprint 2 wiki, section 7</a>) and was executed in Sprint 3 with the scope described below.</p>

Item | Definition
-- | --
Objective | Check whether an analyst can complete a guided import and understand the origin and confidence of each mapping without help (NFR-11, NFR-12).
Evaluated in this round | Entering the module, creating a session, uploading the file and analyzing it (the first four steps of the flow), plus the participants' overall impression of the module. One participant also commented on the mapped-columns table.
Not evaluated in this round | Preview check, correcting or ignoring a column, load confirmation, progress and ETA, failed-rows report (T2–T8), performance and LLM configuration.
Environment | Application deployed at its public URL (section 7). Each participant uploaded the same file, prueba_res_partner_odoo.csv (22 fictitious contacts with res.partner columns). The AI analysis was not enabled in the environment.
Method | Moderated, one participant at a time. The moderator gave context about the module and the order of the steps, then observed while the participant completed each task. The level of confusion was recorded while the task was being completed.
Procedure | (1) Context about the module and its flow · (2) the participant performs the four tasks with a file they upload · (3) the observer records the confusion, detours and errors on each task · (4) closing questions: confusion rating (1 = very clear, 5 = very confused) and open suggestions.
Task completion condition | Each task has a completion condition (see 5.3).
Materials | Observation notes (usability report, Spanish original), the file to upload. <!-- TODO: attach consent form and screen recordings if they exist -->
Data collected | Task completion, observed confusion and errors, rating of confusion (1–5) and open feedback. Not collected: time per task, SUS questionnaire.
Deviations from the protocol | (1) Only 4 of the 8 planned tasks were run, as T2–T8 depend on screens and features that were not yet part of this round (see the dependency warning below). (2) A 1–5 confusion scale was used instead of the 10-item SUS. (3) Times per task were not recorded; the moderator estimated each participant's total time at 5–10 minutes for the four tasks, so NFR-11 (< 10 min for the full flow) cannot be verified from this round. (4) The profile questionnaire is not documented in the notes. (5) The participants were systems engineering students with medium Excel experience, not data analysts or administrative assistants as the protocol planned, so the results show first-contact usability of the flow, not that of the target user. (6) The post-test questions about trust in the mapping and about replacing the native importer were not asked. (7) The AI analysis was not enabled during the sessions.

</body></html><!--EndFragment-->
</body>
</html># 5. Usability Test Results

**Owner:** Tomás Gañán (UX/UI) · **Facilitator (moderator):** Tomás Gañán · **Observer:** Samuel Serpa
**Protocol reference (Sprint 2):** [[Sprint 2 wiki, section 7 — Usability testing protocol](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/Sprint-2)](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/Sprint-2)

> **Scope of this round:** 3 users (systems engineering students, none had used Odoo before), moderated sessions held on 2026-11-05 covering the **first part of the flow** (enter the module → create a session → upload the file → analyze the file). The preview, mapping correction, load confirmation, progress and failed-rows tasks (T2–T8 of the protocol) were **not executed** in this round; see 5.1 and 5.9.

## 5.1 Protocol Applied

The protocol was drafted in Sprint 2 ([[Sprint 2 wiki, section 7](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/Sprint-2)](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/Sprint-2)) and was executed in Sprint 3 with the scope described below.

| Item | Definition |
|---|---|
| Objective | Check whether an analyst can complete a guided import and understand the origin and confidence of each mapping without help (NFR-11, NFR-12). |
| Evaluated in this round | Entering the module, creating a session, uploading the file and analyzing it (the first four steps of the flow), plus the participants' overall impression of the module. One participant also commented on the mapped-columns table. |
| Not evaluated in this round | Preview check, correcting or ignoring a column, load confirmation, progress and ETA, failed-rows report (T2–T8), performance and LLM configuration. |
| Environment | Application deployed at its public URL ([[section 7](https://claude.ai/chat/6855364d-1f40-48b9-9a77-543a69ef9cb9#7-application-deployment)](#7-application-deployment)). Each participant uploaded the same file, `prueba_res_partner_odoo.csv` (22 fictitious contacts with `res.partner` columns). The AI analysis was **not enabled** in the environment. |
| Method | Moderated, one participant at a time. The moderator gave context about the module and the order of the steps, then observed while the participant completed each task. The level of confusion was recorded while the task was being completed. |
| Procedure | (1) Context about the module and its flow · (2) the participant performs the four tasks with a file they upload · (3) the observer records the confusion, detours and errors on each task · (4) closing questions: confusion rating (1 = very clear, 5 = very confused) and open suggestions. |
| Task completion condition | Each task has a completion condition (see 5.3). |
| Materials | Observation notes (usability report, Spanish original), the file to upload. <!-- TODO: attach consent form and screen recordings if they exist --> |
| Data collected | Task completion, observed confusion and errors, rating of confusion (1–5) and open feedback. **Not collected:** time per task, SUS questionnaire. |
| Deviations from the protocol | (1) Only 4 of the 8 planned tasks were run, as T2–T8 depend on screens and features that were not yet part of this round (see the dependency warning below). (2) A 1–5 *confusion* scale was used instead of the 10-item SUS. (3) Times per task were not recorded; the moderator estimated each participant's total time at 5–10 minutes for the four tasks, so NFR-11 (< 10 min for the full flow) cannot be verified from this round. (4) The profile questionnaire is not documented in the notes. (5) The participants were systems engineering students with medium Excel experience, not data analysts or administrative assistants as the protocol planned, so the results show first-contact usability of the flow, not that of the target user. (6) The post-test questions about trust in the mapping and about replacing the native importer were not asked. (7) The AI analysis was not enabled during the sessions. |

> **Dependency warning (from the Sprint 2 review):** T7 (progress and ETA) and T8 (failed rows) depend on features that were partial or missing at the end of Sprint 2 (no Odoo Bus, no ETA, no failed-rows download). They were not run and are excluded from the success rate.

## 5.2 Participants

> Three participants completed the round. P4 (consultant / administrator) was not run.

| ID | Profile (user type) | Odoo experience | Excel level | Date | Evidence |
|---|---|---|---|---|---|
| P1 | Systems engineering student | None | Medium | 2026-11-05 | Observer notes (usability report) · <!-- TODO: recording and consent, to be attached --> |
| P2 | Systems engineering student | None | Medium | 2026-11-05 | Observer notes (usability report) · <!-- TODO: to be attached --> |
| P3 | Systems engineering student | None | Medium | 2026-11-05 | Observer notes (usability report) · <!-- TODO: to be attached --> |
| P4 (optional) | Not run | — | — | — | — |

## 5.3 Tasks

**Tasks executed in this round** (each with its completion condition):

| Task | Description | Completion condition | Protocol task |
|---|---|---|---|
| A1 | Enter the module | Click on "importador inteligente" | Start of T1 |
| A2 | Create a session | Click on "New" | Start of T1 |
| A3 | Upload the file | Select the file and click the "subir archivo" button | T1 |
| A4 | Analyze the file | Click the "analizar local (cache)" button | Before T2 / T3 |

**Tasks of the protocol not executed in this round:**

| Task | Description | Hypothesis | Status |
|---|---|---|---|
| T2 | Verify the file is the right one (preview) | H1 | Not executed |
| T3 | Identify the low-confidence columns | H2, H3 | Not executed (P1 only commented on the mapped table) |
| T4 | Fix a wrongly mapped column (e.g., *City*) | H4 | Not executed |
| T5 | Exclude a column (e.g., *Internal notes*) | H4 | Not executed |
| T6 | Confirm the load and read how many records are created vs. existing | H5 | Not executed |
| T7 | Monitor progress and ETA | H6 | Not testable (see warning in 5.1) |
| T8 | Find and understand the failed rows | PI4 | Not testable (see warning in 5.1) |
| **Total** | Complete flow T1–T8 | H7 | Not measured |

**Hypotheses**

| ID | Hypothesis | Evaluated in this round? |
|---|---|---|
| H1 | The user recognizes their data in the preview and confirms it is the right file. | No |
| H2 | The user understands what the source badge (deterministic / fuzzy / AI / manual) means. | No |
| H3 | The user finds the doubtful columns in under 30 seconds using the confidence colors. | No |
| H4 | The user corrects or ignores a column without instructions. | No |
| H5 | The user understands the load confirmation (created vs. existing, irreversible action). | No |
| H6 | The user knows the load continues if they close the tab. | No |
| H7 | An analyst completes the full flow in under 10 minutes. | No (time not recorded, partial flow) |

**Research questions answered:** PI1 and PI3 were not answered. PI2 (are the interface texts interpreted as designed?) was partially answered: participants asked for more messages about what is happening and what to do next (see F4, F5).

## 5.4 Results per Participant

Cell format: *completed without moderator help (Y / H = with help / N) · time in seconds · errors*. Times were not recorded (n/r).

| Task | P1 | P2 | P3 | Success rate |
|---|---|---|---|---|
| A1 Enter the module | Y · n/r · 0 (module slow to respond) | Y · n/r · 0 (2–3 s to respond) | Y · n/r · 0 (loaded faster) | 3/3 |
| A2 Create a session | Y · n/r · 0 | Y · n/r · 0 | Y · n/r · 0 | 3/3 |
| A3 Upload the file | Y · n/r · 1 (could not find the upload button, left the flow to the extended models section, came back and found the file already uploaded) | Y · n/r · 0 (took a while to find the upload button) | Y · n/r · 0 (explored the whole view before finding it) | 3/3 completed; 1/3 without detour or delay |
| A4 Analyze the file | Y · n/r · 0 recorded (said the AI button placed before the local one causes doubt about which to press) | Y · n/r · 1 (clicked "analizar con IA", got an error, searched the view, then used the local option) | Y · n/r · 1 (chose the AI option for being more prominent, it failed, then used the local option) | 3/3 completed; 1/3 on the first attempt |
| Mapped table (comment only) | Liked the design of the mapped tables | — | — | — |
| **Total time (4 tasks, estimated by the moderator)** | ≈ 5–10 min | ≈ 5–10 min | ≈ 5–10 min | — |
| **Confusion rating (1 clear – 5 confused)** | Start 4 → end 2 | 4 | 3.5 | Average at the end: 3.2 |
| **Satisfaction (SUS)** | Not applied | Not applied | Not applied | — |

> Success is counted as completing the task without moderator help. The team confirmed that no help was given in any session.

## 5.5 Aggregated Metrics vs. Targets

| Metric | How it is measured | Target | Origin | Result | Met? |
|---|---|---|---|---|---|
| Success rate per task | Completed without facilitator help | ≥ 80 % | NFR-11 | A1–A4: 100 % (12 of 12 task attempts completed) on the 4 tasks run. First-attempt success: A3 33 %, A4 33 % | Completed: yes, on the 4 tasks run. Without detour or delay: no. T2–T8 not measured |
| Total flow time (T1–T8) | Stopwatch | < 10 min | NFR-11, TC-13 | Estimated 5–10 min per participant for the first 4 tasks only (not stopwatch-timed) | Not verifiable for the full T1–T8 flow |
| Time to locate low-confidence columns | Stopwatch in T3 | < 30 s | TC-07 | Not measured | Not verifiable |
| Understanding of the origin badge | Correct answer to the TC-04 question | 3 of 3 participants | Derived from TC-04 | Not evaluated | Not verifiable |
| Errors per task | Count of incorrect actions | <!-- TODO: define --> | — | 3 errors in total: A3 ×1 (left the flow), A4 ×2 (clicked AI first, which failed) | — |
| Satisfaction | Self-reported confusion, 1–5 (1 = very clear) | <!-- TODO: define; the team used this scale instead of SUS --> | Team proposal | Average 3.2 at the end of the session (P1: 2, P2: 4, P3: 3.5). P1 started at 4 | — |

## 5.6 Post-test Interview

| Question | Summary of answers |
|---|---|
| What was the most confusing step? | **Uploading and analyzing the file.** P1 and P2 could not find the upload button easily; P2 and P3 clicked the AI analysis first and it failed. |
| Did you trust the automatic mapping? Why? | Not asked directly. P1 liked how the mapped tables looked. |
| Was it clear where each suggestion came from? | Not asked directly. P1, P2 and P3 said the AI and local options doing the same function in the same place was confusing. |
| Would you use this instead of the native importer? | Not asked. |
| What would you change first? | **P1:** a tutorial or more messages about what is happening and what to do next; buttons (except "New") at the bottom right; AI option before the local one causes confusion. **P2:** move the buttons to a more accessible area; add small messages such as "cargando…" and "subiendo…"; the local button should not be gray, it should be purple, and the AI option should move to the next section. **P3:** explain why the steps and the confirmation at each one matter, or remove them if they are not needed; offer only the local option on the analyze step and the AI one on the next, so the same function is not given twice. |

## 5.7 Findings

Severity is the team's proposal and should be confirmed in the review.

| # | Finding | Severity | Participants affected | Evidence |
|---|---|---|---|---|
| F1 | **The main action buttons are hard to find.** The "subir archivo" button was not visible or took time to find. P1 left the flow and ended up in the extended models section. Participants asked for the buttons at the bottom right. | High | P1, P2, P3 | Observer notes; P1's detour |
| F2 | **The AI analysis is offered before and next to the local analysis, and it failed.** P2 and P3 clicked it first and got an error; P1 said the order creates doubt about which one to press. Two buttons for the same function confuse the user. The AI analysis was not enabled in the test environment, yet the button was still shown as a main, clickable option and returned an error: a feature that is not available should not be offered, and a failure should explain what to do. | High | P1, P2, P3 | Observer notes; errors in A4 |
| F3 | **The local analysis button is gray, so it does not look like the main action.** | Medium | P2 (P3 chose the AI button because it was more prominent) | Observer notes |
| F4 | **The module gives little feedback while it works.** It takes 2–3 s to respond when entering and there are no messages such as "cargando…", "subiendo…" or "analizando…" between actions. | Medium | P1, P2 | Observer notes |
| F5 | **Lack of guidance on the steps.** There is no tutorial, and it is not clear why each step and confirmation matters or what to do next. | Medium | P1, P3 | Observer notes |
| F6 | **The interface mixes Spanish and English.** | Low | Reported in the summary of changes | Observer summary |
| F7 | **What worked:** entering the module and creating a session were easy for all three participants; P1 liked the design of the mapped tables; P1's confusion dropped from 4 to 2 as the flow progressed. | Positive | P1, P2, P3 | Observer notes |

## 5.8 Decisions: Adjustments to the Interface

> Simple adjustments are applied before the final delivery. Complex ones become user stories for a hypothetical Sprint 4.

| Finding | Complexity | Decision | Story / PR | Status |
|---|---|---|---|---|
| F1 — Move the buttons to the empty space at the bottom right | Simple | Apply before the final delivery | <!-- TODO: PR link --> | Pending (no changes made yet) |
| F2 / F3 — Make the local analysis the primary action (purple, first), and move the AI analysis to the next section so the same function is not offered twice | Simple | Apply before the final delivery | <!-- TODO: PR link --> | Pending |
| F2 — Hide or disable the AI option when it is not configured, and show a clear message if it fails (no provider, timeout); also covers NFR-04 and R1 | Simple | Apply before the final delivery | <!-- TODO: PR link --> | Pending |
| F4 — Add status messages or an overlay during actions ("cargando archivo…", "subiendo…", "analizando…") | Simple | Apply before the final delivery | <!-- TODO: PR link --> | Pending |
| F5 — Explain in the module why each step and confirmation matter, or remove steps that are not needed; add a short guide or tutorial | Complex | Sprint 4 | <!-- TODO: US-29 --> | Planned |
| F6 — Use a single language across the whole application | Simple | Apply before the final delivery | <!-- TODO: PR link --> | Pending |
| Run T2–T8 of the protocol with the target user profile (after the changes above) | Complex | Next round of sessions | <!-- TODO: US-30 --> | Planned |

## 5.9 Conclusions

This round tested only the first four steps of the import flow with three users. **All of them completed the four tasks without help**, but with detours and mistakes: only one of three found the upload button without hesitation, and only one of three picked the right analysis option on the first attempt. The average confusion at the end was 3.2 out of 5 (1 = very clear), a neutral to confused rating. The moderator estimated 5–10 minutes per participant for these four tasks. NFR-11 (< 10 min for the full flow, ≥ 80 % success) **cannot be confirmed** because times were not stopwatch-timed and the later tasks were not run. A limitation: the three participants were systems engineering students with no Odoo experience, not data analysts, so the results show how a newcomer copes with the flow and should be repeated with the target profile. NFR-12 (source and confidence always visible) **was not evaluated** in this round.

The tests **changed** the design in three ways: the buttons move to the bottom right, the local analysis becomes the primary action and the AI one moves to the next section, and the module shows status messages while it works. They **confirmed** that creating a session is easy and that the mapped-tables design is liked. The first two adjustments address the problems that appeared in all three sessions, and are quick to apply.

Pending to close this section: no interface change has been applied yet, so the adjustments in 5.8 are still planned; and a second round that covers T2–T8 (preview, correcting and ignoring a column, load confirmation, progress and failed rows) once those features are final, with times per task, the SUS questionnaire and the post-test questions on trust.

---

### Suggested row for the change log (section 2.1, CH-17)

| # | Type | Affected item | Change | Reason / Source | Date | Approved by |
|---|---|---|---|---|---|---|
| CH-17 | Changed | Upload and analyze screens | Action buttons moved to the bottom right; local analysis becomes the primary (purple) action; AI analysis moved to the next step; status messages added during actions; single interface language. | Usability test findings F1–F4, F6 (section 5.7) | <!-- TODO --> | <!-- TODO --> |

# 6. User Manual

> **Format:** written manual in this wiki + video walkthrough (<!-- TODO: link -->). Features marked with † are not available yet (pause/resume/cancel, automatic retries, retry only failed rows); the real-time Control Tower, the ETA and the failed rows download depend on Sprint 3 work — keep their steps only if they were delivered.
> Screenshots: replace each placeholder with the real capture of the deployed application.

## 6.1 Who Is This Manual For

| User | What you can do | Go to |
|---|---|---|
| **Data analyst / Administrative assistant** | Upload a file, review the mapping, load the data, follow progress and fix failed rows. | [6.3](#63-analyst-step-by-step-import) |
| **Odoo implementation consultant** | Everything the analyst does, plus reusing validated mappings as templates. | [6.4](#64-consultant-reuse-a-mapping-template) |
| **Odoo administrator / IT** | Configure the LLM provider, thresholds, chunk size, groups; review sessions. | [6.5](#65-administrator-configuration-and-access) |
| **Commercial manager / Data owner** | Consult the result in Contacts and read the load quality report. | [6.6](#66-commercial-manager-consuming-the-result) |

**Before you start**

- You need an Odoo 19 user in the group *Smart Importer / User* (analysts) or *Smart Importer / Administrator* (administrators).
- Supported files: `.xlsx`, `.xls` and `.csv`, up to the maximum size configured by the administrator (default 50 MB).
- Nothing is written to your contacts until you press **Confirm & Import** (human-in-the-loop).

## 6.2 Reading the Screens: Badges and Colors

| Badge | Color | Meaning | What you should do |
|---|---|---|---|
| **Deterministic** | Green `#28A745` | The header matched exactly a known synonym (e.g., `NIT` → `vat`). Confidence 100 %. | Normally nothing. |
| **Fuzzy** | Yellow `#FFC107` | The header looked like a known one (typo, accent, capitalization). | Quickly check it. |
| **AI** | Purple `#9B59B6` | An AI model proposed the field from the column name and sample values. Hover to read its justification. | Review it carefully. |
| **Manual** | — | You changed the assignment. Confidence 100 %. | — |
| **Unresolved / Error** | Red `#DC3545` | No field was proposed, or two columns target the same field (conflict). | Choose a field or ignore the column. |

The confidence bar goes from red (low) to green (high). Use the summary panel (*M mapped · N ambiguous · X ignored*) to jump to the doubtful columns first.

## 6.3 Analyst: Step-by-step Import

### Step 1 — Open the module and start a new import

*Smart Importer → Sessions → New Import*. The list shows your previous sessions with state, date and row counts.

![Session list](TODO-screenshot-session-list.png)

### Step 2 — Upload the file

Drag and drop the file (or click to select it), keep the target model as **Contacts**, and optionally choose a template. Press **Analyze**.

- If the file has an unsupported extension, a message lists the supported ones and no session is created.
- If it exceeds the maximum size, the message states the limit.

![Upload screen](TODO-screenshot-upload.png)

### Step 3 — Check the preview

You see the detected headers, the first 10 rows, and the detected encoding and delimiter. If it is not the file you meant, press **Back**.

![Preview](TODO-screenshot-preview.png)

### Step 4 — Review the mapping

For each column you see the original name, three sample values, the proposed Odoo field, the source badge and the confidence bar.

1. **Change a field:** open the dropdown and choose another Odoo field. The badge changes to *Manual*.
2. **Ignore a column:** press the ignore button (e.g., *Internal Notes*). It appears crossed out and is not loaded.
3. **Resolve conflicts:** if two columns point to the same field, choose which one keeps it.
4. Compare the original data with the transformed data side by side before accepting.

![Mapping review](TODO-screenshot-mapping.png)

### Step 5 — Review cleansing and duplicates

The validation panel summarizes what will be normalized (emails, phones, documents, country, capitalization) and the duplicates detected inside the file and against existing contacts in Odoo. Review the detailed errors, if any.

![Validation panel](TODO-screenshot-validation.png)

### Step 6 — Confirm the load

The confirmation screen shows the mapping summary, how many records will be **created** and **updated**, and the duplicates found. Loading is an irreversible action: read the warning and press **Start Import**.

![Confirmation](TODO-screenshot-confirmation.png)

### Step 7 — Follow progress in the Control Tower

After confirming, you recover control of Odoo immediately. Open *Smart Importer → Control Tower* to see your session with a progress bar, the percentage, processed / total rows, rows per second and the estimated time of arrival (ETA). The page updates by itself; **you can close the tab and the load continues**. Sections: *Active*, *Queued* and *Completed*. The chunk list shows each block as queued, processing, OK or error. Pause, resume and cancel buttons †.

![Control Tower](TODO-screenshot-control-tower.png)

### Step 8 — Read the results and fix failed rows

When the session ends, the results screen shows created, updated, skipped and failed records. Valid rows are always saved, even if others failed. For failed rows you see the row number, the original data and the reason.

1. Press **Download XLSX Report**.
2. Fix the rows in the file.
3. Upload the corrected file as a new import (or use **Retry Only Failed** †).

![Results and error report](TODO-screenshot-results.png)

## 6.4 Consultant: Reuse a Mapping Template

1. After validating a mapping, press **Save as template** and give it a name (e.g., "Distributor X — monthly file").
2. On the next load from the same source, the system recognizes the header structure and applies the template automatically; the mapping appears already resolved.
3. Templates show a usage counter so you can see which ones are reused.
4. The session also offers an AI-assisted flow that prepares a template from the file; review it like any other mapping before confirming. Because the AI receives column names and sample values, use it only if the administrator enabled the provider.

## 6.5 Administrator: Configuration and Access

Go to *Settings → Smart Importer*.

| Setting | What it does | Default |
|---|---|---|
| LLM provider and API key | Enables level 3 of the mapping (AI). The key is stored in system parameters, never shown in the interface. | — |
| Fuzzy threshold | Minimum similarity (0–100) for a fuzzy proposal. Higher = stricter. | 85 |
| Maximum file size (MB) | Files above this limit are rejected. | 50 |
| Chunk size | Number of rows per job. | 500 in the current code (Sprint 0 target: 5,000) |
| Retry count | Automatic retries for transient failures †. | 3 |

**Groups:** *Smart Importer / User* sees only their own sessions; *Smart Importer / Administrator* sees all sessions and the settings menu. Users without a group do not see the menu.

**Session history:** *Smart Importer → Sessions* shows who loaded which file, when, with which mapping and with which result. Sessions are not editable once closed.

**Token and cost counter:** the history shows the tokens consumed by the AI per session.

## 6.6 Commercial Manager: Consuming the Result

You do not operate the module. Open *Contacts* in Odoo to see the loaded customers and ask the analyst for the load quality report (created, updated, skipped and failed records).

## 6.7 Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| The *Smart Importer* menu does not appear | Your user has no module group. | Ask the administrator to assign *Smart Importer / User*. |
| "Only CSV and Excel files are supported" | Wrong extension. | Save the file as `.xlsx` or `.csv`. |
| Accents appear as strange symbols | Wrong encoding detected. | Re-save the CSV as UTF-8 and upload again. |
| The header is not detected correctly | Title rows above the header. | Delete the extra rows and upload again. |
| A column has no AI proposal | The LLM provider is not configured or not reachable. | The system keeps working with levels 1–2; map the column manually or ask the administrator to check the provider. |
| The Control Tower does not update | The browser lost the WebSocket connection. | Reload the page; the load is not affected. |
| A session stays in *Queued* | No job runner / worker available. | Ask the administrator to check that the job runner is active. |
| Some rows failed | Invalid values (email, phone, document) or duplicates. | Download the failed rows report, fix and re-upload. |

## 6.8 Frequently Asked Questions

**Does the AI write directly to my contacts?** No. The AI only proposes; nothing is written until you confirm the mapping and the load.

**Is my customer data sent to a third party?** Only the column name and a small anonymized sample of values for unresolved columns, if the administrator enabled the AI provider.

**Can I close the browser during a load?** Yes. Jobs run in the background; come back to the Control Tower at any time.

**What happens if one row is invalid?** Only that row fails. The valid rows of the same block are saved, and you get a report of the failed ones.

**Video manual:** <!-- TODO: link to the recorded walkthrough, one section per user type -->

---

# 7. Application Deployment

**Public URL:** <!-- TODO: https://... --> · **Cloud provider:** <!-- TODO: AWS / GCP / Azure / DigitalOcean / ... --> · **Deployment type:** manual with a documented runbook <!-- TODO: change if automatic -->

> **Open decisions before publishing this section:**
> 1. The Sprint 2 commit messages mention **Odoo.sh**. If the application is hosted there, the Docker runbook below does not apply: keep only the module installation, configuration and verification parts, and add the Odoo.sh branch/submodule setup. If a VM is used, delete this note.
> 2. `queue_job` is no longer declared in the module manifest (CH-11). The installation step `-i queue_job` and the job-runner configuration only work if CH-14 restores it; otherwise replace them with the cron-based queue.

## 7.1 Deployment Architecture

```mermaid
graph LR
    U["User Browser"] -->|HTTPS 443| RP["Reverse proxy<br/>(Nginx / Caddy + TLS)"]
    RP -->|HTTP 8069| ODOO["Odoo 19<br/>smart_data_importer"]
    RP -->|/websocket 8072| BUS["Odoo gevent / Bus"]
    ODOO --> JR["queue_job runner<br/>+ workers"]
    ODOO --> PG[("PostgreSQL 15")]
    JR --> PG
    ODOO -->|HTTPS, optional| LLM["External LLM API"]
```

| Component | Technology | Notes |
|---|---|---|
| Reverse proxy | Nginx or Caddy | TLS certificate (Let's Encrypt); routes `/websocket` to the Odoo gevent port (8072) so the Control Tower receives real-time events. |
| Application | Odoo 19 (Community) + module `smart_data_importer` | Runs with workers enabled (required by the job runner and the bus). |
| Queue | OCA `queue_job` | Loaded as a server-wide module; channels define parallelism. |
| Database | PostgreSQL 15+ | Persistent volume + daily backup. |
| Python dependencies | `pandas`, `openpyxl`, `chardet`, `rapidfuzz`, `phonenumbers`, `email-validator`, `xlsxwriter` | Pinned in `requirements.txt`. |

## 7.2 Prerequisites

- A VM in the public cloud: ≥ 4 vCPU, 8 GB RAM, 40 GB disk, Ubuntu LTS, ports 80/443 open, 8069/8072 closed to the internet.
- A domain name pointing to the VM's public IP.
- Docker and Docker Compose installed.
- Access to the repository <https://github.com/Eafit-Par-0/ODOO-PARSER-0-V3>.
- The OCA `queue` repository for the Odoo 19 branch <!-- TODO: confirm that branch 19.0 exists and which release is used -->.

## 7.3 Step-by-step Installation (manual)

**1. Prepare the server**

```bash
sudo apt update && sudo apt install -y docker.io docker-compose-plugin git
sudo mkdir -p /opt/odoo && cd /opt/odoo
git clone https://github.com/Eafit-Par-0/ODOO-PARSER-0-V3.git addons-custom
git clone --depth 1 --branch 19.0 https://github.com/OCA/queue.git addons-oca-queue
```

**2. `docker-compose.yml`**

```yaml
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_DB: postgres
      POSTGRES_USER: odoo
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    volumes:
      - pgdata:/var/lib/postgresql/data
    secrets: [db_password]
    restart: unless-stopped

  odoo:
    build: .            # Dockerfile based on the Odoo 19 image + pip install -r requirements.txt
    depends_on: [db]
    ports:
      - "127.0.0.1:8069:8069"
      - "127.0.0.1:8072:8072"
    volumes:
      - odoo-data:/var/lib/odoo
      - ./addons-custom:/mnt/extra-addons/custom
      - ./addons-oca-queue:/mnt/extra-addons/queue
      - ./odoo.conf:/etc/odoo/odoo.conf:ro
    secrets: [db_password]
    restart: unless-stopped

volumes:
  pgdata:
  odoo-data:

secrets:
  db_password:
    file: ./secrets/db_password.txt   # never committed to the repository
```

**3. `odoo.conf`**

```ini
[options]
db_host = db
db_user = odoo
; db_password is provided through the container environment / secret, not committed
addons_path = /usr/lib/python3/dist-packages/odoo/addons,/mnt/extra-addons/custom,/mnt/extra-addons/queue
server_wide_modules = base,web,queue_job
workers = 4
proxy_mode = True
limit_time_cpu = 600
limit_time_real = 1200
list_db = False
admin_passwd = <strong random value kept outside the repository>

[queue_job]
channels = root:4
```

**4. Start and install the module**

```bash
docker compose up -d --build
docker compose exec odoo odoo -d importer_prod -i base,queue_job,smart_data_importer --stop-after-init
docker compose restart odoo
```

**5. Reverse proxy (Caddy example)**

```text
importer.example.com {
    @ws path /websocket
    reverse_proxy @ws 127.0.0.1:8072
    reverse_proxy 127.0.0.1:8069
}
```

**6. Initial configuration inside Odoo**

1. Create the groups assignment: one administrator and one analyst demo user.
2. *Settings → Smart Importer*: set the LLM provider and API key, fuzzy threshold (85), maximum file size (50 MB) and chunk size (500 in the current code; 5,000 is the Sprint 0 target).
3. Run the smoke test in [7.5](#75-verification-checklist).

## 7.4 Operation: Updates, Backups and Rollback

| Task | Procedure |
|---|---|
| Update the module | `git pull` in `addons-custom`, then `docker compose exec odoo odoo -d importer_prod -u smart_data_importer --stop-after-init` and `docker compose restart odoo`. |
| Daily backup | `pg_dump` of the database + the filestore volume, kept for 7 days (cron on the VM). <!-- TODO: confirm configured --> |
| Restore | Create an empty database, `psql < dump.sql`, restore the filestore volume, restart Odoo. |
| Rollback | `git checkout <previous tag>` in `addons-custom`, update the module and restart. Restore the backup if a data migration was involved. |
| Logs | `docker compose logs -f odoo`; the failed jobs are visible in *Settings → Technical → Queue Jobs*. |
| Secrets | DB password in a Docker secret; LLM API key in `ir.config_parameter` through *Settings*; none of them in Git. GitHub secret scanning enabled. |

## 7.5 Verification Checklist

| # | Check | Expected result | Status |
|---|---|---|---|
| 1 | Open the public URL from a different network | The Odoo login loads over HTTPS | <!-- TODO --> |
| 2 | Module `smart_data_importer` is installed on a clean database (NFR-16) | Menu *Smart Importer* visible | <!-- TODO --> |
| 3 | Upload `Example_data.xlsx` and analyze | Session in `mapped` with column mappings | <!-- TODO --> |
| 4 | Confirm a 12,000-row file with chunk size 5,000 | 3 jobs created and processed in the background | <!-- TODO --> |
| 5 | Control Tower updates without refreshing | Progress, rate and ETA change in real time (WebSocket works through the proxy) | <!-- TODO --> |
| 6 | Disable the LLM key and run the pre-mapping | Session still reaches `mapped` (NFR-04) | <!-- TODO --> |
| 7 | User without module group | Menu not visible; direct URL denied | <!-- TODO --> |
| 8 | Restart the container during a load | Pending jobs resume or can be re-enqueued | <!-- TODO --> |
| 9 | Backup and restore on a test database | Data recovered | <!-- TODO --> |

## 7.6 Deployment Evaluation Notes

| Criterion | How it is covered |
|---|---|
| Correctly deployed in a public cloud | Section 7.3 and the public URL above. |
| Maintainable / secure and resilient to errors (manual deployment) | Versioned configuration, secrets outside the repository, health checks, backups, documented rollback. |
| Accessible from the Internet | Public domain with TLS; internal ports closed. |
| Complete and clear documentation | This section, plus the link in the repository README. <!-- TODO: add the URL and a short install guide to README.md (it is currently empty) --> |

---

# 8. Functional Tests and Automated Tests (Sprint 3)

**Owner:** Samuel Serpa (QA / Testing Engineer) · **Test cases in the management tool:** <!-- TODO: link --> · **Test execution evidence:** <!-- TODO: link -->

## 8.1 Test Strategy

| Item | Definition |
|---|---|
| Scope | Manual functional tests of the stories delivered in Sprint 3 (cleansing, chunking, background processing, Control Tower, error isolation, failed rows report) + regression of Sprint 1–2 critical paths. |
| Technique | Black-box, derived from each acceptance criterion in the format *Given a situation, when an event occurs, then the system must…* |
| Environment | Deployed application ([section 7](#7-application-deployment)) and a local Odoo 19 + PostgreSQL 15 with `queue_job`. |
| Test data | 3 anonymized client files from the PO (agreement A2) + synthetic files: 12,000 rows, 100,000 rows, a chunk with 3 invalid rows, files with duplicates, invalid emails/phones. |
| Entry / exit criteria | Story marked *ready for test* / 100 % of applicable cases executed and no open blocking or critical bugs. |
| Bug traceability | Every failure opens an issue labelled `bug`, linked to its story and test case. |

## 8.2 Traceability Matrix (Story → Acceptance Criterion → Test Case)

| Story | Acceptance criterion | Test case |
|---|---|---|
| US-13 | AC1: emails, phones and documents are normalized | CP-S3-01 |
| US-13 | AC2: invalid values are flagged, not silently altered | CP-S3-02 |
| US-14 | AC1: duplicates inside the file are detected | CP-S3-03 |
| US-15 | AC1: matches with existing Odoo contacts are detected | CP-S3-04 |
| US-18 | AC1: file is split into chunks of the configured size | CP-S3-05 |
| US-17 | AC1: confirming the load does not block the interface | CP-S3-06 |
| US-19 | AC1: progress updates in real time without refresh | CP-S3-07 |
| US-20 | AC1: processing rate and ETA are displayed | CP-S3-08 |
| US-22 | AC1: valid rows are saved when others fail | CP-S3-09 |
| US-23 | AC1: failed rows report can be downloaded with the reason | CP-S3-10 |
| US-06 / US-07 | AC1: LLM unavailable → session still reaches `mapped` | CP-S3-11 |
| US-28 | AC1–AC3: access by group (regression) | CP-S3-12 |
| US-06 | AC2: unmasked values are never sent to the provider (A5, NFR-07) | CP-S3-13 |
| US-07 | AC2: the API key is not exposed in settings view, URL or logs (NFR-08) | CP-S3-14 |
| US-22 | AC2: a session with failed chunks is not marked `done` | CP-S3-15 |
| US-18 | AC2: re-running a chunk already `done` does not duplicate contacts | CP-S3-16 |

<!-- TODO: add the Sprint 2 stories (US-03, US-06 – US-11) if they were delivered in Sprint 2 and are regression-tested here. -->

## 8.3 Test Case Detail

| ID | Story | Given | When | Then (expected result) | Actual result | Status | Bug |
|---|---|---|---|---|---|---|---|
| CP-S3-01 | US-13 | A mapped session with emails in uppercase, phones with spaces and a document with dots | The load is processed | Emails lowercased, phones in E.164 format, document normalized | <!-- TODO --> | <!-- TODO --> | |
| CP-S3-02 | US-13 | A row with the email `juan@` and a phone with letters | The cleansing runs | The row is flagged with the reason; values are not invented | <!-- TODO --> | <!-- TODO --> | |
| CP-S3-03 | US-14 | A file where the same `vat` appears twice | The cleansing runs | Duplicates are reported; the user's policy is applied | <!-- TODO --> | <!-- TODO --> | |
| CP-S3-04 | US-15 | A contact with the same `vat` already exists in Odoo | The cleansing runs | The match is shown as "update" instead of "create" | <!-- TODO --> | <!-- TODO --> | |
| CP-S3-05 | US-18 | A file of 12,000 rows and chunk size 5,000 | The user confirms the load | 3 `import.job` records: 5,000 / 5,000 / 2,000 rows | <!-- TODO --> | <!-- TODO --> | |
| CP-S3-06 | US-17 | A confirmed load of 100,000 rows | The user presses *Start Import* | The UI answers in < 500 ms and the user can keep using Odoo | <!-- TODO --> | <!-- TODO --> | |
| CP-S3-07 | US-19 | A session in `processing` | A chunk finishes | The Control Tower progress bar updates in < 1 s without page refresh | <!-- TODO --> | <!-- TODO --> | |
| CP-S3-08 | US-20 | A session in `processing` | The user opens the Control Tower | Rows/second and ETA are displayed and recalculated | <!-- TODO --> | <!-- TODO --> | |
| CP-S3-09 | US-22 | A chunk of 5,000 rows with 3 invalid rows | The chunk is processed | 4,997 rows persisted; 3 `import.row.error` records | <!-- TODO --> | <!-- TODO --> | |
| CP-S3-10 | US-23 | A finished session with failed rows | The user presses *Download XLSX Report* | The file lists row number, raw data and reason for each failure | <!-- TODO --> | <!-- TODO --> | |
| CP-S3-11 | US-06 / US-07 | The LLM API is disabled | The pre-mapping runs | The session reaches `mapped` with levels 1–2; ambiguous columns stay unresolved; no exception | <!-- TODO --> | <!-- TODO --> | |
| CP-S3-12 | US-28 | A user without module groups / with *User* / with *Administrator* | They open the module | No menu / only own sessions / all sessions and settings | <!-- TODO --> | <!-- TODO --> | |
| CP-S3-13 | US-06 | The LLM provider is enabled and a file with personal data in the sample columns | The pre-mapping runs | The payload shows masked or anonymized values; the audit log records it | <!-- TODO --> | <!-- TODO --> | |
| CP-S3-14 | US-07 | An administrator saved an API key | The settings are opened and the request is sent | The key is hidden in the view and never appears in the URL or in logs | <!-- TODO --> | <!-- TODO --> | |
| CP-S3-15 | US-22 | A load where one chunk ends in `error` | All other chunks finish | The session is not `done`; it shows *done with errors* and the failed chunk | <!-- TODO --> | <!-- TODO --> | |
| CP-S3-16 | US-18 | A chunk already `done` with the `create` policy | The chunk is executed again | No duplicated contacts are created | <!-- TODO --> | <!-- TODO --> | |

> Each case must also exist as an item linked to its story in the project tool. <!-- TODO: confirm -->

## 8.4 Execution Summary

| Story | Cases designed | Executed | Passed | Failed | Blocked | Bugs opened |
|---|---|---|---|---|---|---|
| US-13 | 2 | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| US-14 | 1 | | | | | |
| US-15 | 1 | | | | | |
| US-17 | 1 | | | | | |
| US-18 | 1 | | | | | |
| US-19 | 1 | | | | | |
| US-20 | 1 | | | | | |
| US-22 | 1 | | | | | |
| US-23 | 1 | | | | | |
| US-06 / US-07 | 1 | | | | | |
| US-28 | 1 | | | | | |
| Sprint 2 findings (US-06, US-07, US-18, US-22) | 4 | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| **Total** | **16** | | | | | |

## 8.5 Bug Report

> Every bug exists as an issue labelled `bug`, linked to its story and test case. According to the Sprint 2 wiki only #29 has an issue link; create the missing ones.

| Bug ID | Test case | Story | Description | Severity | Priority | Status | Assignee | Link |
|---|---|---|---|---|---|---|---|---|
| BUG-01 | CP-02 | US-01 | The uploader did not check the file type; an invalid file gave an unexpected error. | Major | High | Closed | Sara | <https://github.com/AdyuerHack/ODOO-PARCER-0/issues/29> |
| BUG-02 | <!-- TODO --> | US-01 | The `ir.sequence` for session names is missing; every session is named "New". | Low | <!-- TODO --> | Open | <!-- TODO --> | <!-- TODO: no issue yet --> |
| BUG-03 | CP-05 | US-02 | Header not detected outside row 1 (fixed at row 0 in V3). | Low | <!-- TODO --> | Open | Adyuer Ojeda | <!-- TODO: no issue yet --> |
| BUG-04 | CP-07 / CP-08 | US-03 | Preview OWL assets commented out in the manifest. | Major | <!-- TODO --> | Fixed in V3 <!-- TODO: confirm --> | Sara Vásquez | <!-- TODO: no issue yet --> |
| BUG-05 | <!-- TODO --> | <!-- TODO --> | <!-- TODO: bugs found while executing the Sprint 3 cases --> | | | | | |

**Story ↔ test case ↔ bug connection:** every test case derives from one acceptance criterion of one story, and every bug references the case that revealed it. No test exists that is not traceable to a requirement.

## 8.6 Automated Tests

| Suite | Covers | Type | Status | Result |
|---|---|---|---|---|
| `tests/test_import_session.py` | Upload validation; hash mapping; AI JSON parsing; AI template flow (mocked provider) | Odoo `TransactionCase` | 4 tests exist since Sprint 2 | <!-- TODO: confirm they pass --> |
| `tests/test_file_reader.py` | Encoding, delimiter, header row, empty file | Unit (no ORM) | <!-- TODO --> | <!-- TODO --> |
| `tests/test_mapper_hash.py` | ≥ 20 synonyms, conflict detection | Unit | <!-- TODO --> | <!-- TODO --> |
| `tests/test_mapper_fuzzy.py` | Typos (`direcion`, `Teléfno`, `e-mail`, `Razon Social`), threshold | Unit | <!-- TODO --> | <!-- TODO --> |
| `tests/test_llm_agent.py` | Prompt, parsing, timeout and degradation (mocked provider) | Unit | <!-- TODO --> | <!-- TODO --> |
| `tests/test_cleaner.py` | Email, phone, document, country normalization; duplicates | Unit | <!-- TODO --> | <!-- TODO --> |
| `tests/test_job_manager.py` | Chunking (12,000 rows → 5,000 / 5,000 / 2,000) | Odoo `TransactionCase` | <!-- TODO --> | <!-- TODO --> |
| `tests/test_chunk_processor.py` | Savepoints: 3 invalid rows of 5,000 → 4,997 persisted | Odoo `TransactionCase` | <!-- TODO --> | <!-- TODO --> |
| `tests/test_security.py` | Groups and record rules | Odoo `TransactionCase` | <!-- TODO --> | <!-- TODO --> |

**Sprint 2 baseline:** 4 tests; coverage not measured; no tests for cleansing, duplicates, chunks, templates, security or preview; no CI. Target for Sprint 3: at least two tests per functionality.

| Metric | Target | Result |
|---|---|---|
| Tests passing in CI | 100 % | <!-- TODO --> |
| Coverage of the service layer (NFR-15) | ≥ 70 % | <!-- TODO --> |

## 8.7 Quality Gates

| Gate | Sprint 1 | Sprint 2 (code review) | Sprint 3 | Evidence |
|---|---|---|---|---|
| `ruff` configured (`pyproject.toml`) and applied | Missing | Still absent | <!-- TODO --> | <!-- TODO --> |
| `pylint-odoo` updated to Odoo 19 and to this module | Needs update | Inherited `.pylintrc` in `rules/`; fixes unverified | <!-- TODO --> | <!-- TODO --> |
| `.gitignore` and removal of committed `__pycache__` | Missing | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| CI pipeline (lint, odoo lint, tests, install check) | Not started | No GitHub Actions | <!-- TODO --> | <!-- TODO: `.github/workflows/` --> |
| Pull requests with review | None | 0 pull requests in V3 | <!-- TODO --> | <!-- TODO --> |
| Branching strategy | Single branch | `main` + an empty `pruebas`; strategy not confirmed | <!-- TODO --> | <!-- TODO --> |
| Branch protection on `main` (PR + approval + green pipeline) | Not enabled | Not mentioned | <!-- TODO --> | <!-- TODO --> |
| Commit convention (Conventional Commits) | Partial | Mixed | <!-- TODO --> | `git log --oneline` |
| Secret scanning / Dependabot / CodeQL | Not enabled | Not enabled | <!-- TODO --> | <!-- TODO --> |

---

# 9. Sprint 3 Development

**Repository:** <https://github.com/Eafit-Par-0/ODOO-PARSER-0-V3> · **Branch:** `main` · **Demo recording:** <!-- TODO: link -->

## 9.1 Functional Compliance

> Status according to the [Sprint 2 code review](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/Sprint-2) of `main`; "complete" does not mean validated. Fill the "Final" column after the Sprint 3 validation. Points come from the Sprint 0 backlog.

**Work still open at the start of Sprint 3** (partial or not evidenced in Sprint 2)

| Story | Description | Points | Sprint 2 state | Gap to close | Assignee | Final |
|---|---|---|---|---|---|---|
| US-17 | Process large files in the background | 13 | Partial | Chunks run synchronously (CH-11): restore the queue (CH-14) | <!-- TODO: no assignee --> | <!-- TODO --> |
| US-18 | Split the file into chunks and enqueue them | 8 | Partial | Same; re-read the file once, not per chunk (finding 4) | <!-- TODO: no assignee --> | <!-- TODO --> |
| US-19 | Real-time progress without refreshing | 8 | Partial | Odoo Bus publisher, listener and Control Tower | <!-- TODO: no assignee --> | <!-- TODO --> |
| US-20 | Processing rate and ETA | 5 | Partial | Rate and ETA calculation and display | <!-- TODO: no assignee --> | <!-- TODO --> |
| US-23 | Download the failed rows report | 5 | Partial | XLSX download and *Retry only failed* | <!-- TODO: no assignee --> | <!-- TODO --> |
| | **Subtotal of partial stories** | **39** | | | | |
| US-12 | Dry run | 5 | Not evidenced | Implement or move to Sprint 4 | `chainchair` | <!-- TODO --> |
| US-21 | Pause, resume, cancel | 8 | Not evidenced | Implement or move to Sprint 4 | <!-- TODO --> | <!-- TODO --> |
| US-24 | Automatic retries | 5 | Not evidenced | Implement or move to Sprint 4 | <!-- TODO --> | <!-- TODO --> |

**Stories already complete in code (Sprint 2) that still need validation, tests and closing in the board:** US-01, US-03, US-04, US-05, US-07, US-08, US-09, US-10, US-11, US-13, US-14, US-15, US-16, US-22, US-25, US-26, US-27 (basic); US-06 complete in function but blocked by the anonymization decision (CH-15). Assignees: `sara-ivasquez` (US-13, US-14), `triveraEafit` (US-15, US-16), `depcito` (US-08, US-22), `chainchair` (US-09, US-11).

**Committed in Sprint 3:** <!-- TODO --> · **Delivered:** <!-- TODO -->

<!-- NOTE FOR THE TEAM: the partial stories add up to 39 points against a reference velocity of 21 (Sprint 1). Record in Sprint 3 Planning what is actually committed (suggested core path: restore the queue + Control Tower with Odoo Bus + failed rows download + fix findings 1–3 and 7 + anonymization + tests/CI) and move the rest to the Sprint 4 table. -->

**Definition of Done check** (per the Sprint 0 DoD)

| Story | PR approved | AC met | CI green | No lint warnings | Wiki updated | Accepted in review |
|---|---|---|---|---|---|---|
| <!-- TODO --> | | | | | | |

## 9.2 What Was Built

Target structure of the module `smart_data_importer` after Sprint 3 (from the Sprint 0 architecture):

```text
smart_data_importer/
├── __manifest__.py
├── models/
│   ├── import_session.py         # lifecycle with queued / processing / done states
│   ├── import_job.py             # one record per chunk
│   ├── import_row_error.py       # rows that could not be persisted
│   ├── import_column_mapping.py
│   ├── mapping_registry.py
│   └── res_config_settings.py    # + chunk size, retry count, LLM provider
├── services/
│   ├── pipeline_orchestrator.py
│   ├── job_manager.py            # chunking + dispatch to queue_job
│   ├── mappers/                  # hash, fuzzy
│   ├── rules_engine/             # vectorized cleansing and duplicate detection
│   └── llm_providers/            # Strategy interface + provider
├── static/src/
│   ├── components/               # preview_table, import_dashboard, control_tower
│   └── utils/websocket_listener.js
├── security/
├── views/
└── tests/
```

| Component (architecture) | Status after Sprint 2 | Notes |
|---|---|---|
| C5 Pipeline Orchestrator, C6 File Reader, C7 Hash Mapper, C8 Fuzzy Mapper | Implemented | Header row fixed at 0 (BUG-03) |
| C9 LLM Agent | Implemented (`services/mapper_llm.py`) | Multi-provider; no anonymization; no error handling in the AI template flow |
| C1 Import Dashboard (UI) | Partial | `preview_table.js` loads once and is read-only; mapping edit/ignore delivered as Odoo views <!-- TODO: confirm --> |
| C10 Rules Engine / Cleaner | Implemented | Cleansing, duplicates and policy |
| C11 Job Manager | Implemented (`import_job.py`) | Runs synchronously; state-transition defects (findings 1–3, 7) |
| C12 Worker / Chunk Processor | Partial | Chunk re-reads the whole file; a `done` chunk can run again |
| C13 Persistence Layer (`create_multi` + savepoints) | <!-- TODO --> | |
| C14 Bus Publisher, C2 Control Tower, C3 WebSocket Listener | Not implemented | Sprint 3 target |
| C15 Template Manager | Implemented (`import_template.py`) | Plus the AI template flow |
| C17 Audit & Reporting (failed rows XLSX) | Not implemented | Sprint 3 target |
| C18 CI/CD | Not implemented | See [8.7](#87-quality-gates) |

## 9.3 Technical Management of the Development

| Item | State | Evidence |
|---|---|---|
| Repository contains all MVP code | Yes — code in ODOO-PARSER-0-V3; backlog and wiki in ODOO-PARCER-0 (CH-13) | Both repositories |
| Commits | 45 on `main` between 2026-08-25 and 2026-10-12 (Sprint 2 wiki) · <!-- TODO: Sprint 3 count --> | `git log` |
| Conventional Commits | Mixed (Sprint 2 wiki) · <!-- TODO --> | `git log --oneline` |
| Pull requests and peer review | 0 pull requests at the end of Sprint 2 · <!-- TODO: Sprint 3 count --> | PR list |
| Branching strategy | `main` + an empty `pruebas` branch; Sprint 1 referenced branches that do not exist · <!-- TODO: strategy adopted --> | `git branch -a` |
| Contribution attribution (git identity of every member) | <!-- TODO: was a problem in Sprint 1 --> | `git shortlog -sn` |
| Repository hygiene (`.gitignore`, no `__pycache__`, no unrelated modules) | The repo still contains `pgm_osaka_loyalty`, `pgm_extended_fields_osaka`, `pgm_wms_progress` and `rules/` · <!-- TODO --> | |
| `README.md` with description, installation and the public URL | Wrong title ("ODOO-PARCERO-V1") and no content; `sprint.md` still holds Sprint 0 content · <!-- TODO --> | |

## 9.4 Technical Debt and Hypothetical Sprint 4

### Findings from the Sprint 2 code review

> From the [Sprint 2 wiki](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/Sprint-2), section 11.1 (module not run; reproduce each point before opening the issue). Findings 1–3 and 7 are the first to fix in Sprint 3.

| # | Finding | File | Risk |
|---|---|---|---|
| 1 | The session is marked `done` even if chunks are in `error`. | `import_job.py` | Misleading result |
| 2 | Session counters are read, summed and written from Python; parallel chunks can lose increments. | `import_job.py` | Incorrect metrics |
| 3 | Two chunks finishing at the same time may fail to mark the session as `done`. | `import_job.py` | Sessions stuck in `processing` |
| 4 | Each chunk re-reads the whole file. | `import_job.py` | Cost with 50 MB files (NFR-01) |
| 5 | A chunk failing after committing rows leaves rows saved but counters not updated. | `import_job.py` | Data/counter inconsistency |
| 6 | `raw_data` stores the full row in the error. | `import_job.py` | Personal data in errors (NFR-19) |
| 7 | The session moves to `queued` before the chunks are created; if creation fails it stays `queued` with no jobs. | `import_session.py` | Inconsistent state |
| 8 | `preview_data` is a computed field that always returns `'preview'`. | `import_session.py` | Dead code |
| 9 | `get_dashboard_summary` catches any exception and returns it as `error`. | `import_session.py` | Hides real failures |
| 10 | The domain of `target_field_id` in the template is fixed to `res.partner`. | `import_template.py` | Limits extension to other models |
| 11 | The OWL widget loads data once and is read-only. | `preview_table.js` | No edit/ignore from the widget (US-09, US-11) |
| 12 | The LLM mapper sends header names and up to 5 values per column without masking. | `mapper_llm.py` | Personal data leaves Odoo (A5, NFR-19) |
| 13 | API key in plain text in `ir.config_parameter`; the Gemini call puts it in the URL. | `res_config_settings.py`, `mapper_llm.py` | Credential exposure (NFR-08) |
| 14 | No error handling around the LLM call in `action_ai_prepare_and_upload_template`; on failure the session stays in `analyzing`. | `import_session.py` | Sessions stuck without a message |
| 15 | A chunk already `done` can run again; with the `create` policy it inserts duplicates. | `import_job.py` | Duplicated contacts |
| 16 | The AI flow returns policies `ignore`/`update`/`block` while the session uses `skip`/`update`/`create`. | `mapper_llm.py`, `import_session.py` | Policy not applied as intended <!-- TODO: confirm --> |
| 17 | With `queue_job` removed, each chunk runs inside the user's request. | `import_session.py` | Timeouts with large files (NFR-01) |

**Status of the fixes in Sprint 3:** <!-- TODO: list which findings were fixed, with PR links -->

### Carry-over to a hypothetical Sprint 4

| # | Item | Reason | Story |
|---|---|---|---|
| 1 | Pause, resume and cancel a load | Not evidenced in Sprint 2 | US-21 |
| 2 | Automatic retries with backoff | Not evidenced in Sprint 2 | US-24 |
| 3 | Dry run without writing to the database | Not evidenced in Sprint 2 | US-12 |
| 4 | Session history / audit view beyond the basic fields | US-27 is basic | US-27 |
| 5 | Header-row heuristic for files with a title above the header | Fixed at row 0 | US-02 (BUG-03) |
| 6 | Complex adjustments from the usability tests | See [5.8](#58-decisions-adjustments-to-the-interface) | US-29+ |
| 7 | <!-- TODO: any Sprint 3 item not finished --> | | |

---

# 10. Sprint Review, Retrospective and Presentation

## 10.1 Sprint Review (with the client)

| Item | Content |
|---|---|
| Date | <!-- TODO --> |
| Attendees | <!-- TODO --> |
| Meeting link | <!-- TODO --> |
| Sprint goal presented | See [1.2](#12-sprint-3-goal-and-result) |
| Demonstrated | <!-- TODO: stories --> |
| Pending / debt shown | <!-- TODO --> |
| PO feedback | <!-- TODO --> |
| PO acceptance | <!-- TODO --> |
| Acceptance evidence (signature, email) | <!-- TODO --> |

## 10.2 Sprint 3 Retrospective

**Meeting link:** <!-- TODO -->

| Team member | Role | What went well | What to improve | Actions for the future |
|---|---|---|---|---|
| Samuel Echeverri | Scrum Master | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| Victor Infante | Architect | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| Samuel Serpa | QA / Testing | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| Adyuer Ojeda | Backend | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| Sara Vásquez | Frontend | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| Tomás Gañán | UX / UI | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |

**Follow-up of the "Next steps toward Sprint 3" ([Sprint 2 wiki](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/Sprint-2), section 11.3)**

| # | Action | Owner | Result |
|---|---|---|---|
| 1 | Agree the Sprint 2 goal and commitment; record deviations CH-06 to CH-13 | <!-- TODO --> | <!-- TODO --> |
| 2 | Work with feature branches and reviewed PRs into `main`; enable branch protection | <!-- TODO --> | <!-- TODO --> |
| 3 | Configure `ruff` and a GitHub Actions workflow that runs the tests | <!-- TODO --> | <!-- TODO --> |
| 4 | Implement the planned tests (at least two per functionality) | <!-- TODO --> | <!-- TODO --> |
| 5 | Write acceptance criteria for US-13 to US-26 and update the backlog | <!-- TODO --> | <!-- TODO --> |
| 6 | Fix findings 1–3 and 7 of the code review | <!-- TODO --> | <!-- TODO --> |
| 7 | Decide real-time monitoring (Odoo Bus), restoration of asynchronous processing and anonymization of the LLM payload | <!-- TODO --> | <!-- TODO --> |
| 8 | Run the usability protocol | <!-- TODO --> | <!-- TODO --> |

**Follow-up of the Sprint 1 team actions**

| # | Action | Owner | Result |
|---|---|---|---|
| 1 | Work through pull requests with at least one review | Full team | <!-- TODO --> |
| 2 | Set up the CI pipeline and `ruff` | Samuel Echeverri | <!-- TODO --> |
| 3 | Fix the git identity of every member | Full team | <!-- TODO --> |
| 4 | Add `.gitignore` and remove committed `__pycache__` files | Adyuer Ojeda | <!-- TODO --> |


---