# THUNAI — Deep Research Report

**Research cut-off:** 26 November 2026  
**Question:** What credible evidence supports THUNAI's problem framing, how does it fit the existing Chennai/India disaster-management ecosystem, and what research-backed design and proof obligations should guide the prototype?

## 1. Executive assessment

THUNAI is strongest when presented as an **auditable rescue-coordination and decision-support layer that begins after a warning or distress report exists**. It should not be described as a new flood forecasting system, a national alert network, an autonomous rescue dispatcher, or a replacement for the control rooms and authorities already operating in Chennai.

The external evidence supports four claims:

- Chennai has experienced severe flood impacts in recent years. During Cyclone Michaung, the NDRF reports 19 teams deployed across Chennai and Thiruvallur and 6,271 people evacuated. An IIT Madras assessment report reproduced in the OA 180/2023 NGT filing bundle states that Nungambakkam recorded 530 mm between 2 and 4 December 2023. [E01][E02]
- India already has a national, geo-targeted, multilingual, multi-channel alert platform through NDMA SACHET. [E03]
- Tamil Nadu already operates a Chennai-focused Real Time Flood Forecasting and Spatial Decision Support System, with 74 watersheds and 989 km of modelled river length described on its portal. [E04]
- Disability inclusion is not merely a product differentiator: UNDRR guidance and Section 8 of India's Rights of Persons with Disabilities Act point to the need for inclusive disaster planning, communications and evacuation arrangements. [E05][E06][E07]

The technical approach is credible as a prototype direction: vehicle-routing models can express capacity, time windows and optional visits; emergency-logistics literature covers evacuation, relief distribution and casualty transportation. However, the precise THUNAI model, priority weights, route constraints, speech extraction quality and resilience metrics must be validated with actual runs and domain input. [E09][E10][E11][E12][E13]

**Overall judgement:** a coherent and defensible hackathon concept, with a distinctive resilience/replanning story. It is not yet an empirically validated operational system. The key proof task is to demonstrate that replanning improves validated, vulnerability-weighted coverage over fair baselines without relaxing safety constraints.

## 2. What the project is — and is not

**Project definition:** convert multilingual, unstructured emergency reports into verified structured requests; prioritise according to reviewable vulnerability and hazard factors; match households with compatible resources and shelters; stress-test plans against disruptions; replan affected work; and present a candidate plan to an authorised human for approval.

**It is:**
- a decision-support workflow for a dispatcher or authorised response officer;
- a coordination layer that may consume verified flood, road and shelter information from authorised sources;
- a system for transparent prioritisation, capability matching, disruption testing and auditability;
- a local-first software prototype using clearly marked synthetic data.

**It is not:**
- an official alert/forecast generator;
- an autonomous rescue service or an authority to dispatch emergency vehicles;
- a substitute for NDRF, SDRF, police, fire, ambulance, GCC, district administration or existing control rooms;
- proof that a particular vehicle can safely traverse a given water depth;
- a deployed or field-tested public safety system.

## 3. Chennai evidence and operating context

### 3.1 Cyclone Michaung: defensible facts

| Claim | Checked evidence | Safe wording |
|---|---|---|
| NDRF deployment and evacuations | NDRF's official operations page reports 19 teams deployed in Chennai and Thiruvallur and 6,271 persons evacuated. [E01] | “NDRF reports 19 teams deployed across Chennai and Thiruvallur and 6,271 people evacuated during Cyclone Michaung.” |
| Nungambakkam rainfall | An IIT Madras report included in the NGT OA 180/2023 filing bundle states the Nungambakkam Meteorological Station recorded 530 mm between 2 and 4 December 2023. [E02] | “An IIT Madras assessment report reproduced in the NGT filing records 530 mm at Nungambakkam from 2–4 December 2023.” |
| Operational need | The official rescue deployment establishes large response activity; it does **not** quantify SOS volume, missed requests, response delays or capability mismatches. [E01] | Use Michaung as context for response scale, not as quantitative proof of THUNAI's specific gap. |

The 530 mm number should not be loosely attributed to “TNPCB rainfall data.” The source bundle is a TNPCB filing before the NGT, and the 530 mm sentence is in the IIT Madras report embedded later in that bundle. Cite the complete filing and explain the embedded report attribution. [E02]

### 3.2 Existing systems: complement, do not duplicate

