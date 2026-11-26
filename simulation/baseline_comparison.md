# Baseline Comparison Protocol

## 1. Benchmarked Policies

| Policy ID | Policy Name | Description | Key Weakness Addressed by THUNAI |
|---|---|---|---|
| **B1** | Nearest-Available | Assigns rescue requests in FIFO arrival sequence to the geographically nearest available asset. Ignores vulnerability flags. | Vulnerable and medically fragile citizens are starved of timely rescue if requests arrive late. |
| **B2** | Priority-Sorted Greedy | Sorts requests by THUNAI Priority Score $P_i(t)$, then greedily assigns nearest available compatible asset. | Lacks dynamic replanning and network-level stability penalties when roads or assets fail. |
| **T** | THUNAI Engine | Urgency prioritization + strict capability matching + 9-rule validator + rolling-horizon replanning with stability lock. | Optimizes multi-modal routing while freezing safe en-route missions during disruption replans. |

## 2. Evaluation Metrics

Evaluated across $N=50$ random seeds with synthetic demand distributions:

1. **Vulnerability-Weighted Coverage ($C_w$)**: Sum of priority weights of successfully assigned households divided by total population priority weight:
   $$C_w = \frac{\sum_{i \in \text{Assigned}} w_i}{\sum_{i \in \text{All}} w_i}$$
2. **Vulnerable Households Unassigned ($U_{\text{vuln}}$)**: Count of households with medical dependency ($M_i \ge 0.7$) or severe mobility impairment ($B_i \ge 0.7$) left without validated evacuation.
3. **Priority-Weighted Mean Time-to-Rescue (PWMTR)**: Simulated time from distress signal to safe shelter arrival, weighted by household urgency.
4. **Plan Stability After Disruption ($S_{\text{plan}}$)**: Percentage of active operational dispatches preserved without churn when a disruption occurs.
5. **Replan Latency ($\tau_{\text{replan}}$)**: Elapsed seconds for the deterministic solver to return a validated revised rescue plan.

## 3. Reporting Protocol

All reported figures represent simulated metrics derived from the synthetic city testbed (`data/synthetic_city.json`). They establish algorithmic resilience and invariant preservation under extreme operational chaos.
