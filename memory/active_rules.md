# Active Trading Rules (Learned)

_Initialized: 2026-11-27 by Bond. No trade history yet — no learned rules to apply._

## How this file works
- This file is **appended to only**, by the `post-mortem` skill, when a specific
  failure mode causes `>= 2` consecutive losses (see `post-mortem/SKILL.md`).
- It never duplicates the baseline hard rules that already live in the skill
  files themselves (`alpha-congress`, `risk-execution`, `kalshi-macro`) —
  those are fixed procedure, not "learned" adjustments.
- Keep total rules under 15 bullets so context stays compact (per
  `post-mortem` pitfalls section). Oldest/lowest-value rules should be pruned
  before adding new ones once that limit is approached.

## Learned Rules
_(none yet — first candidates will appear after the first weekly audit with
sufficient closed-trade sample size)_

## 2026-12-14: All strategies except GEX_IC decommissioned
Per Tony's direct instruction, removed the other 4 paper-trading tracks
entirely (cron jobs deleted, not paused):
- `alpha-congress-scan` + `insider-dashboard-scan` (congressional/insider
  signal pipeline) — zero live trades beyond one rejected candidate in its
  whole run, no open positions to flatten.
- `run-grok-daily` (QQQ) — flat, no open positions.
- `run-gemini-daily` (SPY+GLD) — had 1 open SPY position (20.8797 sh,
  entered 703.04). Flattened via `DELETE /v2/positions/SPY` (market sell,
  filled ~701.265) since this was a strategy removal, not a signal-driven
  exit — logged in `gemini.json` with a note distinguishing it from a real
  strategy exit. Account confirmed 100% cash after ($99,751.53 equity).
- `run-chatgpt-orb` (SPY opening-range breakout) — flat, no open positions.
- `run-weekly-edge-audit` simplified to `run-gex-ic-weekly-audit`, scoped
  to GEX_IC only (stays silent while GEX_IC remains paused/inactive).
Ledger files for the removed strategies were left on disk as historical
record, not deleted. GEX_IC itself remains PAUSED (see below) — it was
not resumed by this cleanup, only everything else was removed around it.

## Known Data-Source Limitations
_(not "learned rules" in the post-mortem sense — operational notes about the
current data pipeline, recorded 2026-11-30 by Bond)_

- **QuiverQuant (official, MCP-connected):** authenticated and wired up, but
  the account has no active subscription for the datasets we need
  (congress trading, 13F institutional holdings). Blocked pending Tony
  activating a plan. Re-test before trusting its output.
- **Quantgress (unofficial 3rd-party, api.quantgress.dhruvmulajkar.me):**
  primary data source while QuiverQuant is pending. Used for paper trading
  specifically so data quality can be observed before trusting it further.
  - `/trades` (congressional disclosures): appears live, updates through
    at least 2026-11-29. Confirmed genuine by cross-checking Pelosi's
    known public trades. **No reliable sort — `offset`/`limit` do NOT
    guarantee newest-first.** Must pull a large multi-page sample and
    filter client-side by `filed_date`, never trust the first N rows as
    "most recent."
  - `/insiders` (SEC Form 4): **STALE / frozen snapshot.** Data only covers
    2026-09-03 through 2026-09-30 regardless of `limit`, `offset`, `sort`,
    or `date_from` params — none of them change the result. Do not use
    this dataset for live insider-trading signals until this is re-verified;
    treat any future "current" insider data from Quantgress with suspicion
    until cross-checked against a known public Form 4 filing.
  - No reliable way yet found to get current/live insider trading data
    from any connected source. If this matters for strategy, needs a
    different data source entirely.
