# Slide-by-Slide Content (K! Hacks 4.0 Official 8-Slide Template)

## Slide 1 — Title
- **Event**: [K! Hacks 4.0](https://k-hacks.kurukshetraceg.org.in/) (Kurukshetra, CEG Tech Forum)
- **Team Name**: Neon
- **College Name**: College of Engineering Guindy, Anna University, Chennai
- **Problem Track**: Disaster Management
- **Project Name**: THUNAI (துணை): Resilience-Aware Flood Rescue Coordination
- **Tagline**: When disaster plans fail, THUNAI finds another way.

## Slide 2 — Problem Statement
**Flood warnings reach people. Rescue coordination is where it breaks.**
- **Extreme Weather Context**: Intense precipitation causes rapid urban inundation; emergency control rooms are overwhelmed by thousands of concurrent distress calls.
- **Messy Distress Intake**: SOS signals arrive as dialect-heavy, forwarded voice notes referencing informal landmarks rather than coordinates.
- **Unfair Prioritization**: Medically dependent, elderly, and mobility-impaired individuals are lost in the queue behind loudest callers.
- **Capability Mismatch**: Incompatible assets deployed (e.g. standard dinghy for stretcher patient; shelter without ramp).
- **Brittle Execution**: A single submerged arterial road or engine breakdown collapses linear plans under pressure.
- **The Core Gap**: No integrated, needs-aware platform that understands informal distress, matches specialized capabilities, stress-tests against failures, and maintains auditable human control.

## Slide 3 — Solution Abstract
**THUNAI: Understand → Prioritise → Match → Stress-Test → Approve → Verify**
1. **Understand (VoiceBridge)**: Tamil, Tanglish, and English voice/text converted into structured needs with confidence scores, landmark grounding, and duplicate merging.
2. **Prioritise (Priority Engine)**: Transparent, auditable urgency scoring rising dynamically with water rise rate and waiting time.
3. **Match (Allocation Core)**: Google OR-Tools assigns boats, vans, trucks, and shelters by strict capability, capacity, and route accessibility.
4. **Stress-Test (Chaos Engine)**: Injects road closures, asset breakdowns, and shelter saturation to verify Plan Resilience Score (PRS).
5. **Approve (Dispatcher Dashboard)**: An authorised officer reviews and approves every dispatch order. Full cryptographic audit log.
6. **Verify (Rescue Proof)**: Evacuation confirmed at shelter check-in—closing the loop because "assigned" is not "rescued".
- **Guiding Axiom**: AI understands and proposes. Deterministic algorithms enforce. Authorised humans approve.

## Slide 4 — Architecture & System Design
- **Technology Stack**: React, FastAPI, PostgreSQL / PostGIS, Google OR-Tools, OpenStreetMap, Speech-to-Text, Structured JSON Extraction, Docker.
- **Safety Invariants**: 9 deterministic gates (resource availability, unique assignment, capacity limits, capability fit, household accessibility, shelter medical/ramp fit, route traversability, data freshness).
- **Human Authority**: Zero autonomous dispatch without explicit officer authorization.

## Slide 5 — Feasibility & Unique Selling Points
- **Feasibility Benchmark**: Evaluated on an auditable synthetic city testbed (households, diverse rescue fleet, accessible shelters, 6 chaos scenarios). Software-only, runs locally, zero exotic hardware required.
- **Unique Selling Points**:
  1. **Replans When Plans Fail**: Chaos Engine + Plan Resilience Score stress-tests assignments before and during operations.
  2. **Needs-First Matching**: Physiological vulnerability and vehicle capabilities dictate routing, not proximity alone.
  3. **Localized Intake**: Robust handling of colloquial Tamil/Tanglish dialects with landmark resolution and duplicate pruning.
  4. **Explainable Safety**: Invariant rule validator provides counterfactual reasons; every decision is preserved in an immutable audit trail.

## Slide 6 — Market Study & Business Model
- **Target Segments**:
  - Gated Communities & RWAs: Pre-monsoon resident registry and localized evacuation drills.
  - Campuses, Hospitals & Industry: Evacuation continuity planning and accessible fleet allocation.
  - Municipal & District Authorities: Zonal control room decision-support copilot.
  - NGOs & CSR Foundations: Community volunteer routing and accessible shelter coordination.
- **Go-To-Market Plan**: Phase 1 institutional pilots → Phase 2 monsoon drills and metric validation → Phase 3 municipal zonal integration.
- **Revenue Model**: Tiered annual facility subscriptions, municipal per-zone licensing, and integration training.

## Slide 7 — Research & References
1. **NDMA SACHET**: National Disaster Alert Portal (CAP multi-channel early warning).
2. **Chennai RTFF & SDSS**: Real-Time Flood Forecasting and Spatial Decision Support System.
3. **UNDRR (2023)**: Inclusive Early Warning Early Action: Checklist and Implementation Guide.
4. **Google OR-Tools**: Vehicle Routing with Capacities, Time Windows, and Pickups/Deliveries.
5. **Altay & Green / Caunhye et al.**: Operations research in disaster logistics and emergency fleet allocation.
6. **Statutory Frameworks**: DPDP Act 2023 (Section 7 legitimate use) & RPwD Act 2016 (Section 8 disaster safety).
- **GitHub Repository**: [github.com/rajpriyanid-creator/thunai](https://github.com/rajpriyanid-creator/thunai)

## Slide 8 — Team Details
- **Rajpriyan S** (Team Lead / Backend & Optimization) — CSE III, College of Engineering Guindy, Anna University
- **Jeevananthan K** (Team Member / Full Stack & Systems) — CSE III, College of Engineering Guindy, Anna University
