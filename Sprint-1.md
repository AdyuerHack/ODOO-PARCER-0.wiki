 **integrative project 2** · deliverable Sprint 1 · MVP Version 1
> **Team:** Samuel Echeverri, Sara Vásquez, Adyuer Ojeda, Tomás Gañán, Victor Infante, Samuel Serpa
> **Repository:** [Repo](https://github.com/AdyuerHack/odoo-parser-0)
> **Project Board:** [Project](https://github.com/users/AdyuerHack/projects/12)
> **Sprint window:** <!-- TODO: start date --> → <!-- TODO: end date -->
> **Deadline:** <!-- TODO -->

---

## index

1. [Ceremonies, Evidence and Backlog Status](#1-ceremonies-evidence-and-backlog-status)
2. [Requirements Update](#2-requirements-update)
3. [Business Case — Version 1](#3-business-case--version-1)
   - [3.1 Business Description](#31-business-description)
   - [3.2 Market Analysis](#32-market-analysis)
   - [3.3 Product or Service](#33-product-or-service)
4. [Functional Test Design and Execution](#4-functional-test-design-and-execution)
5. [Software Quality](#5-software-quality)
6. [MVP V1 Development](#6-mvp-v1-development)
7. [Sprint 2 Planning and Requirement Owners](#7-sprint-2-planning-and-requirement-owners)
8. [Sprint Review and Retrospective](#8-sprint-review-and-retrospective)
9. [Presentation](#9-presentation)

---

# 1. Ceremonies, Evidence and Backlog Status

## 1.1 Sprint 1 Goal

> *"A user can upload a file, view the detected headers, and obtain a deterministic and approximate pre-mapping on `res.partner`, within Odoo."*

**Committed:** 23 story points · **Completed:** <!-- TODO --> · **Carried over:** <!-- TODO -->

## 1.2 Ceremony Evidence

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
| Sprint 1 Review (with client) | <!-- TODO --> | <!-- TODO --> | Team + PO | <!-- TODO: paste meeting link --> |
| Sprint 1 Retrospective | <!-- TODO --> | <!-- TODO --> | Team | <!-- TODO: paste meeting link --> |
| Sprint 2 Planning | <!-- TODO --> | <!-- TODO --> | Full Team | <!-- TODO: paste meeting link --> |

**Evidence folder (recordings, minutes, photos):** <!-- TODO: link -->

## 1.3 Pending Evidence Carried Over from Sprint 0

> Sprint 0 left several evidence cells empty. Close them here so the Sprint 0 section stops losing points.

| Item | Section in Sprint 0 wiki | Status | Link |
|---|---|---|---|
| Signed agreements minutes (A1–A7) | 1.2 Agreements | <!-- TODO --> | <!-- TODO: paste meeting link --> |
| Story Mapping session | 1.3 Ceremonies | <!-- TODO --> | <!-- TODO: paste meeting link --> |
| Sprint 0 Review with client | 1.3 Ceremonies | <!-- TODO --> | <!-- TODO: paste meeting link --> |
| Sprint 0 Retrospective | 1.3 Ceremonies | <!-- TODO --> | <!-- TODO: paste meeting link --> |
| Elicitation evidence (interview, shadowing, doc analysis) | 2.2 Needs assessment | <!-- TODO --> | <!-- TODO: link --> |
| Figma prototype public link | 4.1 Prototype | <!-- TODO --> | <!-- TODO: link --> |
| Miro/Canva Story Map public link | 2.3 Story Mapping | <!-- TODO --> | <!-- TODO: link --> |
| Prototype acceptance minutes (PO signature) | 4.2 Prototype Testing | <!-- TODO --> | <!-- TODO: link --> |

## 1.4 Backlog Status

**Link to backlog in the management tool:** <!-- TODO: link to GitHub Projects -->

| Metric | Value |
|---|---|
| Total stories in backlog | 28 (+ <!-- TODO --> added in Sprint 1) |
| Stories closed in Sprint 1 | <!-- TODO --> |
| Points committed / completed | 23 / <!-- TODO --> |
| Bugs opened in Sprint 1 | <!-- TODO --> |
| Bugs closed in Sprint 1 | <!-- TODO --> |
| Sprint 1 formally closed in the tool | <!-- TODO: Yes / No --> · <!-- TODO: screenshot link --> |

> **Screenshot of the closed sprint / burndown:** <!-- TODO: image -->

---

# 2. Requirements Update

> Only what **changed** with respect to Sprint 0 is recorded here. Everything not listed remains valid as documented in the Sprint 0 wiki.

## 2.1 Change Log

| # | Type | Affected item | Change | Reason / Source | Date | Approved by |
|---|---|---|---|---|---|---|
| CH-01 | <!-- Added / Modified / Removed / Split --> | <!-- FR-xx / US-xx / NFR-xx --> | <!-- TODO: what changed --> | <!-- TODO: PO feedback, technical finding, test result --> | <!-- TODO --> | <!-- TODO --> |
| CH-02 | | | | | | |
| CH-03 | | | | | | |

## 2.2 Updated Functional Requirements Catalog

> Status legend: `Done` = implemented and accepted in Sprint 1 · `In progress` · `Pending` = still in backlog · `Modified` · `New`

| ID | Requirement | Priority | Epic | Sprint | Status |
|---|---|---|---|---|---|
| FR-01 | Upload `.xlsx`, `.xls`, `.csv` files from the Odoo interface. | Must | Ingestion | 1 | <!-- TODO --> |
| FR-02 | Automatically detect header row, delimiter and encoding. | Must | Ingestion | 1 | <!-- TODO --> |
| FR-03 | Preview the first N rows before processing. | Should | Ingestion | 1 | <!-- TODO --> |
| FR-04 | Map columns using a deterministic synonym dictionary. | Must | Mapping Engine | 1 | <!-- TODO --> |
| FR-05 | Apply fuzzy matching (Levenshtein) to unresolved headers. | Must | Mapping Engine | 1 | <!-- TODO --> |
| FR-25 | Restrict access with Odoo security groups and `ir.model.access`. | Must | Security | 1 | <!-- TODO --> |
| FR-06 | Query an LLM agent for ambiguous columns. | Must | Mapping Engine | 2 | Pending |
| FR-07 | Display the level that resolved each mapping and its confidence score. | Must | Transparency | 2 | Pending |
| FR-08 | Manually correct any assignment before confirming. | Must | Human-in-the-loop | 2 | Pending |
| FR-09 | Mark a column as "ignore". | Must | Human-in-the-loop | 2 | Pending |
| FR-10 | Show original and transformed data side by side. | Must | Human-in-the-loop | 2 | Pending |
| FR-11 | Normalize and validate email, phone, document, country, casing. | Must | Cleansing | 3 | Pending |
| FR-12 | Detect duplicates within the file and against Odoo. | Must | Cleansing | 3 | Pending |
| FR-13 | Choose duplicate policy: skip, update, create. | Should | Cleansing | 3 | Pending |
| FR-14 | Split large files into chunks processed as async jobs. | Must | Scalability | 3 | Pending |
| FR-15 | Publish real-time progress via Odoo Bus, without polling. | Must | Monitoring | 3 | Pending |
| FR-16 | Control Tower with active/queued/completed sessions, rate and ETA. | Must | Monitoring | 3 | Pending |
| FR-17 | Pause, resume or cancel an ongoing load. | Should | Monitoring | 4 | Pending |
| FR-18 | Isolate errors per record inside a chunk. | Must | Robustness | 3 | Pending |
| FR-19 | Automatic retry of jobs failing for transient causes. | Should | Robustness | 4 | Pending |
| FR-20 | Downloadable report of failed rows with reason. | Must | Robustness | 3 | Pending |
| FR-21 | Save a validated mapping as a reusable template. | Should | Templates | 4 | Pending |
| FR-22 | Auto-apply an existing template on a known header structure. | Should | Templates | 4 | Pending |
| FR-23 | Traceability log per session. | Must | Audit | 4 | Pending |
| FR-24 | Configure LLM provider, API key and chunk size. | Must | Configuration | 2 | Pending |
| FR-26 | Dry run without writing to the database. | Could | Human-in-the-loop | 4 | Pending |
| FR-27 | <!-- TODO: requirement discovered during Sprint 1 --> | | | | New |
| FR-28 | <!-- TODO: requirement discovered during Sprint 1 --> | | | | New |

## 2.3 Non-functional Requirements Touched in Sprint 1

| ID | Requirement | How it was addressed in Sprint 1 | Evidence |
|---|---|---|---|
| NFR-02 | No UI operation blocks the HTTP thread > 2 s | <!-- TODO --> | <!-- TODO --> |
| NFR-08 | Credentials never in code or repository | Secret scanning enabled in CI; no key committed | <!-- TODO: CI run link --> |
| NFR-09 | Access controlled by groups and record rules | US-28 implemented | <!-- TODO: test link --> |
| NFR-15 | `ruff` / `pylint-odoo` clean, ≥ 70 % coverage in services | <!-- TODO: coverage % --> | <!-- TODO: CI report --> |
| NFR-16 | Installs as a standard addon on a clean database | <!-- TODO --> | <!-- TODO: CI job --> |

---

# 3. Business Case — Version 1

> Per the Sprint 1 master document, only sections 1, 2 and 3 of the Business Case are developed in this delivery.

## 3.1 Business Description

### The Business

<!-- TODO: 1–2 paragraphs. Suggested content:
- Who the business serves: Odoo implementation partners, consultancies and companies migrating to Odoo 19.
- What is sold: a native Odoo addon (one-time license or per-implementation) that removes manual data homologation.
- Where it lives commercially: Odoo Apps Store and/or direct sale to implementation partners.
- Relationship with the PO (Jesús Alberto Pérez de la Hoz, Odoo) and the academic context.
-->

**Business model (draft):**

| Item | Definition |
|---|---|
| Type of business | <!-- TODO: software product / addon --> |
| Distribution channel | <!-- TODO: Odoo Apps Store, partners, direct --> |
| Revenue model | <!-- TODO: one-time addon license per database, per-implementation fee, support plan --> |
| Main cost drivers | LLM token consumption, maintenance across Odoo versions, support |
| Key partners | Odoo S.A., Odoo implementation partners, LLM provider |

### Mission

<!-- TODO: one sentence, long-term direction. Example seed:
"Eliminate manual data homologation in ERP migrations, giving any functional user the ability to load clean, reliable data into Odoo without depending on technical staff." -->

### Vision

<!-- TODO: one sentence, 3–5 year horizon. Example seed:
"To be the standard data ingestion layer for the Odoo ecosystem, extending from contacts to any model, and learning from every correction a user makes." -->

### Value Proposition (statement)

<!-- TODO: one paragraph tying mission + product. Anchor on: native to Odoo, explainable AI, mandatory human validation, asynchronous scale. -->

## 3.2 Market Analysis

### Market Research

> Requirement: depth, breadth, and **reliable, up-to-date sources with consultation date**.

| # | Finding / Figure | Value | Source | Consulted on |
|---|---|---|---|---|
| 1 | Number of Odoo users worldwide | <!-- TODO --> | <!-- TODO: odoo.com official --> | <!-- TODO --> |
| 2 | Number of Odoo partners in Colombia / LATAM | <!-- TODO --> | <!-- TODO: Odoo partner directory --> | <!-- TODO --> |
| 3 | Share of an ERP project spent on data migration | <!-- TODO --> | <!-- TODO: consultancy report --> | <!-- TODO --> |
| 4 | Typical cost of poor data quality per year | <!-- TODO --> | <!-- TODO: Gartner / IBM figure --> | <!-- TODO --> |
| 5 | ERP implementation failure rate attributable to data issues | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| 6 | Data onboarding / data prep market size and CAGR | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| 7 | Measured internal baseline: hours per file today (2–5 h) | From PO interview | Sprint 0 elicitation | <!-- TODO --> |

> These are the figures to quote in the presentation: the master document requires statistics that back the problem.

### Market Segmentation

| Segment | Description | Size / Volume | Specific Need | Priority for us |
|---|---|---|---|---|
| **S1. Odoo implementation partners** | Consultancies migrating several clients per year to Odoo. | <!-- TODO --> | Reuse mappings across clients; cut migration hours. | High |
| **S2. SMEs already running Odoo** | Companies receiving third-party files (distributors, fairs, chambers of commerce). | <!-- TODO --> | Recurring loads without IT help. | High |
| **S3. Large companies with dedicated IT** | Have data teams and ETL tooling. | <!-- TODO --> | Native, auditable integration inside the ERP. | Medium |
| **S4. Odoo Community / developers** | Install addons from the Apps Store. | <!-- TODO --> | Free/low-cost extensible module. | Low |

### Target Customers

> Reuse and deepen the Sprint 0 user types with behavioural insight.

| Customer | Profile | Behaviour / Preferences | Insight | Pain we remove |
|---|---|---|---|---|
| **Data Analyst / Administrative Assistant** | Excel-proficient, does not code. | Works file by file; keeps personal "cheat sheets" of column equivalences; distrusts automation that cannot be reviewed. | Will accept AI only if they can see and override the decision. | 2–5 h of manual mapping per file. |
| **Odoo Implementation Consultant** | Technical-functional, per-project work. | Repeats the same migration ritual per client; bills hours. | Values reusable templates over raw speed. | Repeating identical mappings for every client. |
| **Odoo Administrator / IT** | Technical, occasional user. | Concerned about credentials, permissions and server load. | Adoption blocked if the module can hang production. | Blocking imports and uncontrolled API keys. |
| **Commercial Manager / Data Owner** | Consumes results, does not operate. | Judges the tool by the state of the contacts database. | Duplicates are the visible symptom of failure. | Dirty, duplicated customer data. |

**Buyer vs. user:** <!-- TODO: who pays (partner/IT manager) vs. who uses (analyst) and how that shapes the pitch. -->

## 3.3 Product or Service

### Product Description

**Odoo Multi-Format Data Importer** — a native Odoo 19 module that turns a raw Excel/CSV file into clean `res.partner` records through an AI-assisted ETL pipeline with mandatory human validation.

| Feature | What it does | Customer problem it solves | Status |
|---|---|---|---|
| Multi-format ingestion | Reads `.xlsx`, `.xls`, `.csv`; detects header row, delimiter and encoding. | Files arrive in inconsistent shapes and break the native importer. | Sprint 1 |
| Cascading mapping (hash → fuzzy → LLM) | Resolves obvious columns in O(1), tolerates typos, and reasons only over what is left. | Manual column-by-column assignment. | Sprint 1 (L1–L2) / Sprint 2 (L3) |
| Explainability | Shows source badge and confidence score per column. | AI as a black box is not trusted with customer data. | Sprint 2 |
| Human-in-the-loop | Original vs. mapped side by side, manual override, ignore column. | Wrong mappings are expensive and hard to reverse. | Sprint 2 |
| Cleansing and deduplication | Normalizes email, phone, document, country; detects duplicates. | Dirty and duplicated contact base. | Sprint 3 |
| Asynchronous chunked processing | Queued jobs, no blocked interface. | Native importer fails and blocks on large files. | Sprint 3 |
| Control Tower | Real-time progress, rate and ETA over Odoo Bus. | The user is blind during a long load. | Sprint 3 |
| Templates and audit | Reusable validated mappings; full session traceability. | Repeating work and no accountability. | Sprint 4 |

### Value Proposition

| Benefit | Evidence / Metric |
|---|---|
| Cuts homologation time from 2–5 h per file to under 10 minutes | NFR-11, measured in the usability test |
| Never a black box: every automatic decision shows its origin and confidence | NFR-12, agreement A4 |
| Lives inside Odoo: no extra subscription, no data leaving the ERP | Competitor analysis, Sprint 0 |
| Scales to 100,000 records without blocking the ERP | NFR-01, NFR-03 |
| Nothing is written without explicit human confirmation | Agreement A4 |

**Differentiation vs. competitors** (Odoo `base_import`, Flatfile, OneSchema, Talend/Alteryx): see the Sprint 0 competitor table. Update prices before the presentation.

| Competitor | Price checked on | Current figure | Source |
|---|---|---|---|
| Flatfile | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| OneSchema | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| Talend / Alteryx | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |

---

# 4. Functional Test Design and Execution

**Owner:** Samuel Serpa (QA / Testing Engineer)
**Test cases in the management tool:** <!-- TODO: link to the Test / Issue view -->
**Test design session evidence:** <!-- TODO: paste meeting link -->

## 4.1 Test Strategy

| Item | Definition |
|---|---|
| Scope | Manual functional testing of the 6 stories committed to Sprint 1 |
| Technique | Black-box, derived directly from each acceptance criterion (Given–When–Then) |
| Environment | Odoo 19 + PostgreSQL 15, clean database, module installed from the repo branch <!-- TODO --> |
| Test data | 3 real anonymized client files provided by the PO (agreement A2) + synthetic edge-case files |
| Entry criterion | Story marked *ready for test* in the board, deployed in the test environment |
| Exit criterion | 100 % of designed test cases executed; no open blocking/critical bugs |
| Bug traceability | Every failure opens an issue labelled `bug` linked to its story and test case |

## 4.2 Traceability Matrix (Story → Acceptance Criterion → Test Case)

| Story | Acceptance Criterion | Test Case | Result | Bug |
|---|---|---|---|---|
| US-01 | AC1: valid `.xlsx` creates session in `draft` | CP-01 | <!-- TODO --> | <!-- TODO --> |
| US-01 | AC2: unsupported extension is rejected | CP-02 | <!-- TODO --> | |
| US-01 | AC3: oversized file is rejected indicating the limit | CP-03 | <!-- TODO --> | |
| US-02 | AC1: `latin-1` CSV with `;` reads without corrupt characters | CP-04 | <!-- TODO --> | |
| US-02 | AC2: header on row 3 is detected | CP-05 | <!-- TODO --> | |
| US-02 | AC3: empty file reports the issue without unhandled exception | CP-06 | <!-- TODO --> | |
| US-03 | AC1: first 10 rows and headers displayed | CP-07 | <!-- TODO --> | |
| US-03 | AC2: file with fewer than 10 rows shows all without error | CP-08 | <!-- TODO --> | |
| US-04 | AC1: `NIT` → `vat`, confidence 1.0, source `hash` | CP-09 | <!-- TODO --> | |
| US-04 | AC2: `Correo electrónico` → `email` | CP-10 | <!-- TODO --> | |
| US-04 | AC3: two columns to the same field flags a conflict | CP-11 | <!-- TODO --> | |
| US-05 | AC1: `direcion` → `street`, source `fuzzy`, visible score | CP-12 | <!-- TODO --> | |
| US-05 | AC2: below threshold stays *unresolved* | CP-13 | <!-- TODO --> | |
| US-05 | AC3: changing the threshold changes the result | CP-14 | <!-- TODO --> | |
| US-28 | AC1: user without groups sees no menu and is blocked by URL | CP-15 | <!-- TODO --> | |
| US-28 | AC2: *User* group sees only its own sessions | CP-16 | <!-- TODO --> | |
| US-28 | AC3: *Administrator* group sees all and reaches configuration | CP-17 | <!-- TODO --> | |

## 4.3 Test Case Detail

> Template — replicate for CP-01 … CP-17. Each one must also exist as an item linked to its story in the management tool.

### CP-01 — Create a session from a valid XLSX

| Field | Content |
|---|---|
| Related story | US-01 |
| Acceptance criterion | Given I am authenticated with import permissions, when I select an `.xlsx` file, then an `import.session` is created in `draft` and the file name is shown |
| Preconditions | User in group *Smart Importer / User*; module installed; file `clientes_demo.xlsx` (500 rows) available |
| Steps | 1. Log into Odoo · 2. Open *Smart Importer → New Import* · 3. Attach `clientes_demo.xlsx` · 4. Save |
| Test data | `clientes_demo.xlsx` |
| Expected result | Session created in state `draft`; file name visible; no error dialog |
| Actual result | <!-- TODO --> |
| Status | <!-- Passed / Failed / Blocked --> |
| Executed by / date | <!-- TODO --> |
| Evidence | <!-- TODO: screenshot / recording link --> |
| Bug | <!-- TODO: issue id if failed --> |

### CP-02 — Reject an unsupported extension

| Field | Content |
|---|---|
| Related story | US-01 |
| Acceptance criterion | Given I upload an unsupported extension, when I save, then a clear error is shown and no session is created |
| Preconditions | Same as CP-01; file `manual.pdf` available |
| Steps | 1. *New Import* · 2. Attach `manual.pdf` · 3. Save |
| Expected result | Blocking message naming the accepted formats; no `import.session` record created |
| Actual result | <!-- TODO --> |
| Status | <!-- TODO --> |
| Executed by / date | <!-- TODO --> |
| Evidence | <!-- TODO --> |
| Bug | <!-- TODO --> |

<!-- TODO: replicate the block above for CP-03 … CP-17 -->

## 4.4 Execution Summary

| Story | Cases designed | Executed | Passed | Failed | Blocked | Bugs opened |
|---|---|---|---|---|---|---|
| US-01 | 3 | <!-- TODO --> | | | | |
| US-02 | 3 | | | | | |
| US-03 | 2 | | | | | |
| US-04 | 3 | | | | | |
| US-05 | 3 | | | | | |
| US-28 | 3 | | | | | |
| **Total** | **17** | | | | | |

**Execution evidence:** <!-- TODO: link to test run, screenshots or recording -->

## 4.5 Bug Report

> Every bug must exist as an issue in the management tool, labelled `bug` and linked to its story and test case.

| Bug ID | Test case | Story | Description | Severity | Priority | Status | Assignee | Link |
|---|---|---|---|---|---|---|---|---|
| BUG-01 | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- Blocker/Critical/Major/Minor --> | <!-- TODO --> | <!-- Open/In progress/Fixed/Closed --> | <!-- TODO --> | <!-- TODO: issue link --> |
| BUG-02 | | | | | | | | |

**HU ↔ CP ↔ Bug logical connection:** every test case above derives from one acceptance criterion of one story, and every bug references the case that revealed it. No test exists that is not traceable to a requirement.

---

# 5. Software Quality

## 5.1 Naming Standards

| Scope | Standard | Convention | Reference |
|---|---|---|---|
| Python (Odoo) | OCA Guidelines + PEP 8 | `snake_case` for methods/variables/fields, `PascalCase` for classes, private methods prefixed `_` | <!-- TODO: link OCA guidelines --> |
| Odoo models | Odoo convention | `import.session`, `import.job`, dot-separated lowercase | <!-- TODO: link Odoo docs --> |
| Odoo files | OCA structure | `models/`, `services/`, `views/`, `security/`; file named after the model (`import_session.py`) | <!-- TODO --> |
| XML ids | Odoo convention | `<model>_<type>_<purpose>` e.g. `import_session_view_form` | <!-- TODO --> |
| JavaScript / OWL | Odoo JS guidelines + ES6 | `camelCase` for variables/functions, `PascalCase` for components, one component per folder | <!-- TODO --> |
| SCSS | Odoo web design system | `o_sdi_` prefix for module classes to avoid collisions | <!-- TODO --> |
| Branches | <!-- TODO: strategy chosen below --> | `feat/US-01-file-upload`, `fix/BUG-02-encoding` | — |
| Commits | Conventional Commits | `feat(importer): add multi-format table support` | <!-- TODO --> |

**Justification:** <!-- TODO: 3–5 lines. Why OCA/PEP 8 rather than an in-house convention: the module must be readable by any Odoo developer, publishable to the Apps Store, and lintable by existing tooling. -->

## 5.2 Static Code Analysis

| Tool | Purpose | Configuration | Config file | Enforces naming? | Auto-fix? |
|---|---|---|---|---|---|
| `ruff` | Linter + formatter for Python | <!-- TODO: rule set, e.g. E,F,I,N,UP --> | `pyproject.toml` / `ruff.toml` | Yes (`N` rules) | Yes (`ruff format`) |
| `pylint-odoo` | Odoo-specific checks (manifest, XML ids, ORM misuse) | <!-- TODO: recommended/strict --> | `.pylintrc` | Partially | No |
| `ESLint` + `Prettier` | JavaScript / OWL | <!-- TODO --> | <!-- TODO --> | Yes | Yes (Prettier) |
| <!-- TODO: security tool --> | Dependency and secret scanning | <!-- TODO: e.g. `bandit`, `pip-audit`, GitHub secret scanning / Dependabot --> | <!-- TODO --> | — | — |

**Justification of the choice and configuration:** <!-- TODO: why ruff over flake8+isort+black (single fast tool, one config), why pylint-odoo is still needed (Odoo-specific rules ruff does not know). -->

**Configuration files in the repo:** <!-- TODO: links to `pyproject.toml`, `.pylintrc`, `.eslintrc` -->

**Current result:**

| Metric | Value | Evidence |
|---|---|---|
| `ruff` errors | <!-- TODO --> | <!-- TODO: CI run link --> |
| `pylint-odoo` score | <!-- TODO --> | <!-- TODO --> |
| Formatter applied to the whole codebase | <!-- TODO: Yes/No --> | <!-- TODO --> |
| Test coverage (service layer) | <!-- TODO: % --> | <!-- TODO --> |

> **Extra points:** naming enforced by the linter (`ruff` `N` rules) and automatic formatting (`ruff format` / Prettier). Confirm both are active in CI.

## 5.3 Branching Strategy

**Chosen strategy:** <!-- TODO: GitHub Flow / GitFlow / Trunk Based Development -->

| Branch | Purpose | Merges into | Protection |
|---|---|---|---|
| `main` | Always deployable | — | Protected: PR + 1 approval + green pipeline |
| <!-- TODO: develop? --> | | | |
| `feat/US-xx-...` | One story | <!-- TODO --> | — |
| `fix/BUG-xx-...` | One bug | <!-- TODO --> | — |

**Justification:** <!-- TODO: why this fits a 6-person team on a 2-week sprint cadence with a single deployable module. -->

**Reference:** <!-- TODO: link to the strategy documentation -->

## 5.4 Continuous Integration Pipeline

**Pipeline file:** `.github/workflows/<!-- TODO -->.yml` · **Link:** <!-- TODO -->

| Stage | What it runs | Blocks merge? |
|---|---|---|
| Lint | `ruff check` + `ruff format --check` | <!-- TODO: Yes/No --> |
| Odoo lint | `pylint-odoo` | <!-- TODO --> |
| Tests | `pytest` / `odoo-bin --test-enable` on a clean database | <!-- TODO --> |
| Install check | Module installs on a fresh DB (NFR-16) | <!-- TODO --> |
| Security | Secret scanning / dependency audit | <!-- TODO --> |

**Branch protection rules configured:** <!-- TODO: Yes/No --> — merge blocked until the pipeline is green **and** the PR has at least one peer approval.

**Evidence:** <!-- TODO: screenshot of a green run and of a blocked PR -->

## 5.5 Security and Vulnerability Analysis

| Tool | Scope | Status | Findings |
|---|---|---|---|
| <!-- TODO: Dependabot --> | Python/JS dependencies | <!-- TODO --> | <!-- TODO --> |
| <!-- TODO: secret scanning --> | Repository history | <!-- TODO --> | <!-- TODO --> |
| <!-- TODO: bandit / CodeQL --> | Source code | <!-- TODO --> | <!-- TODO --> |

---

# 6. MVP V1 Development

**Repository:** <!-- TODO: link --> · **Sprint 1 branch/tag:** <!-- TODO --> · **Demo recording:** <!-- TODO: paste link -->

## 6.1 Functional Compliance

| Story | Description | Points | Assignee | Status | PR | Demo timestamp |
|---|---|---|---|---|---|---|
| US-01 | Upload Excel/CSV file from Odoo | 3 | Adyuer Ojeda | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| US-02 | Automatic detection of headers, delimiter, encoding | 5 | Adyuer Ojeda | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| US-03 | Preview of the first rows | 2 | Sara Vásquez | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| US-04 | Deterministic mapping using synonym dictionary | 5 | Victor Infante | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| US-05 | Fuzzy matching with Levenshtein distance | 5 | Victor Infante | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| US-28 | Security groups and `ir.model.access` | 3 | Samuel Echeverri | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| | **Total** | **23** | | | | |

**Definition of Done check** (per Sprint 0 DoD): PR approved by ≥ 1 reviewer · acceptance criteria met · tests green in CI · no linter warnings · wiki updated · demonstrated in the review.

| Story | PR approved | AC met | CI green | No lint warnings | Wiki updated | Accepted in review |
|---|---|---|---|---|---|---|
| US-01 | <!-- ☐ --> | | | | | |
| US-02 | | | | | | |
| US-03 | | | | | | |
| US-04 | | | | | | |
| US-05 | | | | | | |
| US-28 | | | | | | |

## 6.2 What Was Built

| Component (from architecture) | Implemented in Sprint 1 | Notes |
|---|---|---|
| C4 Controllers / RPC | <!-- TODO: partial --> | Upload endpoint and permission validation |
| C5 Pipeline Orchestrator | <!-- TODO --> | `run_premapping` for levels 1–2 only |
| C6 File Reader / Sniffer | <!-- TODO --> | `pandas`, `chardet`, `csv.Sniffer` |
| C7 Hash Mapper | <!-- TODO --> | `mapping.registry` seeded ES/EN |
| C8 Fuzzy Mapper | <!-- TODO --> | `rapidfuzz`, configurable threshold |
| C1 Import Dashboard (UI) | <!-- TODO: preview only --> | Preview table (US-03) |
| C16 Security & Config | <!-- TODO --> | Groups, `ir.model.access.csv`, record rule |
| C18 CI/CD | <!-- TODO --> | Lint + tests workflow |
| C9 LLM Agent · C10 Cleaner · C11–C14 queues/bus | Not started | Sprints 2–3 |

## 6.3 Technical Management of the Development

| Item | Evidence |
|---|---|
| Commits follow Conventional Commits | <!-- TODO: link to commit history --> |
| Work done through PRs with review | <!-- TODO: link to merged PRs --> |
| Branch naming follows the strategy | <!-- TODO --> |
| Repository contains all MVP code | <!-- TODO --> |
| Number of commits / PRs in Sprint 1 | <!-- TODO --> |
| Contributions per team member | <!-- TODO: link to insights/contributors --> |

## 6.4 Technical Debt and Carry-over

| # | Item | Reason it was not finished | Moved to |
|---|---|---|---|
| 1 | <!-- TODO --> | <!-- TODO --> | Sprint 2 |
| 2 | | | |

---

# 7. Sprint 2 Planning and Requirement Owners

**Sprint 2 Goal (draft):** <!-- TODO. Suggested: *"The analyst sees the AI proposal with its source and confidence, and can correct or ignore any column before confirming."* -->

**Sprint 2 window:** <!-- TODO --> → <!-- TODO --> · **Capacity:** <!-- TODO --> · **Commitment:** <!-- TODO --> points

## 7.1 Requirement Owners for Sprint 2

> This is the table the Sprint 1 delivery asks for: **who resolves each upcoming requirement**.

| Requirement | Story | Description | Points | Owner (developer) | Support | Reviewer (PR) | Test owner |
|---|---|---|---|---|---|---|---|
| FR-06 | US-06 | LLM agent proposes a field for ambiguous columns using a value sample | 13 | Adyuer Ojeda | Victor Infante | Victor Infante | Samuel Serpa |
| FR-24 | US-07 | Configure LLM provider, API key and chunk size | 3 | Samuel Echeverri | Adyuer Ojeda | Adyuer Ojeda | Samuel Serpa |
| FR-10 | US-08 | Original vs. mapped data side by side | 8 | Sara Vásquez | Tomás Gañán | Victor Infante | Samuel Serpa |
| FR-08 | US-09 | Manually correct a proposed assignment | 5 | Sara Vásquez | Tomás Gañán | Adyuer Ojeda | Samuel Serpa |
| FR-07 | US-10 | Show confidence score and deciding engine per column | 3 | Tomás Gañán | Sara Vásquez | Victor Infante | Samuel Serpa |
| FR-09 | US-11 | Mark a column as "ignore" | 2 | Sara Vásquez | — | Adyuer Ojeda | Samuel Serpa |
| — | — | Test design and execution for Sprint 2 | — | Samuel Serpa | Full team | Samuel Echeverri | — |
| — | — | Ceremony facilitation, evidence and PO liaison | — | Samuel Echeverri | — | — | — |
| — | — | Architecture review and component boundaries | — | Victor Infante | — | — | — |
| | | **Total (development)** | **34** | | | | |

> Adjust the total against the real capacity before committing; 34 points against a 23-point Sprint 1 velocity is likely too much. Candidate to defer: US-06 split into *prompt + provider integration* and *integration into the cascade*.

## 7.2 Story Detail for Sprint 2

> Same format as Sprint 0: tasks, acceptance criteria, estimate, assignee. Fill in during Sprint 2 Planning.

### US-06 — LLM agent for ambiguous columns

> **As** a data analyst, **I want** an AI agent to propose the correct field for ambiguous columns, **so that** I do not have to map them by hand.

**Tasks**

- [ ] Define the `llm_providers/` interface (Strategy pattern) with at least one concrete provider.
- [ ] Build the versioned prompt: column name + N sample values + list of still-available Odoo fields.
- [ ] Parse the response into `target_field`, `confidence`, `llm_reasoning`.
- [ ] Timeout, retry and degradation to *unresolved* if the provider fails (NFR-04).
- [ ] Log token consumption per session (NFR-17).
- [ ] Anonymize / bound the sample sent (NFR-07).

**Acceptance Criteria**

- **Given** a column not resolved by hash or fuzzy, **when** the pre-mapping runs, **then** the agent proposes a field with `source = 'llm'`, a confidence score and a justification.
- **Given** the LLM provider is unavailable, **when** the pre-mapping runs, **then** the session completes with levels 1–2 and the column stays *unresolved*, without raising an error.
- **Given** an already-assigned field, **when** the agent is queried, **then** that field is not offered as a candidate.

**Estimate:** 13 points · **Owner:** Adyuer Ojeda

<!-- TODO: replicate for US-07 … US-11 -->

## 7.3 Requirement Owners Beyond Sprint 2 (indicative)

| Sprint | Requirements | Main owner |
|---|---|---|
| Sprint 3 | FR-11, FR-12, FR-14, FR-15, FR-16, FR-18, FR-20 (cleansing, queues, Control Tower) | Adyuer Ojeda (backend/queues) · Sara Vásquez (Control Tower UI) |
| Sprint 4 | FR-13, FR-17, FR-19, FR-21, FR-22, FR-23, FR-26 (policies, templates, audit, dry run) | Victor Infante · Samuel Echeverri |

---

# 8. Sprint Review and Retrospective

## 8.1 Sprint Review (with the client)

| Item | Content |
|---|---|
| Date | <!-- TODO --> |
| Attendees | <!-- TODO --> |
| Meeting link | <!-- TODO: paste meeting link --> |
| Sprint goal presented | <!-- TODO: met / partially met --> |
| Demonstrated | <!-- TODO --> |
| Pending / debt shown | <!-- TODO --> |
| PO feedback | <!-- TODO --> |
| PO acceptance | <!-- TODO: Yes / Yes with observations / No --> |
| Acceptance evidence (signature, email) | <!-- TODO: link --> |

## 8.2 Sprint 1 Retrospective

**Meeting link:** <!-- TODO: paste meeting link -->

| Team member | Role | What went well | What to improve | Actions for Sprint 2 |
|---|---|---|---|---|
| Samuel Echeverri | Scrum Master | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| Victor Infante | Architect | | | |
| Samuel Serpa | QA / Testing | | | |
| Adyuer Ojeda | Backend | | | |
| Sara Vásquez | Frontend | | | |
| Tomás Gañán | UX / UI | | | |

**Agreed team actions:**

| # | Action | Owner | Due |
|---|---|---|---|
| 1 | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
| 2 | | | |

---

# 9. Presentation

**Slides:** <!-- TODO: link --> · **Review recording (client):** <!-- TODO: paste meeting link --> · **Professor session:** <!-- TODO: paste meeting link -->

## 9.1 For the Client — Sprint Review (pitch)

1. Sprint 1 goal and whether it was met.
2. Live demo: upload → detection → preview → deterministic and fuzzy pre-mapping.
3. Progress against the roadmap.
4. Debt and pending items, with the sprint they move to.
5. What comes in Sprint 2 and what we need from the PO (real files, LLM budget, decisions).

## 9.2 For the Professor

| Area | Content | Presenter | Time |
|---|---|---|---|
| Code development | Demo of the Sprint 1 MVP functionality | <!-- TODO --> | <!-- TODO --> |
| Business case | Executive summary: business, market, product and value proposition | <!-- TODO --> | <!-- TODO --> |
| Functional testing | How cases were designed, which case per story, how many bugs were reported | Samuel Serpa | <!-- TODO --> |
| Software quality | Technical demo: linter run, CI pipeline, blocked PR, branching strategy | <!-- TODO --> | <!-- TODO --> |

> **Reminder:** attendance at the presentation is mandatory for every member. An absent member scores 0.0 for the whole sprint.

---

## Appendix — Meeting Links Registry

> Single place to collect every recording/minute link. Copy each one into its section above as well.

| # | Meeting | Type | Date | Participants | Link |
|---|---|---|---|---|---|
| M-01 | <!-- TODO --> | <!-- Planning / Weekly / Daily / Refinement / Review / Retro / Technical --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO: paste link --> |
| M-02 | | | | | |
| M-03 | | | | | |
| M-04 | | | | | |
| M-05 | | | | | |
| M-06 | | | | | |
| M-07 | | | | | |
| M-08 | | | | | |
