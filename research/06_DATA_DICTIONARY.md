# Data Dictionary and Fixture Semantics

All rows in `data/` are demo fixtures generated for this research pack. They do not refer to real households, roads, vehicles, shelters or SOS senders. Node IDs are abstract and must not be placed on a real Chennai map.

## Files

| File | Purpose |
|---|---|
| `households.csv` | 30 synthetic base households, vulnerability flags, hazard/wait factors and an example priority calculation. |
| `resources.csv` | Five synthetic vehicles plus two foot teams. Depth/capacity fields are simulation parameters only. |
| `shelters.csv` | Three fictional shelter profiles and capacity/accessibility attributes. |
| `road_network_edges.csv` | Abstract 20-edge road graph with base travel times and synthetic road state. |
| `waterway_edges.csv` | Six abstract water-route edges for boat-only routing tests. |
| `scenario_catalog.csv` | Six disruption definitions. |
| `additional_demand_plus20pct.csv` | Six added household profiles for the +20% scenario, using the same priority-factor fields as the base household fixture. |
| `sos_examples.csv` | Fictional Tanglish/English message examples, expected field categories and candidate duplicate grouping. Not an ASR dataset. |
| `validator_test_cases.csv` | Ten expected validator outcomes (nine rule families plus one valid control). They are test oracles, not test results. |
| `metric_definitions.csv` | Metric definitions and reporting cautions. |
| `experiment_matrix_900_runs.csv` | 50 seeds × 6 scenarios × 3 methods. Planned runs only. |
| `run_results_template.csv` | Empty results schema; intentionally no fabricated outcomes. |
| `source_register.csv` | Checked references and evidence limitations. |

## Household fields

- `M_medical`, `B_mobility`, `A_age`, `D_dependents`, `H_hazard`, `W_waiting`: normalised factors in [0,1] used in the initial master-document priority heuristic.
- `priority_score_raw`: weighted sum before any override.
- `priority_category`: category after threshold/override logic.
- `critical_override_applied`: 1 when powered-medical dependency and water inside the home are both flagged in this synthetic fixture.
- `location_status`: deliberately indicates abstract nodes, not geocoded locations.
- `consent_status`: synthetic test data only.

The fixture uses the master-document weights: 0.25M + 0.20B + 0.10A + 0.10D + 0.25H + 0.10W. Those weights are provisional. Their presence in the fixture is not an endorsement or validation.

## Resource fields

`max_road_depth_m` and `min_water_depth_m` are toy model values. They must never be interpreted as official vehicle or boat operating limits. `people_capacity`, wheelchair slots and stretcher slots are likewise illustrative and need agency/manufacturer verification for real use.

## Shelter fields

`ramp_access`, `powered_medical_backup`, `family_space`, `women_safe_area`, `bed_capacity`, `occupied_beds` and `reserved_beds` support a simple capability/capacity filter. These are fictional. Real shelters require verified accessibility assessments and real-time occupancy.

## Road edge fields

`base_state` is a synthetic initial state. Scenario changes are applied on top. `state_verified` only means the sample fixture has a boolean flag; it does not model an actual source-of-truth chain. Implement a source, reporter, verifier, timestamp and confidence record for real road reports.

## Scenario behavior

- SC02 blocks R04.
- SC03 disables BOAT-02.
- SC04 sets SHELTER-01 free beds to zero.
- SC05 adds six rows from `additional_demand_plus20pct.csv`.
- SC06 applies the SC02, SC03, SC04 and SC05 changes together.

## Reproducibility

The fixture is one fixed example. For statistical evaluation, use the seed field in the 900-run experiment matrix and generate a new but deterministic city per seed. Save each generated input snapshot or its content hash so every result can be reproduced.