**NDMA SACHET.** SACHET describes itself as a CAP-based integrated alert system using geo-intelligence for near-real-time warnings. Its public page describes geo-targeted alerts, multiple languages and simultaneous dissemination channels, including SMS, mobile apps, browser notifications and RSS. [E03]

**Chennai RTFF & SDSS.** The Tamil Nadu flood-monitoring portal describes a World Bank-funded Real Time Flood Forecasting and Spatial Decision Support System. It describes 74 watersheds, 989 km of modelled river length, rainfall forecasting, hydrological and hydraulic models, lake-operation guidance, storm-water-drain modelling, 2D flood inundation and a web-based DSS. It also describes street-level inundation forecasts for identified flood-vulnerable areas. [E04]

**THUNAI's proposed position.** It should sit downstream of authorised warning/forecast and field-reporting processes. Its distinctive proposed tasks are:

1. intake and de-duplication of household distress reports;
2. verification and confidence-aware structuring of needs and locations;
3. transparent household prioritisation;
4. resource and shelter capability matching;
5. resilience stress-testing and rolling-horizon replanning;
6. rule validation, officer approval and an audit trail;
7. optional rescue-to-shelter confirmation.

The public sources reviewed do not prove that no existing agency or vendor already performs these tasks. Use **“THUNAI targets the coordination gap between warnings/forecasts and household-level rescue allocation”**, not “no other system does this.” Agency interviews and competitor discovery are still required.

## 4. Inclusion and policy basis

UNDRR notes that persons with disabilities may face barriers to warnings, appropriate transport, assistance from carers and access to required medical equipment. It emphasises consultation and disaggregated data. [E06] Its inclusive early-warning/early-action checklist spans governance, risk knowledge, detection/monitoring/forecasting, dissemination/communication and preparedness to respond, with gender and disability inclusion considered across the system. [E05]

Section 8 of the Rights of Persons with Disabilities Act, 2016, provides a direct Indian policy anchor for equal protection and safety for persons with disabilities in natural disasters. It also describes inclusion duties for NDMA/SDMA and record/information responsibilities for District Disaster Management Authorities. [E07]

**Design consequences:**
- store functional evacuation needs rather than unnecessary diagnoses;
- support accessible transport and shelter attributes as hard compatibility constraints;
- do not assume a smartphone, individual literacy, or ability to speak clearly under stress;
- provide volunteer-assisted intake and a non-digital verification path;
- consult persons with disabilities and representative organisations before fixing priority weights or workflows;
- audit under-reporting/silent zones so low digital reporting is not mistaken for low need.

The legislation supports inclusive design, but it does not certify the proposed score or prove that THUNAI is compliant. A deployment requires agency and legal review.

## 5. Technical research synthesis

### 5.1 Resource allocation and routing

Google OR-Tools documents vehicle-routing problems with capacities, time constraints, resource constraints and optional dropped visits. It explicitly cautions that VRPs become computationally difficult and that OR-Tools can return good, but not necessarily globally optimal, solutions. [E09] Its penalties documentation explains that skipped nodes can carry penalties, so priority-sensitive drop costs are an available modelling pattern. [E10]

Emergency-logistics reviews cover pre-disaster evacuation and facility location as well as post-disaster relief distribution and casualty transportation. [E11] Wider OR/MS reviews position optimisation as a core family of methods in disaster operations management while also highlighting modelling assumptions and research gaps. [E12][E13]

**Implication for THUNAI:** OR-Tools is a suitable candidate, not a magic guarantee. Build in stages: first compatible assignment and shelter feasibility; then route sequencing with capacity/time constraints; then scenario-based replanning. Make every hard constraint visible and test it independently of the solver.

### 5.2 The deterministic safety boundary

The model architecture in the master document is directionally sound:

- AI/speech components interpret language, extract candidate facts, ask follow-up questions and draft explanations;
- deterministic modules compute priority snapshots, solve assignments and enforce rules;
- authorised humans approve, modify or reject dispatch proposals.

The LLM must not declare a road passable, fabricate a GPS point, waive a capacity check or change dispatch state. Low-confidence facts need verification. Scripted disruption scenarios must remain available so the demo does not depend on a live model or venue connectivity.

### 5.3 Replanning under disruption

The strongest technical identity is not “AI dispatch”; it is **resilience-aware replanning**. When a road, boat or shelter fails, THUNAI should freeze completed and safely en-route work, invalidate only affected open assignments, re-solve the remaining problem, validate the new plan, show the difference and request approval.

