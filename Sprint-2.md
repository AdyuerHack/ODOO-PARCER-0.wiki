# Odoo Multi-Format Data Importer

> **Proyecto Integrador 2** · Sprint 2 Deliverable · MVP Version 2
> **Team:** Samuel Echeverri, Sara Vásquez, Adyuer Ojeda, Tomás Gañán, Victor Infante, Samuel Serpa
> **Repository:** [ODOO-PARCER-0](https://github.com/AdyuerHack/ODOO-PARCER-0) · **Project board:** [Project](https://github.com/users/AdyuerHack/projects/12)
> **Sprint 2 window:** [PENDIENTE DE CONFIRMAR] → [PENDIENTE DE CONFIRMAR] · **Delivery date:** [PENDIENTE DE CONFIRMAR]

Related pages: [Home](Home) · [Sprint 0](Sprint-0) · [Sprint 1](Sprint-1)

---

## Table of contents

1. [Scope of this page and sources](#1-scope-of-this-page-and-sources)
2. [Sprint 2 goal and deliverables status](#2-sprint-2-goal-and-deliverables-status)
3. [MVP V2 development](#3-mvp-v2-development)
4. [Up-to-date backlog](#4-up-to-date-backlog)
5. [Designed and executed test cases](#5-designed-and-executed-test-cases)
6. [Automated software testing](#6-automated-software-testing)
7. [Usability testing protocol](#7-usability-testing-protocol)
8. [Business case — version 2](#8-business-case--version-2)
9. [Ceremonies and evidence](#9-ceremonies-and-evidence)
10. [Sprint review and defense](#10-sprint-review-and-defense)
11. [Technical debt, risks and next steps](#11-technical-debt-risks-and-next-steps)

---

# 1. Scope of this page and sources

This page documents Sprint 2 without repeating what is already recorded in [Sprint 0](Sprint-0) (product definition, architecture, mockups) or [Sprint 1](Sprint-1) (MVP V1, manual tests, quality). Only changes, progress and pending items are recorded here.

**Status convention used throughout the document**

| Status | Meaning |
|---|---|
| **Implemented (on branch)** | Code exists in the repository covering the functionality. It does not imply that it has been tested, accepted by the PO or merged into `main`. |
| **Partial** | The code covers only part of the acceptance criteria. |
| **Not evidenced** | No code or verifiable record was found. |
| **Validated** | An executed test case exists with evidence (screenshot, recording or a green automated test). |

**Sources reviewed for this page**

| Source | What was reviewed |
|---|---|
| Repository wiki | The 3 existing pages: [Home](Home), [Sprint 0](Sprint-0) and [Sprint 1](Sprint-1). |
| Sprint 2 master document | Structure and evaluation criteria for this deliverable. |
| Repository branches | `main`, `dev-base`, `dev-preview-widget`, `development_01`, `test_01`. |
| Commit history | Branches `dev-base` and `dev-preview-widget`. |
| `dev-base` code | `__manifest__.py`, `models/import_session.py`, `models/import_job.py`, `models/import_template.py`, `models/mixins/import_progress_mixin.py`, `services/orchestrator.py`, `services/cleansing_engine.py`, `services/deduplication_engine.py`, `security/security.xml`, `static/src/js/preview_table.js`, `tests/test_import_session.py`, and the module folder listing. |
| Issues and Pull Requests | 22 open issues, 7 closed, 0 Pull Requests. |
| GitHub Actions | No workflow is configured. |

**Could not be verified:** the GitHub Projects board (requires login), the Sprint 2 ceremony recordings in Teams/SharePoint, the contents of `file_reader.py`, `mapper_hash.py`, `mapper_fuzzy.py`, `import_column_mapping.py`, `res_config_settings.py` and the XML views in `dev-base`, and the actual execution of the tests. These points are marked `[PENDIENTE DE CONFIRMAR]`.

---

# 2. Sprint 2 goal and deliverables status

## 2.1 Sprint 2 goal

**Planned goal** (draft proposed in [Sprint 1, section 8](Sprint-1#8-sprint-2-planning-and-requirement-owners)): close the Sprint 1 debt (row preview, header heuristic, code quality) and add the LLM agent (US-06) for ambiguous columns. The official sprint goal was not recorded in the wiki: `[PENDIENTE DE CONFIRMAR: Sprint 2 goal agreed at planning]`.

**Planned commitment:** Sprint 1 recommended a commitment of 22 points (quality 3 + US-03 2 + bug fixes 4 + US-06 13) against a reference velocity of 21 points. The final agreed commitment is `[PENDIENTE DE CONFIRMAR]`.

**What the repository shows:** the work after Sprint 1's main commit (08/26/2026) is concentrated in the `dev-base` and `dev-preview-widget` branches and **does not match the recommended plan**. There is code for data cleansing, duplicate detection, asynchronous chunked processing, mapping templates and an OWL preview widget. No LLM agent code (US-06/US-07) is evidenced. This deviation is analyzed in [section 3.6](#36-deviations-from-the-plan) and must be validated by the team and the Product Owner.

## 2.2 Sprint 2 master document deliverables

| Deliverable | Weight | Section | Status |
|---|---|---|---|
| Automated software tests | 30 | [6](#6-automated-software-testing) | Strategy documented. Implementation insufficient: only 2 tests exist in `dev-base`. |
| Usability testing protocol | 20 | [7](#7-usability-testing-protocol) | Protocol drafted from prior requirements and mockups. Execution in Sprint 3, per the master document. |
| MVP V2 development | 30 | [3](#3-mvp-v2-development) | Substantial progress on development branches; not merged into `main`. |
| Presentation (defense) | 20 | [10](#10-sprint-review-and-defense) | Checklist prepared; date `[PENDIENTE DE CONFIRMAR]`. |
| Test cases designed and executed | — | [5](#5-designed-and-executed-test-cases) | Design proposed; execution `[REGISTRAR RESULTADOS DE PRUEBAS]`. |
| Up-to-date backlog | — | [4](#4-up-to-date-backlog) | Out of date in GitHub Issues relative to the code. |
| Second version of the Business Case | — | [8](#8-business-case--version-2) | Partial update; market data missing. |
| Ceremony evidence | — | [9](#9-ceremonies-and-evidence) | `[AGREGAR EVIDENCIA]` |

---

# 3. MVP V2 development

## 3.1 Repository and branches

**Repository:** <https://github.com/AdyuerHack/ODOO-PARCER-0> · **Module:** `smart_data_importer/` (Odoo 19, version `19.0.1.0.0`, LGPL-3 license).

| Branch | Position relative to `main` | Note |
|---|---|---|
| `main` | — (default branch) | Contains MVP V1. Does not include Sprint 2 development. |
| `dev-base` | 16 commits ahead, 2 behind | Branch with the most complete module development. |
| `dev-preview-widget` | 16 commits ahead, 2 behind | Same history as `dev-base`; differs in the last commit (admin group and access rights fix). |
| `development_01` | 3 behind, 0 ahead | No verifiable work of its own. |
| `test_01` | 3 behind, 0 ahead | No verifiable work of its own. |

> **Discrepancy with Sprint 1:** [section 5 of Sprint 1](Sprint-1#5-software-quality) mentions the branches `main`, `Pruebas_01`, `llm` and `DEV-BASE`. These branches no longer appear under those names. Needs team confirmation (renamed, deleted or replaced).

## 3.2 Relevant Sprint 2 commits

| Date | Commit (message) | Account | Branch |
|---|---|---|---|
| 08/27/2026 | `feat: async queue jobs, cleansing rules, deduplication, OWL dashboard, templates and mixin architecture` | `jmarmolejo_summa` | `dev-base`, `dev-preview-widget` |
| 08/27/2026 | `Simplify security to use base groups to guarantee menu visibility` | `jmarmolejo_summa` | `dev-base`, `dev-preview-widget` |
| 08/27/2026 | `Fix deletion error: use command 6 to detach old groups from ir.rule` | `jmarmolejo_summa` | `dev-base`, `dev-preview-widget` |
| 09/04/2026 | `Resolve merge conflict: keep cleansing rules + target_field_name fix` | `sara-ivasquez` | `dev-base` |
| 09/04/2026 | `Fix: add missing admin group and correct access rights` | `sara-ivasquez` | `dev-preview-widget` |

Dates come from the public GitHub history. `[CONFIRMAR that the account sara-ivasquez corresponds to Sara Vásquez]` and commit hashes `[AGREGAR EVIDENCIA]`.

## 3.3 Functional compliance

The *Evidence in `dev-base`* column describes what was observed in the code. No row is marked **Validated** because there is no verifiable record of Sprint 2 test execution.

### Stories committed or recommended for Sprint 2

| Story | Description | Status | Evidence in `dev-base` | Notes |
|---|---|---|---|---|
| US-03 | Preview of the first rows | **Implemented (on branch)** | `__manifest__.py` now registers `preview_table.xml` and `preview_table.js` in `web.assets_backend`; `import.session.get_dashboard_summary` returns 10 original and transformed rows. | Resolves the cause of CH-01 in [Sprint 1](Sprint-1#21-change-log) (commented-out assets). Issue #3 is closed, while Sprint 1 records it as not delivered. Validate and update the status. |
| US-02 / BUG-03 | Header-row heuristic | **Not evidenced** | `services/file_reader.py` exists; its contents were not reviewed in `dev-base`. | `[PENDIENTE DE CONFIRMAR]` |
| BUG-01 / BUG-02 | Failing test and session `ir.sequence` | **Not evidenced** | `import.session` assigns a name using the `import.session` sequence on create. | It was not verified that the sequence record exists in `data/`. `[PENDIENTE DE CONFIRMAR]` |
| US-06 | LLM agent for ambiguous columns | **Not evidenced** | There is no `services/llm_providers/` and no LLM references in the orchestrator. | The `source` field accepts the value `llm` (defined since Sprint 1), but no logic produces it. |
| US-07 | LLM provider configuration | **Not evidenced** | `res_config_settings.py` was not reviewed in `dev-base`. | `[PENDIENTE DE CONFIRMAR]` |
| US-08 | Original vs. mapped data | **Partial** | `preview_table.js` offers the `raw`, `transformed` and `side_by_side` modes. | Read-only. |
| US-09 | Manually correct a mapping | **Not evidenced** | The widget does not allow editing. | Editing might exist in the standard Odoo XML views: `[PENDIENTE DE CONFIRMAR]`. |
| US-10 | Show confidence and decision engine | **Partial** | `import.column.mapping` stores `source` and `confidence`; the widget defines color classes by threshold (≥80 success, ≥50 warning, <50 danger). | Badge rendering in the XML template still to be confirmed. |
| US-11 | Mark a column as "ignore" | **Partial** | `is_ignored` field on the mapping; honored when processing a chunk and when applying templates. | No UI action evidenced in the widget. |

### Stories delivered ahead of the wiki plan (planned for Sprints 3 and 4)

| Story | Description | Status | Evidence in `dev-base` |
|---|---|---|---|
| US-13 | Email, phone and ID document normalization | **Implemented (on branch)** | `services/cleansing_engine.py` (handler registry by action type), `models/import_cleansing_rule.py`, `data/cleansing_rules_data.xml`. The orchestrator assigns suggested rules by target field (`email`, `phone`/`mobile`, `vat`, `name`/`street`/`street2`/`city`). |
| US-14 | Duplicates within the file | **Implemented (on branch)** | `DeduplicationEngine.analyze_file_duplicates`; runs in `action_analyze`. |
| US-15 | Matches with existing Odoo contacts | **Implemented (on branch)** | `DeduplicationEngine.find_existing_partner` (criteria `vat`, `email`, `vat_or_email`), used in `import.job.process_chunk`. |
| US-16 | Duplicate policy | **Implemented (on branch)** | Fields `duplicate_criterion` and `duplicate_policy` (skip, update, create) on the session and the template. |
| US-17 / US-18 | Asynchronous processing and chunk splitting | **Implemented (on branch)** | `queue_job` added to `depends`; `action_confirm_mapping` creates `import.job` records per row range and enqueues them with `with_delay`. Default chunk size: **500** (the [Sprint 0](Sprint-0#32-system-dimensions-and-usage-scenarios) design sets 5,000). |
| US-19 / US-20 | Progress, speed and ETA | **Partial** | `import.progress.mixin` computes `progress_percent`, `duration_seconds` and `speed_rows_per_sec`. It does **not** publish to the Odoo Bus and does **not** compute ETA. |
| US-22 | Save valid rows even if others fail | **Implemented (on branch)** | Each row is processed inside a *savepoint*; failures create `import.row.error`. |
| US-23 | Downloadable report of failed rows | **Partial** | `import.row.error` exists (row, data, type and message). Report download was not evidenced. |
| US-24 | Automatic retries | **Not evidenced** | `import.job.attempts` only counts executions; there is no limit or re-enqueue. |
| US-25 / US-26 | Save and apply mapping templates | **Implemented (on branch)** | `models/import_template.py` (`import.template` and `import.template.line`), `action_save_as_template`, `action_apply_template`, `find_matching_template` in the orchestrator via `import.signature.mixin`. |
| US-21, US-12 | Pause/cancel; dry run | **Not evidenced** | No associated states or actions. |
| US-27 | Session history | **Partial** | The session stores user, file, status and counters; no history view was reviewed. |
| US-28 | Security groups | **Partial (approach changed)** | `security.xml` no longer defines its own groups: it uses `base.group_user` (sees only their sessions) and `base.group_system` (sees all). See [3.6](#36-deviations-from-the-plan). |

## 3.4 Implemented architecture and domain model

Changes relative to the [Sprint 1 domain model](Sprint-1#23-domain-model-actually-implemented):

| Entity | Sprint 1 | Sprint 2 (in `dev-base`) | Note |
|---|---|---|---|
| `import.session` | Yes | Yes, extended | States `draft → analyzing → mapped → queued → processing → done` and `error`; template, duplicate policy and criterion, counters. Inherits 4 mixins. |
| `import.column.mapping` | Yes | Yes | Adds per-column cleansing rules and the `template` source. |
| `mapping.registry` | Yes | Yes | No verified changes. |
| `import.job` | No | **Yes** | Chunks with states `pending`, `processing`, `done`, `error`. |
| `import.row.error` | No | **Yes** | Failed rows with their reason. |
| `import.template` / `import.template.line` | No | **Yes** | Reusable templates. |
| `import.cleansing.rule` | No (not in Sprint 0) | **Yes (new)** | Configurable cleansing rules. |

**Mixins added** (`models/mixins/`): `import_file_mixin`, `import_deduplication_mixin`, `import_progress_mixin`, `import_signature_mixin`.

**Services** (`services/`): `file_reader`, `mapper_hash`, `mapper_fuzzy`, `orchestrator` (Sprint 1) and the new `cleansing_engine` and `deduplication_engine`. Chunk splitting lives in `import_session.action_confirm_mapping`; the `job_manager.py` component planned in Sprint 0 and the `llm_providers/` folder **do not exist**.

**Implemented lifecycle**

```mermaid
stateDiagram-v2
    [*] --> draft: file uploaded
    draft --> analyzing: action_analyze
    analyzing --> mapped: hash + fuzzy (or template)
    mapped --> queued: action_confirm_mapping
    queued --> processing: worker picks up a chunk
    processing --> done: no pending chunks
    processing --> error: unrecoverable failure
    done --> [*]
    error --> [*]
```

**Status of the [Sprint 0](Sprint-0#35-component-description) architecture components**

| Component | Status |
|---|---|
| C1 Import Dashboard (UI) | Partial: read-only OWL preview widget. |
| C2 Control Tower · C3 WebSocket Listener · C14 Bus Publisher | Not evidenced. |
| C5 Orchestrator · C6 File Reader · C7 Hash Mapper · C8 Fuzzy Mapper | Implemented (Sprint 1). |
| C9 LLM Agent | Not evidenced. |
| C10 Rules Engine / Cleaner | Implemented (on branch). |
| C11 Job Manager · C12 Worker | Implemented inside `import.session` and `import.job` (on branch). |
| C13 Persistence Layer | Implemented with per-row *savepoints* (on branch). |
| C15 Template Manager | Implemented (on branch). |
| C16 Security & Config | Implemented with changes (see 3.6). |
| C17 Audit & Reporting | Partial. |
| C18 CI/CD | Not started. |

## 3.5 Technical development management (Git)

| Aspect | Verified status |
|---|---|
| Pull Requests and peer review | **0 Pull Requests** (open or closed). The Definition of Done breach recorded in [Sprint 1](Sprint-1#61-functional-compliance) continues. |
| Branching strategy | Development branches exist, but the work was not merged into `main` via PR. `[PENDIENTE DE CONFIRMAR: strategy adopted]` |
| Continuous integration | No GitHub Actions workflows. |
| `.gitignore` and `requirements.txt` | Present in `dev-base` (action 4 of [Sprint 1](Sprint-1#92-sprint-1-retrospective) partly addressed; `[CONFIRMAR]` that the already-versioned `__pycache__` files were removed). |
| `ruff` configuration | No `pyproject.toml` at the root of `dev-base`. |
| Commit convention | Mixed: the main commit of 08/27 follows Conventional Commits; several intermediate ones do not. |
| Attribution | Commits are recorded under `jmarmolejo_summa` and `sara-ivasquez`. The Git identity problem noted in Sprint 1 persists. |
| Unrelated modules in the repository | `pgm_osaka_loyalty`, `pgm_extended_fields_osaka`, `pgm_wms_progress` and `rules/` remain at the root. |

## 3.6 Deviations from the plan

Proposed entries for the requirements change log (continues the CH-xx numbering of [Sprint 1](Sprint-1#21-change-log)). All require approval from the team and the PO.

| # | Type | Item | Observed change | Source | Approval status |
|---|---|---|---|---|---|
| CH-06 | Brought forward | FR-11, FR-12, FR-13, FR-14, FR-18 (Sprint 3 in the catalog) | The code includes cleansing, deduplication, duplicate policy, asynchronous chunks and per-row error isolation. | Commit of 08/27/2026 | `[PENDIENTE DE CONFIRMAR]` |
| CH-07 | Brought forward | US-25, US-26 (Sprint 4) | Mapping templates saved and applied automatically. | `import_template.py`, `orchestrator.py` | `[PENDIENTE DE CONFIRMAR]` |
| CH-08 | Postponed | US-06, US-07 (Sprint 2) | No LLM agent code in the reviewed branches. | `services/` structure | `[PENDIENTE DE CONFIRMAR]` |
| CH-09 | Design change | FR-25 / US-28 | The custom groups *Smart Importer / User* and *Administrator* were removed; Odoo base groups are now used. The acceptance criteria of US-28 (a user without the group does not see the menu) must be reviewed, since any internal user is now authorized. | `security.xml`, commit "Simplify security to use base groups" | `[PENDIENTE DE CONFIRMAR]` |
| CH-10 | Parameter | Chunk size | Default value 500 versus the 5,000 in the Sprint 0 design. | `import_session.py` | `[PENDIENTE DE CONFIRMAR]` |
| CH-11 | Dependency | Installation | The module now depends on `queue_job` (OCA). Its installation must be documented to meet NFR-16 (clean-database installation). | `__manifest__.py` | `[PENDIENTE DE CONFIRMAR]` |

---

# 4. Up-to-date backlog

**Backlog in the tool:** <https://github.com/users/AdyuerHack/projects/12> (not verifiable without login: `[AGREGAR EVIDENCIA: screenshot of the board and the closed sprint]`).

**Repository issues (verified):** 7 closed (US-01, US-02, US-03, US-04, US-05, US-28 and bug #29 "BUG #101 Uploader does not type check") and 22 open (US-06 to US-27).

**Inconsistencies to fix to bring the backlog up to date**

| Finding | Action |
|---|---|
| US-13, US-14, US-15, US-16, US-17, US-18, US-22, US-25 and US-26 are still open in GitHub, but have code in `dev-base`. | Update status (e.g. "On branch, pending validation") and close only when the acceptance criteria are met and a test exists. |
| US-03 is closed, but Sprint 1 records it as not delivered. | Confirm the closing date and correct [Sprint 1](Sprint-1#15-backlog-status) if appropriate. |
| BUG-02, BUG-03 and BUG-04 are described in the wiki but do not exist as issues. | Create the issues with the `bug` label and link them to their story. |
| The issues for the stories brought forward have no acceptance criteria in the wiki (US-13 to US-26). | Write them in Given/When/Then format before designing their tests. |

| Metric | Value |
|---|---|
| Total stories | 28 |
| Sprint 2 commitment (points) | `[PENDIENTE DE CONFIRMAR]` |
| Points delivered and validated | `[PENDIENTE DE CONFIRMAR]` |
| Sprint 1 formally closed in the tool | `[PENDIENTE DE CONFIRMAR]` |
| Sprint 2 formally closed in the tool | `[PENDIENTE DE CONFIRMAR]` |

---

# 5. Designed and executed test cases

**Owner:** Samuel Serpa (QA / Testing Engineer). **Cases in the management tool:** `[AGREGAR EVIDENCIA]`.

## 5.1 Current Sprint 1 results

Status recorded in [section 4 of Sprint 1](Sprint-1#4-functional-test-design-and-execution). Cases not listed have no documented result.

| Case | Story | Documented result | Bug |
|---|---|---|---|
| CP-01 | US-01 | Passed (09/11/2026) | — |
| CP-02 | US-01 | Failed → Passed (09/11/2026) | #29 |
| CP-03 | US-01 | Passed (09/11/2026) | — |
| CP-09 | US-04 | Passed (09/11/2026) | — |
| CP-14 | US-05 | Blocked (threshold not configurable in that run) | — |
| CP-04 to CP-06, CP-10 to CP-13, CP-15 to CP-17 | US-02, US-04, US-05, US-28 | `[REGISTRAR RESULTADOS DE PRUEBAS]` | — |

## 5.2 Proposed cases for Sprint 2

Derived from the acceptance criteria already written in [Sprint 1](Sprint-1#82-story-detail-for-sprint-2). Execution status: **not executed**.

| ID | Story | Acceptance criterion | Summary of steps | Expected result | Execution |
|---|---|---|---|---|---|
| CP-18 | US-03 | Given an uploaded file, when I open the session, I see headers and the first 10 rows. | Upload file → open session. | Table with headers and 10 rows. | `[REGISTRAR RESULTADOS DE PRUEBAS]` |
| CP-19 | US-03 | Given a file with fewer than 10 rows, when I preview it, I see all of them without error. | Upload a 3-row file. | 3 rows, no error. | `[REGISTRAR RESULTADOS DE PRUEBAS]` |
| CP-20 | US-03 | Given an unreadable file, when I open the session, I see an explanatory message. | Upload a corrupt file. | Error message, no empty table. | `[REGISTRAR RESULTADOS DE PRUEBAS]` |
| CP-21 | US-06 | Given a column resolved by neither hash nor fuzzy, the agent proposes a field with `source = llm`. | Analyze a file with an ambiguous column. | Proposal with confidence and justification. | Blocked: US-06 has no evidenced code. |
| CP-22 | US-06 | Given an unavailable LLM provider, the session reaches `mapped` without error. | Disable provider → analyze. | Session `mapped`; column unresolved. | Blocked: US-06 has no evidenced code. |

Cases for the stories brought forward (US-13 to US-26) depend on their acceptance criteria being written (see [section 4](#4-up-to-date-backlog)).

## 5.3 Bug report

| ID | Case | Story | Description | Severity | Status | Link |
|---|---|---|---|---|---|---|
| BUG-01 | CP-02 | US-01 | The uploader does not validate the file type. | Major | Closed | [#29](https://github.com/AdyuerHack/ODOO-PARCER-0/issues/29) |
| BUG-02 | — | US-01 | The `ir.sequence` record used to name sessions is missing. | `[PENDIENTE DE CONFIRMAR]` | `[PENDIENTE DE CONFIRMAR]` | `[AGREGAR EVIDENCIA]` |
| BUG-03 | CP-05 | US-02 | The header is not detected on a row other than the first. | `[PENDIENTE DE CONFIRMAR]` | `[PENDIENTE DE CONFIRMAR]` | `[AGREGAR EVIDENCIA]` |
| BUG-04 | CP-18 | US-03 | OWL assets commented out in the manifest. | Major | Fixed in `dev-base` (assets enabled); `[CONFIRMAR with a test]` | `[AGREGAR EVIDENCIA]` |

---

# 6. Automated software testing

## 6.1 Current status (verified)

| Item | Status |
|---|---|
| Test file | `smart_data_importer/tests/test_import_session.py` in `dev-base`. |
| Existing tests | **2**: `test_01_upload_and_validation` (rejects `.pdf`, creates a `.csv` session in `draft`) and `test_02_analyze_and_mapping` (analyzes a 4-column CSV and checks that `NIT` and `Correo electronico` are assigned by *hash*). |
| Framework | Odoo `TransactionCase` with the `post_install` tag. |
| Result of the last run | `[REGISTRAR RESULTADOS DE PRUEBAS]` |
| Execution on Pull Requests | No (no workflows or PRs). |
| Coverage | Not measured. |
| Tests for Sprint 2 code (cleansing, duplicates, chunks, templates) | None. |

The master document requirement ("every delivered functionality must have at least **two** automated tests: *happy path* and an alternative flow") is **not met today** for most functionalities.

> Technical note: `test_02` checks the mapping attribute `target_field_name`, while a commit of 08/26/2026 changed views from `target_field_name` to `target_field_id`. Confirm that `target_field_name` still exists on `import.column.mapping` (as a related field) so the test does not fail. `[PENDIENTE DE CONFIRMAR]`

## 6.2 Automated testing strategy

Types used: **U** = unit, **E** = scenarios, **I** = component integration, **F** = full flow, **P** = performance, **G** = golden. The *Status* column distinguishes what exists from what is planned.

| Functionality | Test type | Justification | Happy path | Alternative flow | Status |
|---|---|---|---|---|---|
| US-01 File upload | Integration (`TransactionCase`) | Validates the `import.session` model against the ORM and the extension and size constraints. | A `.csv` file creates a session in `draft`. | `.pdf` and a file over the limit raise `ValidationError`. | Partial: `.pdf` and `.csv` exist in `test_01`; the size limit is missing. |
| US-02 Reading and detection | Unit + Scenarios (`FileReader`) | A pure function from bytes to DataFrame, testable without a database, with several real formats. | `;`-delimited CSV in `latin-1` with header on row 1. | Empty file; header on row 3. | Planned |
| US-04 *Hash* mapping | Unit (`HashMapper`) | Deterministic resolution; allows covering the 23 seeded synonyms. | `NIT → vat`, `Correo electrónico → email`. | Two columns mapped to the same field flag a conflict. | Partial: `test_02` covers *hash*; the conflict is missing. |
| US-05 *Fuzzy* mapping | Unit with a typo dataset | Verifies threshold and scoring with known cases (`direcion`, `Teléfno`). | `direcion → street` with `source = fuzzy`. | Similarity below the threshold stays unresolved; changing the threshold changes the result. | Planned |
| US-28 Security | Scenarios with users of each group | The criteria depend on record rules and permissions that only show with real users. | An internal user sees only their sessions. | An administrator sees all; an outside user gets an access error. | Planned (review after CH-09) |
| US-03 Preview | Unit (`get_dashboard_summary`) + OWL component test | Data logic is tested in Python; rendering, with Odoo *tours*. | First 10 rows with headers. | File with fewer than 10 rows; unreadable file returns `error`. | Planned |
| US-13 Data cleansing | Unit + *Golden* (`CleansingEngine`) | Each handler is a pure function; an input file with expected output detects regressions. | Email, phone and tax ID normalized. | Null value; unknown rule is logged and skipped. | Planned |
| US-14/15/16 Duplicates | Unit + Integration (`DeduplicationEngine`, `import.job`) | Requires a database with existing contacts for the `vat`, `email` and `vat_or_email` criteria. | A new contact is created. | Policies `skip`, `update` and `create` applied to a duplicate. | Planned |
| US-17/18 Asynchronous chunks | Integration | Verifies that the session generates the right number of `import.job` records and that `process_chunk` processes them. | 1,200 rows generate 3 chunks (with size 500) and the session ends in `done`. | A file with no rows ends in `done` with no chunks. | Planned |
| US-22 Error isolation | Scenarios | Reproduces the NFR-05 case: invalid rows do not roll back valid ones. | Chunk without errors. | 3 invalid rows: the rest are saved and 3 `import.row.error` records are created. | Planned |
| US-25/26 Templates | Integration | Checks the cycle save → recognize headers → apply. | The same structure reuses the template. | A different structure does not apply it. | Planned |
| Full flow | Guided manual E2E and, if feasible, Odoo *tour* | Joins upload, mapping, confirmation and contact loading. | Full load without errors. | Load with failed rows. | Planned |
| NFR-01 Performance | Performance | Measures the required 5,000 records per minute per *worker*. | 100,000 rows. | 50 MB file. | Planned (Sprint 3) |

## 6.3 Consistency with test cases and acceptance criteria

Each automated test must be named with the identifier of the story and the criterion it covers (for example `test_us04_ac3_conflict`) to keep traceability with the [Sprint 1 matrix](Sprint-1#42-traceability-matrix-story--acceptance-criterion--test-case). Automated tests **complement** the manual ones: manual testing concentrates on usability (see [section 7](#7-usability-testing-protocol)).

## 6.4 Extras

| Master document extra | Status |
|---|---|
| Fix the static analysis findings from Sprint 1 | Not verifiable: there is no `ruff` configuration; an inherited `.pylintrc` is in `rules/`. `[PENDIENTE DE CONFIRMAR]` |
| Run tests on every PR and block the merge if they fail | Not started (no workflows or PRs). |
| Coverage control | Not started. |

---

# 7. Usability testing protocol

> According to the master document, in Sprint 2 the protocol is **only planned**; execution happens in Sprint 3. This section is based on requirements NFR-11, NFR-12 and NFR-13, test cases TC-01 to TC-13, the prototype in [section 4 of Sprint 0](Sprint-0#4-interface-design-mockups), and the module's current interface. The reference "Usability Testing Protocol" format provided by the course was not available when writing this page: `[PENDIENTE DE CONFIRMAR: adapt to the reference format]`.

## 7.1 Objective and scope

Evaluate whether an analyst without technical training can complete a guided contact import and understand the origin and confidence of each mapping, without help from the team (NFR-11, NFR-12).

**Evaluated:** file upload, preview, mapping review, load confirmation, reading progress and the error report.

**Not evaluated:** processing performance and LLM provider configuration (administrator user).

## 7.2 Participants

| Profile | Role in the test | Number | Source of the criterion |
|---|---|---|---|
| Data analyst / administrative assistant | Primary user | 3 | NFR-11: "usability test with 3 real users" |
| Odoo implementation consultant | Secondary user | `[PENDIENTE DE CONFIRMAR]` | [Sprint 0](Sprint-0#user-types) |
| Odoo administrator / IT | Configuration only | `[PENDIENTE DE CONFIRMAR]` | [Sprint 0](Sprint-0#user-types) |

Recruitment, date, modality and facilitator: `[PENDIENTE DE CONFIRMAR]`. The data used will be anonymized (agreement A5) and the handling of participants' personal data will comply with Colombian Law 1581 of 2012 (NFR-19). Informed consent will be requested before recording.

## 7.3 Tasks

Written from the user's point of view, without naming buttons or interface steps.

| ID | Task | Real user goal | Source case |
|---|---|---|---|
| T1 | "You have a customer file sent by a distributor. Load it into Odoo to start importing it." | Start an import. | TC-01 |
| T2 | "Confirm that you uploaded the right file." | Verify the content before processing. | TC-03 |
| T3 | "Identify which columns the system could not assign with confidence." | Focus the review. | TC-04, TC-07 |
| T4 | "The *City* column was assigned to the wrong field. Fix it." | Correct a mapping. | TC-05 |
| T5 | "The *Internal notes* column must not be loaded. Exclude it." | Discard information. | TC-06 |
| T6 | "Load the contacts and tell me how many will be created and how many already existed." | Confirm with knowledge of the effect. | TC-08 |
| T7 | "Check how the load is going and estimate how much is left." | Monitor. | TC-09 |
| T8 | "Some rows failed. Find which ones and why." | Fix and retry. | TC-11 |

Tasks T4, T5, T7 and the downloadable report of T8 depend on functionality that is currently **partial or not evidenced** (see [3.3](#33-functional-compliance)); testing them requires that they exist in the version being evaluated.

## 7.4 Hypotheses

| ID | Hypothesis (based on the design or prior assumptions) | Task |
|---|---|---|
| H1 | Users recognize their file in the 10-row preview without help. | T2 |
| H2 | Users understand that the origin badge (Deterministic, Approximate, AI, Manual) indicates who proposed the mapping and that they can change it. | T3 |
| H3 | The confidence color code lets them find doubtful columns in under 30 seconds. | T3 |
| H4 | Correcting or ignoring a column requires no additional instructions. | T4, T5 |
| H5 | The confirmation screen makes the user understand how many records will be created or updated. | T6 |
| H6 | The user understands that they can close the tab without losing the load. | T7 |
| H7 | An analyst completes the full flow in under 10 minutes. | T1–T8 |

## 7.5 Research questions

| ID | Question | Hypothesis | Tasks |
|---|---|---|---|
| PI1 | Which part of the mapping causes the most doubts or errors? | H2, H3, H4 | T3–T5 |
| PI2 | Are the interface texts (states, badges, warnings) interpreted as designed? | H2, H5, H6 | T3, T6, T7 |
| PI3 | Is the total time compatible with the NFR-11 goal? | H7 | T1–T8 |
| PI4 | Does the user know what to do after a load with errors? | H5 | T8 |

## 7.6 Evaluation criteria (measurable)

| Metric | How it is measured | Success threshold | Origin of the threshold |
|---|---|---|---|
| Success rate per task | Task completed without facilitator help | ≥ 80 % | NFR-11 |
| Total flow time (T1–T8) | Stopwatch | < 10 min | NFR-11, TC-13 |
| Time to locate low-confidence columns | Stopwatch in T3 | < 30 s | TC-07 |
| Errors per task | Count of incorrect actions | `[PENDIENTE DE CONFIRMAR]` | — |
| Satisfaction | Post-test questionnaire (e.g. the 10-item SUS scale) | `[PENDIENTE DE CONFIRMAR]` | Team proposal |
| Understanding of the origin badge | Correct answer to the TC-04 question | 3 of 3 participants | Proposal, derived from TC-04 |

## 7.7 Procedure and materials

1. Welcome, consent and explanation (the system is evaluated, not the person).
2. Initial profile questionnaire (experience with Odoo and Excel).
3. Execution of T1–T8 using the think-aloud technique; the facilitator does not help and records observations.
4. Post-test questionnaire and short interview.
5. Recording of findings with severity (High, Medium, Low) and adjustment action, using the format of [Findings and adjustments from Sprint 0](Sprint-0#findings-and-adjustments).

**Materials:** Odoo 19 instance with the module installed, 3 anonymized files provided by the PO (agreement A2) plus one file with ambiguous columns and invalid rows, facilitator script, consent form, observation sheet and screen recording `[AGREGAR EVIDENCIA]`.

**Schedule:** execution in Sprint 3; date `[PENDIENTE DE CONFIRMAR]`.

---

# 8. Business case — version 2

Version 1 is in [section 3 of Sprint 1](Sprint-1#3-business-case--version-1) (business description, market analysis and product or service). The Sprint 2 master document requests a second version but does not include the "Business Case Outline", so no new sections are assumed. `[PENDIENTE DE CONFIRMAR: official outline for version 2]`

## 8.1 Changes relative to version 1

| Section | Proposed change | Support |
|---|---|---|
| Product or service | Update the description: level 3 of the mapping engine (AI agent) remains a future stage; the product already includes (on branch) data cleansing, duplicate detection, asynchronous chunked processing and mapping templates. | [3.3](#33-functional-compliance) |
| Value proposition | Add the benefits of "reusing templates across customers" and "not losing the whole load because of one invalid row", now implemented on branch. Keep the privacy message: no data leaves Odoo except anonymized samples sent to the LLM (agreement A5). | `import_template.py`, `import_job.py` |
| Target customers | No changes. | — |

## 8.2 Information still pending (inherited from version 1)

| Item | Status |
|---|---|
| Distribution channel and revenue model | `[PENDIENTE DE CONFIRMAR]` |
| Figures supporting the problem (Odoo users, partners in Colombia/LATAM, share of data migration in an ERP project, cost of poor data quality) with source and consultation date | `[AGREGAR EVIDENCIA]` |
| Rejection rate of the native importer and duplicates generated (symptom table in [Sprint 0](Sprint-0#problem-statement)) | `[PENDIENTE DE CONFIRMAR: measure]` |
| Verification of Flatfile, OneSchema, Talend and Alteryx pricing | `[PENDIENTE DE CONFIRMAR]` |
| Elicitation evidence (interview, observation, document analysis) | `[AGREGAR EVIDENCIA]` |

---

# 9. Ceremonies and evidence

Weekly meetings with the PO: Saturdays 1:00 p.m. (UTC-5), per agreement A3 of [Sprint 0](Sprint-0#12-agreements-with-the-client--product-owner).

| Ceremony | Date | Duration | Participants | Evidence |
|---|---|---|---|---|
| Sprint 1 Review and Retrospective | `[PENDIENTE DE CONFIRMAR]` | `[PENDIENTE DE CONFIRMAR]` | `[PENDIENTE DE CONFIRMAR]` | `[AGREGAR EVIDENCIA]` |
| Sprint 2 Planning | `[PENDIENTE DE CONFIRMAR]` | `[PENDIENTE DE CONFIRMAR]` | Full team | `[AGREGAR EVIDENCIA]` |
| Weekly with the PO (week 1) | `[PENDIENTE DE CONFIRMAR]` | `[PENDIENTE DE CONFIRMAR]` | Team + PO | `[AGREGAR EVIDENCIA]` |
| Weekly with the PO (week 2) | `[PENDIENTE DE CONFIRMAR]` | `[PENDIENTE DE CONFIRMAR]` | Team + PO | `[AGREGAR EVIDENCIA]` |
| Daily meetings (log) | `[PENDIENTE DE CONFIRMAR]` | — | Team | `[AGREGAR EVIDENCIA]` |
| Test design session (QA) | `[PENDIENTE DE CONFIRMAR]` | `[PENDIENTE DE CONFIRMAR]` | QA + team | `[AGREGAR EVIDENCIA]` |
| Usability protocol planning | `[PENDIENTE DE CONFIRMAR]` | `[PENDIENTE DE CONFIRMAR]` | UX + QA | `[AGREGAR EVIDENCIA]` |
| Sprint 2 Review (with the client) | `[PENDIENTE DE CONFIRMAR]` | `[PENDIENTE DE CONFIRMAR]` | Team + PO | `[AGREGAR EVIDENCIA]` |
| Sprint 2 Retrospective | `[PENDIENTE DE CONFIRMAR]` | `[PENDIENTE DE CONFIRMAR]` | Team | `[AGREGAR EVIDENCIA]` |
| Sprint 3 Planning | `[PENDIENTE DE CONFIRMAR]` | `[PENDIENTE DE CONFIRMAR]` | Full team | `[AGREGAR EVIDENCIA]` |

**Evidence pending from Sprint 0 and Sprint 1:** signed minutes of agreements A1–A7, story mapping session, public Miro/Canva link, elicitation evidence and prototype acceptance minutes. See [Sprint 1, section 1.4](Sprint-1#14-pending-evidence-carried-over-from-sprint-0).

---

# 10. Sprint review and defense

Attendance is mandatory for all members (absence means a grade of 0.0 for the Sprint).

## 10.1 For the client (Sprint review, pitch style)

| Item | Content to present | Ready |
|---|---|---|
| Sprint goal | `[PENDIENTE DE CONFIRMAR]` (see [2.1](#21-sprint-2-goal)) | ☐ |
| Progress | Mapping cascade, cleansing, duplicates, chunked processing, templates and preview (see [3.3](#33-functional-compliance)) | ☐ |
| Debts and pending commitments | LLM agent (US-06/US-07), real-time monitoring (US-19/20), pause/cancel (US-21), retries (US-24), merge into `main` | ☐ |
| Decisions needing the PO | CH-06 to CH-11 ([3.6](#36-deviations-from-the-plan)) | ☐ |

## 10.2 For the professor

| Area | Content | Section | Ready |
|---|---|---|---|
| Code development | Demo of the MVP V2 functionalities | [3](#3-mvp-v2-development) | ☐ |
| Business case | Summary of the update | [8](#8-business-case--version-2) | ☐ |
| Usability protocol | Summary of the planned protocol | [7](#7-usability-testing-protocol) | ☐ |
| Automated tests | Summary of the implementation and technical demo | [6](#6-automated-software-testing) | ☐ |

---

# 11. Technical debt, risks and next steps

## 11.1 Technical debt and defects found in the code review

Findings from reading the `dev-base` code. The module was not run; each point must be reproduced before opening the corresponding issue.

| # | Finding | File | Risk |
|---|---|---|---|
| 1 | The session is marked `done` even if there are chunks in `error` state: the check only looks at `pending` and `processing`. | `import_job.py` | Misleading result for the user. |
| 2 | Session counters are read, summed and written from Python. With parallel chunks, increments can be lost. | `import_job.py` | Incorrect metrics. |
| 3 | Two chunks finishing at the same time may fail to mark the session as `done`. | `import_job.py` | Sessions stuck in `processing`. |
| 4 | Each chunk re-reads the whole file. | `import_job.py` | High cost with 50 MB files (NFR-01). |
| 5 | If a chunk fails after committing rows, they stay saved but their counters are not updated. | `import_job.py` | Inconsistency between data and counters. |
| 6 | `raw_data` stores the full row in the error. | `import_job.py` | Personal data in the errors table (NFR-19). |
| 7 | The session moves to `queued` before the chunks are created; if creation fails, it stays `queued` with no jobs. | `import_session.py` | Inconsistent state. |
| 8 | `preview_data` is a computed field that always returns `'preview'`. | `import_session.py` | Unused code. |
| 9 | `get_dashboard_summary` catches any exception and returns it as `error`. | `import_session.py` | Hides real failures. |
| 10 | The domain of `target_field_id` in the template is fixed to `res.partner`, ignoring the template's model. | `import_template.py` | Limitation when extending to other models. |
| 11 | The OWL widget loads data only once and is read-only. | `preview_table.js` | Does not allow editing or ignoring columns (US-09, US-11). |

## 11.2 Risks

| Risk | Impact | Proposed mitigation |
|---|---|---|
| Development is on branches, not in `main`. | The professor's review ("the repository contains all the MVP code") might not see it. | Merge into `main` via reviewed Pull Request before the defense. |
| Zero Pull Requests and zero CI. | Breaches the Definition of Done and the Sprint 2 extras. | Create a workflow with `ruff` and tests; protect `main`. |
| Minimal automated test coverage. | Worth 30 % of the grade. | Prioritize the tests in the [table in 6.2](#62-automated-testing-strategy). |
| LLM agent has no code. | Key product functionality and part of the value proposition. | Decide with the PO whether it enters Sprint 3 and reflect it in the backlog. |
| Dependency on `queue_job` (OCA). | Clean-database installation (NFR-16). | Document the installation and the *worker* configuration. |

## 11.3 Next steps toward Sprint 3

| # | Action | Owner | Date |
|---|---|---|---|
| 1 | Agree on the Sprint 2 goal and commitment and record deviations CH-06 to CH-11. | `[COMPLETAR RESPONSABLE]` | `[PENDIENTE DE CONFIRMAR]` |
| 2 | Open Pull Requests from `dev-base` to `main` and enable branch protection. | `[COMPLETAR RESPONSABLE]` | `[PENDIENTE DE CONFIRMAR]` |
| 3 | Configure `ruff` and a GitHub Actions workflow that runs the tests. | `[COMPLETAR RESPONSABLE]` | `[PENDIENTE DE CONFIRMAR]` |
| 4 | Implement the tests in table 6.2 (minimum two per functionality). | `[COMPLETAR RESPONSABLE]` | `[PENDIENTE DE CONFIRMAR]` |
| 5 | Write acceptance criteria for US-13 to US-26 and update the backlog. | `[COMPLETAR RESPONSABLE]` | `[PENDIENTE DE CONFIRMAR]` |
| 6 | Fix findings 1 to 3 and 7 of the [table in 11.1](#111-technical-debt-and-defects-found-in-the-code-review). | `[COMPLETAR RESPONSABLE]` | `[PENDIENTE DE CONFIRMAR]` |
| 7 | Decide the scope of the LLM agent (US-06/US-07) and real-time monitoring (US-19/US-20, Odoo Bus). | `[COMPLETAR RESPONSABLE]` | `[PENDIENTE DE CONFIRMAR]` |
| 8 | Run the usability protocol (Sprint 3). | `[COMPLETAR RESPONSABLE]` | `[PENDIENTE DE CONFIRMAR]` |
