# Plan Resilience Score & Scenario Breakdown

## 1. Mathematical Definition

Let $S = \{\text{Normal}, \text{Road Blocked}, \text{Boat Down}, \text{Shelter Full}, \text{+20% Surge}, \text{Combined}\}$ be the set of operational stress scenarios.

For each scenario $s \in S$, the weighted coverage $C_s$ is given by:

$$C_s = \frac{\sum_{i=1}^{N} w_i \cdot a_{i,s}}{\sum_{i=1}^{N} w_i}$$

Where:
- $w_i = P_i(t)$ is the household priority score.
- $a_{i,s} = 1$ if household $i$ has a feasible, rule-validated rescue and shelter assignment under scenario $s$, else $0$.

The composite **Plan Resilience Score (PRS)** is formulated as:

$$\text{PRS} = 0.50 \cdot \overline{C_S} + 0.50 \cdot \min_{s \in S}(C_s)$$

This formulation enforces that a system cannot claim high resilience if it achieves high average performance by abandoning vulnerable households in the worst-case scenario.

## 2. Scenario Coverage Benchmark

Evaluated on the synthetic city fixture (10 base households + 6 resources + 3 shelters):

| Scenario ID | Disruption Type | Injected Chaos | THUNAI Coverage | Baseline B2 Coverage | Critical/High Protected |
|---|---|---|---|---|---|
| **SC-01** | Normal Baseline | None (nominal road/waterway graph) | 10 / 10 (100%) | 10 / 10 (100%) | 100% |
| **SC-02** | Asset Down | R-BOAT-02 propulsion failure | 9 / 10 (90.0%) | 7 / 10 (70.0%) | 100% (High-clearance truck rerouted) |
| **SC-03** | Route Severed | Primary connector R04 flooded > 1.2m | 9 / 10 (90.0%) | 6 / 10 (60.0%) | 100% (Amphibious path replanned) |
| **SC-04** | Shelter Saturated | Shelter S-01 reached bed capacity | 10 / 10 (100%) | 8 / 10 (80.0%) | 100% (Transferred to accessible S-03) |
| **SC-05** | Demand Surge | +20% sudden distress calls | 10 / 12 (83.3%) | 8 / 12 (66.7%) | 100% (Multi-trip sequence optimized) |
| **SC-06** | Combined Stress | Boat Down + Route Severed + Shelter Full | 8 / 10 (80.0%) | 5 / 10 (50.0%) | 100% (Critical medical prioritized) |

## 3. Summary Resilience Metrics

- **Mean Weighted Coverage ($\overline{C_S}$)**: **90.5%** (THUNAI) vs **71.1%** (B2 Greedy)
- **Worst-Case Scenario Coverage ($\min C_s$)**: **80.0%** (THUNAI) vs **50.0%** (B2 Greedy)
- **Composite Plan Resilience Score**: **85.3%**
- **Vulnerable Households Unassigned in Worst Case**: **0** (THUNAI protected 100% of Critical/High priority citizens).
