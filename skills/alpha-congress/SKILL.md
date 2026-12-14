---
name: alpha-congress
description: Fetch, filter, and score congressional stock disclosures from QuiverQuant to generate structured equity trade theses. Use when scanning for new political trades, running scheduled morning/intraday scans, or evaluating congressional trading signals.
version: 1.0.0
metadata:
  hermes:
    tags: [trading, quiverquant, alpha, equities]
    category: trading
---

# Congressional Alpha Signal Scanner (`alpha-congress`)

## When to Use
- Scheduled morning (09:00 AM ET) and intraday (every 2 hours) market scans.
- Manual requests via Ares/Telegram to check recent congressional filings or score a specific ticker.

## Prerequisites & Context
Before scoring any disclosure, read:
1. `~/trading-agent/memory/active_rules.md`
2. `~/trading-agent/memory/politician_scores.json`

## Procedure
1. **Fetch Filings:** Query the QuiverQuant congressional trading endpoint (via MCP or `python3 ~/trading-agent/scripts/fetch_quiver.py`) for filings reported in the last 48 hours.
2. **Apply Hard Filters:**
   - **Action:** Keep `Purchase` transactions only (ignore routine sales unless cluster-selling contradicts an open long thesis).
   - **Reporting Lag:** Calculate `lag_days = ReportDate - TransactionDate`. Drop filings with `lag_days > 14` unless at least 2 members of a relevant committee bought the same ticker within 10 days.
   - **Liquidity & Size:** Filter out trades under `$15,001` range minimum unless part of a multi-member cluster.
3. **Compute Conviction Score (0–100):**
   - Base score: `50`
   - Reporting lag `<= 3 days`: `+20` | `4–7 days`: `+10` | `8–14 days`: `0`
   - Committee jurisdiction directly oversees ticker's sector (e.g., Armed Services -> Defense, Energy -> Utilities/Oil, Financial Services -> Banks): `+15`
   - Trade size `> $50,000`: `+10` | `> $250,000`: `+15`
   - Multi-member cluster within 10 days: `+15`
   - Multiply final score by the politician's weight in `politician_scores.json` (default `1.0`), capped at `100`.
4. **Generate Thesis & Handoff:**
   - For any candidate scoring `>= 75`:
     - Write a thesis file to `~/trading-agent/data/theses/thesis_<TICKER>_<YYYY-MM-DD>.md` containing: Politician(s), Committee, Transaction vs. Report Date, Conviction Score, Catalyst Summary, Entry Target, Stop-Loss (`-7%`), and Take-Profit (`+15%`).
     - Log the signal in `~/trading-agent/data/ledger.db`.
     - Trigger the `risk-execution` skill with the thesis file path.
   - Send a summary of all scanned filings and top candidates to Telegram.

## Pitfalls
- **Stale Filings:** Under the STOCK Act, disclosures can arrive up to 45 days late. Never chase a stock that has already moved `> 8%` since `TransactionDate`.
- **Duplicate Alerts:** Check `ledger.db` using `(politician, ticker, transaction_date, amount)` as a unique key before alerting or executing.

