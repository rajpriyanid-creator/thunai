# Dataset Card — THUNAI Synthetic Chennai-inspired Flood-Rescue Fixture

## Summary

A fictional 30-household city fixture plus six incremental synthetic requests for scenario testing. It uses abstract nodes and zones, not geospatial Chennai locations. It includes five mock rescue vehicles, two foot teams, three mock shelters, twenty abstract road edges and six disruption scenarios.

## Intended use

- schema validation;
- priority-engine smoke tests;
- capability/capacity/shelter constraint tests;
- scenario replay and replan demonstrations;
- deterministic benchmark development.

## Not intended for

- emergency dispatch;
- training operational vehicle drivers or rescue teams;
- real Chennai flood mapping;
- medical triage or clinical decisions;
- evaluating a real individual's vulnerability;
- public policy or resource planning without local data and authority review.

## Composition

The 30-household base fixture includes exactly 8 mobility-limited, 4 elderly-alone, 3 powered-medical-support and 3 infant-present profiles. Flags overlap by design. The additional-demand file contains six more fictional profiles (20% of 30).

## Provenance

Generated for this pack on 2026-11-26 using a fixed local random seed. It is not scraped, collected from, or modelled from named real residents. The synthetic zones, nodes, travel times, road states, shelter capacities and resource limits are invented test parameters.

## Bias and limitations

- Profiles are simplified and do not represent the diversity of disability, age, family structure or medical support needs.
- Priority weights are placeholders from the THUNAI master document, not calibrated weights.
- The abstract graph is not topographically or hydrologically accurate.
- No empirical Tamil speech-recognition dataset is supplied; SOS examples are fictional text prompts only.
- A passing test on this data establishes only software behavior against the modelled fixture.

## Maintenance

Version the file set and record hashes with every benchmark. Never add real personal data without an approved governance process, appropriate lawful basis, access controls and retention policy.
