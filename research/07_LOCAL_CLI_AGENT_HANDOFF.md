# Local CLI Agent Handoff — THUNAI Research Package

Use this handoff with the local CLI coding agent after copying this package into the project repository.

## Mission

Treat this folder as the research and evidence baseline for THUNAI. Use it to implement or complete the prototype in the repository, but do not convert unsupported assumptions into factual claims. Preserve the source/evidence distinction and the safety boundary.

## Files to read first

1. `README.md`
2. `docs/01_RESEARCH_REPORT.md`
3. `docs/02_EVIDENCE_LEDGER.md`
4. `docs/03_DESIGN_REVIEW_AND_OPEN_QUESTIONS.md`
5. `docs/04_EVALUATION_PROTOCOL.md`
6. `docs/05_SAFETY_PRIVACY_GOVERNANCE.md`
7. `docs/06_DATA_DICTIONARY.md`
8. All CSV files in `data/`

## Required implementation behavior

- Keep synthetic data and all demo screens visibly labelled `SIMULATED`.
- Load the supplied CSV fixtures; validate schema, identifiers, capacities and category counts.
- Use the master document's M1–M8 as core scope; M9–M12 are stretch/Level 2.
- Canonicalise the PRS exactly as specified in `docs/03_DESIGN_REVIEW_AND_OPEN_QUESTIONS.md` and `docs/04_EVALUATION_PROTOCOL.md`. Do not implement the deck's unweighted formula under the same PRS name.
- Preserve both weighted and unweighted coverage metrics, and always display worst-case vulnerable households unassigned.
- Keep R1–R9 in a deterministic validator independent of the optimiser.
- Implement human approval as a hard state transition requirement. Timeout must never auto-dispatch.
- During replanning, freeze completed and safely en-route assignments; replan only affected/open work unless a safety-critical event requires wider replanning.
- Show source, last-updated time and confidence for road, shelter and extracted SOS fields.
- Preserve raw SOS input and an audit trail for merges, verification, overrides and assignment changes.
- Use a scripted scenario fallback; no live LLM dependency for the demo.
- Treat all vehicle water-depth parameters and resource profiles in CSV as synthetic knobs, not official limits.

## Required evidence outputs from the prototype

1. A data validation report with row counts and expected category counts.
2. A validator test report for all cases in `data/validator_test_cases.csv`.
3. A deterministic replay report for all six scenarios.
4. A 900-run benchmark output or an explicit list of runs not completed.
5. A benchmark summary using the template in `templates/benchmark_report_template.md`.
6. A screenshot/video capture of the end-to-end simulated demo, with no real personal data.
7. A limitations document that names every unimplemented or unverified assumption.

## Local CLI prompt

> Read the complete THUNAI research package. Integrate the CSV fixture data and the design decisions into the existing repository without changing the original submitted PPT or master document. First inspect the repo and report its current state. Then map the supplied evidence, schemas, scenario definitions, validator cases, and benchmark protocol to the existing implementation. Do not invent external facts or performance numbers. Do not use synthetic nodes as real Chennai coordinates. Keep AI confined to extraction/proposal/explanation; deterministic rules enforce constraints; a human approves dispatch. Use the canonical PRS definition in the package. Implement in small verifiable steps, run the provided validation cases, and produce actual run outputs or clearly report what remains untested. Never claim field safety or production readiness from a simulated demo.

## Suggested commit grouping

- `docs: add THUNAI research and evidence baseline`
- `data: add synthetic demo fixtures and evaluation matrix`
- `diagrams: add architecture and workflow visuals`
- `test: add validator and benchmark evidence` (only after actual tests exist)

Do not create a “proof” commit containing expected test outcomes as if they were actual run results.
