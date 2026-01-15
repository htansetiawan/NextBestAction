# N.B.A. — Next Best Action

**Reinforcement Learning for Optimal Sports Betting Decisions**

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

---

## Overview

**N.B.A.** (Next Best Action) is an institutional-grade reinforcement learning framework designed to ingest real-time NBA game telemetry and market lines to derive mathematically optimal betting decisions. Built on principles employed by quantitative trading desks and sophisticated betting syndicates, N.B.A. treats sports wagering as a sequential decision problem under uncertainty.

The system continuously learns from live game dynamics—player tracking data, momentum shifts, injury reports, and market movements—to identify edges invisible to traditional statistical models.

```
Market Inefficiency + Real-Time Signal Processing + Optimal Policy Learning = Edge
```

---

## Core Philosophy

Traditional sports betting models rely on pre-game predictions that become stale the moment tip-off occurs. N.B.A. operates differently:

1. **Continuous State Observation** — Every possession updates the agent's world model
2. **Dynamic Action Space** — Bet sizing and market selection adapt to live conditions
3. **Reward Shaping** — Optimizes for risk-adjusted returns, not raw accuracy
4. **Market Microstructure Awareness** — Models line movement, liquidity, and closing line value

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           N.B.A. SYSTEM ARCHITECTURE                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐ │
│  │   TELEMETRY  │   │    MARKET    │   │   FEATURE    │   │    POLICY    │ │
│  │   INGESTION  │──▶│  AGGREGATOR  │──▶│   ENGINEER   │──▶│    NETWORK   │ │
│  └──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘ │
│         │                  │                  │                  │         │
│         ▼                  ▼                  ▼                  ▼         │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐ │
│  │  Play-by-Play│   │ Odds Feeds   │   │  Temporal    │   │   Action     │ │
│  │  Box Scores  │   │ Line History │   │  Embeddings  │   │   Selection  │ │
│  │  Player Track│   │ Market Depth │   │  Graph Nets  │   │   Kelly Opt  │ │
│  └──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘ │
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │                        EXECUTION ENGINE                               │  │
│  │   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐              │  │
│  │   │  Position   │    │   Risk      │    │  Order      │              │  │
│  │   │  Manager    │───▶│   Control   │───▶│  Router     │              │  │
│  │   └─────────────┘    └─────────────┘    └─────────────┘              │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Key Features

### Real-Time Data Fusion

- **Live Statistics Pipeline** — Sub-second ingestion of play-by-play, box scores, and player tracking coordinates
- **Multi-Source Odds Aggregation** — Normalized feeds from major sportsbooks with latency monitoring
- **Injury & Lineup Detection** — NLP-driven parsing of injury reports and starting lineup announcements

### Reinforcement Learning Engine

- **State Representation** — High-dimensional encoding of game state, market state, and portfolio state
- **Policy Architecture** — Transformer-based policy network with attention over temporal sequences
- **Training Paradigm** — Offline RL from historical data + online fine-tuning during live games
- **Algorithms** — Support for PPO, SAC, Decision Transformer, and Conservative Q-Learning

### Risk Management

- **Kelly Criterion Integration** — Fractional Kelly sizing with configurable risk multipliers
- **Correlation Modeling** — Portfolio-level risk accounting for correlated outcomes
- **Drawdown Controls** — Hard limits and dynamic position scaling based on session P&L
- **Bankroll Segmentation** — Separate allocations for different edge profiles

### Market Modeling

- **Closing Line Value (CLV) Tracking** — Primary metric for edge validation
- **Line Movement Prediction** — Anticipate market moves before they occur
- **Vig-Adjusted True Odds** — Proprietary devigging algorithms
- **Steam Move Detection** — Identify sharp money across books

---

## Technical Stack

| Component | Technology |
|-----------|------------|
| Core Runtime | Python 3.11+ |
| RL Framework | PyTorch, Stable-Baselines3, CleanRL |
| Data Pipeline | Apache Kafka, Redis Streams |
| Feature Store | Feast, DuckDB |
| Model Serving | ONNX Runtime, TorchServe |
| Orchestration | Ray, Celery |
| Observability | Prometheus, Grafana, OpenTelemetry |
| Storage | TimescaleDB, ClickHouse |

---

## Installation

### Prerequisites

- Python 3.11 or higher
- Redis 7.0+
- PostgreSQL 15+ (with TimescaleDB extension)

### Quick Start

```bash
# Clone the repository
git clone https://github.com/your-org/NextBestAction.git
cd NextBestAction

# Create virtual environment
python -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -e ".[all]"

# Initialize configuration
nba init --config-dir ~/.nba

# Run database migrations
nba db upgrade

# Start the agent
nba run --mode paper
```

### Docker Deployment

```bash
docker compose up -d
```

---

## Configuration

N.B.A. uses a hierarchical configuration system. Create `~/.nba/config.yaml`:

```yaml
agent:
  algorithm: decision_transformer
  checkpoint: models/dt_v2.3.pt
  inference_device: cuda

data:
  feeds:
    - provider: nba_api
      endpoints: [play_by_play, boxscore, player_tracking]
    - provider: odds_api
      markets: [spreads, totals, moneylines, player_props]

  cache:
    backend: redis
    ttl_seconds: 5

risk:
  max_position_pct: 0.05      # Max 5% of bankroll per position
  kelly_fraction: 0.25         # Quarter Kelly
  daily_loss_limit_pct: 0.10   # Stop at 10% daily drawdown
  correlation_penalty: true

execution:
  mode: paper                  # paper | live
  min_edge_threshold: 0.02     # Require 2% expected edge
  books: [pinnacle, circa, bookmaker]
```

