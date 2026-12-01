# Autonomous Trading Agents — from a hackathon to a production system

An end-to-end algorithmic trading platform designed, built and operated by one engineer:
live trading agents, an automated analyst that re-learns every week, a research pipeline
replaying years of tick data, a Telegram bot, a web dashboard and a CI/CD pipeline that
deploys to a Linux server.

> This repository is a **public overview**. The production code is private; this page
> describes the system and [`methodology_showcase.ipynb`](methodology_showcase.ipynb)
> demonstrates the evaluation method on synthetic data, with the proprietary parts masked.
> I'm happy to walk through the real code in an interview.

## How it started

The project began at the **Alpaca AI Trading Agents Hackathon** (lablab.ai × Alpaca) with an
autonomous options agent on paper trading: a "wheel" strategy (cash-secured puts / covered
calls), a deterministic risk guard (position sizing, exposure limits, circuit breakers), a
backtester and a React monitoring dashboard.

After the hackathon I kept going and moved to markets that trade **24/7** on MetaTrader 5.
More trades per day means faster, statistically meaningful feedback — which is what the
whole project is built around.

I started without a finance background: the project is an exercise in applying software
engineering and measurement discipline to markets.

## Where it is today

```mermaid
flowchart LR
    M[(Market data<br/>ticks · M1 bars)] --> A
    subgraph Live["Live — one service per account"]
        A[Trading agent<br/>entries · sizing · exits] <--> B[Broker / MT5]
    end
    A --> J[(Decision journal<br/>PostgreSQL)]
    J --> N[Automated analyst<br/>weekly re-learning · drift]
    J --> R[Morning review<br/>replays yesterday]
    N -->|proposal + evidence| T[Telegram bot]
    R --> T
    T -->|operator approves| A
    J --> D[Web dashboard]
    S[Research<br/>tick replays · walk-forward] -->|validated rules| N
```

### Live trading agents

The same engine runs as several independent services, one per account, each with its own
risk profile. Each agent:

- **enters** on market structure confirmed on several timeframes, filtered by regime
  signals learned per instrument;
- **sizes** each position from a conformity score under per-trade and per-day risk budgets;
- **manages** the trade actively — break-even, partial exits, a stepped profit lock,
  trailing stops, pyramiding financed only by locked-in gains, and a basket-level
  trailing stop on the day's total gain;
- **survives failures** — stops live at the broker, a virtual stop takes over if the broker
  refuses a level, and on restart the agent reconciles its state with the open positions;
- reloads its settings **hot** from per-account files: a parameter change never needs a restart.

### Automated analyst (MLOps)

- re-learns the exit committee and the entry filters **every week**
  (weekly re-learning was measured to beat monthly);
- monitors drift (PSI, live quality) and re-evaluates models walk-forward;
- **proposes** changes in Telegram with the evidence and a threshold; the operator approves
  or rejects. New ideas run in **shadow portfolios** first — nothing reaches a live account
  without human approval.

A **morning review** replays every position closed the day before against alternative exit
rules, flags mistakes (gains given back, losses taken against every timeframe, refused
stops…) and posts the report to Telegram.

### Research

- tick-level replays **including the broker's real spread**, on several years of data,
  with out-of-sample and walk-forward checks (heavier models trained on Colab);
- results reported **in days** — share of winning days, median day, worst day — because the
  goal is daily income, not a good-looking average;
- placebo tests and refutations are kept: most ideas are measured and rejected, and that
  is documented as carefully as what ships;
- a V2 applies the same method to real markets (FX, crypto, gold), re-learning the rules
  per market, in shadow mode.

### Operations

- **Telegram bot** — signals, daily reports, analyst proposals with OK / No buttons.
- **Web dashboard** — FastAPI + React: accounts, live controls (risk caps, kill switch),
  shadow portfolios, system health, analyst activity.
- **Infrastructure** — Linux VPS, MetaTrader 5 under Wine, one systemd service per account,
  PostgreSQL with hourly backups, Docker image.
- **CI/CD** — GitHub Actions: ~1,650 tests on Windows and Linux, linting, a security job
  that fails if a secret is committed, then promotion and deployment with per-service
  restart, health check and a Telegram deployment report.

## What the notebook shows

[`methodology_showcase.ipynb`](methodology_showcase.ipynb) runs on a synthetic market and
walks through the evaluation loop used for every rule:

1. positions measured in **R** (initial risk) and exit policies compared on the **same entries**;
2. judging a rule **in days**, not on an average;
3. a **placebo** test against random directions;
4. **walk-forward** re-learning, week by week.

Entry logic, production parameters, learned models, instruments and accounts are masked.
Its honest conclusion: on a market without an edge, exits reshape the results but never
create an edge — which is why the real work sits on the entry side and in the discipline
of measuring.

## Engineering principles

- **Measure before shipping.** No setting is chosen "because it feels right"; each one is
  replayed at tick level, with costs, out of sample, and judged in days.
- **Safety first.** Broker-side stops, virtual-stop fallback, state recovery, daily loss
  limits, shadow mode before real money, human approval for any live change.
- **Secrets never in the repository** — enforced by the CI.
- **A test for every production incident**, and small modules split by responsibility.

## Tech stack

Python 3.13 · pandas / NumPy · LightGBM / scikit-learn · MetaTrader 5 · FastAPI ·
React (Vite) · PostgreSQL · Docker · systemd · GitHub Actions · Telegram Bot API

## Run the notebook

```bash
pip install -r requirements.txt
jupyter notebook methodology_showcase.ipynb
```

## Disclaimer

Personal engineering and research project — not investment advice. Trading leveraged
products carries a high risk of loss; simulated results do not guarantee future ones.
