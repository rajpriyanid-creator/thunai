# Safety, Privacy and Governance Notes

**Scope:** design review for a prototype and a future pilot. This is not legal advice, an operational rescue SOP or a safety certification.

## 1. Non-negotiable operating boundary

- The software may propose and explain candidate plans.
- Deterministic rules must enforce declared hard constraints.
- An authorised officer retains final dispatch authority.
- No timeout, missing response or model-generated message may auto-approve a dispatch.
- If the system is unavailable, control-room SOPs remain authoritative.

## 2. Human factors and accountability

Every approval/override/rejection event should record:

- actor ID and role;
- action and target assignment/plan version;
- timestamp and time zone;
- before/after values;
- reason code and free-text explanation where appropriate;
- data sources and freshness labels shown to the actor;
- validator result and any unresolved warning.

The UI should distinguish clearly between **suggested**, **verified**, **approved**, **dispatched**, **arrived**, **rescued** and **shelter-confirmed**. Do not use a single “success” indicator to represent every stage.

## 3. Privacy-by-design

Recommended minimum data approach:

- collect voluntary preparedness profiles where possible;
- record functional requirements (e.g., wheelchair transfer assistance, powered equipment support, stretcher transfer) rather than diagnosis details;
- minimise exact personal identifiers and restrict access by role;
- separate raw audio from the structured request record and define short retention rules;
- hash contact identifiers only where the operational purpose justifies it; remember hashes can remain linkable personal data;
- encrypt data in transit and at rest in any deployed environment;
- define deletion, correction, access and incident-response processes;
- use fictional profiles in demos, never real household medical or disability data.

## 4. Legal position to handle carefully

### Rights of Persons with Disabilities Act, 2016

Section 8 addresses equal protection and safety for persons with disabilities in natural disasters and identifies disaster-management inclusion responsibilities. This is a relevant policy foundation for accessible intake, transport, shelters and response planning. [E07]

### Digital Personal Data Protection Act, 2023

The official MeitY Gazette notification G.S.R. 843(E), published 13 November 2025, sets out staged commencement. It schedules Sections 7–10, among others, to commence 18 months after publication, i.e. 13 May 2027. Therefore, **as of 26 November 2026, do not describe Section 7(h)'s disaster-related legitimate-use clause as already in force**. [E08]

Safe prototype wording:

> “Designed for consent-first, data-minimised handling of fictional demo data. Any real-world processing, including emergency use, requires an organisation-specific legal and privacy review under the provisions in force at the time of deployment.”

Do not infer that the future emergency provision authorises a product vendor to collect or process all household data for every purpose. The exact controller/processor role, lawful basis, notice, security, retention and disclosure arrangement needs counsel review.

## 5. Threat and misuse considerations

| Threat | Example | Minimum control |
|---|---|---|
| False SOS | Prank or malicious request | Corroboration, rate limiting, confidence flag, human verification; never silently delete raw reports. |
| Duplicate overcount | Same report forwarded many times | Candidate clustering while retaining raw reports and a merge audit trail. |
| Wrong landmark | Similar place names or incomplete dialect | Candidate list, confidence, explicit confirmation; allow GPS pin when available. |
| Prompt injection / model manipulation | Message asks model to ignore safety rules | Treat every input as untrusted data; schema-validate model output; no tool or dispatch authority in the model. |
| Stale road state | Old report still marks a road passable | Timestamp/source, freshness threshold, officer confirmation and fail-closed policy for critical routes. |
| Shelter capacity drift | Current occupancy differs from stored beds | Reserved capacity, live check-in/out, last-updated timestamp and confirmation. |
| Insider misuse | Unauthorised access or priority override | Role-based access, reasoned overrides, audit log and periodic review. |
| Data leakage | Audio/contact/location exposed | Data minimisation, role scoping, encryption, retention controls and incident response. |
| Algorithmic under-service | Quiet/low-connectivity zone receives fewer reports | Fairness Auditor, proactive outreach list and non-digital intake channels. |
| Unsafe overconfidence | UI displays route as safe based on toy depths | Label estimates, show provenance and never turn simulation thresholds into operating advice. |

## 6. Accessibility and inclusion checklist

- keyboard-accessible dispatcher interface and clear focus order;
- readable text, high contrast and non-colour status cues;
- plain-language labels and local-language support;
- no smartphone requirement for a rescued person to be counted;
- responder and shelter-operator confirmation options;
- functional needs used for matching, not unnecessary diagnosis;
- consultation with persons with disabilities and representative organisations;
- an audit for silent zones and digitally underrepresented communities.

## 7. Field deployment gates

Before any pilot involving real people or emergency workflows:

1. obtain written approval from the relevant authority and a named operational owner;
2. complete legal, privacy, security and accessibility review;
3. verify all vehicle capabilities and route constraints with relevant agencies;
4. verify shelter capabilities, capacities, power backup and check-in SOP;
5. perform tabletop exercises with responders and disability organisations;
6. run in shadow mode without dispatch authority;
7. document rollback and manual fallback procedures;
8. approve data retention, breach response and audit access;
9. only then consider a tightly scoped, supervised pilot.