- **insider-dashboard-scan fixed (2026-12-11):** Tony noticed the scan
  kept surfacing the same trades (Thiel/PLTR $122M, NFRX, PEPG, KNOP) for
  ~2 weeks. Root cause verified live: the data WAS refreshing every run
  (confirmed via direct scrape, "Last Updated: X minutes ago", fresh
  disclosures present) -- the bug was in the *framing*, not the data.
  The old prompt asked for "top 5-8 largest purchases" from a page
  showing a rolling ~30-day window, so a handful of mega-trades
  dominated the "largest" ranking for weeks since nothing bigger came
  along, masking the fact that smaller new trades were appearing daily.
  Fixed by changing the ranking criteria to RECENCY (only rows disclosed
  in the last 36 hours) instead of size, and added a dedup state file
  (`~/trading-agent/data/insider_scan_seen.json`, {ticker,name,date}
  tuples, pruned after 10 days) so the same disclosure is never
  re-flagged across cycles even if it stays in the page's rolling
  window. Tested live 2026-12-11: correctly surfaced 16 new Dec 8-10
  trades, zero carryover from the old mega-trades.
- **GEX_IB — RETIRED 2026-12-14, replaced by GEX_IC.** History for
  context: 0-DTE SPX iron butterflies pinned to the zero-gamma level,
  gated on positive net GEX. Never once got a live fill in its whole
  deployment (2026-12-07 to 2026-12-14). Root cause confirmed
  2026-12-08: its GEX calc pulled open interest from Alpaca's contracts
  endpoint, which is always prior-day's close -- but 0-DTE SPX/SPXW
  contracts are same-day-listed, so they didn't exist yesterday and
  virtually every strike's OI came back `None`. Of 285 contracts on
  12/08, 283 had `gex=0.0`; only 2 adjacent strikes had any nonzero
  value and single-handedly decided the day's positive/negative sign --
  the entry gate was effectively noise, not real dealer positioning.
  Weekly audit (2026-12-12) confirmed zero entries across all 4 trading
  days since inception. `gex_ib.json` never existed on disk. Retired
  rather than patched after Tony reviewed VIX-regime research and chose
  to replace it outright with a differently-gated strategy (see below).

- **GEX_IC — ON HOLD (2026-12-14).** Paused all 3 cron jobs (entry,
  exit, daily-review) after a modeled 5-year backtest (real VIX+SPX
  daily data, Black-Scholes pricing, NOT real historical options data --
  caveats documented in `~/trading-agent/scripts/backtest_gex_ic_modeled.py`)
  showed a concerning pattern: 86% of modeled trades got breached on
  VIX>24 days, net modeled P&L -$530,865 over 169 modeled trades (14.2%
  win rate), and widening wings/lowering delta didn't fix it (200pt/
  8-delta variant: still -$509,028). Never got a live fill, so nothing
  to unwind. Jobs are PAUSED not deleted -- resume with `hermes cron
  resume 20446534814d / e69e58ede4e9 / 99d6a7cb0000` if revisited.
