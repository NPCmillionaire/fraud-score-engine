# Fraud Scoring Engine — Design

Date: 2026-08-14
Status: Approved for implementation

## Purpose

A Python library + CLI that computes a fraud risk score (0-100) for
online, card-not-present credit card transactions, given a set of
transaction signals (AVS/CVV results, IP/billing/shipping geolocation,
device info, velocity, account age, etc.). The score maps to a risk
tier and a recommended decision (approve / review / decline), with a
full breakdown of which rules fired and why — explainability is a
first-class requirement, not an afterthought.

This is v1 of a larger eventual system (ingestion pipeline, automated
decisioning, analyst review dashboard). Those are out of scope here
and will be separate sub-projects, specced independently once this
engine's output shape is proven out.

## Scope decisions

- **Data**: synthetic/simulated transactions only. No real cardholder
  data, no PCI-DSS scope. A synthetic data generator is part of this
  project so the engine can be developed and tested without a real
  data source.
- **Interface**: Python library + CLI. No REST API in v1 — the engine
  is a pure function of transaction data in, `ScoreResult` out, so an
  API can wrap it later without redesign.
- **Scoring approach**: layered — hard-block rules (deterministic,
  instant-decline conditions) plus weighted, config-driven rules for
  everything else. No ML in v1; the rules layer is designed so a
  future ML-based scorer could be swapped in without changing the
  `Transaction` → `ScoreResult` interface.

## Architecture

```
fraud-score-engine/
  fraud_score/
    __init__.py
    models.py          # Transaction, ScoreResult dataclasses
    rules/
      __init__.py
      base.py           # Rule interface (hard-block vs weighted)
      hard_rules.py
      weighted_rules.py
    engine.py            # loads config, runs rules, produces ScoreResult
    config.py            # loads/validates rules.yaml
    cli.py                # `fraud-score score transaction.json`
  config/
    rules.yaml           # weights, thresholds, tunable without code changes
  synthetic/
    generate.py           # generates fake transactions (legit + fraud patterns)
  tests/
    test_hard_rules.py
    test_weighted_rules.py
    test_engine.py
  pyproject.toml
```

Rules are plain Python objects implementing a common interface
(`evaluate(transaction) -> RuleResult | None`), registered in
`hard_rules.py` / `weighted_rules.py`. Weights and thresholds live in
`config/rules.yaml`, not hardcoded, so tuning doesn't require code
changes. The engine (`engine.py`) loads config, runs hard rules first
(short-circuiting on first hit), then runs all weighted rules and sums
their contributions into a final score.

## Data model — `Transaction`

Input fields (all synthetic; note `card_bin` is the first 6 digits
only, never a full PAN):

- `transaction_id`, `timestamp`, `amount`, `currency`
- `card_bin`, `card_country`
- `avs_result`, `cvv_result` — match / mismatch / unavailable
- `billing_country`, `shipping_country`, `ip_country`, `ip_is_proxy_or_vpn`
- `customer_account_age_days`, `customer_email_domain`, `is_disposable_email`
- `device_id`, `device_is_new`
- `transactions_last_hour`, `transactions_last_24h`
- `order_value_percentile` — how this order compares to the customer's history

## Rules

**Hard-block tier** (any one match → score = 100, decision = decline,
evaluation stops; no further rules run):
- Card BIN or device ID on internal blocklist
- Impossible/contradictory geolocation (IP and billing country
  incompatible with plausible travel time)
- CVV mismatch on a transaction above a configurable high-value threshold

**Weighted tier** (each contributes configurable points toward the
0-100 score; all evaluated, all contributions summed and clamped to
100):
- AVS mismatch
- Billing/shipping/IP country mismatches
- VPN/proxy IP
- High velocity (transactions_last_hour / transactions_last_24h over
  configurable limits)
- New device
- Disposable email domain
- New account (low `customer_account_age_days`) combined with high
  `order_value_percentile`
- Risky card BIN/country (configurable list)

## Output — `ScoreResult`

```python
ScoreResult(
    transaction_id="...",
    score=73,                    # 0-100
    risk_tier="high",            # low (0-29) / medium (30-69) / high (70-100)
    decision="review",           # approve / review / decline
    triggered_rules=[
        {"rule": "avs_mismatch", "points": 25, "reason": "AVS result: no match"},
        {"rule": "high_velocity", "points": 20, "reason": "4 transactions in last hour (limit: 3)"},
        {"rule": "new_device", "points": 15, "reason": "device_id not previously seen for this account"},
    ],
)
```

Decision thresholds are config-driven, with defaults: score < 30 →
approve, 30-69 → review, ≥ 70 → decline. A hard-block rule firing
always forces score=100/decline regardless of configured thresholds.

## CLI

- `fraud-score generate --count 500 --fraud-rate 0.1 -o transactions.json`
  — generates a mix of normal and fraud-patterned synthetic transactions
- `fraud-score score transactions.json [--json]` — scores a file of
  transactions, prints a table or JSON
- `fraud-score score --interactive` — prompts for individual field
  values for quick manual testing

## Testing

- Unit tests per rule: trigger case and non-trigger case, using
  synthetic transactions built for that specific rule.
- Integration tests on the full engine:
  - Pure-legit transaction → approve, score near 0.
  - Single hard-block trigger → decline, score 100, regardless of
    other signals present.
  - Weighted signals accumulating across each threshold boundary
    (approve → review → decline).
- Synthetic generator itself gets a smoke test: generated "fraud
  pattern" transactions should score meaningfully higher on average
  than generated "legit pattern" transactions.

## Out of scope (future sub-projects)

- Ingestion pipeline (receiving live transaction events)
- Automated decisioning/action-taking on the decision output
- Analyst review dashboard/UI
- ML-based scoring (would replace or augment the weighted tier)
- Any real payment processor integration / real cardholder data
  (would bring PCI-DSS into scope)
