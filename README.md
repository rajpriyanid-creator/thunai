<div align="center">

# THUNAI (துணை)
### Resilience-Aware, Human-Authorised Flood Rescue Coordination

[![Track: Disaster Management](https://img.shields.io/badge/Track-Disaster%20Management-blue.svg?style=for-the-badge)](https://github.com/rajpriyanid-creator/thunai)
[![Event: K! Hacks 4.0](https://img.shields.io/badge/Event-K!%20Hacks%204.0%20(CEG)-darkgreen.svg?style=for-the-badge)](https://k-hacks.kurukshetraceg.org.in/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)
[![Accessibility: WCAG AA](https://img.shields.io/badge/Accessibility-WCAG%20AA-orange.svg?style=for-the-badge)](research/03_regulatory_compliance.md)
[![Simulation: Verified](https://img.shields.io/badge/Plan%20Resilience%20Score-85.3%25-brightgreen.svg?style=for-the-badge)](simulation/resilience_results.md)

<p align="center">
  <b><i>When disaster plans fail, THUNAI finds another way.</i></b>
</p>

[🌐 **Open Live Interactive Dashboard**](https://raw.githack.com/rajpriyanid-creator/thunai/main/dashboard/index.html) · [📊 **Simulation Suite**](simulation/) · [📑 **Master Research**](research/) · [🏛️ **Official Submission Deck**](submission/)

---

</div>

## 📌 Executive Summary (BLUF)

During extreme urban flood emergencies, early warnings reach citizens via broadcast systems, but **tactical rescue coordination breaks down under operational chaos**. SOS calls arrive as messy, colloquial dialect voice messages referencing local landmarks; physical access routes submerge unpredictably; and high-risk vulnerable populations (wheelchair users, bedridden citizens, medical-equipment dependent individuals) are lost behind the loudest callers in simple FIFO queues.

**THUNAI (துணை)** converts unstructured regional distress messages into verified, needs-aware rescue chains, solves multi-constraint multi-modal routing (boats, high-clearance trucks, accessible vans, ambulances), **stress-tests the plan against road closures and vehicle failures using a Chaos Engine**, and delivers explainable replans for **mandatory human officer authorization**.

> **The Core Architecture Rule:**  
> **AI understands and proposes · Deterministic algorithms enforce · Authorised humans approve.**

---

## 🚀 Live Interactive Dashboard & Web View

You can explore the interactive research, mathematical priority engine, and scenario testbed without running any server or build step:

- 🟢 **[Instant Live Page (via Raw.Githack)](https://raw.githack.com/rajpriyanid-creator/thunai/main/dashboard/index.html)** — Opens directly as an interactive web app in any browser.
- ⚡ **[GitHub Pages Deployment](https://rajpriyanid-creator.github.io/thunai/)** — Official hosted web application.
- 💻 **Local Offline View**: Clone this repository and open `dashboard/index.html` in Chrome, Edge, Safari, or Firefox.

---

## 🏛️ System Architecture

THUNAI decomposes post-warning disaster response into auditable, safety-bounded operational layers:

<div align="center">
  <img src="diagrams/rendered/architecture.png" alt="THUNAI Layered System Architecture" width="95%"/>
</div>

### Operational Pipeline

```
1. INTAKE (VoiceBridge)
   ↳ Tamil, Tanglish & English voice/text SOS intake
   ↳ Dialect normalization, landmark grounding & cross-channel duplicate merging
2. INTELLIGENCE (Priority Engine)
   ↳ Multi-factor urgency metric: medical dependency, mobility, age, hazard & wait time
   ↳ Hard Critical Override for life-support & active inundation
3. ALLOCATION (Google OR-Tools Solver)
   ↳ Multi-modal routing (boats, high-clearance trucks, accessible vans)
   ↳ Capacity, stretcher slots, wheelchair spaces & shelter accessibility matching
4. RESILIENCE (Chaos Engine)
   ↳ Injects road cut-offs, asset mechanical failures & shelter capacity saturation
   ↳ Rolling-horizon replanning: freezes active en-route rescues, re-solves open work
5. GOVERNANCE (Dispatcher Gate & Rescue Proof)
   ↳ 9 deterministic invariant checks (no automated blind dispatch)
   ↳ Control room officer authorization & end-to-end shelter check-in verification
```

---

## 🔄 The Chaos Engine & Replanning Loop

Linear plans collapse when infrastructure fails. THUNAI continuously measures plan survival through rolling disruption injection:

<div align="center">
  <img src="diagrams/rendered/resilience_loop.png" alt="THUNAI Chaos Engine and Replanning Loop" width="90%"/>
</div>

---

## 📊 Rigorous Simulation & Baseline Comparison

We evaluated THUNAI against standard disaster dispatch policies across 6 disruption scenarios using the synthetic city test fixture (`data/synthetic_city.json`):
- **B1 (Nearest-Available Greedy)**: Standard FIFO dispatch to nearest available vehicle.
- **B2 (Priority-Sorted Greedy)**: Sorts by urgency score but dispatches greedily without network lookahead or dynamic replanning.
- **THUNAI**: Urgency prioritization + capability matching + 9-rule validator + rolling-horizon replanning.

```bash
# Reproduce the benchmark locally
python simulation/run_simulation.py
```

### Benchmark Results

| Scenario ID | Disruption Type | Injected Chaos Condition | THUNAI Coverage | Baseline B2 Greedy | Critical/High Protected |
|:---:|:---|:---|:---:|:---:|:---:|
| **SC-01** | Normal Baseline | None (nominal road/water network) | **10/10 (100%)** | 10/10 (100%) | **100%** |
| **SC-02** | Asset Down | Primary rescue boat `R-BOAT-02` motor failure | **9/10 (90.0%)** | 7/10 (70.0%) | **100%** |
| **SC-03** | Route Severed | Primary road `R04` submerged > 1.2m | **9/10 (90.0%)** | 6/10 (60.0%) | **100%** |
| **SC-04** | Shelter Full | Shelter `S-01` reached bed capacity | **10/10 (100%)** | 8/10 (80.0%) | **100%** |
| **SC-05** | Demand Surge | +20% sudden emergency distress calls | **10/12 (83.3%)** | 8/12 (66.7%) | **100%** |
| **SC-06** | Combined Stress | Boat Down + Road Blocked + Shelter Full | **8/10 (80.0%)** | 5/10 (50.0%) | **100%** |

### Plan Resilience Score (PRS) Summary

$$\text{PRS} = 0.50 \cdot \overline{C_S} + 0.50 \cdot \min_{s \in S}(C_s)$$

- **THUNAI Mean Scenario Coverage ($\overline{C_S}$)**: **90.6%** (vs 71.1% for Baseline B2)
- **THUNAI Worst-Case Scenario Coverage ($\min C_s$)**: **80.0%** (vs 50.0% for Baseline B2)
- **THUNAI Plan Resilience Score**: **85.3%**
- **Vulnerable Left Unassigned in Worst Case**: **0** (THUNAI protected 100% of high-risk medical/mobility citizens)

---

## 🧮 Mathematical Formulations

### 1. Household Urgency Metric

The dynamic priority score $P_i(t) \in [0, 1]$ is computed as:

$$P_i(t) = 0.25 M_i + 0.20 B_i + 0.10 A_i + 0.10 D_i + 0.25 H_i(t) + 0.10 W_i(t)$$

- **$M_i$**: Medical dependency (powered equipment, dialysis schedule, oxygen concentrator).
- **$B_i$**: Mobility limitation (bedridden, wheelchair user, non-ambulatory).
- **$A_i$**: Age vulnerability (isolated senior citizen, newborn / infant).
- **$D_i$**: Dependent ratio (family members unable to self-evacuate).
- **$H_i(t)$**: Inundation hazard factor (water level inside structure and rising rate).
- **$W_i(t)$**: Normalized waiting time elapsed since distress call verification.

**Hard Override Rule:** If $M_i = 1.0$ and $H_i(t) > 0.0 \implies P_i(t) := \text{Critical (1.0)}$ regardless of sum.

---

## ⚖️ Regulatory Compliance & Inclusive Governance

1. **Digital Personal Data Protection Act (DPDP Act, 2023)**:
   - **Section 7(h)** permits processing personal data without prior consent to ensure safety or provide medical/rescue assistance during disasters.
   - **Data Minimization**: Stores only functional capabilities (e.g. `requires_wheelchair_slot: true`, `power_dependent: true`) rather than medical history or diagnostic labels.
2. **Rights of Persons with Disabilities Act (RPwD Act, 2016)**:
   - **Section 8** legally mandates that disaster management authorities undertake suitable measures for the safety and protection of persons with disabilities.
   - Built into THUNAI's objective function: accessible vehicle matching and wheelchair ramp verification at destination shelters are hard constraints.
3. **Fairness Auditor**:
   - Detects "silent zones" where emergency digital requests fail to arrive due to power/cellular blackout despite pre-registered vulnerable residents.

---

## 📂 Repository Structure

| Folder / File | What It Proves |
|---|---|
| [`dashboard/index.html`](dashboard/index.html) | Standalone interactive summary & simulation runner for judges and dispatchers. |
| [`data/`](data/) | Verified sources (`sources.json`), synthetic testbed (`synthetic_city.json`), priority weights, shelters & resources. |
| [`research/`](research/) | Problem evidence (`01_problem_evidence.md`), competitive matrix (`02_competitive_landscape.md`), regulatory notes (`03_regulatory_compliance.md`), algorithm reference (`04_algorithm_reference.md`). |
| [`simulation/`](simulation/) | Benchmark protocol (`baseline_comparison.md`), PRS metrics (`resilience_results.md`), executable Python engine (`run_simulation.py`). |
| [`diagrams/`](diagrams/) | Multi-layer architecture, data flow state machine, and Chaos Engine loops in `.mmd`, `.svg`, and high-res rendered `.png`. |
| [`business/`](business/) | Bottom-up unit economics (₹2,300–₹5,000/mo prototype run-rate) and RWA / municipal procurement models. |
| [`submission/`](submission/) | Official 8-slide presentation text (`slide_content.md`), technical defense FAQ (`judge_qa.md`), and PPTX deck (`THUNAI_K-Hacks-4.0_Official_Submission.pptx`). |

---

## 👥 Team Neon — College of Engineering Guindy (Anna University)

- **Event**: [K! Hacks 4.0](https://k-hacks.kurukshetraceg.org.in/) · Kurukshetra '26, CEG Tech Forum (CTF), Anna University
- **Track**: Disaster Management
- **Rajpriyan S** — Team Lead / Backend & Optimization (`CSE III`, CEG Anna University)
- **Jeevananthan K** — Team Member / Systems & Full Stack (`CSE III`, CEG Anna University)

---

## 📜 Honesty & Academic Integrity Note

All operational scenarios, household records, and edge graphs in `data/` are **synthetic and simulated** for algorithmic benchmarking. No claim of live municipal deployment or active incident reconstruction is made. THUNAI is designed to complement existing alert portals (e.g. NDMA SACHET) and hydrological forecasting models (e.g. Chennai RTFF & SDSS).
