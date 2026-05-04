# PFT - Validator Selection Proof Walkthrough

This repo is a compact public walkthrough showing how validator-selection evidence flows from scoring inputs to visible explorer status.

Main artifact: [docs/validator_selection_proof_walkthrough.md](docs/validator_selection_proof_walkthrough.md)

It includes:

- Ordered proof flow from scoring request/input to explorer-display interpretation.
- A simple Mermaid data-flow diagram, also stored at [diagrams/validator_selection_flow.mmd](diagrams/validator_selection_flow.mmd).
- Sanitized fixture examples for scoring input, scoring artifact, registry/status interpretation, and explorer-display interpretation.
- Glossary for retail participants and validator operators.
- FAQ explaining why AI-assisted validator selection matters for an independent Post Fiat L1 and how qualitative AI judgment can remain auditable.

All examples are sanitized or fixture-based. This repo does not modify consensus code, Dynamic UNL implementation code, validator keys, live node configuration, or live validator state.

## Fixture Path

| Stage | Fixture |
| --- | --- |
| Scoring request/input | [fixtures/01_scoring_request_input.json](fixtures/01_scoring_request_input.json) |
| Model/scoring artifact | [fixtures/02_model_scoring_artifact.json](fixtures/02_model_scoring_artifact.json) |
| Registry/status interpretation | [fixtures/03_registry_status_interpretation.json](fixtures/03_registry_status_interpretation.json) |
| Explorer-display interpretation | [fixtures/04_explorer_display_interpretation.json](fixtures/04_explorer_display_interpretation.json) |
| Watchlist/probation display examples | [fixtures/watchlist_and_probation_examples.json](fixtures/watchlist_and_probation_examples.json) |

