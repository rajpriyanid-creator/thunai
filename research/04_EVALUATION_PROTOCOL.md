# THUNAI — Simulation and Benchmark Protocol

## 1. Purpose

Measure whether the proposed optimisation and disruption-replanning layer improves validated household coverage—especially for vulnerable households—over understandable greedy baselines. This protocol is designed for a software simulation, not a real flood response evaluation.

## 2. Test population and fixtures

The pack includes one fixed synthetic city fixture:

- 30 base households;
- 5 rescue vehicles: 2 boats, 1 high-clearance truck, 1 accessible van, 1 ambulance;
- 2 foot-assistance teams;
- 3 shelters with different capacity/accessibility/power profiles;
- 20 fictional road edges across an abstract graph;
- 6 disruption scenarios.

The household category mix follows the master concept: 8 mobility-limited profiles, 4 elderly-alone profiles, 3 powered-medical-support profiles and 3 infant-present profiles. These flags can overlap. The coordinates are **not geographic**; the network uses abstract node IDs only.

See `data/dataset_card.md` for limitations and usage restrictions.

## 3. Six fixed scenarios

| ID | Scenario | Injected change |
|---|---|---|
| SC01 | Normal baseline | No disruption. |
| SC02 | Road blocked | Edge R04 becomes blocked. |
| SC03 | Boat down | BOAT-02 becomes unavailable. |
| SC04 | Shelter full | SHELTER-01 free beds become zero. |
| SC05 | +20% demand | Add six synthetic households (6/30). |
| SC06 | Combined failure | R04 blocked, BOAT-02 down, SHELTER-01 full, six more households. |

Do not call SC06 a Michaung reconstruction. It is a fictional compound stress test only.

## 4. Algorithms compared

- **B1 — Nearest-compatible:** requests in arrival order; select the nearest available compatible resource and suitable shelter; respect the same hard constraints and time windows.
- **B2 — Priority-sorted greedy:** sort by the same priority policy, then choose nearest available compatible resource and suitable shelter; respect the same hard constraints and time windows.
- **THUNAI — Optimiser + validator + rolling replan:** constrained assignment/routing, validator, scenario re-evaluation, freeze completed/safely en-route assignments, replan affected open work.

For a fair comparison, all three methods must use the same input dataset, resource capacities, shelter conditions, road graph, priority policy and hard capability rules. The validator must not be disabled for the baselines; otherwise the comparison rewards unsafe behavior.

## 5. Experiment matrix

`data/experiment_matrix_900_runs.csv` contains 900 planned run slots:

`50 seeds × 6 scenarios × 3 methods = 900 runs`.

The supplied CSVs are one illustrative base fixture. The implementing simulator must generate 50 deterministic dataset variants, record the seed, and apply the same seed/scenario inputs to all three methods. The matrix is a plan, not evidence that any runs have already executed.

Recommended reproducibility record per run:

- seed and dataset version/hash;
- scenario ID and disruption timestamp;
- algorithm configuration and objective weights;
- solver status/objective and time limit;
- CPU, memory, OS and library versions;
- output plan version and validator results;
- metrics listed below.

## 6. Metrics to report

The complete definitions are in `data/metric_definitions.csv`.

Primary metrics:

1. vulnerability-weighted validated coverage (per scenario);
2. mean and worst-case coverage across scenarios;
3. worst-case vulnerable households left without a validated assignment;
4. unweighted household coverage;
5. priority-weighted rescue time for served households and explicit unserved counts;
6. replan latency (median, p95 and maximum);
7. plan stability (changed open assignments, excluding frozen completed/en-route work);
8. validator detection rate by rule, with false-blocks and missed violations;
9. resource utilisation;
10. intake extraction and duplicate-merging quality if those modules are evaluated.

Do not convert an unserved household into zero rescue time. Report it as unserved, then show time metrics for those served with the denominator stated.

## 7. Canonical Plan Resilience Score

For scenario `s`:

`C_s = Σ_i(w_i × a_i,s) / Σ_i(w_i)`

Where:

- `w_i` is the documented vulnerability/priority weight for household `i` (must be defined consistently before runs);
- `a_i,s = 1` only when household `i` has a fully validated assignment after scenario `s`, else 0.

Report:

- `PRS_mean = 100 × mean_s(C_s)`;
- `PRS_worst = 100 × min_s(C_s)`;
- `worst_case_vulnerable_unassigned_count`;
- `unweighted_household_coverage` as a separate metric.

Optional composite:

`PRS_composite = 100 × [0.5 × mean_s(C_s) + 0.5 × min_s(C_s)]`

Use the optional composite only if the team has explicitly adopted it and always show its components. This canonical definition resolves the deck/master inconsistency described in `docs/03_DESIGN_REVIEW_AND_OPEN_QUESTIONS.md`.

## 8. Statistical reporting

For the 50 seeds, report mean, standard deviation and 95% confidence intervals for each metric and method. Prefer paired comparisons because each method sees the same seed and scenario. Show per-scenario breakdowns; an overall mean can hide a catastrophic combined-failure result.

A useful addition is an ablation study:

- THUNAI without vulnerability weighting;
- THUNAI without rolling-horizon/frozen assignments;
- THUNAI without scenario pre-testing;
- THUNAI with validator disabled **only as a negative control**, never as a deployable mode.

## 9. Acceptance criteria (proposed, not observed)

These are engineering gates for a prototype, not official safety standards:

- 100% of the 10 validator test cases produce their expected decision in the test harness.
- No invalid assignment can transition to DISPATCHED without recorded approval.
- All 6 scenarios can be replayed offline and deterministically.
- A repeated run with the same seed/configuration produces the same input fixture and same result within the solver's documented determinism settings.
- No metric is shown without denominator, units, scenario and synthetic-data label.
- The demo can show at least one blocked proposal and one valid alternative.
- The results report includes worst-case vulnerable-household coverage, not only average coverage.

## 10. Results reporting

`data/run_results_template.csv` has headers only. Do not populate it until actual runs are complete.

Use `templates/benchmark_report_template.md` to report results. It requires exact configuration, raw run data, metric definitions, failed runs and caveats. Never put “X% faster”, “X% safer”, “proven resilience”, or “field-ready” on a slide without evidence from the corresponding study design.
