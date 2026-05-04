# Validator Selection Proof Walkthrough

This public walkthrough shows how validator-selection evidence can move from scoring inputs to visible explorer status using sanitized, fixture-based examples. It is written for retail participants, validator operators, and capital allocators who need to understand AI-assisted validator selection without reading implementation repos.

All examples are sanitized or fixture-derived. No contributor data, private endpoints, production validator keys, secrets, live chain state, consensus-code changes, or live validator-state mutations are included.

## Ordered Proof Flow

1. **Scoring request/input**: a sanitized evidence bundle describes validator reliability signals, confidence, and reason codes.
2. **Model or scoring artifact**: the scorecard or model output records the verdict, confidence, reason codes, and auditable inputs used to reach the recommendation.
3. **Registry/status interpretation**: the registry layer interprets the scoring artifact as a validator status, such as active, watchlist, probation, or manual review.
4. **Explorer-display interpretation**: a public explorer converts registry status into retail-facing language and links back to evidence artifacts.

## Data-Flow Diagram

```mermaid
flowchart LR
    A["1. Scoring request/input<br/>sanitized evidence bundle"] --> B["2. Model/scoring artifact<br/>verdict + reason codes"]
    B --> C["3. Registry/status interpretation<br/>eligible, watchlist, probation, override"]
    C --> D["4. Explorer-display interpretation<br/>retail-facing status + evidence links"]

    E["Public fixtures only"] -. constrains .-> A
    F["No consensus-code changes"] -. boundary .-> C
    G["No live validator-state mutation"] -. boundary .-> D
```

## End-To-End Sanitized Status Path

The fixture path below follows one validator from scoring input to public display:

| Stage | File | What It Shows |
| --- | --- | --- |
| Scoring request/input | [fixtures/01_scoring_request_input.json](../fixtures/01_scoring_request_input.json) | The validator has a safe-to-score evidence bundle, 0.82 confidence, positive recovery movement, and current-batch health. |
| Model/scoring artifact | [fixtures/02_model_scoring_artifact.json](../fixtures/02_model_scoring_artifact.json) | The scorecard emits `eligible` with auditable input fields and reason codes. |
| Registry/status interpretation | [fixtures/03_registry_status_interpretation.json](../fixtures/03_registry_status_interpretation.json) | The registry interpretation maps the artifact to `active`, `promote`, and Dynamic UNL `eligible`. |
| Explorer-display interpretation | [fixtures/04_explorer_display_interpretation.json](../fixtures/04_explorer_display_interpretation.json) | The explorer display shows `Eligible / Active` with evidence links and a non-live-state disclaimer. |

### Scoring Request Example

```json
{
  "validator_id": "val-demo-eligible-001",
  "request_id": "score-request-demo-001",
  "evidence_bundle": {
    "overall_verdict": "safe_to_score",
    "overall_confidence": 0.82,
    "score_input_fields": {
      "projected_live_voting_share": 0.82,
      "reliability_score_delta": 0.14,
      "checkpoint_continue_ratio": 1.0,
      "checkpoint_rollback_ratio": 0.0,
      "threshold_chosen_action": "continue"
    }
  }
}
```

### Model/Scoring Artifact Example

```json
{
  "artifact_id": "scoring-artifact-demo-001",
  "verdict": "eligible",
  "confidence": 0.82,
  "reason_codes": [
    "SCORING_READY_EVIDENCE",
    "POSITIVE_RECOVERY_SIGNAL",
    "WITHIN_THRESHOLDS",
    "CURRENT_BATCH_HEALTHY"
  ]
}
```

### Registry/Status Interpretation Example

```json
{
  "registry_status": "active",
  "registry_decision": "promote",
  "dynamic_unl_interpretation": {
    "unl_status": "eligible",
    "score_signal": "positive_registry_promotion",
    "risk_flags": []
  }
}
```

### Explorer-Display Interpretation Example

```json
{
  "explorer_status": "Eligible / Active",
  "visible_fields": {
    "dynamic_unl_status": "eligible",
    "registry_status": "active",
    "latest_decision": "promote",
    "watchlist": false,
    "probation": false,
    "override_active": false
  }
}
```

## Glossary

| Term | Retail Participant Meaning | Operator Meaning |
| --- | --- | --- |
| Dynamic UNL | A changing list of validators considered eligible or relevant for network trust decisions. | A validator-list process where status can respond to fresh evidence, reviews, and risk flags. |
| Scoring artifact | The visible evidence-backed recommendation, such as eligible or watchlist. | A structured output with verdict, confidence, reason codes, and auditable fields. |
| Registry status | The public status label attached to a validator record. | The interpreted operational state, such as active, manual review, watchlist, or probation. |
| Override | A clearly marked exception to normal scoring or registry treatment. | An authorized review action that must carry evidence, scope, and follow-up expectations. |
| Watchlist | A caution label that means the validator is being monitored. | A state requiring closer review, appeal handling, or next-epoch evidence collection. |
| Probation | A stronger caution label than watchlist. | A constrained state where follow-up evidence or override review is expected before normal status language returns. |
| Explorer status | The human-readable label shown in a public explorer. | A display interpretation of registry evidence, not a replacement for registry or consensus logic. |

## FAQ

### Why does AI-assisted validator selection matter for an independent Post Fiat L1?

An independent L1 needs validator trust decisions that can scale beyond a small manual committee while still being explainable. AI assistance can summarize reliability evidence, flag weak or conflicting records, and keep status recommendations consistent across validator cohorts. The trust benefit comes from showing the evidence path, not from asking users to accept an opaque model label.

### How can qualitative AI judgment remain auditable?

Qualitative judgment stays auditable when every recommendation points back to structured inputs, reason codes, confidence, review flags, and public evidence references. In this walkthrough, the scoring artifact records which fields drove the recommendation, and the explorer interpretation links back to the fixture evidence.

### Does this walkthrough modify consensus code?

No. It is a documentation and fixture artifact only. It does not modify consensus code, Dynamic UNL implementation code, validator keys, live node configuration, or live registry state.

### Does explorer status mean a validator was changed on-chain?

No. The explorer-display example is a public interpretation of sanitized fixture records. It is not a live chain state claim and does not mutate validator state.

### What should operators do with watchlist or probation labels?

Operators should treat those labels as review prompts. Watchlist means monitor or attach clarifying evidence. Probation means stronger follow-up is needed before the validator should be described with normal eligibility language.

### What should capital allocators look for?

Allocators should look for clear reason codes, stable evidence links, explicit override handling, and conservative display language. A validator-selection process is more trustworthy when the public can inspect why a status changed.

## Scope Boundary

This repository packages the proof flow at a high level. It does not create a new validator selector, router, scoring model, issuance engine, consensus patch, live Dynamic UNL updater, or production explorer integration.

