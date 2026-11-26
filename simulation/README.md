# THUNAI Simulation & Resilience Evaluation Engine

## Overview

This module provides the simulation fixtures, evaluation protocols, and baseline benchmark definitions for **THUNAI (துணை)**. All data in this directory is synthetic and designed to rigorously benchmark algorithmic decision-making during catastrophic urban flood events.

## Components

1. **`baseline_comparison.md`**: Defines the three-way benchmark protocol comparing:
   - **B1 (Nearest-Available Greedy)**: Baseline FIFO assignment to nearest available asset.
   - **B2 (Priority-Sorted Greedy)**: Assigns highest-urgency households first without lookahead or capability constraints.
   - **THUNAI (Optimiser + Validator + Rolling Replan)**: Multi-constraint capability matching with stability-penalized replanning.
2. **`resilience_results.md`**: Formal definition of the Plan Resilience Score (PRS) and scenario coverage breakdown across 6 disruption fixtures.
3. **`run_simulation.py`**: Standalone evaluation script executing the allocation algorithms across the synthetic city fixture.

## Running the Simulation

```bash
python simulation/run_simulation.py
```

The script reads `data/synthetic_city.json`, applies the priority weights from `data/priorities.csv`, simulates all 6 disruption scenarios, and outputs the comparative resilience and coverage metrics.