- **GEX_IC strategy (2026-12-14), replaces GEX_IB:** 0-DTE SPX iron
  CONDOR (not a centered butterfly), gated on an elevated-VIX regime
  instead of a GEX sign. $10,000 bucket, 1 contract, one entry per day
  (9:45am ET), ~12-delta short strikes, 120-point SPX wings (scaled
  ~10x from published "10-15 points on SPY" high-VIX-IC guidance).
  - **Entry gate: VIX proxy > 24** (Tony's explicit threshold, after
    reviewing research showing iron condors in VIX 25-35 collect 2-3x
    normal premium but need wider wings/smaller size/lower delta than
    standard, and that negative dealer gamma + elevated VIX are closely
    correlated -- which is why GEX_IB's positive-GEX filter would have
    structurally sat out this exact regime rather than exploiting it).
  - **No live VIX feed exists on this data plan** (confirmed: Alpaca's
    index endpoint returns "forbidden: insufficient grants" for VIX same
    as it did for SPX). Proxy built instead: ATM implied vol of the SPX
    expiration nearest 30 calendar days out (`gex_lib.compute_vix_proxy`),
    solved the same Black-Scholes-bisection way as everything else here.
    This correlates with but will NOT exactly equal the official CBOE
    VIX print (real VIX is a variance-swap replication across a wide OTM
    strip, not just ATM IV) -- flagged to Tony, not yet independently
    validated against a real VIX print.
  - **Unlike GEX_IB, this proxy does NOT depend on open interest at
    all** -- only live bid/ask quotes -- so it sidesteps the stale-OI
    bug that killed GEX_IB entirely. Worth confirming this holds up once
    real trades accumulate, rather than assuming it's fixed by design.
  - Short strikes found via `gex_lib.find_strike_by_delta` (Black-Scholes
    delta on each candidate strike's own solved IV, picks the closest
    match to +/-0.12). Wings placed via nearest-strike lookup 120 points
    beyond each short.
  - **Exit logic (12:45-13:00 PT, polled every minute):** close early if
    debit-to-close <= 50% of credit received (the standard "manage
    winners at 50% max profit" convention, sourced from tastytrade's
    published short-premium research) OR if SPX has breached either
    short strike (Bond's own risk-management interpretation, not an
    explicit Tony instruction -- caps the loss short of full wing-width
    max loss). Otherwise rides to 0-DTE cash settlement.
  - Live-tested 2026-12-14: correctly computed vix_proxy=20.65 (from the
    2027-01-13 expiration, 30 days out) and correctly skipped since
    20.65 <= 24. Order-submission path (the actual 4-leg mleg sell) has
    NOT been live-tested yet -- every test so far hit the below-threshold
    skip branch before reaching it, same caveat GEX_IB had initially.
  - Standing objective (carried over verbatim from GEX_IB): test, learn,
    improve to maximize profit while minimizing money risked. Daily
    review at 13:05 PT (`run-gex-ic-daily-review`) + folded into the
    Saturday weekly audit.

- **AI-strategy paper trading (2026-12-07):** three strategies from
  `~/Git/ai-trading-contest-main/strategies/` are now live on Alpaca paper,
  $10,000 virtual bucket each, tracked in `~/trading-agent/data/strategy_ledgers/`:
  - `grok` — QQQ, 3 moving averages (50/150/200d), daily, no shorts, no stop.
  - `gemini` — IBS swing, SPY (proxy for US500) + GLD (proxy for XAUUSD).
    Nikkei/JP225 leg dropped (no decent Alpaca equivalent) per Tony's
    instruction. Stop-loss = 2.5x 20-day ATR.
  - `chatgpt` — opening range breakout, SPY (proxy for US500) only. DAX/DE40
    leg dropped per Tony's instruction. 5-min bars, runs 9:00-12:05 ET.
  - `claude` (the fourth strategy) was **not** deployed at all — it trades
    USDJPY/EURUSD and Alpaca has no forex support.
  - These proxies mean none of the three is a faithful replica of its
    original CFD-based backtest. Treat early results with extra skepticism
    until enough live samples accumulate to know if the substitution broke
    the edge.
  - Tony's explicit standing instruction (2026-12-07): **actively look for
    exploitable edges/patterns across all paper trading activity**, not
    just failure attribution. See `run-weekly-edge-audit` cron (Saturdays).

- **QuiverQuant public website (quiverquant.com/insiders/, scraped via
  Firecrawl, 2026-12-01):** confirmed LIVE and current (table shows
  same-day/next-day disclosures), and **requires no login** — it's a
  public page, not gated behind Tony's account. Only "alerts" (push
  notifications) are Premium-gated per the page's own copy; the data
  table itself is free and current. This may make the paid QuiverQuant
  API subscription unnecessary for insider trading data specifically —
  worth weighing before paying for a plan. Page is JS-rendered; scraping
  it requires `waitFor >= ~4000ms` or the table comes back empty.
  Standing cron job `insider-dashboard-scan` covers this twice daily.
