**Submission Header:** Problem 3 – Adversarial Market-Making Agent
**Candidate Name:** Ajoy Mathew
**Institution & Roll Identifier:** IIT Madras | CS23B101
**GitHub Repository Link:** https://github.com/ajoymathew07/adversarial-market-making-agent
**Target Commit Hash:** TBD

<!-- Strict limit: 800 words for the sections below. -->

## 1. Problem Definition

A market maker shows a bid and an ask and earns the gap when people trade with it. Most traders trade for their own reasons, so that gap is profit. Informed traders know where the price is heading and trade only when my quote is wrong, so they cost money. This is adverse selection.

The job: earn the spread, lose little to informed traders, stay within inventory limits, and hold up when conditions change or a rival competes.

## 2. Solution Approach with Use Case

I built the market, then improved the agent one idea at a time. Each idea was tuned on seeds 0–29 and had to beat a tuned control.

| Step | What I did | Why | Result (base) |
|---|---|---|---|
| 1 | Built the market: hidden value, ordinary and informed traders, order book, risk gate | No data; replayed trades can't react to quotes | Know who was informed |
| 2 | v0: fixed quotes around the last trade | Baseline | At the position limit 34% of the time |
| 3 | v1: skew quotes against inventory (Avellaneda–Stoikov) | Get out of positions | Never at the limit; Sharpe 0.18 |
| 4 | v2: Kalman fair value from order flow | The last trade lags the true value | Sharpe 1.10 |
| 5 | Estimated taker behaviour from own fills | Remove leaked simulator parameters | Honest estimates |
| 6 | Compared the market with a day of BTCUSDT trades | Check realism | Stress scenarios for bursty flow and fat tails |
| 7 | v3: widen after losing fills | Dodge informed traders | No gain; a 4-tick base spread did: 3.23 |
| 8 | v4: adapt to busier markets | Flow rate varies | Small gain on dev, flat held-out |
| 9 | Added a rival maker | The tournament has rivals | A tighter rival takes most flow |
| 10 | v5: tune everything jointly for worst-case Sharpe | Settings interact | 4.61, half the drawdown, ~13% less PnL |
| 11 | v6: undercut when losing volume | Win flow back | Loses money; v5 stays final |

## 3. User Interface Design

No GUI: a CLI (`python -m mm --agents --seeds --scenarios`) driven by one commented config file. `make run` prints one row per condition and writes a report, CSV and four plots.

## 4. System Architecture & Technical Approach

**Market.** The true value V is a hidden random walk. Ordinary traders take a quote d ticks from V with probability e^(−kd). Informed traders see V ten steps ahead.

| Final agent (v5) | What it does |
|---|---|
| Kalman filter | Unexpected buying means V is higher |
| Inventory skew | Shifts both quotes 0.2 ticks per lot held |
| Spread | 5 ticks, wider after losing fills |
| Flow intensity | Adapts to busier or quieter markets |

| Component | Choice | Why |
|---|---|---|
| Order book | Price → FIFO deque, sorted price list | Exact price-time priority |
| Money | Integer ticks and lots | Exact PnL |
| Invariant monitor | Checks only what changed | O(n) per episode, not O(n²) |

## 5. Invariants, Concurrency & Edge Conditions

| Invariant | Enforced by |
|---|---|
| Position limit, sane sizes and prices | `apply_gate`, the only path to the book |
| No self-cross, no crossing a rival | The gate rejects the quote |
| No double fills, PnL reconciles, book never crossed | Monitor after every step; halts on violation |
| Determinism | Seeded generators; CI compares digests |

Episodes are single-threaded and share no state, so nothing races. Tests cover price bands, partial fills, FIFO ties, tampered cash, an agent pinned at its limit, and rivals.

## 6. Empirical Benchmarks & Performance Metrics

v2-tuned is v2 with a 4-tick spread. Held-out seeds 1000–1029, 2000 steps, tick 0.01, limit 50 lots, 15% informed (40% toxic). ✔: paired difference from v2-tuned excludes 0.

| Condition | Sharpe v1 | Sharpe v2-tuned | Sharpe v5 | PnL v1 | PnL v2-tuned | PnL v5 |
|---|---|---|---|---|---|---|
| base | 0.18 | 3.23 | 4.61 ✔ | 0.45 | 16.42 | 14.37 ✔ |
| toxic | 0.41 | 4.01 | 5.19 ✔ | 1.83 | 20.83 | 17.17 ✔ |
| realistic_mix (unseen) | −0.54 | 2.19 | 3.01 ✔ | −2.86 | 10.89 | 9.30 ✔ |
| Average of 13 | 0.14 | 2.39 | 3.36 | 0.30 | 11.91 | 10.20 |

- v5's Sharpe is significantly higher in all 13 conditions.
- Worst-case Sharpe: 4.23 dev, 4.27 held-out, so no overfitting.
- `make run`: under 80 s cold on GitHub's 4-core runner (limit 180 s); about 75,000 steps/s (Apple M5).

## 7. Trade-Off Analysis & Scalability Limits

| Chose | Over | Gave up |
|---|---|---|
| Discrete steps | Event-driven time | Sub-step latency races |
| Python and numpy | Rust or C++ | Raw speed |
| Kalman and skew | Machine learning | Possible edge, for derivability |

At 10× scale the bottleneck is the per-step Python loop, one core per episode. More episodes already run in parallel and could shard across machines. Longer episodes need vectorised takers, a compiled book and streamed metrics. Limitation: ordinary flow never moves V.

## 8. AI Assistance Audit Log

Claude Code (Claude Opus 5.5) wrote code via subagents; I settled designs and reviewed every PR.

- **Leaked parameters.** The agent got the simulator's true parameters, so v2 was right by construction. I asked how a real maker could know them. Fix: estimate them from training seeds.
- **Wrong toxicity score.** v3 marked fills against a fair value the fill itself moves, so markets without informed traders looked most toxic. A detection check caught it.

Full log: `docs/ai_audit_log.md`.
