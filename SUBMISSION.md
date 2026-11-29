**Submission Header:** Problem 3 – Adversarial Market-Making Agent
**Candidate Name:** Ajoy Mathew
**Institution & Roll Identifier:** IIT Madras | CS23B101
**GitHub Repository Link:** https://github.com/ajoymathew07/adversarial-market-making-agent
**Target Commit Hash:** TBD

<!-- Strict limit: 800 words for the sections below. -->

## 1. Problem Definition

A market maker shows a bid and an ask and earns the gap when people trade with it. Most traders trade for their own reasons, so that gap is profit. Informed traders know where the price is heading and trade only when my quote is wrong, so they cost money. This is adverse selection.

The job: earn the spread, lose little to informed traders, stay within inventory limits, and hold up when conditions change or a rival competes. No data was given, so I also built the market.

## 2. Solution Approach with Use Case

| Step | You do | You get |
|---|---|---|
| 1 | `make run` | The final agent on 30 unseen seeds in 13 market conditions, in under 80 s |
| 2 | Read the console | Sharpe, PnL, drawdown and more per condition, with 95% CIs |
| 3 | Open `results/` | Report, CSV, four plots |
| 4 | Edit `config/default.toml` | Change any constraint without code |
| 5 | `python -m mm --agents skew,final` | Paired comparison against the baseline |

| Decision | Why | Cost |
|---|---|---|
| Simulate, not replay trades | Replayed trades can't react to my quotes or reveal who was informed | Checked against BTCUSDT trades |
| Agent sees only what a real maker sees | No hidden parameters | Noisier estimates |
| Tune on seeds 0–29, report on 1000–1029 | No tuning to the test | Less tuning data |
| Maximise worst-case Sharpe | Robust everywhere | ~13% less PnL |
| Each idea must beat a tuned control | Credit the idea, not retuning | Three ideas failed |

## 3. User Interface Design

No GUI: a CLI (`python -m mm --agents --seeds --scenarios`) driven by one commented config file; scenarios are override tables. Plots: Sharpe by condition, PnL breakdown, one episode up close, markouts.

## 4. System Architecture & Technical Approach

**Market.** The true value V is a hidden random walk (1 tick per step). Ordinary traders take a quote d ticks from V with probability e^(−kd). Informed traders see V ten steps ahead and trade when my quote is at least 1 tick wrong.

| Final agent (v5) | What it does |
|---|---|
| Kalman filter | Estimates V from order flow: unexpected buying means V is higher |
| Inventory skew | Shifts both quotes 0.2 ticks per lot held |
| Spread | 5 ticks each side, wider after losing fills |
| Flow intensity | Adapts to busier or quieter markets |

| Component | Choice | Why |
|---|---|---|
| Order book | Price → FIFO deque, sorted price list | Exact price-time priority, O(1) queue operations |
| Money | Integer ticks and lots | Exact PnL |
| Invariant monitor | Checks only what changed | O(n) per episode, not O(n²) |

## 5. Invariants, Concurrency & Edge Conditions

| Invariant | Enforced by |
|---|---|
| Position limit, sane sizes and prices | `apply_gate`, the only path to the book |
| No self-cross, no crossing a rival | The gate rejects the quote |
| No double fills, PnL reconciles, book never crossed | Monitor after every step; halts on violation |
| Determinism | Seeded generators; CI compares digests |

Episodes are single-threaded and share no state, so nothing races. Tests cover price-band edges, partial fills, FIFO ties, tampered cash, an agent pinned at its limit, and rival priority.

## 6. Empirical Benchmarks & Performance Metrics

v1 is the baseline (inventory skew); v2-tuned is the Kalman agent with a tuned fixed spread. Held-out seeds 1000–1029, 2000 steps, tick 0.01, limit 50 lots, 15% informed (40% toxic). ✔: paired difference from v2-tuned excludes 0.

| Condition | Sharpe v1 | Sharpe v2-tuned | Sharpe v5 | PnL v1 | PnL v2-tuned | PnL v5 |
|---|---|---|---|---|---|---|
| base | 0.18 | 3.23 | 4.61 ✔ | 0.45 | 16.42 | 14.37 ✔ |
| toxic | 0.41 | 4.01 | 5.19 ✔ | 1.83 | 20.83 | 17.17 ✔ |
| realistic_mix (unseen) | −0.54 | 2.19 | 3.01 ✔ | −2.86 | 10.89 | 9.30 ✔ |
| vs_v1 rival (unseen) | −1.17 | 0.08 | 0.29 ✔ | −5.17 | −0.37 | 0.50 |
| Average of 13 | 0.14 | 2.39 | 3.36 | 0.30 | 11.91 | 10.20 |

- v5's Sharpe is significantly higher in all 13 conditions; drawdown halves, PnL drops.
- Worst-case Sharpe: 4.23 dev, 4.27 held-out, so no overfitting.
- `make run`: under 80 s cold on GitHub's 4-core runner (limit 180 s); about 75,000 steps/s (Apple M5).

## 7. Trade-Off Analysis & Scalability Limits

| Chose | Over | Gave up |
|---|---|---|
| Discrete steps | Event-driven time | Sub-step latency races |
| Python and numpy | Rust or C++ | Raw speed |
| Kalman and skew | Machine learning | Possible edge, for derivability |

At 10× scale the bottleneck is the per-step Python loop, one core per episode. More episodes already run in parallel and could shard across machines by seed. Longer episodes need vectorised takers, a compiled book and streamed metrics. Limitation: ordinary flow never moves V.

## 8. AI Assistance Audit Log

Claude Code (Claude Opus 5.5) wrote code via subagents; I settled designs and reviewed every PR.

- **Leaked parameters.** The agent got the simulator's true parameters, so v2 was right by construction. I asked how a real maker could know them. Fix: estimate them from training seeds.
- **Frozen filter.** Capping fill probability at 1 froze the Kalman fair value at the position limit. Fix: uncapped intensity, plus a regression test.
- **Wrong toxicity score.** v3 marked fills against a fair value the fill itself moves, so markets without informed traders looked most toxic. A detection check caught it.

Full log: `docs/ai_audit_log.md`.
