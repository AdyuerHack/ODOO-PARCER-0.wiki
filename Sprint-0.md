# Odoo Multi-Format Data Importer

> **integrative project 2** · deliverable Sprint 0 ·
> **Team:** Samuel Echeverri, Sara Vasquez, Adyuer Ojeda, Tomas Gañán, Victor Infante, Samuel Serpa
> **Repository:** [Repo](https://github.com/AdyuerHack/odoo-parser-0)
> **Project Board (GitHub Projects):** 
> **Deadline:** 5/08/2026

---

## index

1. [Repositories, Wiki, Agreements and Ceremonies](#1-repositories-wiki-agreements-and-ceremonies)
2. [product definition](#2-product-definition)
   - [2.1 Project Overview](#21-Project-Overview)
   - [2.2 Needs assessment](#22-Needs-assessment)
   - [2.3 User Story Mapping and Backlog](#23-User-Story-Mapping-and-Backlog)
3. [Architectural Design](#3-Architectural-Design)
4. [Interface Design (Mockups)](#4-Interface-Design-mockups)
---

---

# 1. Repositories, Wiki, Agreements and Ceremonies

## 1.1 Repositories

| Resource | URL | Description |
|---|---|---|
| Repository | <!-- TODO --> | Module Odoo 19 `Multi_format_data_importer` |
| Wiki | <!-- TODO --> | Project Docs (this wiki) |
| project Board | <!-- TODO --> | GitHub Projects: backlog, sprints and tasks |
| Evidence folder | <!-- TODO --> | Minutes, recordings and photos of ceremonies |
| Mockup (Figma) | <!-- TODO --> | Interactive Mockup  |
| Story Mapping (Miro/Canva) | <!-- TODO --> | User story map |


### Commits Convention (Conventional Commits)

```text
<type>(<scope>): <short commit title >

<short description or bullet points if more than a change>

types: feat | fix | docs | refactor | test | chore
examples: 

feat(importer): add multi-format table support

The system now accepts CSV, Excel, and JSON input formats.
This change was necessary to support legacy data sources
from various customer ERP systems.


fix(parser): handle empty CSV files

docs(readme): update installation instructions
```

### Definition of Done (DoD)

A story is considered finished when:

1. The code is in development via a pull request approved by at least one reviewer.
2. It meets all story acceptance criteria.
3. It has unit tests that pass in CI (GitHub Actions).
4. It does not introduce any linter warnings (`pylint-odoo` / `ruff`).
5. The associated documentation is up-to-date on the wiki.
6. It was demonstrated and accepted in the Sprint Review.

### Definition of Ready (DoR)

A story enters the sprint when it has a description in the format "As... I want... for...", acceptance criteria, point estimate, assigned responsible party, and identified dependencies.

## 1.2 Agreements with the Client / Product Owner

**Product Owner:** Jesús Alberto Pérez de la Hoz from Odoo

### Decision Log

| # | Agreement | Owner | Status |
|---|-----------|-------|--------|
| A1 | The MVP scope is limited to the import of **accounting** (`res.partner`). Other models are out of scope for Sprints 0–4. | Team + PO | Accepted |
| A2 | The customer provides at least **3 real anonymized files** (Excel/CSV) as guide data. | PO | Accepted |
| A3 | Follow-up meetings with the PO every week on Saturdays at 1pm utc-5 | Team + PO | Accepted |
| A4 | The system **never** writes to production without explicit human confirmation (human-in-the-loop). | Team | Accepted |
| A5 | Customer data used in testing will be anonymized; no real personal data is sent to the LLM provider. | Team | Accepted |
| A6 | The Official communication channel is Teams and the Expected response time is 24 business hours. | Team + PO | Accepted |
| A7 | Acceptance of each deliverable is recorded in writing in this wiki with date and the PO's digital signature. | PO | Accepted |
> **Evidence:** <!-- TODO: link al acta firmada / grabación de la reunión de acuerdos -->

## 1.3 Ceremony Evidence

| Ceremony | Date | Duration | Participants | Evidence |
|---|---|---|---|---|
| Client Meeting | Aug 1, 2026 | 30 min | Full Team | [Video](https://eafit-my.sharepoint.com/:v:/g/personal/ajojedab_eafit_edu_co/IQBNponrC67USovB15Cff8jwARw81q0H4VPyY9bVRxQ5U4s) |
| Sprint 0 Planning | Aug 4, 2026 | 1 hour | Full Team | <!-- TODO: link --> |
| Story Mapping Session | <!-- TODO --> | <!-- TODO --> | Team | <!-- TODO: link --> |
| Sprint 0 Review (with client) | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO: link --> |
| Sprint 0 Retrospective | <!-- TODO --> | <!-- TODO --> | Team | <!-- TODO: link --> |

---

### Sprint 0 Retrospective

| What went well | What to improve | Actions for Sprint 1 |
|---|---|---|
| <!-- TODO --> | <!-- TODO --> | <!-- TODO --> |
---

# 2. product definition

## 2.1 Project Overview

### Problem Statement

**Customer data homologation** is currently a manual task. When a company migrates to Odoo or receives third-party databases (from distributors, trade fairs, chambers of commerce, or legacy systems), each file arrives with different column headers: `NIT`, `Nit Client`, `Identification`, `Doc.`, or `RUT` all refer to the same concept, but Odoo expects the `vat` field. An analyst must open the file, interpret each column, manually rename them, and run the native importer—which fails at the first inconsistency, forcing the cycle to be repeated.

The three consecuences of the problem

| Symptom | Impact |
|---|---|
| Manual mapping time per file | from 2 to 5 h based on file size |
| Record rejection rate by the native importer | <!-- TODO: medir --> |
| Duplicates generated due to lack of standardization | <!-- TODO: medir --> |


### Proposed Software Solution

**Odoo Multi-Format Data Importer** is a native Odoo19 module that transforms a raw file (Excel/CSV) into clean Odoo records through an AI-assisted ETL pipeline.

The mapping engine works in a three-level cascade, from the reliable and low-cost rule-based approach to the high-level AI:

1. **Hash Mapping (Deterministic):** a dictionary of known synonyms with constant-time resolution. `"NIT" → vat`.
2. **Fuzzy Matching:** Levenshtein distance applied to column headers to handle spelling mistakes, accents, and capitalization differences. `"STREET" → street`.
3. **LLM Agent (Semantic Analysis):** only for the columns that remain unresolved after the previous two stages. The column name and a file of real values are sent to the agent, together with the Odoo fields, so it can infer the correct mapping and provide a justification.

None of this is a black box: the interface displays the original data alongside the mapped data, the level that made the decision, and its confidence score as a percentage and an associated color from green to red, allowing users to make corrections before persisting the data. For large volumes, processing is divided into queued chunks, and users can monitor the progress through a real-time monitoring dashboard.

### Team and roles


| Name | Role | Responsibilities |
|------|------|------------------|
| Samuel Echeverri | Scrum Master | Facilitates ceremonies, removes impediments, safeguards evidence, and serves as the primary liaison with the client |
| Victor Infante | Architect | Designs the system architecture, makes technical decisions, models the domain, and defines component boundaries |
| Samuel Serpa | QA / Testing Engineer | Defines the testing strategy, writes test cases, manages validation datasets, and oversees quality control |
| Adyuer de Jesús Ojeda | Backend Developer | Builds the ETL pipeline, Odoo models, mapping engine, queues, and persistence layer |
| Sara Vásquez | Frontend Developer | Develops OWL components for the human-in-the-loop dashboard and Control Tower |
| Tomás Gañán | UX / UI Designer | Conducts user research, creates interactive prototypes, maintains the style guide, and runs usability tests |


**Product Owner:** Jesús Alberto Pérez de la Hoz from Odoo

## Target Audience and Context

#### User Types

| User | Profile | Primary Need | Usage Frequency |
|------|---------|--------------|-----------------|
| **Data Analyst / Administrative Assistant** | Functional user, proficient in Excel, does not code. Currently performs homologation manually. | Upload a file and validate the mapping without depending on IT. | Daily / Weekly |
| **Odoo Implementation Consultant** | Technical-functional profile, migrates clients to Odoo. | Reuse mapping templates across clients and handle high-volume imports. | Per project |
| **Odoo Administrator / IT** | Technical profile. | Configure LLM credentials, permissions, queues, and monitor uploads. | Occasional |
| **Commercial Manager / Data Owner** | Does not operate the system, consumes the results. | Trust that the customer database is clean and free of duplicates. | Query / Review |
----
#### Interacting Systems

| System | Type | Role in the Solution |
|--------|------|----------------------|
| Odoo 19 (ORM + `res.partner`) | Software | Host system and data destination |
| PostgreSQL | Software | Persistence layer, batch-level `savepoints` |
| `queue_job` (OCA) | Software | Queue engine for asynchronous processing |
| Odoo Bus / WebSockets | Software | Real-time progress notifications |
| LLM Provider (API) | External Service | Semantic inference for ambiguous column headers |
| Excel / CSV Files | Data Source | Pipeline input |
| User Browser | Hardware / Software | OWL interface client |
| Application Server (Workers) | Hardware | Executes processing jobs |

#### Context diagram

```mermaid
graph LR
    A[" Data Analyst"] -->|Uploads file and validates mapping| S
    B[" Odoo Consultant"] -->|Manages templates| S
    C[" IT Administrator"] -->|Configures and monitors| S
    S["Odoo Smart Data Importer<br/>(Odoo 19 module)"]
    S -->|Creates/updates records| D[("Odoo ERP<br/>res.partner / PostgreSQL")]
    S -->|Enqueues chunks| Q["queue_job Workers"]
    Q --> S
    S -->|Ambiguous columns + sample| L[" External LLM API"]
    L -->|Suggested field + confidence| S
    S -->|Real-time progress| W(["Odoo Bus / WebSockets"])
    W --> A
    F[" Excel / CSV"] --> A
    S -->|Error report| A
```

### Interaction Process Description

#### Data Analyst — Main Flow

```mermaid
flowchart TD
    I([Start]) --> U[Uploads Excel/CSV file]
    U --> P[System detects headers and creates import.session]
    P --> M{Cascading mapping engine}
    M -->|Exact match| H[Level 1: Deterministic hash]
    M -->|Approximate match| FZ[Level 2: Fuzzy / Levenshtein]
    M -->|No match| LL[Level 3: LLM Agent]
    H --> R[Mapping proposal with confidence score]
    FZ --> R
    LL --> R
    R --> V[/Human-in-the-loop Dashboard:<br/>original vs. mapped/]
    V --> D{Is the mapping correct?}
    D -->|No| E[Corrects the mapping manually]
    E --> V
    D -->|Yes| G[Confirms and executes the load]
    G --> CH[Chunking and enqueuing]
    CH --> MO[Control Tower: progress, ETA, rate]
    MO --> RES{Any failed rows?}
    RES -->|Yes| FIX[Downloads error report and fixes]
    FIX --> U
    RES -->|No| OK([Data loaded into Odoo])

    classDef user fill:#e1f5fe,stroke:#01579b,color:#000;
    classDef process fill:#fff3e0,stroke:#e65100,color:#000;
    classDef decision fill:#f3e5f5,stroke:#6a1b9a,color:#000;
    classDef system fill:#e8f5e9,stroke:#2e7d32,color:#000;
    classDef endpoint fill:#ffebee,stroke:#c62828,color:#000;
    
    class I,OK endpoint;
    class U,P,G,CH,MO process;
    class M,D,RES decision;
    class H,FZ,LL,R,V,E,FIX system;
```

---

#### Other Users

| User | Interaction |
|---|---|
| **Odoo Consultant** | Executes the main flow and additionally saves the validated mapping as a reusable `import.template`; on the next load from the same source, the system applies the template and the mapping is immediate. |
| **IT Administrator** | Goes to *Settings → Smart Importer*: registers the LLM API key, defines chunk size and retry settings, assigns security groups, and reviews the session history. Does not upload files. |
| **Commercial Manager** | Does not operate the module. Consumes the result in Odoo's standard Contacts view and receives the load quality report. |

### Glossary of Terms

| Term | Definition |
|---|---|
| **Data Homologation** | Process of matching fields from an external source to the target system's fields. |
| **Mapping** | Explicit association between a column in the source file and a technical field in Odoo. |
| **`res.partner`** | Odoo model that stores contacts: customers, suppliers, and contact persons. |
| **`vat`** | Odoo field for the tax identification number (NIT/RUT/CIF depending on the country). |
| **ETL** | *Extract, Transform, Load*: extract data from the source, transform it, and load it into the target. |
| **Levenshtein Distance** | Minimum number of single-character edits (insertions, deletions, substitutions) required to transform one string into another. Basis for fuzzy matching. |
| **Fuzzy Matching** | Approximate text matching that tolerates typos, diacritics, and formatting variations. |
| **LLM** | *Large Language Model*. Language model used here to infer the semantic meaning of a column. |
| **Human-in-the-loop (HITL)** | Pattern where the AI proposes and a human validates before the decision takes effect. |
| **Chunk** | Block of N records into which a large file is split for parallel processing. |
| **Job / Worker** | Background task and the process that executes it, outside the HTTP thread. |
| **`queue_job`** | OCA module that provides the asynchronous job queue engine in Odoo. |
| **Odoo Bus** | Odoo's real-time notification channel, over WebSockets. |
| **OWL** | *Odoo Web Library*, the JavaScript component framework for Odoo's frontend. |
| **Savepoint** | Partial restore point within a PostgreSQL transaction; allows discarding a failed record without losing the entire batch. |
| **Payload** | Clean, normalized data structure ready to be written into Odoo. |
| **Deduplication** | Detection and unification of records representing the same real-world entity. |
| **ETA** | *Estimated Time of Arrival*: estimated remaining time to complete the load. |
| **Confidence Score** | Value from 0 to 1 indicating how confident the engine is about a proposed mapping. |
| **Import Template** | Validated and saved mapping, reusable for future loads from the same source. |
| **MVP** | *Minimum Viable Product*: the minimal version that delivers value and allows validating the hypothesis. |
---
## 2.2 Needs assessment

### Functional Requirements

#### Elicitation Process

| Technique | Date | Participants | Duration | Evidence |
|---|---|---|---|---|
| **Semi-structured interview** with the analyst who currently performs homologation | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO: recording + transcript --> |
| **Direct observation** of the current manual process (*job shadowing*) | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO: notes + video --> |
| **Document analysis**: 3 real client files and the native importer error log | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO: anonymized files --> |
| **Story Mapping Workshop** with the PO | <!-- TODO --> | <!-- TODO --> | <!-- TODO --> | <!-- TODO: Miro board + photos --> |
| **Benchmarking** of existing solutions in the market | <!-- TODO --> | Team | <!-- TODO --> | See [competitor analysis](#competitor-analysis) |

> Interview script, transcripts, and meeting minutes: <!-- TODO: link to evidence folder -->

#### Functional Requirements Catalog

| ID | Requirement | Priority (MoSCoW) | Epic |
|---|---|---|---|
| FR-01 | The system must allow uploading `.xlsx`, `.xls`, and `.csv` files from the Odoo interface. | Must | Ingestion |
| FR-02 | The system must automatically detect the header row, delimiter, and file encoding. | Must | Ingestion |
| FR-03 | The system must preview the first N rows before processing. | Should | Ingestion |
| FR-04 | The system must map columns using a deterministic synonym dictionary. | Must | Mapping Engine |
| FR-05 | The system must apply fuzzy matching (Levenshtein) to headers that did not have an exact match. | Must | Mapping Engine |
| FR-06 | The system must query an LLM agent for ambiguous columns, sending the column name and a sample of values, restricted to Odoo fields not yet assigned. | Must | Mapping Engine |
| FR-07 | The system must display, for each column, the level that resolved the mapping and its confidence score. | Must | Transparency |
| FR-08 | The user must be able to manually correct any assignment before confirming. | Must | Human-in-the-loop |
| FR-09 | The user must be able to mark a column as "ignore". | Must | Human-in-the-loop |
| FR-10 | The system must display side-by-side the original data and the transformed data. | Must | Human-in-the-loop |
| FR-11 | The system must normalize and validate formats: email, phone, tax ID/document, country, and case formatting. | Must | Cleansing |
| FR-12 | The system must detect duplicate records within the file and against existing data in Odoo. | Must | Cleansing |
| FR-13 | The user must be able to choose the duplicate policy: skip, update, or create anyway. | Should | Cleansing |
| FR-14 | The system must split large files into chunks and process them as asynchronous jobs. | Must | Scalability |
| FR-15 | The system must publish real-time progress via Odoo Bus, without polling. | Must | Monitoring |
| FR-16 | The Control Tower must display active, queued, and completed sessions, with progress bar, records/second rate, and ETA. | Must | Monitoring |
| FR-17 | The user must be able to pause, resume, or cancel an ongoing load. | Should | Monitoring |
| FR-18 | The system must isolate errors per record: valid rows in a chunk are saved even if others fail. | Must | Robustness |
| FR-19 | The system must automatically retry jobs that fail due to transient causes (network, DB lock, LLM rate limit). | Should | Robustness |
| FR-20 | The system must generate a downloadable report of failed rows with the error reason. | Must | Robustness |
| FR-21 | The user must be able to save a validated mapping as a reusable template. | Should | Templates |
| FR-22 | The system must automatically apply an existing template when it recognizes the same header structure. | Should | Templates |
| FR-23 | The system must log traceability for each session: who, when, which file, which mapping, and which result. | Must | Audit |
| FR-24 | The administrator must be able to configure the LLM provider, API key, and chunk size. | Must | Configuration |
| FR-25 | The system must restrict access using Odoo security groups and `ir.model.access` rules. | Must | Security |
| FR-26 | The system must allow simulating the load (dry run) without writing to the database. | Could | Human-in-the-loop |

### Competitor Analysis

| Solution | Company | Approximate Cost | Description | Our Differentiator |
|---|---|---|---|---|
| **Odoo Native Importer** (`base_import`) | Odoo S.A. | Included in Odoo license | Allows uploading CSV/Excel and manually mapping columns against Odoo fields. Remembers previous mappings by exact column name. | Does not infer anything: the user assigns each column manually. Does not cleanse or normalize data, does not deduplicate, and is synchronous (blocks the interface and fails on high volumes). We automate mapping with cascading AI, cleanse data, and process via queues. |
| **Flatfile** | Flatfile, Inc. | SaaS subscription, with entry plan and volume-based pricing <!-- TODO: verify current figures at flatfile.com/pricing --> | Data onboarding platform that embeds into applications; offers assisted mapping, validation, and cleansing. | It is an external, generic product that must be integrated and paid for separately; data leaves the ERP to a third party. Our solution lives **inside** Odoo, knows the actual `res.partner` schema, and does not require leaving the ERP or paying an additional subscription. |
| **OneSchema** | OneSchema, Inc. | SaaS subscription <!-- TODO: verify current figures --> | Embeddable CSV importer with configurable validations and automatic column mapping. | Same as above: product-developer oriented, requires API integration, and is not aware of Odoo's data model. We offer native human-in-the-loop, client-specific templates, and queue monitoring in Odoo's own UI. |
| **Talend Data Preparation / Alteryx Designer** | Qlik (Talend) / Alteryx, Inc. | High-cost enterprise license <!-- TODO: verify --> | Professional ETL suites with extensive profiling, cleansing, and data transformation capabilities. | Powerful but heavy: require specialist profiles, costly licenses, and their own infrastructure, and still require building the flow to Odoo. Our proposal is one-click for a functional user, scoped to a concrete use case. |

> **Before presenting:** verify prices on official websites and cite the source with the consultation date. SaaS prices change frequently.

**Competitive Advantage Summary:** we are the only one of the four that combines *(a)* native residency within Odoo, *(b)* automatic cascading mapping deterministic → fuzzy → LLM with visible explanation, *(c)* mandatory human validation before writing, and *(d)* asynchronous processing with real-time monitoring, at no additional subscription cost.

## 2.3 User Story Mapping and Backlog

### Story Mapping

**Tablero:** <!-- TODO: link a Miro/Canva (con permiso de lectura público) -->

**Board:** <!-- TODO: link to Miro/Canva (with public read permissions) -->

```mermaid
graph LR
    subgraph Activities[" Backbone (user activities)"]
        A1[1. Prepare<br/>the load] --> A2[2. Review<br/>the mapping] --> A3[3. Cleanse and<br/>validate data] --> A4[4. Execute<br/>the load] --> A5[5. Audit and<br/>reuse]
    end
```

| Activity | Release 1 — MVP | Release 2 | Release 3 |
|---|---|---|---|
| **1. Prepare the load** | Upload XLSX/CSV · Detect headers · Preview | Validate size and format · Multi-sheet | Direct connection to external sources |
| **2. Review the mapping** | Hash mapping · Fuzzy · LLM · View confidence and origin · Edit/ignore column | Multiple suggestions per column | Learning from previous corrections |
| **3. Cleanse and validate** | Normalize email/phone/document · Detect duplicates within file | Deduplicate against Odoo · Duplicate policy | User-customizable cleansing rules |
| **4. Execute the load** | Chunking + queues · Real-time progress · Error isolation · Failure report | Pause/resume/cancel · Automatic retries | Full session rollback |
| **5. Audit and reuse** | Session history | Save and apply templates | Data quality metrics and reports |

### Product Backlog

**Link to backlog in the management tool:** <!-- TODO: link to GitHub Projects -->

**Estimation scale:** story points, Fibonacci sequence (1, 2, 3, 5, 8, 13).


| ID | Epic | User Story | Priority | Estimate |
|---|---|---|---|---|
| US-01 | E1. Ingestion | As an analyst, I want to upload an Excel or CSV file from Odoo to start an import without leaving the ERP. | Must | 3 |
| US-02 | E1. Ingestion | As an analyst, I want the system to automatically detect headers, delimiter, and encoding so I don't have to configure them manually. | Must | 5 |
| US-03 | E1. Ingestion | As an analyst, I want to preview the first rows of the file to confirm I uploaded the correct one. | Should | 2 |
| US-04 | E2. Mapping Engine | As an analyst, I want obvious columns to map automatically using a synonym dictionary to save repetitive work. | Must | 5 |
| US-05 | E2. Mapping Engine | As an analyst, I want the system to tolerate typos and diacritics in headers using approximate matching so it doesn't fail due to a typo. | Must | 5 |
| US-06 | E2. Mapping Engine | As an analyst, I want an AI agent to propose the correct field for ambiguous columns, analyzing a sample of real data. | Must | 13 |
| US-07 | E2. Mapping Engine | As an administrator, I want to configure the LLM provider and API key to control cost and privacy. | Must | 3 |
| US-08 | E3. Human-in-the-loop | As an analyst, I want to see the original data side-by-side with the mapped data to verify the transformation before accepting it. | Must | 8 |
| US-09 | E3. Human-in-the-loop | As an analyst, I want to manually correct any proposed assignment to keep control of the decision. | Must | 5 |
| US-10 | E3. Human-in-the-loop | As an analyst, I want to see the confidence level and which engine decided each mapping to know where to focus my attention. | Must | 3 |
| US-11 | E3. Human-in-the-loop | As an analyst, I want to mark columns as "ignore" to discard information I don't want to load. | Must | 2 |
| US-12 | E3. Human-in-the-loop | As an analyst, I want to run a simulation without writing to the database to test the result without risk. | Could | 5 |
| US-13 | E4. Cleansing | As an analyst, I want emails, phones, and documents to be normalized automatically to meet the company standard. | Must | 8 |
| US-14 | E4. Cleansing | As an analyst, I want the system to detect duplicates within the file to avoid creating duplicate records. | Must | 5 |
| US-15 | E4. Cleansing | As an analyst, I want the system to detect matches with existing contacts in Odoo to decide whether to update or create. | Must | 8 |
| US-16 | E4. Cleansing | As an analyst, I want to choose the duplicate policy (skip, update, create) to adapt to each case. | Should | 3 |
| US-17 | E5. Scalability | As an analyst, I want large files to be processed in the background so I can continue using Odoo while they run. | Must | 13 |
| US-18 | E5. Scalability | As a system, I want to split the file into chunks and enqueue them to parallelize processing. | Must | 8 |
| US-19 | E6. Monitoring | As an analyst, I want to see the progress of my load in real-time, without refreshing the page, to know how much time is left. | Must | 8 |
| US-20 | E6. Monitoring | As an analyst, I want to see the processing rate and estimated completion time to plan my work. | Should | 5 |
| US-21 | E6. Monitoring | As an administrator, I want to pause, resume, or cancel an ongoing load to free server resources. | Should | 8 |
| US-22 | E7. Robustness | As an analyst, I want valid rows to be saved even if others fail so I don't lose all work due to a single error. | Must | 8 |
| US-23 | E7. Robustness | As an analyst, I want to download a report of failed rows with the error reason to fix and retry them. | Must | 5 |
| US-24 | E7. Robustness | As a system, I want to automatically retry jobs that fail due to transient causes so the user doesn't have to repeat the load. | Should | 5 |
| US-25 | E8. Templates | As a consultant, I want to save a validated mapping as a template to reuse it in future loads from the same source. | Should | 5 |
| US-26 | E8. Templates | As a consultant, I want the system to recognize a file's structure and apply the appropriate template automatically. | Should | 8 |
| US-27 | E9. Audit & Security | As an administrator, I want to consult the import session history to audit who loaded what and when. | Must | 5 |
| US-28 | E9. Audit & Security | As an administrator, I want to restrict module access by security groups to protect customer data. | Must | 3 |

**Summary:** 28 user stories grouped into 9 epics.

### Sprint 1 Planning

**Sprint 1 Goal:** *"A user can upload a file, view the detected headers, and obtain a deterministic and approximate pre-mapping on `res.partner`, within Odoo."*

**Team Capacity:** <!-- TODO: 6 people × N h/week × 2 weeks --> · **Commitment:** 21 points.

| # | Story | Estimate | Assignee |
|---|---|---|---|
| US-01 | Upload Excel/CSV file from Odoo | 3 | Adyuer Ojeda |
| US-02 | Automatic detection of headers, delimiter, and encoding | 5 | Adyuer Ojeda |
| US-03 | Preview of the first rows | 2 | Sara Vásquez |
| US-04 | Deterministic mapping using synonym dictionary | 5 | Victor Infante |
| US-05 | Fuzzy matching with Levenshtein distance | 5 | Victor Infante |
| US-28 | Security groups and `ir.model.access` | 3 | Samuel Echeverri |
| | **Total** | **23** | |
---

#### US-01 — Upload Excel/CSV file from Odoo

> **As** a data analyst, **I want** to upload an `.xlsx`, `.xls`, or `.csv` file from an Odoo view, **so that** I can start an import without leaving the ERP.

**Tasks**

- [ ] Create the module skeleton `smart_data_importer` (`__manifest__.py`, `__init__.py`).
- [ ] Define the `import.session` model with fields: `file`, `filename`, `state`, `user_id`, `create_date`.
- [ ] Create the form view and the *Smart Importer* menu action.
- [ ] Validate file extension and maximum file size.
- [ ] Store the binary and register the `ir.attachment`.
- [ ] Unit tests for the model (QA support: Samuel Serpa).

**Acceptance Criteria**

- **Given** I am authenticated with import permissions, **when** I enter the *Smart Importer* menu and select an `.xlsx` file, **then** the system creates an `import.session` in `draft` state and displays the file name.
- **Given** I upload a file with an unsupported extension (e.g., `.pdf`), **when** I save, **then** the system shows a clear error message and does not create the session.
- **Given** I upload a file that exceeds the configured maximum size, **when** I save, **then** the system rejects it indicating the limit.

**Estimate:** 3 points · **Assignee:** Adyuer Ojeda

---

#### US-02 — Automatic detection of headers, delimiter, and encoding

> **As** a data analyst, **I want** the system to detect only the header row, the separator, and the encoding, **so that** I don't have to configure them manually.

**Tasks**

- [ ] Implement the file reader with `pandas` (`read_excel` / `read_csv`).
- [ ] Detect encoding with `chardet` and delimiter with `csv.Sniffer`.
- [ ] Heuristic to locate the header row (first row with majority of non-empty, unique text cells).
- [ ] Normalize column names (trim, lowercase, remove diacritics) while preserving the original.
- [ ] Persist the list of detected columns in the session.
- [ ] Tests with at least 3 real anonymized client files.

**Acceptance Criteria**

- **Given** a CSV separated by semicolon and encoded in `latin-1`, **when** I upload it, **then** the system reads it without corrupt characters and correctly lists its columns.
- **Given** an Excel file whose header is on row 3 because the first two rows are a title, **when** I process it, **then** the system identifies row 3 as the header.
- **Given** an empty file or one with no recognizable headers, **when** I process it, **then** the system reports the issue without throwing an unhandled exception.

**Estimate:** 5 points · **Assignee:** Adyuer Ojeda

---

#### US-03 — Preview of the first rows

> **As** a data analyst, **I want** to see the first rows of the uploaded file, **so that** I can confirm I uploaded the correct file before processing it.

**Tasks**

- [ ] Create the OWL preview table component.
- [ ] Expose a model method that returns the first 10 rows.
- [ ] Handle display of null values and very long cells.
- [ ] View tests.

**Acceptance Criteria**

- **Given** a correctly uploaded file, **when** I open the session, **then** I see a table with the detected headers and the first 10 rows.
- **Given** a file with fewer than 10 rows, **when** I preview it, **then** I see all available rows without error.

**Estimate:** 2 points · **Assignee:** Sara Vásquez

---

#### US-04 — Deterministic mapping using synonym dictionary

> **As** a data analyst, **I want** obvious columns to map automatically, **so that** I don't have to repeat evident assignments in every load.

**Tasks**

- [ ] Define the `mapping.registry` model (synonym → Odoo field → model).
- [ ] Load seed synonym data in Spanish and English for `res.partner`.
- [ ] Implement `HashMapper` with key normalization and O(1) resolution.
- [ ] Tag each result with `source = 'hash'` and `confidence = 1.0`.
- [ ] Unit tests with at least 20 synonyms.

**Acceptance Criteria**

- **Given** a file with a column named `NIT`, **when** I run the pre-mapping, **then** it assigns to the `vat` field with confidence 1.0 and source `hash`.
- **Given** a column `Correo electrónico`, **when** I run the pre-mapping, **then** it assigns to `email`.
- **Given** that an Odoo field has already been assigned, **when** another column tries to map to the same field, **then** the system marks the conflict instead of silently overwriting.

**Estimate:** 5 points · **Assignee:** Victor Infante

---
#### US-05 — Fuzzy matching with Levenshtein distance

> **As** a data analyst, **I want** the system to recognize headers with typos or spelling variations, **so that** a typo does not force me to map manually.

**Tasks**

- [ ] Integrate `rapidfuzz` (or `python-Levenshtein`) in the module dependencies.
- [ ] Implement `FuzzyMapper` on columns not resolved by `HashMapper`.
- [ ] Define the acceptance threshold (e.g., ratio ≥ 85) and make it configurable.
- [ ] Log `source = 'fuzzy'` and the normalized confidence score 0–1.
- [ ] Tests with a typo dataset: `direcion`, `Teléfno`, `e-mail`, `Razon Social`.

**Acceptance Criteria**

- **Given** a column `direcion`, **when** I run the pre-mapping, **then** it proposes `street` with source `fuzzy` and visible confidence score.
- **Given** a column with similarity below the threshold, **when** I run the pre-mapping, **then** it remains *unresolved* and no field is proposed.
- **Given** the administrator changes the threshold in configuration, **when** I re-run the pre-mapping, **then** the result reflects the new threshold.

**Estimate:** 5 points · **Assignee:** Victor Infante

---

#### US-28 — Security groups and access control

> **As** an Odoo administrator, **I want** to restrict who can use the module, **so that** I can protect customer personal data.

**Tasks**

- [ ] Define the groups `Smart Importer / User` and `Smart Importer / Administrator`.
- [ ] Create `security/ir.model.access.csv` for all models in the module.
- [ ] Add a record rule so that a user can only see their own sessions.
- [ ] Hide the configuration menu from non-administrator users.
- [ ] Access tests with users from each group.

**Acceptance Criteria**

- **Given** a user without any of the groups, **when** they try to open the module, **then** they do not see the menu and receive an access error if they force the URL.
- **Given** a user in the *User* group, **when** they open the session list, **then** they only see their own.
- **Given** a user in the *Administrator* group, **when** they open the list, **then** they see all sessions and access the configuration.

**Estimate:** 3 points · **Assignee:** Samuel Echeverri

---
# 3. Architectural Design

## 3.1 MVP Scope

The complete solution contemplates a universal ETL engine capable of homologating any Odoo model from any source, with continuous learning from user corrections. The MVP cuts that scope to the minimum that demonstrates the value hypothesis.

### In Scope for the MVP

| # | Capability |
|---|------------|
| 1 | A single target model: **`res.partner`** (contacts/customers). |
| 2 | Sources: `.xlsx`, `.xls`, and `.csv` files uploaded manually. |
| 3 | Complete cascading mapping engine: deterministic hash → fuzzy (Levenshtein) → LLM agent. |
| 4 | Human-in-the-loop dashboard: original vs. mapped, confidence score, decision source, manual editing, and ignore column. |
| 5 | Cleansing and normalization of email, phone, document, and country; duplicate detection within the file and against Odoo. |
| 6 | Asynchronous chunk processing with `queue_job`. |
| 7 | Control Tower with real-time progress via Odoo Bus (progress, rate, ETA). |
| 8 | Per-record error isolation with `savepoints` and downloadable failed rows report. |
| 9 | Session traceability and group-based access control. |

### Out of Scope for the MVP

| # | Excluded | Reason |
|---|----------|--------|
| 1 | Other Odoo models (products, invoices, orders). | Value is demonstrated with one model; the architecture is already prepared to extend via `mapping.registry`. |
| 2 | Direct connectors to external sources (Google Sheets, REST API, databases). | Increases integration surface without validating the core hypothesis. |
| 3 | Retraining or fine-tuning the AI model with user corrections. | Requires historical data volume that does not yet exist. |
| 4 | Full rollback of an already confirmed session. | High transactional complexity; mitigated by simulation mode. |
| 5 | Mobile app or interface outside Odoo. | The target user works within the ERP. |
| 6 | Full multi-company and multi-language support. | Spanish and English are supported in the synonym dictionary. |

## 3.2 System Dimensions and Usage Scenarios

> These figures are the design targets agreed with the client. Adjust them with the actual data they provide.

### Volumetry

| Dimension | Target Value |
|---|---|
| Records per file (typical case) | 1,000 – 20,000 |
| Records per file (maximum supported case) | 100,000 |
| Maximum file size | 50 MB |
| Columns per file | Up to 60 |
| Chunk size | 5,000 records (configurable) |
| Concurrent loads | Up to 5 simultaneous sessions |
| Concurrent users in the module | 10 – 20 |
| Total registered users | <!-- TODO: based on client data --> |

### Expected Performance

| Operation | Target |
|---|---|
| Reading and header detection (20,000-row file) | < 5 s |
| Deterministic + fuzzy pre-mapping (60 columns) | < 2 s |
| LLM query per ambiguous column | < 8 s (with timeout and retry) |
| Writing a chunk of 5,000 records | < 30 s |
| Full load of 100,000 records | < 20 min with 4 workers |
| Control Tower update latency | < 1 s from event |
| UI response when confirming the load | < 500 ms (non-blocking) |
| Requests per second on the bus channel | ~ 1 event/s per active session |

### Usage Scenarios

| Scenario | Description | Frequency |
|---|---|---|
| **Incremental load** | The analyst uploads a small file (100–2,000 records) with new clients from the week. | Weekly |
| **Initial migration** | The consultant loads the complete historical database of a new Odoo client (50,000–100,000 records). | Once per project |
| **Recurring load with template** | The same source sends a file with the same structure each month; mapping is applied automatically. | Monthly |
| **Post-failure correction** | The analyst downloads the error report, fixes the rows, and retries only those. | On demand |
## 3.3 Non-functional Requirements

| ID | Category | Requirement | Verification Metric |
|---|---|---|---|
| NFR-01 | Performance | The system must process at least 5,000 records per minute per worker. | Load test with a 100,000-row dataset. |
| NFR-02 | Performance | No UI operation should block the HTTP thread for more than 2 seconds. | Measurement in DevTools over the 5 main actions. |
| NFR-03 | Scalability | The architecture must allow horizontal scaling by adding workers without code changes. | Test with 2 and 4 workers; total time should decrease in a near-linear fashion. |
| NFR-04 | Availability | A failure of the LLM provider must not prevent the import: the system degrades to deterministic and fuzzy mapping. | Chaos test by disabling the LLM API. |
| NFR-05 | Reliability | A single invalid record must not cause a rollback of its entire chunk. | Chunk with 3 invalid rows out of 5,000: 4,997 must persist. |
| NFR-06 | Reliability | Failed jobs due to transient causes must be retried up to 3 times with backoff. | Retry log in `queue.job`. |
| NFR-07 | Security | No personally identifiable information must be sent to the LLM without anonymization/controlled sampling and configured consent. | Review of the payload sent in the audit log. |
| NFR-08 | Security | LLM credentials must be stored encrypted in `ir.config_parameter`, never in code or the repository. | Code review and repository check (secret scanning in CI). |
| NFR-09 | Security | Access must be controlled via Odoo groups and record rules; a user can only see their own sessions. | Role-based access tests. |
| NFR-10 | Audit | Every session must log user, date, file, applied mapping, and result, and must be immutable once closed. | Query history and verification of non-editability. |
| NFR-11 | Usability | An analyst without technical training must complete a guided import in less than 10 minutes. | Usability test with 3 real users; success rate ≥ 80%. |
| NFR-12 | Usability | Every automatic mapping must display its source and confidence score: the system is not a black box. | Visual inspection of the mapping screen. |
| NFR-13 | Accessibility | The interface must comply with WCAG 2.1 Level AA for contrast, keyboard navigation, and form labels. | Audit with Lighthouse / axe: no critical errors. |
| NFR-14 | Compatibility | Works on Odoo 19 (Community and Enterprise), PostgreSQL 15+, and current versions of Chrome, Firefox, and Edge. | Compatibility test matrix. |
| NFR-15 | Maintainability | Code must follow Odoo guidelines (OCA), pass `pylint-odoo`/`ruff` with no errors, and have ≥ 70% coverage in the service layer. | CI report. |
| NFR-16 | Portability | The module must install as a standard addon without modifying Odoo core. | Clean installation on a fresh database. |
| NFR-17 | Cost | LLM consumption must be limited to unresolved columns and a bounded sample of rows; cost per session must be logged. | Token counter per session in the history. |
| NFR-18 | Internationalization | UI texts must be translatable (Spanish and English) via Odoo `.po` files. | Language change in Odoo. |
| NFR-19 | Privacy | The system must comply with Law 1581 of 2012 (Colombia) on personal data protection: purpose, minimization, and traceability of processing. | Review of the documented processing policy. |

## 3.4 Domain Modeling

### Main Entities

| Entity | Description | Key Attributes |
|---|---|---|
| **`import.session`** | Represents a complete import: the uploaded file and its entire lifecycle. It is the root aggregate. | `name`, `file`, `filename`, `state` (draft/mapping/queued/processing/done/error), `user_id`, `total_rows`, `processed_rows`, `failed_rows`, `start_time`, `end_time`, `template_id` |
| **`import.column.mapping`** | Association between a file column and an Odoo field, with the trace of how it was decided. | `session_id`, `source_header`, `sample_values`, `target_field`, `source` (hash/fuzzy/llm/manual), `confidence`, `is_ignored`, `llm_reasoning` |
| **`import.job`** | Traceability of an enqueued chunk: its row range and individual status. | `session_id`, `chunk_index`, `row_from`, `row_to`, `state`, `attempts`, `queue_job_uuid`, `error_message` |
| **`import.row.error`** | Row that could not be persisted, with its reason. Feeds the downloadable report. | `job_id`, `row_number`, `raw_data`, `error_type`, `error_message` |
| **`import.template`** | Validated and saved mapping for reuse with files sharing the same structure. | `name`, `model_id`, `header_signature`, `mapping_ids`, `usage_count` |
| **`mapping.registry`** | Synonym dictionary that feeds the deterministic mapper. | `synonym`, `model_id`, `field_id`, `language`, `priority` |
| **`res.partner`** | Odoo's native target model. The system consumes it, without structurally modifying it. | `name`, `vat`, `email`, `phone`, `street`, `city`, `country_id`, … |
| **`res.users` / `res.groups`** | Actor performing the import and their permission level. | Odoo native |
| **`ir.config_parameter`** | Module configuration: LLM provider, API key, chunk size, fuzzy threshold. | `key`, `value` |

### Entity-Relationship Diagram

```mermaid
erDiagram
    RES_USERS ||--o{ IMPORT_SESSION : "executes"
    IMPORT_SESSION ||--|{ IMPORT_COLUMN_MAPPING : "defines"
    IMPORT_SESSION ||--|{ IMPORT_JOB : "splits into"
    IMPORT_JOB ||--o{ IMPORT_ROW_ERROR : "logs"
    IMPORT_TEMPLATE ||--o{ IMPORT_SESSION : "applies to"
    IMPORT_TEMPLATE ||--|{ IMPORT_COLUMN_MAPPING : "stores"
    MAPPING_REGISTRY ||--o{ IMPORT_COLUMN_MAPPING : "suggests"
    IMPORT_JOB ||--o{ RES_PARTNER : "creates or updates"
    IR_MODEL_FIELDS ||--o{ MAPPING_REGISTRY : "references"
    IR_MODEL_FIELDS ||--o{ IMPORT_COLUMN_MAPPING : "targets"

    IMPORT_SESSION {
        int id PK
        string name
        binary file
        string state
        int user_id FK
        int total_rows
        int processed_rows
        int failed_rows
        datetime start_time
    }
    IMPORT_COLUMN_MAPPING {
        int id PK
        int session_id FK
        string source_header
        string target_field
        string source
        float confidence
        bool is_ignored
    }
    IMPORT_JOB {
        int id PK
        int session_id FK
        int chunk_index
        int row_from
        int row_to
        string state
        int attempts
    }
    IMPORT_ROW_ERROR {
        int id PK
        int job_id FK
        int row_number
        json raw_data
        string error_message
    }
    IMPORT_TEMPLATE {
        int id PK
        string name
        string header_signature
        int usage_count
    }
    MAPPING_REGISTRY {
        int id PK
        string synonym
        int field_id FK
        string language
        int priority
    }
    RES_PARTNER {
        int id PK
        string name
        string vat
        string email
        string phone
    }
```

### Ciclo de vida de una sesión de importación

```mermaid
stateDiagram-v2
    [*] --> Borrador: archivo subido
    Borrador --> Analizando: detectar encabezados
    Analizando --> Mapeado: pipeline hash + fuzzy + LLM
    Mapeado --> Mapeado: el usuario corrige asignaciones
    Mapeado --> EnCola: usuario confirma
    EnCola --> Procesando: worker toma el primer chunk
    Procesando --> Pausado: usuario pausa
    Pausado --> Procesando: usuario reanuda
    Procesando --> Finalizado: todos los chunks OK
    Procesando --> FinalizadoConErrores: hay filas fallidas
    Procesando --> Error: fallo irrecuperable
    EnCola --> Cancelado: usuario cancela
    Procesando --> Cancelado: usuario cancela
    Finalizado --> [*]
    FinalizadoConErrores --> [*]
    Error --> [*]
    Cancelado --> [*]
```

## 3.5 Descripción de los componentes

| # | Componente | Subsistema | Responsabilidad | Tecnología | Interfaz que expone |
|---|---|---|---|---|---|
| C1 | **Import Dashboard (UI)** | Presentación | Pantalla human-in-the-loop: previsualización, tabla de mapeo original vs. destino, confianza, edición manual e ignorar columna. | OWL 2, XML (QWeb), SCSS, JavaScript ES6 | Componentes OWL registrados en el `registry` de Odoo; consume RPC del backend. |
| C2 | **Control Tower (UI)** | Presentación | Panel de monitoreo: sesiones activas/encoladas/finalizadas, barra de progreso, registros/segundo, ETA y botones pausar/reanudar/cancelar. | OWL 2, SCSS, Chart-less SVG animado | Vista cliente de Odoo (`tag` de acción). |
| C3 | **WebSocket Listener** | Presentación | Suscripción al canal del Odoo Bus y actualización reactiva del estado de la UI sin *polling*. | JavaScript, servicio `bus_service` de Odoo | `subscribe(channel, callback)`. |
| C4 | **Controllers / RPC Layer** | Aplicación | Punto de entrada HTTP: subida del archivo, disparo del pre-mapeo, confirmación de la carga. Valida permisos y tamaño. | Python, `odoo.http`, decoradores `@route` y `@api.model` | Endpoints JSON-RPC. |
| C5 | **Pipeline Orchestrator** | Aplicación (servicios) | Coordina el flujo: lectura → detección de encabezados → cascada de mapeo → construcción de la propuesta. No contiene lógica de mapeo, la delega. | Python 3.11 | `run_premapping(session_id)`. |
| C6 | **File Reader / Sniffer** | Servicios | Lee XLSX/CSV, detecta codificación, delimitador y fila de encabezados; devuelve un DataFrame. | `pandas`, `openpyxl`, `chardet`, `csv.Sniffer` | `read(file) -> DataFrame, headers`. |
| C7 | **Hash Mapper** | Servicios · Motor de mapeo | Nivel 1: emparejamiento determinista contra `mapping.registry` en tiempo constante. | Python (`dict`), normalización con `unicodedata` | `map(headers) -> {header: field, confidence}`. |
| C8 | **Fuzzy Mapper** | Servicios · Motor de mapeo | Nivel 2: coincidencia aproximada por distancia de Levenshtein sobre los encabezados no resueltos, con umbral configurable. | `rapidfuzz` (o `python-Levenshtein`) | Misma interfaz que C7 (patrón *Strategy*). |
| C9 | **LLM Agent** | Servicios · Motor de mapeo | Nivel 3: envía nombre de columna + muestra de valores + campos aún disponibles a un LLM y obtiene el campo inferido con justificación. Incluye timeout, reintento y degradación. | Python, `requests`/SDK del proveedor, prompts versionados | Misma interfaz que C7; provider intercambiable (`llm_providers/`). |
| C10 | **Rules Engine / Cleaner** | Servicios | Normalización y validación vectorizada: correo, teléfono (E.164), documento, país, capitalización; detección de duplicados. | `pandas`, `re`, `email-validator`, `phonenumbers` | `clean(DataFrame, mapping) -> DataFrame, errors`. |
| C11 | **Job Manager** | Core · Asincronía | Fragmenta la sesión en chunks, crea los `import.job` y despacha los trabajos a la cola. | Python, `queue_job` (OCA) | `dispatch(session_id, chunk_size)`. |
| C12 | **Worker / Chunk Processor** | Core · Asincronía | Ejecuta un chunk: limpia, transforma y persiste en lotes; publica progreso; aísla errores por fila. | Python, `queue_job`, ORM de Odoo (`create_multi`) | Método decorado con `@job`. |
| C13 | **Persistence Layer** | Datos | Escritura por lotes en `res.partner` con `savepoints` de PostgreSQL para aislar fallos y política de duplicados. | ORM de Odoo, PostgreSQL 15+, `SAVEPOINT` | `write_batch(records, policy)`. |
| C14 | **Bus Publisher** | Infraestructura | Publica eventos de progreso, estado y finalización en el canal del Odoo Bus. | `bus.bus` de Odoo, WebSockets | `_sendone(channel, type, payload)`. |
| C15 | **Template Manager** | Servicios | Calcula la firma de encabezados, guarda mapeos validados y sugiere la plantilla aplicable. | Python, hashing SHA-256 de la firma | `match(headers) -> template`. |
| C16 | **Security & Config** | Transversal | Grupos, `ir.model.access.csv`, reglas de registro y parámetros del sistema (API key, chunk size, umbral). | Odoo Security Framework, `ir.config_parameter` | Declarativo (CSV/XML). |
| C17 | **Audit & Reporting** | Transversal | Historial de sesiones, contador de tokens/costo y generación del reporte descargable de filas fallidas. | Python, `xlsxwriter`, vistas de lista de Odoo | Acción de descarga. |
| C18 | **CI/CD** | DevOps | Ejecuta linters y pruebas en cada Pull Request; valida que el módulo instale en una base limpia. | GitHub Actions, `pytest`/`odoo-test`, `ruff`, `pylint-odoo` | Workflow en `.github/workflows/`. |

### Resumen de tecnologías

| Capa | Tecnologías |
|---|---|
| Frontend | OWL 2, XML/QWeb, SCSS, JavaScript ES6, WebSockets (Odoo Bus) |
| Backend | Python 3.11, Odoo 19 ORM, `pandas`, `rapidfuzz`, `chardet`, `phonenumbers`, `openpyxl` |
| Asincronía | `queue_job` (OCA), workers de Odoo |
| IA | API de un proveedor LLM (intercambiable mediante el patrón *Strategy*) |
| Datos | PostgreSQL 15+, SQL, `savepoints`, índices sobre `vat` y `email` |
| Calidad | `pytest`, `ruff`, `pylint-odoo`, GitHub Actions |
| Gestión | GitHub (repo, wiki, Projects), Figma, Miro |

## 3.6 Diagrama de componentes del sistema

```mermaid
graph TB
    subgraph P[" Capa de Presentación — OWL / Navegador"]
        C1["C1 Import Dashboard<br/>(Human-in-the-loop)"]
        C2["C2 Control Tower<br/>(Monitoreo)"]
        C3["C3 WebSocket Listener"]
    end

    subgraph A[" Capa de Aplicación — Odoo Backend"]
        C4["C4 Controllers / RPC"]
        C5["C5 Pipeline Orchestrator"]
        C6["C6 File Reader / Sniffer"]
        C15["C15 Template Manager"]
        subgraph M[" Motor de Mapeo en Cascada"]
            C7["C7 Hash Mapper<br/>determinista O(1)"]
            C8["C8 Fuzzy Mapper<br/>Levenshtein"]
            C9["C9 LLM Agent<br/>semántico"]
        end
        C10["C10 Rules Engine / Cleaner"]
    end

    subgraph Q[" Capa de Asincronía"]
        C11["C11 Job Manager<br/>chunking + dispatch"]
        C12["C12 Workers<br/>Chunk Processors"]
        C14["C14 Bus Publisher"]
    end

    subgraph D[" Capa de Datos"]
        C13["C13 Persistence Layer<br/>create_multi + savepoints"]
        DB[("PostgreSQL<br/>res.partner · import.*")]
    end

    subgraph T[" Transversales"]
        C16["C16 Security & Config"]
        C17["C17 Audit & Reporting"]
        C18["C18 CI/CD"]
    end

    EXT[" API LLM externa"]

    C1 -->|JSON-RPC| C4
    C2 -->|JSON-RPC| C4
    C3 <-->|WebSocket| C14
    C3 --> C2
    C4 --> C5
    C5 --> C6
    C5 --> C15
    C6 --> C7
    C7 -->|no resueltas| C8
    C8 -->|aún ambiguas| C9
    C9 <-->|prompt / respuesta| EXT
    C7 & C8 & C9 --> C1
    C4 -->|confirmación del usuario| C11
    C11 --> C12
    C12 --> C10
    C10 --> C13
    C13 --> DB
    C12 --> C14
    C12 --> C17
    C16 -.-> C4
    C16 -.-> C9
    C17 --> DB
    C18 -.-> A

    classDef ui fill:#3498db,stroke:#2980b9,color:#fff;
    classDef app fill:#2ecc71,stroke:#27ae60,color:#fff;
    classDef ia fill:#e74c3c,stroke:#c0392b,color:#fff;
    classDef queue fill:#e67e22,stroke:#d35400,color:#fff;
    classDef data fill:#34495e,stroke:#2c3e50,color:#fff;
    classDef cross fill:#9b59b6,stroke:#8e44ad,color:#fff;

    class C1,C2,C3 ui;
    class C4,C5,C6,C10,C15 app;
    class C7,C8,C9,EXT ia;
    class C11,C12,C14 queue;
    class C13,DB data;
    class C16,C17,C18 cross;
```

### Justificación del diseño

| Decisión | Alternativa descartada | Por qué |
|---|---|---|
| **Módulo nativo de Odoo** en lugar de aplicación externa | Servicio independiente (FastAPI + React) que consuma la API XML-RPC de Odoo | El usuario objetivo ya vive en Odoo. Un módulo nativo hereda autenticación, permisos, traducciones y el ORM; evita mantener una segunda infraestructura y elimina la latencia de red en cada escritura. Cubre RNF-11, RNF-14 y RNF-16. |
| **Arquitectura tri-capa** (presentación / aplicación / datos) | Lógica embebida en los modelos de Odoo | Separar los servicios (`services/`) de los modelos permite probar el motor de mapeo de forma aislada, sin levantar una base de datos, y mantener el código legible. Cubre RNF-15. |
| **Cascada hash → fuzzy → LLM** | Enviar todas las columnas directamente al LLM | El 70–80 % de las columnas se resuelven de forma determinista en microsegundos y con costo cero. Reservar el LLM para lo verdaderamente ambiguo reduce latencia, costo y exposición de datos. Cubre RNF-01 y RNF-17. |
| **Patrón *Strategy* en los mappers y en los proveedores LLM** | Llamada directa a un proveedor concreto | Permite cambiar de proveedor de IA o añadir un cuarto nivel de mapeo sin tocar el orquestador, y degradar a los niveles deterministas si el LLM cae. Cubre RNF-04. |
| **Human-in-the-loop obligatorio** | Carga automática sin validación | El costo de un mapeo equivocado en datos de clientes es alto y difícil de revertir. Mostrar origen y confianza convierte la IA en un asistente auditable, no en una caja negra. Cubre RNF-12 y el acuerdo A4. |
| **Procesamiento asíncrono con `queue_job`** | Procesamiento síncrono en la petición HTTP | Una carga de 100.000 registros excede cualquier timeout HTTP razonable y bloquea un worker de Odoo. Las colas devuelven el control al usuario de inmediato y permiten escalar añadiendo workers. Cubre RNF-01, RNF-02 y RNF-03. |
| **Chunking de 5.000 registros** | Un único job monolítico | Limita el uso de memoria por worker, permite paralelizar, hace el progreso medible y acota el impacto de un fallo. Cubre RNF-03 y RNF-05. |
| **Odoo Bus / WebSockets** | *Polling* AJAX cada 5 s | Con 20 usuarios y 5 sesiones activas, el polling genera carga constante e inútil y da una sensación de retraso. El bus empuja el evento cuando ocurre. Cubre RNF-02 y la latencia < 1 s. |
| **`savepoints` de PostgreSQL por registro** | Transacción única por chunk | Sin savepoints, una sola fila inválida invalida 5.000 registros correctos. Con ellos, el error se aísla y se reporta. Cubre RNF-05. |
| **`pandas` vectorizado para la limpieza** | Bucle `for` sobre las filas en Python puro | Las operaciones vectorizadas son órdenes de magnitud más rápidas sobre decenas de miles de filas. Cubre RNF-01. |
| **Escritura con `create_multi` en lotes** | `create()` registro por registro | Reduce drásticamente el número de round-trips al ORM y a la base de datos. Cubre RNF-01. |
| **Credenciales en `ir.config_parameter` cifrado** | API key en el código o en variables del repositorio | Evita la filtración de secretos y permite rotarlos sin desplegar. Cubre RNF-08. |

---

# 4. Interface Design (Mockups)

## 4.1 Prototipo interactivo

**Herramienta:** Figma
**Link al prototipo (modo presentación):** <!-- TODO: pegar link público de Figma -->
**Link al archivo de diseño:** <!-- TODO -->

> Inserte aquí las capturas de cada pantalla:
> `![Pantalla de carga](ruta/o/url-de-la-imagen.png)`

### Pantallas del prototipo

| # | Pantalla | Propósito | Elementos principales |
|---|---|---|---|
| P1 | **Lista de sesiones de importación** | Punto de entrada del módulo. | Tabla de sesiones con estado, fecha, usuario, filas totales/procesadas/fallidas · Botón *Nueva importación* · Filtros por estado |
| P2 | **Carga de archivo** | Subir el archivo e iniciar la sesión. | Zona de *drag & drop* · Formatos y tamaño admitidos · Selector de modelo destino (`Contactos`) · Selector de plantilla (opcional) · Botón *Analizar* |
| P3 | **Previsualización** | Confirmar que el archivo se leyó bien. | Tabla con las primeras 10 filas · Encabezados detectados · Codificación y delimitador detectados · Botones *Volver* / *Continuar* |
| P4 | **Mapeo human-in-the-loop** | Pantalla central del producto: validar la propuesta de la IA. | Por cada columna: nombre original, 3 valores de muestra, campo Odoo propuesto (desplegable editable), *badge* de origen (Determinista / Aproximado / IA / Manual), barra de confianza, botón *ignorar* · Panel lateral con resumen: N mapeadas, N ambiguas, N ignoradas · Al pasar el cursor sobre un badge de IA se muestra la justificación del modelo · Botones *Simular*, *Guardar como plantilla* y *Confirmar e importar* |
| P5 | **Confirmación de carga** | Última barrera antes de escribir. | Resumen del mapeo · Registros a crear vs. a actualizar · Duplicados detectados y política elegida · Advertencia de acción irreversible · Botón *Iniciar importación* |
| P6 | **Control Tower** | Monitorear el avance sin bloquear el ERP. | Tarjeta por sesión activa con barra de progreso animada, % , registros procesados/total, registros/segundo y ETA · Lista de chunks con su estado (en cola / procesando / OK / error) · Botones *Pausar*, *Reanudar*, *Cancelar* · Secciones "En cola" y "Finalizadas" |
| P7 | **Resultado y reporte de errores** | Cerrar el ciclo y permitir la corrección. | Resumen: creados, actualizados, omitidos, fallidos · Tabla de filas fallidas con número de fila, dato crudo y motivo · Botón *Descargar reporte XLSX* · Botón *Reintentar solo las fallidas* |
| P8 | **Configuración (administrador)** | Parametrizar el módulo. | Proveedor LLM y API key · Umbral de fuzzy matching · Tamaño de chunk · Número de reintentos · Consumo de tokens y costo acumulado |

### Guía de estilo

| Elemento | Definición |
|---|---|
| Sistema de diseño base | Odoo 19 Web Design System (para integrarse visualmente con el ERP) |
| Color primario | Púrpura Odoo `#714B67` |
| Color de éxito / determinista | `#28A745` |
| Color de advertencia / aproximado | `#FFC107` |
| Color de IA / semántico | `#9B59B6` |
| Color de error | `#DC3545` |
| Tipografía | Inter / Odoo default, 14 px base |
| Retícula | 12 columnas, responsive desde 1280 px |
| Accesibilidad | Contraste mínimo 4.5:1, foco visible, navegación completa por teclado, etiquetas ARIA en la tabla de mapeo |

## 4.2 Prueba del prototipo

### Sesión de pruebas de aceptación

| Dato | Valor |
|---|---|
| Fecha | <!-- TODO --> |
| Modalidad | <!-- TODO: presencial / virtual --> |
| Facilitador | <!-- TODO --> |
| Participantes | <!-- TODO: nombre y rol de cada usuario evaluado --> |
| Evidencia | <!-- TODO: link a grabación y notas --> |

### Casos de prueba iniciales

| ID | Caso de prueba | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-01 | Iniciar una nueva importación | Abrir el módulo → *Nueva importación* → arrastrar un XLSX | Se crea la sesión y avanza a la previsualización | <!-- TODO --> | <!-- OK / Observacion / Falla --> |
| CP-02 | Rechazo de formato inválido | Subir un archivo `.pdf` | Mensaje de error claro; no se crea la sesión | <!-- TODO --> | |
| CP-03 | Interpretar la previsualización | Revisar la tabla de las 10 primeras filas | El usuario reconoce sus datos y confirma que el archivo es el correcto | <!-- TODO --> | |
| CP-04 | Comprender el badge de origen | Preguntar al usuario qué significa el badge "IA" en una columna | El usuario explica correctamente que la asignación la propuso el modelo y que puede cambiarla | <!-- TODO --> | |
| CP-05 | Corregir un mapeo erróneo | Cambiar `Ciudad` de `street` a `city` en el desplegable | El cambio se refleja, el badge pasa a "Manual" y la confianza a 100 % | <!-- TODO --> | |
| CP-06 | Ignorar una columna irrelevante | Marcar *ignorar* en la columna `Observaciones internas` | La columna queda tachada y no se incluye en el resumen de campos a cargar | <!-- TODO --> | |
| CP-07 | Localizar las columnas dudosas | Pedir al usuario que encuentre las columnas de baja confianza | El usuario las localiza en menos de 30 s usando el panel de resumen | <!-- TODO --> | |
| CP-08 | Confirmar la carga | Pulsar *Confirmar e importar* y leer la pantalla de confirmación | El usuario entiende cuántos registros se crean, cuántos se actualizan y que la acción es irreversible | <!-- TODO --> | |
| CP-09 | Interpretar el Control Tower | Observar la pantalla de progreso | El usuario identifica el % de avance, el ETA y sabe que puede cerrar la pestaña sin perder la carga | <!-- TODO --> | |
| CP-10 | Cancelar una carga en curso | Pulsar *Cancelar* en una sesión activa | Aparece confirmación; al aceptar, la sesión pasa a *Cancelado* | <!-- TODO --> | |
| CP-11 | Entender el reporte de errores | Revisar la pantalla de resultado con 3 filas fallidas | El usuario identifica qué filas fallaron y por qué, y sabe cómo descargar el reporte | <!-- TODO --> | |
| CP-12 | Reutilizar una plantilla | Guardar el mapeo como plantilla y simular una segunda carga del mismo origen | El sistema aplica la plantilla y el mapeo aparece resuelto | <!-- TODO --> | |
| CP-13 | Tiempo total de la tarea | Cronometrar el flujo completo P2 → P7 | Menos de 10 minutos sin ayuda (RNF-11) | <!-- TODO --> | |

### Hallazgos y ajustes

| # | Hallazgo | Severidad | Acción / pantalla ajustada |
|---|---|---|---|
| 1 | <!-- TODO --> | <!-- Alta/Media/Baja --> | <!-- TODO --> |
| 2 | <!-- TODO --> | | |

### Acta de aceptación del diseño

> **¿El usuario/cliente aceptó el diseño?** <!-- TODO: Sí / Sí con observaciones / No -->
>
> **Observaciones del cliente:** <!-- TODO -->
>
> **Aprobado por:** <!-- TODO: nombre, cargo --> · **Fecha:** <!-- TODO -->
>
> **Evidencia de aprobación:** <!-- TODO: link al correo, acta firmada o grabación -->

---