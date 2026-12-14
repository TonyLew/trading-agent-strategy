# Trading Agent — Strategy Layer

This repo holds the **strategic layer** of an autonomous paper-trading
agent built on [Hermes](https://hermes-agent.nousresearch.com/docs),
running Claude as the underlying model. It is version-controlled
separately from the **operational layer** (live credentials, trade
ledgers, raw logs, session state) on purpose — see below.

## Why split strategy from operations?

An autonomous agent accumulates two very different kinds of state:

| | Strategic layer (this repo) | Operational layer (not here) |
|---|---|---|
| **What** | Skills (procedures), distilled rules, derived scoring models | Credentials, raw trade logs, session DBs, live ledgers |
| **Changes how often** | Rarely — only when a real lesson is learned | Constantly — every trade, every tick |
| **Who should review it** | A team, via PR | No one manually; it's machine-written exhaust |
| **Value** | Reusable knowledge — "how to act" | Record-keeping — "what happened" |
| **Git-friendly?** | Yes — prose/markdown, meaningful diffs | No — noisy, often binary-ish, sometimes sensitive |

Putting the operational layer in git would bury meaningful changes
under transactional noise (and risk leaking credentials). Putting the
strategic layer in git gets you review, audit trail, and rollback on
the small number of decisions that actually matter.

## What's in here

### `skills/`
Each subdirectory is a Claude Agent Skill (`SKILL.md` + YAML
frontmatter) — a self-contained procedure the agent loads on demand
when it matches the task at hand:

- **`alpha-congress/`** — congressional/insider trading signal
  pipeline: how to pull disclosures, score conviction, and hand off a
  candidate to `risk-execution`.
- **`risk-execution/`** — hard, non-negotiable risk guardrails (max
  position size, portfolio deployment caps, mandatory stop-loss/
  take-profit brackets) that gate every live order. This is the one
  skill in the repo you'd want to require review on before any change
  ships.
- **`post-mortem/`** — the procedure for turning a losing streak into
  a durable rule: reconcile closed trades, attribute the failure mode,
  and only promote it to `memory/active_rules.md` once it's happened
  `>= 2` times (avoids overfitting to a single bad trade).
- **`kalshi-macro/`** — a macro/prediction-market signal skill.

### `memory/`
- **`active_rules.md`** — rules the agent has actually learned from
  real outcomes, appended to only by the `post-mortem` skill, capped
  at ~15 bullets so it stays readable rather than growing forever.
- **`politician_scores.json`** — a derived scoring model (not a raw
  log), updated periodically as more trades close.

## How the agent actually consumes this

Skills are loaded **on demand**, matched by keyword against the task
at hand, not loaded all at once — so adding a skill here doesn't bloat
every interaction. `active_rules.md` is read explicitly before any
trade evaluation or execution, per the agent's standing instructions.

A git commit to this repo does **not** automatically change what the
live agent does — the live filesystem copy is still the one it reads
from. This repo is currently a manually-synced mirror for review and
history; a sync mechanism (pull-before-read or commit-after-write) is
a deliberate next step, not yet built.

## Governance model (proposed)

- `risk-execution/` changes: require review before merge — this gates
  real (paper) money decisions.
- `post-mortem/`, `alpha-congress/`, `kalshi-macro/`, and
  `active_rules.md`: apply immediately in production, reviewed here
  after the fact as an audit trail rather than a pre-merge gate — the
  value of self-correcting agent memory is largely lost if every
  lesson has to wait for human sign-off first.
