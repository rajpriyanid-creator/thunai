# Demo Narrative and Proof Plan

## 1. Three-minute demo story

| Time | Screen/evidence | What the audience should learn |
|---|---|---|
| 0:00–0:20 | One fictional distress message; display `SIMULATED` | Emergency requests can arrive in fragments and non-standard language. |
| 0:20–0:50 | Raw text, extracted fields, confidence and candidate landmark | THUNAI preserves uncertainty and asks for verification. |
| 0:50–1:20 | Priority queue with factor breakdown | Urgency is explainable and can rise as hazard/waiting changes. |
| 1:20–1:50 | Candidate resource and shelter matches with validator checks | Capability and shelter fit matter alongside distance. |
| 1:50–2:30 | Inject blocked road + boat down + shelter full; show diff and coverage metrics | The plan is re-evaluated when assumptions change. |
| 2:30–2:50 | Deliberately invalid action is blocked; valid alternative is approved | Deterministic rules and human approval are real control boundaries. |
| 2:50–3:00 | Audit log, run ID and benchmark result from an actual completed run | Results are measured, reproducible and labelled synthetic. |

## 2. Evidence hierarchy

**Strongest:** raw inputs and versioned datasets; completed automated tests; deterministic run logs; independently repeatable benchmark results; signed review notes from relevant domain stakeholders.

**Supporting:** source ledger, architecture diagram, data dictionary, documented policy assumptions and risk register.

**Weak by itself:** attractive UI, a single hand-picked scenario, a solver objective value, an LLM explanation, or an unverified screenshot.

## 3. Prototype proof checklist

- [ ] All household/resource/shelter IDs are unique and references resolve.
- [ ] Synthetic category counts match the dataset card.
- [ ] Every priority score is reproducible from its factors and policy version.
- [ ] Medical-water override is applied and auditable.
- [ ] Capability, capacity, route, shelter, availability, time, priority exception, approval and freshness tests pass.
- [ ] One blocked proposal is shown with its exact rule and data source.
- [ ] A valid alternative can be approved by an authorised demo role.
- [ ] Scenario replay shows what changed and why.
- [ ] Completed/en-route work is visibly frozen during normal replanning.
- [ ] Every metric has numerator, denominator, units, seed, scenario and algorithm version.
- [ ] No unrun result is shown as measured.
- [ ] Backup recording and local fixtures are available if venue network fails.

## 4. Suggested proof bundle after implementation

`evidence/` can contain:

- `data-validation.json` and a readable `.md` summary;
- `validator-test-results.csv` plus test-run metadata;
- `benchmark-raw.csv` with one row per run;
- `benchmark-report.md` using the template;
- `scenario-replay/` exports for the six disruption cases;
- `demo/` short screen recording and screenshots (fictional data only);
- `stakeholder-feedback/` redacted review notes with consent;
- `known-limitations.md` and a dated risk register.

A “proof” report should state what the evidence actually proves and what it does not prove. Synthetic validation can prove that a software rule behaves as specified in a model. It cannot prove real-world evacuation safety.
