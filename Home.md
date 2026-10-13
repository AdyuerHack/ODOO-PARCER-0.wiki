# Odoo Multi-Format Data Importer

> **integrative project 2**
> **Team:** Samuel Echeverri, Sara Vasquez, Adyuer Ojeda, Tomas Gañán, Victor Infante, Samuel Serpa
> **Repository:** [Repo](https://github.com/AdyuerHack/odoo-parser-0)
> **Project Board:** [Project](https://github.com/users/AdyuerHack/projects/12)
---
## Sprints
- [Sprint 0](https://github.com/AdyuerHack/odoo-parser-0/wiki/Sprint-0)
- [Sprint 1](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/Sprint-1)
- [Sprint 2](https://github.com/AdyuerHack/ODOO-PARCER-0/wiki/Sprint-2)
---

### Problem Statement

**Customer data homologation** is currently a manual task. When a company migrates to Odoo or receives third-party databases (from distributors, trade fairs, chambers of commerce, or legacy systems), each file arrives with different column headers: `NIT`, `Nit Client`, `Identification`, `Doc.`, or `RUT` all refer to the same concept, but Odoo expects the `vat` field. An analyst must open the file, interpret each column, manually rename them, and run the native importer—which fails at the first inconsistency, forcing the cycle to be repeated.

The three consecuences of the problem

| Symptom | Impact |
|---|---|
| Manual mapping time per file | from 2 to 5 h based on file size |
| Record rejection rate by the native importer | <!-- TODO: medir --> |
| Duplicates generated due to lack of standardization | <!-- TODO: medir --> |

## IMPORTANT!!!!!

Due to Odoo's characteristics, the repository must be migrated to a new version every month. The repository is currently on **Version 3 (V.3)**.

### Repository History

- [Repo 1](https://github.com/AdyuerHack/ODOO-PARCER-0)
- [Repo 2](https://github.com/AdyuerHack/ODOO-PARCERO-V1)
- [Repo 3](https://github.com/AdyuerHack/ODOO-PARSER-0-V3)

--- 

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

