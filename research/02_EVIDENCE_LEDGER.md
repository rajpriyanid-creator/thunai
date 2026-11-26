# Evidence Ledger and Claim Audit

This ledger maps public claims to the source register (`data/source_register.csv`). It is intentionally conservative. “Verified” means the cited source supports the wording shown; it does not imply the entire THUNAI concept has been validated.

## 1. Safe-to-use factual claims

| Claim ID | Recommended wording | Source | Status | Notes |
|---|---|---|---|---|
| C01 | NDRF reports 19 teams deployed in Chennai and Thiruvallur during Cyclone Michaung, evacuating 6,271 people. | E01 | VERIFIED_EXTERNAL | Official NDRF page. Do not change “persons” into “households”. |
| C02 | An IIT Madras assessment report reproduced in the NGT OA 180/2023 filing bundle states Nungambakkam recorded 530 mm between 2–4 Dec 2023. | E02 | VERIFIED_EXTERNAL | Attribute the embedded report accurately. |
| C03 | NDMA SACHET is a geo-intelligence-based, multilingual, multi-channel alert-dissemination system. | E03 | VERIFIED_EXTERNAL | Does not establish a rescue-dispatch API. |
| C04 | Chennai RTFF & SDSS is a government-backed forecasting and spatial DSS project; its portal describes 74 watersheds and 989 km of modelled river. | E04 | VERIFIED_EXTERNAL | Does not establish household rescue assignment. |
| C05 | UNDRR guidance calls for gender-responsive and disability-inclusive early-warning and early-action systems. | E05 | VERIFIED_EXTERNAL | Guidance, not a THUNAI certification. |
| C06 | UNDRR highlights warning, transport, assistance and medical-equipment barriers affecting persons with disabilities. | E06 | VERIFIED_EXTERNAL | Supports inclusion rationale, not score weights. |
| C07 | Section 8 of the RPwD Act addresses equal protection/safety in natural disasters and inclusion in disaster management. | E07 | VERIFIED_EXTERNAL / LEGAL_REVIEW | Confirm official consolidated text before deployment. |
| C08 | Under the 13 Nov 2025 commencement notification, DPDP Act Sections 7–10 are scheduled to commence 18 months later, on 13 May 2027. | E08 | VERIFIED_EXTERNAL | As of 26 Nov 2026, Section 7 is not yet in force under this schedule. |
| C09 | OR-Tools supports constrained VRP formulations such as capacities, time windows and optional dropped visits, but does not guarantee global optimality in every case. | E09, E10 | VERIFIED_EXTERNAL | Model quality and runtime remain prototype-specific. |
| C10 | Emergency logistics and disaster operations have a substantial OR/MS research literature. | E11, E12, E13 | VERIFIED_EXTERNAL | Use academic reviews for context, not as validation of THUNAI's design. |

## 2. Claims that must remain hypotheses or simulation-only

| Claim ID | Claim | Status | Required proof |
|---|---|---|---|
| H01 | Tamil/Tanglish voice intake is accurate enough for real dispatch | UNMEASURED | Gold-labelled Tamil/Tanglish clips, independent transcription/extraction evaluation, noise and dialect slices, human verification study. |
| H02 | Landmark grounding safely resolves a distress location | UNMEASURED | Curated landmark benchmark, top-k accuracy, confidence calibration, ambiguity handling and human confirmation tests. |
| H03 | THUNAI gives better vulnerable-household coverage than nearest-available dispatch | UNMEASURED | Same deterministic seed, same resources, same hard constraints, multiple scenarios and confidence intervals. |
| H04 | THUNAI replans in seconds | UNMEASURED | Measured end-to-end replan latency on documented hardware and scenario sizes. |
| H05 | THUNAI has a higher PRS | UNMEASURED | Implement the canonical metric consistently and report all component metrics. |
| H06 | Current agencies have no integrated system like THUNAI | NOT ESTABLISHED | Stakeholder interviews, procurement/market scan, system integration review. Use “to our knowledge” only after bounded research. |
| H07 | Particular road-depth limits are safe for boats/vans/ambulances/trucks | NOT ESTABLISHED | Manufacturer and agency-approved vehicle specifications plus local operating SOPs. Synthetic values are test-only. |
| H08 | Subscription, municipal licence or CSR revenue is viable | BUSINESS HYPOTHESIS | Customer discovery, procurement mapping, pricing interviews, pilot agreements. |

## 3. Attribution note for the Michaung rainfall number

The deck currently attributes 530 mm to a “TNPCB report to NGT, OA 180/2023.” The filing PDF indeed contains TNPCB's material and an IIT Madras report annexed/reproduced within that bundle. The rainfall sentence occurs in the IIT Madras assessment report section. Use this attribution:

> “An IIT Madras assessment report reproduced in the TNPCB filing bundle before the National Green Tribunal in OA 180/2023 states that Nungambakkam recorded 530 mm between 2 and 4 December 2023.”

Source: E02. The NDRF evacuation figure is separately supported by E01. Keep the two figures as separate citations.

## 4. DPDP commencement note (important)

The MeitY Gazette notification G.S.R. 843(E), dated 13 November 2025, specifies staged commencement. Sections 7–10 are scheduled to commence 18 months after publication. Calendar arithmetic gives **13 May 2027**. Therefore, on the research cut-off date (26 November 2026), do not write that DPDP Section 7(h)'s disaster-related legitimate use is already available. The Act's commencement status and related rules should be rechecked immediately before any deployment or legal claim. Source: E08.

## 5. Prohibited / unsupported claims from the earlier master notes

Do not reuse the following without primary source verification: “98% / 85%” performance claims associated with named AI systems; “88% of agent pilots fail”; unsourced 2026 state flood statistics or financial figures; unverified satellite-phone or mesh-network claims; and any claim that THUNAI is “proven”, “field-safe”, “optimal”, or “fully autonomous”.

## 6. How to cite in repo documents and slides

Use stable source IDs `[E01]`–`[E14]` in working documents and link them to `data/source_register.csv`. For a slide, use short source footnotes with the organisation, document/page title and access URL. Do not paste claims from an abstract as though you read the full paper.
