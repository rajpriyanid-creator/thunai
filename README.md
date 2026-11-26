# THUNAI — Git-ready Research & Evidence Pack

**Project:** THUNAI (துணை) — Resilience-aware, human-authorised flood-rescue coordination  
**Prepared:** 26 November 2026  
**Inputs reviewed:** the uploaded K! Hacks 4.0 submission deck and `THUNAI_K-Hacks-4.0_Master_Document.md`  
**Purpose:** research, evidence, diagrams, evaluation fixtures and implementation handoff for a local CLI agent.

> **This is not an application implementation and contains no production source code.** It is a research and non-code evidence package. The datasets are fictional simulation fixtures. No prototype performance results or field-safety claims are supplied.

## What is included

| Folder | Contents |
|---|---|
| `docs/` | Deep research synthesis, evidence ledger, design audit, benchmark protocol, safety/privacy guidance, data dictionary, demo proof plan, limitations and CLI handoff |
| `data/` | Fictional 30-household city fixture, resources, shelters, synthetic road and waterway graphs, six disruption definitions, 20% incremental demand, sample SOS strings, validator test cases, metric definitions, 900-run experiment matrix and empty results template |
| `diagrams/` | Editable SVG architecture, resilience/replanning loop and rescue-proof workflow |
| `web/` | Static offline HTML research brief (no app backend or external runtime dependencies) |
| `templates/` | Claim-to-proof matrix and benchmark report template |
| `references.bib` | Bibliographic records for verified research references |

## Highest-value research conclusions

1. THUNAI should be framed as a **post-warning rescue-coordination layer**. NDMA SACHET provides geo-targeted, multilingual alerts; Chennai's RTFF & SDSS provides flood forecasting and spatial decision support. THUNAI's proposed contribution is household need intake, capability-aware resource/shelter assignment, disruption replanning, validation and officer approval.
2. NDRF's official Michaung page reports 19 teams deployed in Chennai and Thiruvallur and 6,271 people evacuated. The 530 mm Nungambakkam statement appears in an IIT Madras assessment report reproduced in the NGT/TNPCB filing bundle; attribute it precisely.
3. The Rights of Persons with Disabilities Act, 2016, Section 8, is a strong policy basis for disability-inclusive disaster planning. It does not validate THUNAI's priority formula.
4. The DPDP commencement notification of 13 November 2025 schedules Sections 7–10 to commence after 18 months (13 May 2027). **As of 26 November 2026, Section 7's disaster-related legitimate-use clause is not yet in force under that notification.** Use consent-first controls and legal review; do not rely on the future clause as a current exemption.
5. The submission deck and master document use different Plan Resilience Score (PRS) definitions. This pack recommends one canonical, vulnerability-weighted coverage definition, with unweighted coverage and worst-case vulnerable-household counts reported separately.
6. No benchmark result, accuracy score, operational route threshold, or safety guarantee has been invented. The `run_results_template.csv` is intentionally empty.

## Suggested repository placement

Copy the contents of this folder into a repository path such as `research/` or `evidence/`. Keep the original master document and submitted deck in a separate `source-material/` folder if you want the repo to preserve the exact submission inputs.

## Start here

1. Read `docs/01_RESEARCH_REPORT.md`.
2. Review `docs/02_EVIDENCE_LEDGER.md` and `data/source_register.csv` before using any factual claim in a pitch.
3. Resolve the design mismatches in `docs/03_DESIGN_REVIEW_AND_OPEN_QUESTIONS.md`.
4. Hand `docs/07_LOCAL_CLI_AGENT_HANDOFF.md` to your local agent.
5. Do not publish simulated data as real Chennai household, road, shelter or incident data.

## Data status labels

- **VERIFIED_EXTERNAL:** claim directly supported by a checked source.
- **DESIGN_DECISION:** a THUNAI architecture or product choice from the master document.
- **SYNTHETIC:** generated fixture for testing only.
- **UNMEASURED:** must be produced by an actual prototype run.
- **LEGAL_REVIEW:** legal interpretation must be checked by counsel before deployment.

## Reproducibility note

The experiment matrix contains 900 run slots: 50 seeds × 6 scenarios × 3 methods. The CSV fixtures represent one illustrative city instance only. Your simulator must create deterministic seed variants and write actual outcomes into a copy of `data/run_results_template.csv`; do not fill it with guessed values.