---

## Usage

### CLI Commands

```bash
# Run live agent
nba run --mode live --config ~/.nba/config.yaml

# Backtest a strategy
nba backtest --start 2023-01-01 --end 2024-01-01 --strategy momentum_live

# Train a new model
nba train --algorithm sac --episodes 100000 --output models/sac_v1.pt

# Analyze historical performance
nba analyze --metrics clv,roi,sharpe --period 30d

# Monitor live positions
nba positions --format table
```

### Python API

```python
from nba import Agent, Config, Environment

# Initialize
config = Config.from_yaml("~/.nba/config.yaml")
env = Environment(config.data)
agent = Agent.load(config.agent.checkpoint)

# Run inference
while env.is_live():
    state = env.observe()
    action = agent.act(state)

    if action.should_bet:
        env.execute(action)

    env.step()
```

---

## Model Details

### State Space

The observation space encompasses:

| Category | Features | Dimensionality |
|----------|----------|----------------|
| Game State | Score, quarter, time, possession, play type | 128 |
| Player State | On-court lineup, fatigue, foul trouble, hot hand index | 256 |
| Team State | Pace, offensive/defensive ratings (rolling), timeout status | 64 |
| Market State | Current lines, line history, volume indicators | 128 |
| Portfolio State | Current exposure, session P&L, open positions | 32 |
| **Total** | | **608** |

### Action Space

```
A = {(market, direction, size) | market ∈ M, direction ∈ {over, under, home, away}, size ∈ [0, max_bet]}
```

Continuous action space discretized via binning or treated continuously depending on algorithm.

### Reward Function

```
R(s, a, s') = realized_pnl(a)
            - λ_risk * variance_contribution(a)
            - λ_vig * expected_vig_cost(a)
            + λ_clv * closing_line_value(a)
```

---

## Performance Metrics

N.B.A. tracks institutional-grade performance analytics:

| Metric | Description |
|--------|-------------|
| **CLV** | Closing Line Value — percentage edge vs closing line |
| **ROI** | Return on Investment — net profit / total wagered |
| **Sharpe Ratio** | Risk-adjusted returns (annualized) |
| **Win Rate** | Percentage of winning positions |
| **Kelly Efficiency** | Actual sizing vs optimal Kelly |
| **Max Drawdown** | Largest peak-to-trough decline |
| **Recovery Factor** | Net profit / max drawdown |

---

## Data Sources

N.B.A. is designed to integrate with:

- **NBA Stats API** — Official play-by-play, box scores, player tracking
- **Sportradar** — Real-time odds and statistics feeds
- **The Odds API** — Aggregated lines from 40+ sportsbooks
- **ESPN/Covers** — Supplementary injury and news data

> **Note:** Users are responsible for obtaining appropriate API credentials and ensuring compliance with data provider terms of service.

---

## Research Background

This system draws from peer-reviewed research in reinforcement learning and sports analytics:

- Sutton & Barto — *Reinforcement Learning: An Introduction*
- Silver et al. — *Mastering Chess and Shogi by Self-Play with a General RL Algorithm*
- Chen et al. — *Decision Transformer: Reinforcement Learning via Sequence Modeling*
- Hubáček et al. — *Exploiting Sports-Betting Market using Machine Learning*
- Kaunitz et al. — *Beating the Bookies with Their Own Numbers*

---

## Project Structure

```
NextBestAction/
├── nba/
│   ├── agents/           # RL agent implementations
│   ├── data/             # Data ingestion and processing
│   ├── envs/             # Gym-compatible environments
│   ├── features/         # Feature engineering pipelines
│   ├── models/           # Neural network architectures
│   ├── risk/             # Risk management modules
│   ├── execution/        # Order routing and execution
│   └── utils/            # Shared utilities
├── configs/              # Configuration templates
├── scripts/              # Training and evaluation scripts
├── tests/                # Test suite
├── notebooks/            # Research notebooks
└── docs/                 # Documentation
```

---

## Contributing

We welcome contributions from researchers and practitioners. Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Development Setup

```bash
# Install dev dependencies
pip install -e ".[dev]"

# Run tests
pytest tests/ -v

# Run linters
black . && ruff check . && mypy nba/

# Build documentation
mkdocs serve
```

---

## Disclaimer

**This software is provided for educational and research purposes only.**

Sports betting involves substantial risk of loss and is not appropriate for everyone. Past performance does not guarantee future results. The authors and contributors:

- Make no guarantees regarding profitability
- Are not responsible for any financial losses incurred
- Do not provide financial, investment, or legal advice
- Recommend consulting with qualified professionals before wagering

Users must comply with all applicable laws and regulations in their jurisdiction. Online sports betting may be restricted or prohibited in your location.

**Gamble responsibly.** If you or someone you know has a gambling problem, please contact the National Council on Problem Gambling at 1-800-522-4700.

---

## License

This project is licensed under the Apache License 2.0 — see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

Built with inspiration from the quantitative trading community and advances in deep reinforcement learning. Special thanks to the open-source projects that make this work possible.

---

<p align="center">
  <strong>N.B.A.</strong> — Where Game Theory Meets Game Day
</p>
