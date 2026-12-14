---
name: risk-execution
description: Validate position sizing, portfolio exposure limits, and bracket order parameters before executing paper trades on Alpaca. Use whenever a trade candidate is approved by an alpha skill or when managing open Alpaca positions.
version: 1.0.0
metadata:
  hermes:
    tags: [trading, alpaca, risk-management, execution]
    category: trading
---

# Risk Guardrails & Alpaca Execution (`risk-execution`)

## When to Use
- Immediately after `alpha-congress` (or another alpha skill) outputs a candidate with Conviction Score `>= 75`.
- When manually instructed via Ares/Telegram to enter, scale, or flatten a position.

## Hard Risk Rules (Non-Negotiable)
1. **Max Single Position:** Never allocate more than `4%` of total Alpaca paper account equity to a single ticker.
2. **Max Portfolio Deployment:** Never exceed `50%` total invested capital across all open positions (keep at least `50%` cash buffer).
3. **Max Sector Concentration:** Never exceed `15%` of total equity in any single GICS sector.
4. **No Duplicate Tickers:** Do not add to an existing open position unless explicitly executing a pre-defined cluster scale-in rule.
5. **Mandatory Brackets:** Every entry MUST include a stop-loss (`-7%` from entry or just below key support) and a take-profit target (`+15%` from entry).

## Procedure
1. **Inspect Account & Positions:** Call Alpaca MCP/API to fetch current `equity`, `buying_power`, open `positions`, and open `orders`.
2. **Run Deterministic Sizing Check:** Execute `python3 ~/trading-agent/scripts/check_risk.py --ticker <TICKER> --score <SCORE> --thesis <THESIS_PATH>` to compute exact share count and verify all 5 hard risk rules. If any check fails, abort execution and notify Telegram with the rejection reason.
3. **Submit Bracket Limit Order:**
   - Fetch current bid/ask quote on Alpaca. Set limit price at the midpoint (`(bid + ask) / 2`).
   - Submit a `buy` limit bracket order (`time_in_force: gtc` or `day`) with `take_profit` and `stop_loss` legs attached.
4. **Record & Notify:**
   - Update `~/trading-agent/data/ledger.db` with the Alpaca `order_id`, entry limit price, share quantity, and linked thesis file.
   - Send a Telegram confirmation containing: Ticker, Shares, Limit Price, Stop/Target levels, % of Equity used, and a 2-sentence thesis summary.

## Pitfalls
- **After-Hours / Pre-Market Fills:** Do not submit intraday bracket orders outside regular market hours (`09:30–16:00 ET`); queue them for market open or wait until the next intraday scan.
- **Wide Bid-Ask Spreads:** If `(ask - bid) / mid > 0.005` (0.5%), abort and alert Telegram instead of crossing a wide spread.

