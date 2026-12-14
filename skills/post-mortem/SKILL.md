---
name: post-mortem
description: Reconcile closed and open Alpaca paper trades against original theses, update politician reliability weights, and refine active trading rules. Use at market close (4:30 PM ET), during weekly Saturday audits, or on demand via /audit.
version: 1.0.0
metadata:
  hermes:
    tags: [trading, journaling, learning, post-mortem]
    category: trading
---

# Post-Trade Attribution & Continuous Learning (`post-mortem`)

## When to Use
- Daily at `16:30 ET` (Mon–Fri) to reconcile fills and unrealized P&L.
- Weekly on `Saturday at 10:00 AM` to run statistical attribution and update `active_rules.md`.
- On demand when triggered via Ares (`/audit`).

## Procedure
1. **Reconcile Ledger:**
   - Query Alpaca for all closed orders, filled bracket legs, and current open positions.
   - Update `~/trading-agent/data/ledger.db` with actual fill prices, exit timestamps, realized P&L ($ and %), and holding duration.
2. **Analyze Closed Trades:**
   - Read the corresponding `~/trading-agent/data/theses/thesis_<TICKER>_<DATE>.md` for every trade closed since the last audit.
   - Classify each trade outcome into one primary driver:
     - `CATALYST_PLAYED_OUT` (hit take-profit or trended cleanly on thesis)
     - `REPORTING_LAG_DECAY` (move already happened prior to filing disclosure)
     - `STOPPED_OUT_NOISE` (stopped out intraday before thesis window expired)
     - `MACRO_DRAWDOWN` (broad sector/index selloff overwhelmed idiosyncratic catalyst)
3. **Update Politician Weights (`politician_scores.json`):**
   - For any politician with `>= 3` closed trades in `ledger.db`:
     - Win rate `> 60%` and positive expectancy -> increase weight by `+0.05` (max `1.30`).
     - Win rate `< 35%` or negative expectancy -> decrease weight by `-0.10` (min `0.50`).
4. **Refine Rules (`active_rules.md`):**
   - If a specific failure mode (e.g., `lag_days > 10` in a volatile sector) accounts for `>= 2` consecutive losses, append a concise, falsifiable rule to `~/trading-agent/memory/active_rules.md` (keep total rules under 15 bullets so context stays compact).
5. **Send Digest to Telegram:**
   - Report: Total Equity, Weekly Realized/Unrealized P&L, Win Rate, Best/Worst Trade attribution, and any diffs applied to `active_rules.md` or `politician_scores.json`.

## Pitfalls
- **Overfitting Small Samples:** Never rewrite core thresholds based on a single losing trade; require at least 3 samples before adjusting weights or adding negative constraints.