Do not cancel an already-safe rescue merely because a new global plan has a slightly better objective. Stability is an objective, but never a reason to preserve an unsafe assignment.

## 6. Key design decisions recommended by the research

| Area | Recommendation | Why |
|---|---|---|
| Product position | Post-warning rescue coordination layer | SACHET and RTFF & SDSS already cover warning/forecast functions. |
| Intake | Preserve raw report, structured fields, confidence, candidate landmarks and verification status | Avoid silently turning uncertain language into dispatch facts. |
| Duplicate merging | Use location/time/text/contact signals only as candidate evidence; preserve every raw report | False merges can hide separate households; contact hashes are still personal-data-related. |
| Priority | Reviewable multi-factor urgency with water/hazard and waiting-time updates | Aligns with needs-first objective; weights require expert co-design and sensitivity analysis. |
| Allocation | Compatibility and shelter feasibility before routing; OR-Tools for the constrained routing layer | Reduces risk of optimising a plan that is impossible to execute. |
| Flood depths | Treat depth thresholds as configuration assumptions until verified by competent authorities | There is no source in the provided material validating the proposed vehicle-depth values. |
| Disruptions | Fixed scenario library plus optional schema-validated scenario suggestions | Stable, reproducible tests; LLM suggestions cannot change hard constraints. |
| Approval | Human approval required at the dispatch boundary; no timeout auto-approval | Keeps legal and operational authority with the responsible officer. |
| Data freshness | Every road, resource and shelter fact shows source and last-updated time | Stale facts can make a mathematically feasible plan unsafe. |
| Proof of rescue | Separate assigned, dispatched, arrived, rescued and shelter-confirmed states | Assignment is not successful rescue. |

## 7. Research-backed prototype scope

**Core demo gate:** a 30-household synthetic city, five rescue vehicles, two volunteer teams, three shelters and six named disruptions. All labels on the interface must say “SIMULATED”.

**Core end-to-end proof:**

1. create/ingest a synthetic SOS;
2. show raw message and extracted fields with confidence;
3. verify the location and needs;
4. compute a priority category with factor breakdown;
5. produce a feasible compatible assignment and shelter candidate;
6. inject a disruption;
7. produce a before/after assignment diff;
8. run the nine-rule validator;
9. block at least one deliberately invalid proposal with a clear reason;
10. require an officer approval action and append an audit event.

Rescue-to-shelter proof, CrowdVerify, Fairness Auditor, offline queue and SMS gateway are stretch/Level 2 features in the master document. Keep them clearly separate from the core MVP.

## 8. Market and implementation reality

The master document proposes apartment associations and campuses as early pilot customers, followed by municipal/district authorities, NGOs/CSR and later hospitals/care facilities. That is a plausible go-to-market hypothesis, not demonstrated demand. It needs interviews, pricing research, procurement mapping and pilot commitments.

Do not invent a TAM or subscription price. Use a bottom-up calculation only after sourcing counts of potential sites/zones and testing willingness to pay. The fastest validation step is not a large market slide; it is an interview with a campus/apartment emergency coordinator and a local disaster-management practitioner.

## 9. What is still unproven

- Whether local responders need this workflow and would use it during an incident.
- Whether authoritative live data feeds can be accessed and legally integrated.
- Tamil/Tanglish speech recognition and field-extraction quality under real noise, dialect and stress.
- Landmark resolution accuracy and safe fallback when landmarks are ambiguous.
- Whether the OR-Tools formulation gives useful allocations on realistic, larger networks.
- Whether plan recovery improves against fair nearest-compatible and priority-greedy baselines.
- Whether the priority score is fair, calibrated and operationally acceptable.
- Vehicle water-depth operating thresholds and shelter/medical suitability parameters.
- Field usability, offline behavior, incident security and legal compliance.

## 10. Conclusion

THUNAI has a research-supported basis for a software prototype: the response scale in Michaung is evidenced; adjacent warning and flood-forecast systems are documented; disability inclusion has clear policy support; and constrained vehicle routing is an established technical family. Its strongest claim is a **measurable coordination workflow that tests and repairs rescue plans before human-authorised dispatch**.

The next proof must be experimental, not rhetorical: reproducible synthetic benchmark runs, independent validator tests, a documented priority model, and feedback from the people who would operate or be affected by it.
