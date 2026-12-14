---
name: kalshi-macro
description: Cross-reference Kalshi prediction market probabilities with congressional trading signals and macro events for regime filtering or direct event-contract execution. Use when evaluating macro catalysts, regulatory odds, or Kalshi event contracts.
version: 0.1.0
metadata:
  hermes:
    tags: [trading, kalshi, macro, prediction-markets]
    category: trading
---

# Kalshi Event & Macro Confirmation (`kalshi-macro`)

## When to Use
- When evaluating whether macro/regulatory event odds (Fed rates, government shutdowns, FDA/agency approvals, defense budgets) confirm or contradict an `alpha-congress` equity thesis.
- When scanning Kalshi markets for mispriced probabilities driven by congressional committee activity.

## Procedure
1. **Query Relevant Contracts:** Search active Kalshi markets matching the macro theme or regulatory catalyst identified in the equity thesis.
2. **Regime Filter for Equities:**
   - If a Kalshi contract indicates `> 65%` probability of an adverse macro shock (e.g., hawkish rate surprise or sector-specific regulatory block), downgrade correlated `alpha-congress` equity conviction scores by `-15` points.
3. **Direct Event-Contract Check (When Kalshi Execution is Enabled):**
   - Compare implied probability (`Yes` ask price) against estimated catalyst probability from committee filings.
   - Require at least a `10%` edge (`estimated_prob - market_prob >= 0.10`), cap exposure at `2%` of bankroll per contract, and log Brier calibration scores separately in a file called `ledger.db` on the same folder as this SKILL.md file.

