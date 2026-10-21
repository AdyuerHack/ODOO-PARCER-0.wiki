# Odoo Multi-Format Data Importer

> **Proyecto Integrador 2** · Sprint 2 Deliverable · MVP Version 2
> **Team:** Samuel Echeverri, Sara Vásquez, Adyuer Ojeda, Tomás Gañán, Victor Infante, Samuel Serpa
> **Repository:** [ODOO-PARSER-0-V3](https://github.com/AdyuerHack/ODOO-PARSER-0-V3) (latest version, reviewed on 10/12/2026; replaces [ODOO-PARCER-0](https://github.com/AdyuerHack/ODOO-PARCER-0)) · **Project board:** [Project](https://github.com/users/AdyuerHack/projects/12)
> **Delivery date:** 20/10/2026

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
| **Complete (code)** | The code in `main` covers the functionality as described and no gap was found when reading it. It does not imply that it was run, tested, accepted by the PO or that its acceptance criteria were checked. |
| **Partial** | The code covers only part of the acceptance criteria. |
| **Not evidenced** | No code or verifiable record was found. |
| **Validated** | An executed test case exists with evidence (screenshot, recording or a green automated test). |

**Sources reviewed for this page**

| Source | What was reviewed |
|---|---|
| Repository wiki | The 3 existing pages: [Home](Home), [Sprint 0](Sprint-0) and [Sprint 1](Sprint-1). |
| Sprint 2 master document | Structure and evaluation criteria for this deliverable. |
| Repository branches | `main` (default) and `pruebas` in ODOO-PARSER-0-V3. |
| Commit history | 45 commits on `main` (08/25/2026 – 10/12/2026). |
| Code of `main` (V3) | `__manifest__.py`, `models/import_session.py`, `import_job.py`, `import_column_mapping.py`, `import_row_error.py`, `res_config_settings.py`, `models/mixins/import_file_mixin.py`, `import_progress_mixin.py`, `services/orchestrator.py`, `mapper_llm.py`, `file_reader.py`, `deduplication_engine.py`, `security/security.xml`, `views/import_session_views.xml`, `static/src/js/preview_table.js`, `tests/test_import_session.py`, and the folder listings. |
| Issues and Pull Requests | The backlog (issues and board) stays in the repository ODOO-PARCER-0: 15 issues closed (14 stories and bug #29) and 14 open, reviewed on 10/12/2026. ODOO-PARSER-0-V3 has 0 issues and 0 Pull Requests. |
| GitHub Actions | No workflow is configured in V3. |

**Could not be verified:** the GitHub Projects board (requires login), the Sprint 2 ceremony recordings in Teams/SharePoint, the contents of `import_template.py`, `cleansing_engine.py`, `mapper_hash.py`, `mapper_fuzzy.py`, the XML data files, `preview_table.xml` and the `pruebas` branch, and the actual execution of the tests. These points are marked `[PENDIENTE DE CONFIRMAR]`.

> **Change of repository:** this version of the page is based on **ODOO-PARSER-0-V3**, the most recent version of the project. The earlier review covered ODOO-PARCER-0 (`dev-base` branch); where a statement comes from that repository, it says so.

---

# 2. Sprint 2 goal and deliverables status

## 2.1 Sprint 2 goal

**Planned goal** (draft proposed in [Sprint 1, section 8](Sprint-1#8-sprint-2-planning-and-requirement-owners)): close the Sprint 1 debt (row preview, header heuristic, code quality) and add the LLM agent (US-06) for ambiguous columns. The official sprint goal was not recorded in the wiki: `[PENDIENTE DE CONFIRMAR: Sprint 2 goal agreed at planning]`.

**Planned commitment:** Sprint 1 recommended a commitment of 22 points (quality 3 + US-03 2 + bug fixes 4 + US-06 13) against a reference velocity of 21 points. The final agreed commitment is `[PENDIENTE DE CONFIRMAR]`.

**What the repository shows (V3):** the module in `main` contains data cleansing, duplicate detection, chunked processing, mapping templates, an OWL preview widget **and** the AI mapping agent (US-06/US-07 plus an AI-generated template flow, committed on 09/05 and 10/12/2026). The scope therefore covers the recommended plan and goes beyond it. Remaining gaps against the plan: header-row heuristic (US-02), real-time progress, depth of automated tests and CI, and privacy of the data sent to the LLM. The deviations are analyzed in [section 3.6](#36-deviations-from-the-plan) and must be validated by the team and the Product Owner.

## 2.2 Sprint 2 master document deliverables

| Deliverable | Weight | Section | Status |
|---|---|---|---|
| Automated software tests | 30 | [6](#6-automated-software-testing) | Strategy documented. Implementation insufficient: 4 tests exist in V3 (upload, hash mapping, AI parsing, AI template flow); most functionalities lack the 2 required tests. |
| Usability testing protocol | 20 | [7](#7-usability-testing-protocol) | Protocol drafted from prior requirements and mockups. Execution in Sprint 3, per the master document. |
| MVP V2 development | 30 | [3](#3-mvp-v2-development) | Substantial progress, all in `main` of the V3 repository; no Pull Requests or CI. |
| Presentation (defense) | 20 | [10](#10-sprint-review-and-defense) | Checklist prepared; date `[PENDIENTE DE CONFIRMAR]`. |
| Test cases designed and executed | — | [5](#5-designed-and-executed-test-cases) | Design proposed; execution `[REGISTRAR RESULTADOS DE PRUEBAS]`. |
| Up-to-date backlog | — | [4](#4-up-to-date-backlog) | Out of date in GitHub Issues relative to the code. |
| Ceremony evidence | — | [9](#9-ceremonies-and-evidence) | Partial: Teams screenshots of the 10/20/2026 weekly; the rest has no attached evidence. |
| Ceremony evidence | — | [9](#9-ceremonies-and-evidence) | `[AGREGAR EVIDENCIA]` |

---

# 3. MVP V2 development

## 3.1 Repository and branches

**Repository (latest version, reviewed on 10/12/2026):** <https://github.com/AdyuerHack/ODOO-PARSER-0-V3> · **Module:** `smart_data_importer/` (Odoo 19, version `19.0.1.0.0`, LGPL-3 license). This repository **replaces** [ODOO-PARCER-0](https://github.com/AdyuerHack/ODOO-PARCER-0) as the reference for Sprint 2; its `main` branch holds 45 commits that include the earlier history (Sprint 1 skeleton, 08/26/2026).

| Branch | State | Note |
|---|---|---|
| `main` (default) | Contains all the module code, including the Sprint 2 work. Last commit: 10/12/2026. | Single integration branch. |
| `pruebas` | Listed on the branches page; no divergence from `main` is shown. | No verifiable work of its own. `[PENDIENTE DE CONFIRMAR]` |

Root of the repository: `smart_data_importer/`, the modules `pgm_osaka_loyalty`, `pgm_extended_fields_osaka`, `pgm_wms_progress`, `rules/`, `.gitignore`, `requirements.txt`, `README.md` and `sprint.md`.

> **Discrepancies to fix:** (1) the `README.md` title reads "ODOO-PARCERO-V1" and has no content; (2) `sprint.md` still contains the Sprint 0 page and its repository link points to `odoo-parser-0` (TODO); (3) [section 5 of Sprint 1](Sprint-1#5-software-quality) mentions the branches `Pruebas_01`, `llm` and `DEV-BASE`, which do not exist in V3 (the `llm` work was merged, see 3.2).

## 3.2 Relevant Sprint 2 commits

Dates are those shown by the GitHub history of `main`. Some commits appear twice (08/27 and 09/05) because the history was re-applied when the repository was migrated; hashes `[AGREGAR EVIDENCIA]`.

| Date | Commit (message) | Account |
|---|---|---|
| 10/12/2026 | `feat(ai): universal AI connector (DeepSeek, Gemini, Claude, OpenAI, Custom) with automated template analysis, structuring and upload to Odoo` | `jmarmolejo_summa` |
| 10/12/2026 | `chore(deps): add requests to requirements.txt for Odoo.sh` | `jmarmolejo_summa` |
| 09/12/2026 | `Merge pull request #3 from AdyuerHack/llm` and `Merge branch 'main' into llm` | `sara-ivasquez` |
| 09/05/2026 | `US-06/US-07.`, `07 implemented`, `campo target_field_name` and several fixes (`correction`, `looking for error`) | `sara-ivasquez` |
| 09/05/2026 | `Fix: add missing admin group and correct mapping registry access rights` | `sara-ivasquez` |
| 09/05/2026 | `fix: remove queue_job dependency and use absolute imports to avoid Odoo.sh 500 errors` | `jmarmolejo_summa` (author), `sara-ivasquez` (committer) |
| 09/05/2026 | `fix: explicit ondelete='cascade' for ir.model references to avoid Odoo 19 validation error` | `jmarmolejo_summa` / `sara-ivasquez` |
| 08/27 and 09/05/2026 | `feat: async queue jobs, cleansing rules, deduplication, OWL dashboard, templates and mixin architecture` | `jmarmolejo_summa` / `sara-ivasquez` |
| 08/27/2026 | `Simplify security to use base groups to guarantee menu visibility`, `Fix deletion error: use command 6 to detach old groups from ir.rule` | `jmarmolejo_summa` |

`[CONFIRMAR that the account sara-ivasquez corresponds to Sara Vásquez and jmarmolejo_summa to which team member]`. Pull Request #3 belongs to the previous repository: V3 shows 0 Pull Requests.

## 3.3 Functional compliance

The *Evidence in V3* column describes what was observed when reading the code of `main`. No row is marked **Validated**: no verifiable record of test execution (manual or automated) exists. Only the stories covered by the 4 existing automated tests have partial automated support.

### Stories committed or recommended for Sprint 2 (and Sprint 1 stories re-checked)

| Story | Description | Status | Evidence in V3 `main` | Notes |
|---|---|---|---|---|
| US-01 | File upload | **Complete (code)** | `import_file_mixin` validates the extension (`.csv`, `.xls`, `.xlsx`) and the size (`max_file_size_mb`, default 50 MB). `test_01` covers `.pdf` rejection and `.csv` session creation. | The size limit has no test. |
| US-02 | Reading and detection | **Partial** | `FileReader`: encoding with `chardet` (fallback `latin-1`), delimiter with `csv.Sniffer` (fallback comma), formats `.csv`/`.xls`/`.xlsx`. | The header row is **hard-coded to index 0** (BUG-03 not fixed). An empty CSV and invalid base64 are not handled. |
| US-03 | Preview of the first rows | **Complete (code)** | Assets enabled in the manifest; `get_dashboard_summary` returns the first 10 original and transformed rows, columns and metrics; OWL widget with modes `raw`, `transformed`, `side_by_side`; read errors return an `error` key. | `preview_table.xml` not reviewed. CP-18 to CP-20 not executed. |
| US-04 | Deterministic (hash) mapping | **Complete (code)** | `HashMapper` + `mapping_registry_data.xml`; the orchestrator flags `is_conflict` when several columns share a target. `test_02` asserts `NIT → vat` and `Correo electronico → email` by hash. | The conflict case has no test. |
| US-05 | Fuzzy mapping | **Complete (code)** | The orchestrator runs `FuzzyMapper` on unresolved headers; threshold from `smart_data_importer.fuzzy_threshold` (default 85), configurable in settings. | `mapper_fuzzy.py` not reviewed; no test. |
| US-06 | LLM agent for ambiguous columns | **Complete in function; privacy gap** | `LLMMapper.map` is level 3 of the cascade: it receives headers unresolved by hash/fuzzy and returns target field, confidence (0–1), `source = 'llm'` and justification; on any failure it returns `{}` and the session still reaches `mapped`. Also `analyze_and_structure_template` (AI-generated template). `test_03` (JSON parsing) and `test_04` (AI flow with mocked LLM, `source = llm`, confidence 0.98). | Header names and up to 5 sample values per column are sent to the provider **without anonymization**, against agreement A5 and the PII-minimization requirement. If the AI-template flow fails, the session stays in `analyzing`. |
| US-07 | LLM provider configuration | **Complete (code)** | `res.config.settings`: enable flag, provider (DeepSeek, Anthropic, Gemini, OpenAI, custom), model, API key, base URL and `action_test_llm_connection`. | The API key is stored in plain text in `ir.config_parameter`; `test_connection` reports success for any response. |
| US-08 | Original vs. mapped data | **Complete (code)** | Widget modes `raw`, `transformed`, `side_by_side`. | Rendering template not reviewed. |
| US-09 | Manually correct a mapping | **Complete (code)** | The column mapping list is editable in `mapped` state (`target_field_id`, `cleansing_rule_ids`); changing the target suggests a cleansing rule. | It is not evidenced that the source becomes `manual`. `[PENDIENTE DE CONFIRMAR]` |
| US-10 | Show confidence and decision engine | **Complete (code)** | The list shows source and confidence (percentage); the widget defines badges by source and by threshold (≥80 success, ≥50 warning, <50 danger). | In the editable list the source is plain text. Badge rendering to be validated. |
| US-11 | Mark a column as "ignore" | **Complete (code)** | `is_ignored` toggle; honored when processing chunks, in duplicate analysis and in templates. | — |
| US-12 | Simulation (dry run) | **Not evidenced** | No state or action. | — |

### Stories brought forward from the wiki plan (planned for Sprints 3 and 4)

| Story | Description | Status | Evidence in V3 `main` | Notes |
|---|---|---|---|---|
| US-13 | Email, phone and ID document normalization | **Complete (code)** | `cleansing_engine.py`, `import.cleansing.rule`, `cleansing_rules_data.xml`; the orchestrator and the UI assign a suggested rule by target field (`email`, `phone`/`mobile`, `vat`, `name`/`street`/`street2`/`city`); the preview shows transformed values. | The engine was reviewed in the previous repository (`dev-base`) and not re-read in V3. |
| US-14 | Duplicates within the file | **Complete (code)** | `DeduplicationEngine.analyze_file_duplicates` (uses the cleansing rules of the mapped column). | For `vat_or_email` it returns the larger of the two counts, not the sum. |
| US-15 | Matches with existing contacts | **Complete (code)** | `find_existing_partner` (criteria `vat`, `email`, `vat_or_email`), used per row in `process_chunk`. | — |
| US-16 | Duplicate policy | **Complete (code)** | `duplicate_criterion` and `duplicate_policy` (skip, update, create) in the session and the template. | The AI template flow returns the values `ignore`/`update`/`block`; whether they are translated to `skip`/`update`/`create` was not confirmed. `[PENDIENTE DE CONFIRMAR]` |
| US-17 / US-18 | Asynchronous processing and chunk splitting | **Partial** | `action_confirm_mapping` creates `import.job` records per row range (default size 500, parameter `chunk_size`). They are enqueued with `with_delay` **only if `queue_job` is installed**. | The commit "remove queue_job dependency" took it out of `depends`: by default each chunk runs **synchronously** in the same request. |
| US-19 / US-20 | Progress, speed and ETA | **Partial** | `import.progress.mixin`: `progress_percent`, `duration_seconds`, `speed_rows_per_sec`; counters in the form. | No Odoo Bus, no ETA, no progress bar. |
| US-21 | Pause/cancel | **Not evidenced** | No state or action. | — |
| US-22 | Save valid rows even if others fail | **Complete (code)** | Each row inside a *savepoint*; failures create `import.row.error`. | Chunk-level caveats in [11.1](#111-technical-debt-and-defects-found-in-the-code-review). |
| US-23 | Downloadable report of failed rows | **Partial** | `import.row.error` stores row, data, type and message. | No export or download; the job `error_message` is hidden by default in the jobs list. |
| US-24 | Automatic retries | **Not evidenced** | `import.job.attempts` only counts executions. | — |
| US-25 / US-26 | Save and apply mapping templates | **Complete (code)** | `action_save_as_template`, `action_apply_template`, automatic match by header signature in the orchestrator, plus AI-generated templates. | No tests. |
| US-27 | Session history | **Complete (basic)** | Session list (name, file, date, state, user) and record rule per user. | Filters and a dedicated history view not evidenced. |
| US-28 | Security groups | **Partial** | `group_smart_importer_admin` is defined (implies `base.group_user`), but the record rules use `base.group_user` (own sessions) and `base.group_system` (all). | The custom group is not used by any rule: any internal user has access. See CH-09. |

### 3.3.1 Which user stories are complete

"Complete" here means that the code in `main` covers the behavior of the story with no gap found when reading it. It **does not** mean validated: no story has an executed test case with evidence, and the required two automated tests per functionality are met by none.

| Group | Stories |
|---|---|
| Complete (code) **and with some automated test** | US-01 (`test_01`), US-04 (`test_02`), US-06 (`test_03`, `test_04`) |
| Complete (code), **no automated test** | US-03, US-05, US-07, US-08, US-09, US-10, US-11, US-13, US-14, US-15, US-16, US-22, US-25, US-26, US-27 (basic) |
| Complete in function but **with an open requirement gap** | US-06 (no anonymization of data sent to the LLM) |
| Partial | US-02 (header row), US-17/US-18 (synchronous by default), US-19/US-20 (no bus/ETA), US-23 (no download), US-28 (groups) |
| Not evidenced | US-12, US-21, US-24 |

## 3.4 Implemented architecture and domain model

Changes relative to the [Sprint 1 domain model](Sprint-1#23-domain-model-actually-implemented):

| Entity | Sprint 1 | Sprint 2 (V3 `main`) | Note |
|---|---|---|---|
| `import.session` | Yes | Yes, extended | States `draft → analyzing → mapped → queued → processing → done` and `error`; template, duplicate policy and criterion, counters, `ai_analysis_summary`, `ai_template_name`. Inherits mixins. |
| `import.column.mapping` | Yes | Yes | Adds cleansing rules, `is_ignored`, `is_conflict`, `llm_justification`, `target_field_name` (related, stored) and the sources `template` and `llm`. |
| `mapping.registry` | Yes | Yes | No verified changes. |
| `import.job` | No | **Yes** | Chunks with states `pending`, `processing`, `done`, `error`. |
| `import.row.error` | No | **Yes** | Failed rows with their reason. |
| `import.template` / `import.template.line` | No | **Yes** | Reusable templates (manual or AI-generated). |
| `import.cleansing.rule` | No | **Yes (new)** | Configurable cleansing rules. |
| `res.config.settings` (extended) | No | **Yes** | File limit, fuzzy threshold, chunk size and LLM settings. |

**Services** (`services/`): `file_reader`, `mapper_hash`, `mapper_fuzzy`, `orchestrator`, `cleansing_engine`, `deduplication_engine` and the new `mapper_llm`. The component `job_manager.py` planned in Sprint 0 does not exist: chunk splitting lives in `import_session.action_confirm_mapping`.

**Implemented lifecycle**

```mermaid
stateDiagram-v2
    [*] --> draft: file uploaded
    draft --> analyzing: action_analyze / AI template
    analyzing --> mapped: hash + fuzzy + LLM (or template)
    mapped --> queued: action_confirm_mapping
    queued --> processing: chunk starts
    processing --> done: no pending chunks
    done --> [*]
```

The `error` state exists at chunk (`import.job`) level; this review did not find a transition of the session itself to `error`.

**Status of the [Sprint 0](Sprint-0#35-component-description) architecture components**

| Component | Status |
|---|---|
| C1 Import Dashboard (UI) | Partial: read-only OWL preview widget plus the session form. |
| C2 Control Tower · C3 WebSocket Listener · C14 Bus Publisher | Not evidenced (no Odoo Bus). |
| C5 Orchestrator · C6 File Reader · C7 Hash Mapper · C8 Fuzzy Mapper | Implemented. |
| C9 LLM Agent | Implemented (code), without data anonymization. |
| C10 Rules Engine / Cleaner | Implemented. |
| C11 Job Manager · C12 Worker | Implemented inside `import.session` and `import.job`; synchronous unless `queue_job` is installed. |
| C13 Persistence Layer | Implemented with per-row *savepoints*. |
| C15 Template Manager | Implemented. |
| C16 Security & Config | Implemented with changes (see 3.6). |
| C17 Audit & Reporting | Partial. |
| C18 CI/CD | Not started. |

## 3.5 Technical development management (Git)

| Aspect | Verified status |
|---|---|
| Pull Requests and peer review | **0 Pull Requests** in V3 (PR #3 appears only as a merge in the history). The Definition of Done breach recorded in [Sprint 1](Sprint-1#61-functional-compliance) continues. |
| Branching strategy | `main` and an empty `pruebas`. `[PENDIENTE DE CONFIRMAR: strategy adopted]` |
| Issues | The backlog stays in ODOO-PARCER-0 (see [section 4](#4-up-to-date-backlog)); V3 has no issues. |
| Continuous integration | No GitHub Actions workflows. |
| `.gitignore` and `requirements.txt` | Present (the latter includes `requests`). Action 4 of the [Sprint 1](Sprint-1#92-sprint-1-retrospective) retrospective is met. |
| `ruff` configuration | No `pyproject.toml` at the root. |
| Commit convention | Mixed: some commits follow Conventional Commits (`feat:`, `fix:`, `chore:`); others do not (`correction`, `looking for error`). |
| Attribution | Commits are recorded under `jmarmolejo_summa` and `sara-ivasquez`. The Git identity problem noted in Sprint 1 persists. |
| Unrelated modules in the repository | `pgm_osaka_loyalty`, `pgm_extended_fields_osaka`, `pgm_wms_progress` and `rules/` remain at the root. |

## 3.6 Deviations from the plan

Proposed entries for the requirements change log (continues the CH-xx numbering of [Sprint 1](Sprint-1#21-change-log)). All require approval from the team and the PO.

| # | Type | Item | Observed change | Source | Approval status |
|---|---|---|---|---|---|
| CH-06 | Brought forward | FR-11, FR-12, FR-13, FR-14, FR-18 (Sprint 3 in the catalog) | The code includes cleansing, deduplication, duplicate policy, chunks and per-row error isolation. | Commit `feat: async queue jobs…` | Done |
| CH-07 | Brought forward | US-25, US-26 (Sprint 4) | Mapping templates saved and applied automatically. | `import_template.py`, `orchestrator.py` | Done |
| CH-08 | Delivered with changes | US-06, US-07 (Sprint 2) | The LLM agent exists with a universal connector (DeepSeek, Gemini, Anthropic, OpenAI, custom), but it is not the planned scheme: it does not anonymize data and its API key is stored in plain text. | `mapper_llm.py`, `res_config_settings.py` | Done |
| CH-09 | Design change | FR-25 / US-28 | The groups *Smart Importer / User* and *Administrator* are no longer used by the rules; Odoo base groups are used. The acceptance criterion "a user without the group does not see the menu" must be reviewed, since any internal user is authorized. | `security.xml` | Done |
| CH-10 | Parameter | Chunk size | Default value 500 (configurable) versus the 5,000 in the Sprint 0 design. | `res_config_settings.py` | Done |
| CH-11 | Dependency | Asynchrony | `queue_job` was removed from the manifest "to avoid Odoo.sh 500 errors": without it the chunks run synchronously. This conflicts with NFR-01 and with the asynchronous design of Sprint 0. | Commit of 09/05/2026, `__manifest__.py` | Done |
| CH-12 | New | AI-generated template | New flow (`action_ai_prepare_and_upload_template`) that analyzes the whole file and creates a template with mappings, cleansing rules, duplicate criterion and summary. It is not in the backlog. | `import_session.py`, `mapper_llm.py` | Done |
| CH-13 | Repository | Project repository | The code reference is now ODOO-PARSER-0-V3 (no issues or PRs). The backlog (board and issues) stays in the repository ODOO-PARCER-0 by team decision. | Repository | Done |

---

# 4. Up-to-date backlog

**Backlog in the tool:** <https://github.com/users/AdyuerHack/projects/12> (not verifiable without login: `[AGREGAR EVIDENCIA: screenshot of the board and the closed sprint]`).

**Repository issues (verified on 10/12/2026 in [ODOO-PARCER-0](https://github.com/AdyuerHack/ODOO-PARCER-0/issues)):** 15 closed (14 user stories and bug [#29](https://github.com/AdyuerHack/ODOO-PARCER-0/issues/29) "BUG #101 Uploader does not type check") and 14 open. There are 0 Pull Requests. The backlog stays in this repository; the code is in [ODOO-PARSER-0-V3](https://github.com/AdyuerHack/ODOO-PARSER-0-V3).

## 4.1 Status of each user story: issue vs. code

The *Code status* column comes from [3.3](#33-functional-compliance). "Complete (code)" does not mean validated.

| Story | Issue | Assigned (GitHub) | Code status | Alignment |
|---|---|---|---|---|
| US-01 Upload files | Closed | `AdyuerHack` | Complete (code), `test_01` | Consistent |
| US-02 Detect file structure | Closed | `AdyuerHack` | **Partial**: header row fixed at 0 | **Inconsistent**: closed with BUG-03 pending |
| US-03 Preview | Closed | `sara-ivasquez` | Complete (code) | Consistent. Sprint 1 records it as not delivered: correct the wiki |
| US-04 Synonym mapping | Closed | `Vinfante06` | Complete (code), `test_02` | Consistent |
| US-05 Fuzzy mapping | Closed | `Vinfante06` | Complete (code) | Consistent, pending validation |
| US-06 AI agent | **Open** | `AdyuerHack` | Complete in function; privacy gap; `test_03`, `test_04` | Close after anonymizing the data sent to the LLM, or after the PO accepts CH-08 |
| US-07 LLM provider configuration | Closed | `AdyuerHack` | Complete (code) | Consistent (API key in plain text noted) |
| US-08 Original vs. mapped | Closed | `depcito` | Complete (code) | Consistent |
| US-09 Edit mappings | Closed | `chainchair` | Complete (code) | Consistent |
| US-10 Confidence and source | **Open** | `Vinfante06` | Complete (code) | Candidate to close after validating the badge rendering |
| US-11 Ignore columns | Closed | `chainchair` | Complete (code) | Consistent |
| US-12 Simulation (dry run) | Open | `chainchair` | Not evidenced | Consistent |
| US-13 Normalization | Closed | `sara-ivasquez` | Complete (code) | Consistent |
| US-14 Duplicates in the file | Closed | `sara-ivasquez` | Complete (code) | Consistent |
| US-15 Existing contacts | Closed | `triveraEafit` | Complete (code) | Consistent |
| US-16 Duplicate policy | Closed | `triveraEafit` | Complete (code) | Consistent; verify the policy values of the AI flow |
| US-17 Asynchronous processing | Open | No one assigned | Partial (synchronous by default) | Consistent |
| US-18 Chunks | Open | No one assigned | Partial (chunks created, run synchronously) | Consistent |
| US-19 Real-time progress | Open | No one assigned | Partial (counters, no bus) | Consistent |
| US-20 Speed and ETA | Open | No one assigned | Partial (speed yes, ETA no) | Consistent |
| US-21 Manage running jobs | Open | No one assigned | Not evidenced | Consistent |
| US-22 Save valid rows | **Open** | `depcito` | Complete (code) | Candidate to close after a load with invalid rows |
| US-23 Failed rows report | Open | No one assigned | Partial (no download) | Consistent |
| US-24 Automatic retries | Open | No one assigned | Not evidenced | Consistent |
| US-25 Save templates | **Open** | No one assigned | Complete (code) | Candidate to close after validating |
| US-26 Apply templates | **Open** | No one assigned | Complete (code) | Candidate to close after validating |
| US-27 Session history | **Open** | No one assigned | Complete (basic) | Candidate to close; confirm the acceptance criteria |
| US-28 Security groups | Closed | `depcito` | **Partial**: any internal user has access | **Inconsistent**: approve CH-09 or fix |

### Assignees (GitHub) as of 10/12/2026

| GitHub account | Assigned stories | Team member |
|---|---|---|
| `AdyuerHack` | US-01, US-02, US-06, US-07 | Adyuer Ojeda (probable: same name as the repository owner) `[CONFIRMAR]` |
| `sara-ivasquez` | US-03, US-13, US-14 and bug #29 | Sara Vásquez (probable) `[CONFIRMAR]` |
| `Vinfante06` | US-04, US-05, US-10 | Victor Infante (probable) `[CONFIRMAR]` |
| `depcito` | US-08, US-22, US-28 | `[COMPLETAR RESPONSABLE]` |
| `chainchair` | US-09, US-11, US-12 | `[COMPLETAR RESPONSABLE]` |
| `triveraEafit` | US-15, US-16 | `[COMPLETAR RESPONSABLE]` |
| No assignee | US-17, US-18, US-19, US-20, US-21, US-23, US-24, US-25, US-26, US-27 | Pending assignment |

Observations: (1) 18 of the 28 stories have an assignee and 10 have none (the ten open stories from US-17 onward, except US-22). (2) The account `depcito` appears as the one who closed most issues, regardless of the assignee. (3) The commit accounts (`jmarmolejo_summa`, `sara-ivasquez`) do not match the assignees of the stories delivered in the code (the Sprint 2 code was committed by those two accounts, while stories such as US-15/US-16 are assigned to `triveraEafit` and US-08/US-28 to `depcito`). The real authorship of each story cannot be inferred from Git history: `[PENDIENTE DE CONFIRMAR]` with the team. The mapping of each GitHub account to a team member must also be confirmed.

**Summary:** of the 28 stories, 14 are closed and 14 are open. Of the 14 closed, 12 agree with the code and 2 (US-02, US-28) are closed with code gaps. Of the 14 open, 6 already have complete code (US-06 conditional, US-10, US-22, US-25, US-26, US-27) and 8 are correctly open (US-12, US-17, US-18, US-19, US-20, US-21, US-23, US-24).

## 4.2 Inconsistencies to fix

| Finding | Action |
|---|---|
| US-02 and US-28 are closed, but the code covers them only partially. | Reopen them or record the gap explicitly (BUG-03 and CH-09). |
| US-06, US-10, US-22, US-25, US-26 and US-27 are open, but have complete code in the V3 `main` branch. | Update status (e.g. "In `main`, pending validation") and close only when the acceptance criteria are met and a test exists. |
| US-03 is closed, but Sprint 1 records it as not delivered. | Confirm the closing date and correct [Sprint 1](Sprint-1#15-backlog-status) if appropriate. |
| BUG-02, BUG-03 and BUG-04 are described in the wiki but do not exist as issues (only #29 exists). | Create the issues with the `bug` label and link them to their story. |
| The issues of the stories brought forward have no acceptance criteria in the wiki (US-13 to US-26). | Write them in Given/When/Then format before designing their tests. |

| Metric | Value |
|---|---|
| Total stories | 28 |
| Stories with a closed issue | 14 (50 %) |
| Stories with a closed issue and code consistent with it | 12 |
| Open stories with complete code (candidates to close) | 6 |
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
| CP-21 | US-06 | Given a column resolved by neither hash nor fuzzy, the agent proposes a field with `source = llm`. | Enable AI → analyze a file with an ambiguous column. | Proposal with confidence and justification. | Not executed (code: `LLMMapper.map`; related automated test: `test_04`). `[REGISTRAR RESULTADOS DE PRUEBAS]` |
| CP-22 | US-06 | Given an unavailable LLM provider, the session reaches `mapped` without error. | Disable the provider → analyze. | Session `mapped`; column unresolved. | Not executed (code returns `{}` on failure). `[REGISTRAR RESULTADOS DE PRUEBAS]` |

Cases for the stories brought forward (US-13 to US-26) depend on their acceptance criteria being written (see [section 4](#4-up-to-date-backlog)).

## 5.3 Bug report

| ID | Case | Story | Description | Severity | Status | Link |
|---|---|---|---|---|---|---|
| BUG-01 | CP-02 | US-01 | The uploader does not validate the file type. | Major | Closed | [#29](https://github.com/AdyuerHack/ODOO-PARCER-0/issues/29) |
| BUG-02 | — | US-01 | The `ir.sequence` record used to name sessions is missing. | Low | Open |  |
| BUG-03 | CP-05 | US-02 | The header is not detected on a row other than the first. | Low | Open: in V3 `header_row_index` is fixed at 0 |  |
| BUG-04 | CP-18 | US-03 | OWL assets commented out in the manifest. | Major | Fixed in V3 (assets enabled in the manifest) |  |

---

# 6. Automated software testing

## 6.1 Current status (verified)

| Element | Status |
|---|---|
| Test file | `smart_data_importer/tests/test_import_session.py` in `main` (V3). |
| Existing tests | **4**: `test_01_upload_and_validation` (rejects `.pdf`, creates a `.csv` session in `draft`); `test_02_analyze_and_mapping` (analyzes a 4-column CSV; `NIT` and `Correo electronico` map by *hash*); `test_03_ai_json_parsing_and_cleaners` (parses markdown-fenced JSON arrays and objects from the LLM); `test_04_ai_prepare_and_upload_template` (mocked LLM: session reaches `mapped`, template with 4 lines, `NIT` mapping with `source = llm` and confidence 0.98). |
| Framework | Odoo `TransactionCase`, tags `post_install` and `-at_install`. |
| Result of the last run |  |
| Execution on Pull Requests | No (no workflows or PRs). |
| Coverage | Not measured. |
| Tests for cleansing, duplicates, chunks, templates, security, preview | None. |

The master document requirement ("every delivered functionality must have at least **two** automated tests: *happy path* and an alternative flow") **is not met today** for most functionalities: only upload, hash mapping and the AI flow have tests, and none has both the happy path and an alternative flow.

> Technical note: `test_02` checks `target_field_name`; V3 defines it as a related stored field of `target_field_id`, so the test is consistent with the model. Whether the suite passes was not verified (no execution record). `[PENDIENTE DE CONFIRMAR]`

## 6.2 Automated testing strategy

Types used: **U** = unit, **E** = scenarios, **I** = component integration, **F** = full flow, **P** = performance, **G** = golden. The *Status* column distinguishes what exists from what is planned.

| Functionality | Test type | Justification | Happy path | Alternative flow | Status |
|---|---|---|---|---|---|
| US-01 File upload | Integration (`TransactionCase`) | Validates the `import.session` model against the ORM and the extension and size constraints. | A `.csv` file creates a session in `draft`. | `.pdf` and a file over the limit raise `ValidationError`. | Partial: `.pdf` and `.csv` exist in `test_01`; the size limit is missing. |
| US-02 Reading and detection | Unit + Scenarios (`FileReader`) | A pure function from bytes to DataFrame, testable without a database, with several real formats. | `;`-delimited CSV in `latin-1` with header on row 1. | Empty file; header on row 3. | Planned |
| US-04 *Hash* mapping | Unit (`HashMapper`) | Deterministic resolution; allows covering the 23 seeded synonyms. | `NIT → vat`, `Correo electrónico → email`. | Two columns mapped to the same field flag a conflict. | Partial: `test_02` covers *hash*; the conflict is missing. |
| US-05 *Fuzzy* mapping | Unit with a typo dataset | Verifies threshold and scoring with known cases (`direcion`, `Teléfno`). | `direcion → street` with `source = fuzzy`. | Similarity below the threshold stays unresolved; changing the threshold changes the result. | Planned |
| US-06/07 AI mapping | Unit + Integration with a mocked provider | The provider is external and non-deterministic; mocking `_call_llm` isolates parsing and the session flow. | Valid JSON creates the template and mappings with `source = llm`. | Provider failure returns `{}` and the session reaches `mapped`; malformed JSON. | Partial: `test_03` and `test_04` cover parsing and the happy path; failure and timeout cases missing. |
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

Task T7 (progress and time remaining) and the downloadable report of T8 depend on functionality that is currently **partial or not evidenced** (see [3.3](#33-functional-compliance)); tasks T4 and T5 can be tested with the editable mapping list. Testing requires that each feature exists in the version being evaluated.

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
| Product or service | Update the description: the product now includes data cleansing, duplicate detection, chunked processing, mapping templates and the AI agent (level 3 of the mapping engine, multi-provider). Asynchronous queueing requires `queue_job`, which is no longer a declared dependency. | [3.3](#33-functional-compliance) |
| Value proposition | Add the benefits of "reusing templates across customers", "not losing the whole load because of one invalid row" and "AI-generated templates". The privacy message (no data leaves Odoo except anonymized samples sent to the LLM, agreement A5) **is not met by the current code**: either fix the code or change the message. | `import_template.py`, `import_job.py`, `mapper_llm.py` |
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
| Sprint 1 Review and Retrospective | Between 09/21 and 10/12/2026 (1st, reported by the team) | Not recorded | Not recorded | Minutes or recording not yet attached |
| Sprint 2 Planning | Between 09/21 and 10/12/2026 (2nd, reported by the team) | Not recorded | Full team | Minutes or recording not yet attached |
| Weekly with the PO (week 1) | Between 09/21 and 10/12/2026 (3rd, reported by the team) | Not recorded | Team + PO | ![Teams weekly capture, 10/20/2026](evidencias/weekly-2026-10-20-captura-1.png) |
| Weekly with the PO (week 2) | Between 09/21 and 10/12/2026 (4th, reported by the team) | Not recorded | Team + PO | ![Teams weekly capture, 10/20/2026](evidencias/weekly-2026-10-20-captura-2.png) |
| Daily meetings (log) | Between 09/21 and 10/12/2026 (reported by the team) | — | Team | Log not yet attached |
| Test design session (QA) | Between 09/21 and 10/12/2026 (reported by the team) | Not recorded | QA + team | Minutes or recording not yet attached |
| Usability protocol planning | Between 09/21 and 10/12/2026 (reported by the team) | Not recorded | UX + QA | Minutes or recording not yet attached |
| **Weekly "PROYECTO 2 GRUPO 7 WEEKLY" (Microsoft Teams)** | **10/20/2026** (visible in the capture) | At least 53 min 49 s (call timer in the capture) | Adyuer Ojeda Badel, Samuel Serpa Zapa, Tomás Gañán Rivera, Samuel Echeverri Castrillón (the PO and the other members are not visible in the captures) | ![Screenshot 1](evidencias/weekly-2026-10-20-captura-1.png)<br>![Screenshot 2](evidencias/weekly-2026-10-20-captura-2.png)<br>![Screenshot 3](evidencias/weekly-2026-10-20-captura-3.png) |
| Sprint 2 Review (with the client) | Not recorded | Not recorded | Team + PO | No evidence yet |
| Sprint 2 Retrospective | Not recorded | Not recorded | Team | No evidence yet |
| Sprint 3 Planning | Not recorded | Not recorded | Full team | No evidence yet |

### Evidence: weekly meeting of 10/20/2026

Screenshots of the Microsoft Teams call "PROYECTO 2 GRUPO 7 WEEKLY" (Universidad EAFIT), taken on 10/20/2026. To display them in the GitHub wiki, upload the three files from the `evidencias/` folder and keep these relative paths.

![Weekly 10/20/2026 - capture 1: call timer at 53:49 and the date in the taskbar](evidencias/weekly-2026-10-20-captura-1.png)

![Weekly 10/20/2026 - capture 2](evidencias/weekly-2026-10-20-captura-2.png)

![Weekly 10/20/2026 - capture 3](evidencias/weekly-2026-10-20-captura-3.png)

The dates of the first seven rows are a window reported by the team (09/21/2026 to 10/12/2026, in the order shown); the exact day of each meeting is not recorded and must not be presented as a precise date.

**Evidence pending from Sprint 0 and Sprint 1:** signed minutes of agreements A1–A7, story mapping session, public Miro/Canva link, elicitation evidence and prototype acceptance minutes. See [Sprint 1, section 1.4](Sprint-1#14-pending-evidence-carried-over-from-sprint-0).

---

# 10. Sprint review and defense

Attendance is mandatory for all members (absence means a grade of 0.0 for the Sprint).

## 10.1 For the client (Sprint review, pitch style)

| Item | Content to present | Ready |
|---|---|---|
| Sprint goal | `[PENDIENTE DE CONFIRMAR]` (see [2.1](#21-sprint-2-goal)) | ☐ |
| Progress | Mapping cascade (hash, fuzzy, AI), cleansing, duplicates, chunked processing, templates (manual and AI-generated) and preview (see [3.3](#33-functional-compliance)) | ☐ |
| Debts and pending commitments | Real-time monitoring (US-19/20), pause/cancel (US-21), dry run (US-12), retries (US-24), header-row heuristic (US-02), failed-row download (US-23), anonymization of data sent to the LLM, asynchronous processing, test coverage and CI | ☐ |
| Decisions needing the PO | CH-06 to CH-13 ([3.6](#36-deviations-from-the-plan)) | ☐ |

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

Findings from reading the code of V3 `main` (items 1–11 first identified in `dev-base`; confirmed or complemented in V3). The module was not run; each point must be reproduced before opening the corresponding issue.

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
| 12 | The LLM mapper sends header names and up to 5 sample values per column to the provider without masking or anonymization. | `mapper_llm.py` | Personal data leaves Odoo (agreement A5, NFR-19). |
| 13 | The API key is stored in plain text in `ir.config_parameter`; the native Gemini call puts the key in the URL. | `res_config_settings.py`, `mapper_llm.py` | Credential exposure in logs and settings. |
| 14 | `action_ai_prepare_and_upload_template` has no error handling around the LLM call; on failure the session stays in `analyzing`. | `import_session.py` | Sessions stuck without a message. |
| 15 | A chunk that is already `done` can run again; with policy `create` it inserts duplicates. | `import_job.py` | Duplicated contacts on retry. |
| 16 | The AI flow returns the duplicate policies `ignore`/`update`/`block`, while the session uses `skip`/`update`/`create`. | `mapper_llm.py`, `import_session.py` | Policy not applied as intended. `[PENDIENTE DE CONFIRMAR]` |
| 17 | With `queue_job` removed, each chunk runs inside the user's request. | `import_session.py` | Timeouts with large files (NFR-01). |

## 11.2 Risks

| Risk | Impact | Proposed mitigation |
|---|---|---|
| All development is in `main` with no review (0 Pull Requests). | The Definition of Done is not met and the course extras (tests on PR, merge block) are missing. | Work on feature branches with reviewed Pull Requests and protect `main`. |
| Zero Pull Requests and zero CI. | Breaches the Definition of Done and the Sprint 2 extras. | Create a workflow with `ruff` and tests; protect `main`. |
| Minimal automated test coverage. | Worth 30 % of the grade. | Prioritize the tests in the [table in 6.2](#62-automated-testing-strategy). |
| The AI agent sends data to external providers without anonymization. | Breaks agreement A5 and the personal-data requirement (Law 1581 of 2012). | Mask or anonymize before the call, protect the API key field and document the data flow. |
| `queue_job` removed from the manifest. | Processing is synchronous; large files (NFR-01, up to 50 MB) can time out the request. | Decide: restore the dependency with documented installation (NFR-16) or implement a cron-based queue. |

## 11.3 Next steps toward Sprint 3

| # | Action | Owner | Date |
|---|---|---|---|
| 1 | Agree on the Sprint 2 goal and commitment and record deviations CH-06 to CH-13. | `[COMPLETAR RESPONSABLE]` | `[PENDIENTE DE CONFIRMAR]` |
| 2 | Work with feature branches and Pull Requests into `main` with review, and enable branch protection. | `[COMPLETAR RESPONSABLE]` | `[PENDIENTE DE CONFIRMAR]` |
| 3 | Configure `ruff` and a GitHub Actions workflow that runs the tests. | `[COMPLETAR RESPONSABLE]` | `[PENDIENTE DE CONFIRMAR]` |
| 4 | Implement the tests in table 6.2 (minimum two per functionality). | `[COMPLETAR RESPONSABLE]` | `[PENDIENTE DE CONFIRMAR]` |
| 5 | Write acceptance criteria for US-13 to US-26 and update the backlog. | `[COMPLETAR RESPONSABLE]` | `[PENDIENTE DE CONFIRMAR]` |
| 6 | Fix findings 1 to 3 and 7 of the [table in 11.1](#111-technical-debt-and-defects-found-in-the-code-review). | `[COMPLETAR RESPONSABLE]` | `[PENDIENTE DE CONFIRMAR]` |
| 7 | Decide real-time monitoring (US-19/US-20, Odoo Bus), the restoration of asynchronous processing (`queue_job`) and the anonymization of data sent to the LLM. | `[COMPLETAR RESPONSABLE]` | `[PENDIENTE DE CONFIRMAR]` |
| 8 | Run the usability protocol (Sprint 3). | `[COMPLETAR RESPONSABLE]` | `[PENDIENTE DE CONFIRMAR]` |
