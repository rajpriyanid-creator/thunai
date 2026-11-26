# Design Review, Metric Canonicalisation and Open Questions

## 1. Material inconsistencies found in the supplied materials

### 1.1 Plan Resilience Score definition mismatch

The submission deck states:

`PRS = 100 × mean_s(feasible assignments ÷ households needing help)`

The master document's Section 7.3 instead defines scenario coverage as a **vulnerability-weighted** fraction:

`C_s = (Σ_i w_i · a_i,s) / (Σ_i w_i)`

where `a_i,s = 1` only if household `i` has a fully validated assignment after scenario `s`, otherwise `0`. It further asks for mean coverage, worst-case coverage and vulnerable households unassigned in the worst case; it optionally combines mean and worst case using equal weights.

These are not the same metric. The deck's simple count may conceal a case where many low-need households are assigned but the most vulnerable are not.

**Recommended canonical definition for implementation:**

- `C_s` = vulnerability-weighted validated-assignment coverage for scenario `s`.
- `PRS_mean = 100 × mean_s(C_s)`.
- `PRS_worst = 100 × min_s(C_s)`.
- Always report `worst_case_vulnerable_unassigned_count` separately.
- Optional composite, if a single headline value is needed: `PRS_composite = 100 × [0.5 × mean_s(C_s) + 0.5 × min_s(C_s)]`.
- Also report `unweighted_household_coverage` so the weighting cannot hide raw counts.

Do not call the unweighted deck calculation PRS unless the team deliberately chooses that version and updates the master document and every report. Do not silently mix the two definitions.

### 1.2 Scope count mismatch

The master document's summary mentions “Core MVP = 5 modules” in one place, but its detailed scope table enumerates M1–M8 as the core demo. The architecture section also includes intake, registry, priority, resource/shelter registry, allocation, Chaos Engine, rule validator and dispatcher dashboard. Treat **M1–M8 as the current core scope**; the “5 modules” line is an editing inconsistency to fix.

### 1.3 Capability/safety language

The deck's phrase “9 checks” should be backed by a named nine-rule list (R1–R9) in the implementation and test plan. The master document supplies these rules. Do not add more rule counts without updating the tests.

## 2. Priority model review

The current proposal is:

`P_i(t) = 0.25M + 0.20B + 0.10A + 0.10D + 0.25H_i(t) + 0.10W_i(t)`

The master document identifies M/B/A/D/H/W as normalised 0–1 factors and marks the weights as placeholders to be tuned with domain experts. It proposes categories: Critical ≥ 0.70; High 0.50–0.69; Medium 0.30–0.49; Low < 0.30, plus a Critical override when `M = 1` and water is inside the home.

**Required clarifications before code is treated as meaningful:**

1. Define the scale for each factor in a versioned policy document. For example, a 0.4 medical-dependency score needs an operational definition, not an intuition.
2. Distinguish powered-medical support dependency from diagnosis. Store only functional needs needed for evacuation.
3. Decide whether infants and dependents are represented in separate factors without double-counting the same vulnerability.
4. Define the hazard factor from authoritative water-level/rise observations, including source, timestamp and uncertainty. Do not infer hazard from an unverified free-text phrase alone.
5. Define the waiting-time cap `T_max` and the update cadence.
6. Make the override explicit in audit output and test it against false positives/false negatives.
7. Have disability organisations, emergency responders and relevant health/evacuation experts review the factors and weights.
8. Run sensitivity analysis. Report whether small weight changes substantially alter assignment order and who remains unserved.
9. Allow a human override with a recorded reason; do not let the override silently rewrite raw data or source observations.

The formula is an initial decision-support heuristic, not a clinically validated triage score and not a substitute for an authorised emergency triage protocol.

## 3. Routing and resource capability

Use separate stages:

- **Feasibility stage:** determine whether the transport mode and resource can meet the household's functional needs and whether a destination shelter is suitable and has capacity.
- **Routing stage:** sequence feasible visits subject to capacity, duty windows, road conditions and time constraints.
- **Resilience stage:** replay the candidate plan under scenario changes and replan affected uncompleted work.

All water-depth thresholds and vehicle capacities in the supplied CSVs are intentionally synthetic. Replace them with signed-off equipment specifications and operational guidance before any field-facing use. Do not let a boat travel on a road edge or a road vehicle cross a blocked road because the route optimiser found it cheap.

## 4. Canonical nine-rule validator

| Rule | Hard/soft | Expected behavior |
|---|---|---|
| R1 Capability fit | Hard | Block resource/vehicle that cannot perform the required assistance or transport. |
| R2 Capacity | Hard | Block passenger, wheelchair-slot and stretcher-slot over-capacity. |
| R3 Route passability | Hard | Block closed/unverified routes for vehicle use; check mode-specific water/road rules. |
| R4 Shelter suitability/capacity | Hard | Block inaccessible or unsuitable shelter assignment and over-capacity. |
| R5 Resource availability | Hard | Block double-booking, failed/unavailable resource or out-of-duty assignment. |
| R6 Time window | Hard or explicit officer escalation | Do not silently accept an expired latest-safe-pickup time. |
| R7 Priority consistency | Review/flag | Flag lower-priority service when a higher-priority feasible request is bypassed; permit documented operational reasons. |
| R8 Human approval | Hard | No DISPATCHED state without authorised approval. |
| R9 Data freshness | Hard or confirm | Stale road/shelter data must be flagged and confirmed before assignment/dispatch. |

R7 is best implemented as an exception detector rather than a simplistic absolute block: real operations can contain mission constraints and safety conditions not captured by the ranking score. A human explanation must be recorded.

## 5. AI boundary and evidence quality

- Speech-to-text and an LLM produce candidate fields with confidence; they do not create ground truth.
- Landmark matching returns candidate locations and evidence; ambiguous location must stay unverified.
- The LLM's disruption suggestions are proposals from a closed schema. A deterministic library remains the fallback.
- The optimiser returns a candidate solution. The validator independently verifies it.
- The officer is the dispatch authority. Timeouts escalate; they do not auto-approve.

Maintain a data lineage record for every critical field: raw input, transformation, confidence, source, verifier, and timestamp.

## 6. Open questions that require people, not more code

1. Which control room or organisation would own incident intake and approval?
2. Who has lawful authority to view household profiles and change priority?
3. Which source is authoritative for water levels, road block status, shelter occupancy and fleet availability?
4. Which routes and vehicle depth restrictions are approved by the operating agencies?
5. Which languages and Chennai dialects must be supported at launch, and who validates the translations?
6. What is the approved SOP when a patient needs powered medical equipment, oxygen, stretcher assistance or a family-preserving evacuation?
7. How will people without phones, accessible devices or literacy enter the system?
8. What is the retention period for audio, contact hashes, location and audit records?
9. Which government procurement, cybersecurity and accessibility standards apply to a real pilot?
10. What is the escalation chain when the system is unavailable or its data is stale?

## 7. Decision log for the local CLI agent

- Use the master document's detailed M1–M8 as core; classify M9–M12 as Level 2.
- Implement one documented PRS definition only (recommended above) and include unweighted coverage as a second metric.
- Keep the nine rules independent of the optimiser.
- Preserve frozen in-progress rescue work during replanning.
- Mark every sample input and UI environment as simulated.
- Treat all threshold values in CSV fixtures as test parameters, never operating guidance.
- Never use the future DPDP Section 7 disaster clause as if it were in force on 26 Nov 2026.
