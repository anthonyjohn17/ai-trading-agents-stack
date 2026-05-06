# CAPABILITY_MAP.md — options-trading-bot-main

## Executive Summary

**AI Options Trading Bot** is a sophisticated, production-ready AI-powered options trading system built around the "Radical Simplicity" philosophy. The system implements a multi-gate trading pipeline with Thompson Sampling for adaptive strategy selection, Trade Memory for pattern learning, RAG knowledge retrieval, multi-agent debate systems, and comprehensive risk management. Designed for live trading with Alpaca, it features extensive observability, MCP tool integrations, and Go ADK orchestration support.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Core Trading Philosophy](#2-core-trading-philosophy)
3. [Architecture](#3-architecture)
4. [Multi-Gate Trading Pipeline](#4-multi-gate-trading-pipeline)
5. [AI & Machine Learning Components](#5-ai--machine-learning-components)
6. [Agent System](#6-agent-system)
7. [MCP (Model Context Protocol) Servers](#7-mcp-model-context-protocol-servers)
8. [Risk Management](#8-risk-management)
9. [RAG Knowledge System](#9-rag-knowledge-system)
10. [Options Strategies](#10-options-strategies)
11. [Data Management](#11-data-management)
12. [Execution & Brokerage](#12-execution--brokerage)
13. [Observability & Telemetry](#13-observability--telemetry)
14. [Go ADK Integration](#14-go-adk-integration)
15. [Configuration](#15-configuration)
16. [Deployment](#16-deployment)
17. [Technical Dependencies](#17-technical-dependencies)
18. [File Structure](#18-file-structure)

---

## 1. Overview

| Attribute | Value |
|-----------|-------|
| **Primary Use Case** | AI-powered options premium selling (Cash-Secured Puts) |
| **Strategy Focus** | 15-20 delta puts, 30-45 DTE, 2% monthly premium target |
| **Broker Integration** | Alpaca (Paper & Live Trading) |
| **AI Models** | LangChain, OpenAI, Anthropic, Google Generative AI |
| **Learning Approach** | Thompson Sampling + Trade Memory + RAG |
| **Language** | Python 3.11+, Go (ADK) |
| **Status** | Production (Day 75/90 R&D Phase) |

### Key Differentiators

1. **Radical Simplicity**: Deleted 90% of bloat, kept what works
2. **Thompson Sampling**: Mathematically optimal strategy selection (~80 lines)
3. **SQLite Trade Memory**: Query past trades before new ones (~150 lines)
4. **Multi-Gate Pipeline**: 15+ sequential gates ensuring trade quality
5. **Bull/Bear Debate Agents**: Based on UCLA/MIT TradingAgents research (42% CAGR improvement)
6. **RAG Knowledge System**: 134+ knowledge files for contextual decision-making

---

## 2. Core Trading Philosophy

### Strategy: Cash-Secured Puts

```
Strategy: Sell 15-20 delta puts, 30-45 DTE
Target:   2% monthly premium (24% annual)
Stocks:   SPY, QQQ, AMD, NVDA
Risk:     Willing to own shares if assigned
```

### Why It Works

1. **Time Decay (Theta)**: Works in your favor every day
2. **High Probability**: 80%+ of options expire worthless
3. **Defined Risk**: Max loss known upfront
4. **Works Sideways**: Doesn't require stocks to go up

---

## 3. Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    TradingOrchestrator                               │
├─────────────────────────────────────────────────────────────────────┤
│  Gate 0:  Psychology Check                                          │
│  Gate 1:  Momentum Filter (Math, Free)                              │
│  Gate 2:  RL Filter (Local Inference) [Optional]                    │
│  Gate 3:  LLM Sentiment (BiasProvider)                              │
│  Gate 3.5: Introspective Council                                    │
│  Gate 4:  Risk Sizing (Hard Rules)                                  │
│  Gate 5:  Execution                                                 │
│  Gate 15: Bull/Bear Debate                                          │
│  Trade Memory Query                                                 │
│  RAG Pre-Trade Query                                                │
│  Security Gate                                                      │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
              ┌───────────────────────────┐
              │   Trade Gateway           │
              │   (All trades must pass)  │
              └───────────────────────────┘
                              │
                              ▼
              ┌───────────────────────────┐
              │   Alpaca API (Execution)  │
              └───────────────────────────┘
```

### Core Components

| Component | Location | Purpose |
|-----------|----------|---------|
| **TradingOrchestrator** | `src/orchestrator/main.py` | Main trading logic, gate pipeline |
| **Gates System** | `src/orchestrator/gates.py` | 15+ sequential validation gates |
| **Trade Gateway** | `src/risk/trade_gateway.py` | Mandatory trade checkpoint |
| **Thompson Sampler** | `src/learning/thompson_sampler.py` | Adaptive strategy selection |
| **Trade Memory** | `src/learning/trade_memory.py` | SQLite pattern storage |
| **Risk Manager** | `src/risk/risk_manager.py` | Position sizing, hard rules |
| **Options Coordinator** | `src/orchestrator/options_coordinator.py` | Options strategy management |

---

## 4. Multi-Gate Trading Pipeline

The system implements a sophisticated 15+ gate pipeline where every trade must pass through sequential validation:

### Gate Definitions

| Gate | Name | Purpose | Implementation |
|------|------|---------|----------------|
| Gate 0 | Psychology | Mental state check | `Gate0Psychology` |
| Gate 1 | Momentum | Math-based momentum filter (free) | `Gate1Momentum` |
| Gate 2 | RL Filter | Reinforcement Learning filter (optional) | `Gate2RLFilter` |
| Gate 3 | Sentiment | LLM sentiment via BiasProvider | `Gate3Sentiment` |
| Gate 3.5 | Introspection | Introspective Council awareness | `Gate35Introspection` |
| Gate 4 | Risk | Position sizing, hard rules | `Gate4Risk` |
| Gate 5 | Execution | Final execution gate | `Gate5Execution` |
| Gate 15 | Debate | Bull/Bear multi-agent debate | `Gate15Debate` |
| Gate Memory | Trade Memory | Query similar past trades | `GateMemory` |
| RAG Query | Pre-Trade | Historical context retrieval | `RAGPreTradeQuery` |
| Trade Memory | Query | Pattern matching before trade | `TradeMemoryQuery` |
| Security | Validation | Security and validation checks | `GateSecurity` |

### Pipeline Execution

```python
# From src/orchestrator/main.py
class TradingOrchestrator:
    def __init__(self, tickers: list[str], paper: bool = True):
        # Gate initialization
        self.macro_agent = MacroeconomicAgent()
        self.momentum_agent = MomentumAgent(min_score=0.0)
        self.rl_filter = RLFilter() if rl_filter_enabled else None
        self.budget_controller = BudgetController()
        self.risk_manager = RiskManager()
        self.anomaly_monitor = AnomalyMonitor()
        self.failure_manager = FailureIsolationManager()
        self.trade_gateway = TradeGateway()
```

---

## 5. AI & Machine Learning Components

### Thompson Sampling

Mathematically optimal strategy selection using Beta distributions:

```python
class ThompsonSampler:
    # Beta distribution for each strategy
    # Sample to select best strategy
    # Update based on win/loss outcomes
    # Proven optimal for <100 decisions
```

### Reinforcement Learning (Optional)

| Component | Description |
|-----------|-------------|
| **RLFilter** | `src/agents/rl_agent.py` |
| **State Space** | Market conditions, positions, signals |
| **Action Space** | BUY/SELL/HOLD decisions |
| **Status** | Disabled by default (CEO directive - reduce complexity) |

### LLM Integration

| Provider | Usage |
|----------|-------|
| **OpenAI** | Strategy analysis, sentiment |
| **Anthropic** | Claude for reasoning |
| **Google Generative AI** | Gemini models |
| **LangChain** | Agent orchestration |
| **LangGraph** | Workflow graphs |

### Trade Memory System

SQLite-based pattern recognition:

```python
class TradeMemory:
    def add_pattern(self, pattern: TradePattern)
    def get_similar_patterns(self, features: dict, limit: int = 5)
    def get_win_rate_for_pattern(self, features: dict) -> float
```

---

## 6. Agent System

### Agent Types

| Agent | Location | Purpose |
|-------|----------|---------|
| **BaseAgent** | `src/agents/base_agent.py` | Abstract agent foundation |
| **MomentumAgent** | `src/agents/momentum_agent.py` | Technical momentum analysis |
| **MacroAgent** | `src/agents/macro_agent.py` | Macroeconomic analysis |
| **RLAgent** | `src/agents/rl_agent.py` | Reinforcement learning filter |
| **ExecutionAgent** | `src/agents/execution_agent.py` | Trade execution |
| **DebateAgents** | `src/agents/debate_agents.py` | Bull/Bear debate system |

### Bull/Bear Debate System

Based on UCLA/MIT TradingAgents research showing 42% CAGR improvement:

```python
from src.agents.debate_agents import DebateModerator

class DebateModerator:
    # Orchestrates Bull vs Bear debate
    # Multiple rounds of argumentation
    # Synthesizes consensus decision
```

### Bias Analysis

```python
class BiasStore:
    # Tracks analyst bias over time
    # Provides bias snapshots for decisions
    # Integrates with Gate 3 Sentiment
```

---

## 7. MCP (Model Context Protocol) Servers

The system includes comprehensive MCP server implementations:

### Available MCP Servers

| Server | Location | Purpose |
|--------|----------|---------|
| **Alpaca Market** | `mcp/servers/alpaca/market.py` | Real-time market data |
| **Alpaca Orders** | `mcp/servers/alpaca/orders.py` | Order management |
| **Trade Agent** | `mcp/servers/trade_agent.py` | AI trade decisions |
| **Sentiment** | `mcp/servers/openrouter/sentiment.py` | Sentiment analysis |
| **Stocks** | `mcp/servers/openrouter/stocks.py` | Stock information |
| **IPO** | `mcp/servers/openrouter/ipo.py` | IPO tracking |
| **Bogleheads** | `mcp/servers/bogleheads_server.py` | Investment philosophy |
| **Gmail** | `mcp/servers/gmail.py` | Email notifications |
| **Slack** | `mcp/servers/slack.py` | Team notifications |
| **Options Order Flow** | `mcp/servers/options_order_flow.py` | Options flow analysis |

### MCP Governance

```
mcp/governance/
├── input_validation.py     # Validate all MCP inputs
└── output_sanitization.py  # Sanitize all MCP outputs
```

### MCP Client & Registry

```python
# mcp/client.py - MCP client implementation
# mcp/registry.py - Server registration
# mcp/registry.json - Server configuration
```

---

## 8. Risk Management

### Risk Components

| Component | Location | Description |
|-----------|----------|-------------|
| **RiskManager** | `src/risk/risk_manager.py` | Core risk calculations |
| **PositionManager** | `src/risk/position_manager.py` | Position tracking |
| **TradeGateway** | `src/risk/trade_gateway.py` | Mandatory trade checkpoint |
| **OptionsRiskMonitor** | `src/risk/options_risk_monitor.py` | Options-specific risk |
| **CapitalEfficiency** | `src/risk/capital_efficiency.py` | Capital allocation |
| **MaxDrawdown** | `src/risk/max_drawdown.py` | Drawdown limits |

### Risk Rules (Enforced by TradeGateway)

| Safeguard | Description |
|-----------|-------------|
| **Position Limits** | Max 5% per position |
| **Daily Loss Limit** | 2% max daily loss |
| **Circuit Breakers** | Auto-halt on 3 consecutive losses |
| **Paper Mode** | 90-day validation before live |
| **Stop-Loss** | Required on all positions |

### Trade Gateway

```python
class TradeGateway:
    # CRITICAL: All trades must go through the gateway
    # No direct executor calls allowed
    def validate_trade(self, request: TradeRequest) -> RejectionReason | None
    def execute(self, request: TradeRequest) -> TradeResult
```

### Exit Conditions

```python
class ExitConditions:
    stop_loss: float
    take_profit: float
    time_stop: datetime
    trailing_stop: float
```

---

## 9. RAG Knowledge System

### Architecture

```
rag_knowledge/
├── 112 *.md files       # Markdown knowledge docs
├── 22 *.json files      # Structured data
└── retriever system     # Vector similarity search
```

### RAG Components

| Component | Location | Purpose |
|-----------|----------|---------|
| **Retriever** | `src/rag/vector_db/retriever.py` | Vector similarity search |
| **LessonsLearnedRAG** | `src/rag/lessons_learned_rag.py` | Learn from past mistakes |
| **Pre-Trade Query** | `RAGPreTradeQuery` gate | Context before trading |

### Knowledge Categories

- Trading lessons and patterns
- Options strategies documentation
- Market regime analysis
- Risk management guidelines
- Historical trade analysis

### Data Storage

```
data/
├── rag/                    # 106+ RAG knowledge files
├── memory/                 # 8 memory state files
├── backtests/              # 20 backtest results
├── sentiment/              # 10 sentiment snapshots
├── options_signals/        # 17 options signal files
├── agent_context/          # 96 agent context files
└── historical/             # 21 CSV historical data files
```

---

## 10. Options Strategies

### Primary Strategy: Cash-Secured Puts (CSP)

| Parameter | Value |
|-----------|-------|
| **Delta Target** | 15-20 delta |
| **DTE Range** | 30-45 days |
| **Premium Target** | 2% monthly |
| **Underlying** | SPY, QQQ, AMD, NVDA |

### Options Coordinator

```python
class OptionsStrategyCoordinator:
    # Manages options strategy selection
    # Coordinates with risk management
    # Handles multi-leg strategies
```

### Options Data

| Component | Description |
|-----------|-------------|
| **IV Data Provider** | `src/data/iv_data_provider.py` |
| **VIX Monitor** | `src/options/vix_monitor.py` |
| **Options Client** | `src/core/options_client.py` |

---

## 11. Data Management

### Data Sources

| Source | Purpose |
|--------|---------|
| **Alpaca** | Real-time quotes, positions, orders |
| **yfinance** | Historical data, fundamentals |
| **Alpha Vantage** | Technical indicators, news |
| **VADER Sentiment** | Text sentiment analysis |
| **YouTube Transcripts** | Video content analysis |
| **Google Sheets** | Portfolio tracking |

### Data Directories

```
data/
├── agent_context/         # 96 context files
├── archive/               # 6 archived files
├── audit_trail/           # 12 audit logs
├── backtests/             # 20 backtest results
├── cache/                 # Cached data
├── datasets/              # ML training data
├── evaluations/           # 5 evaluation results
├── external_signals/      # 4 external signal files
├── feedback/              # User feedback
├── historical/            # 21 historical CSVs
├── ipo/                   # IPO tracking
├── memory/                # 8 memory files
├── ml/                    # ML model data
├── newsletter_signals/    # Newsletter signals
├── options_signals/       # 17 options signals
├── performance_log.json   # Performance tracking
├── rag/                   # 106 RAG files
├── research/              # Research notes
├── sentiment/             # 10 sentiment files
├── trade_plans/           # Trade planning
├── trades.json            # Active trades
├── vector_db/             # Vector embeddings
├── watchlist_*.json       # Watchlists
└── youtube_cache/         # Video caches
```

---

## 12. Execution & Brokerage

### Alpaca Integration

| Component | Location | Description |
|-----------|----------|-------------|
| **AlpacaExecutor** | `src/execution/alpaca_executor.py` | Order execution |
| **AlpacaTrader** | `src/core/alpaca_trader.py` | Trading interface |
| **OptionsClient** | `src/core/options_client.py` | Options trading |

### Execution Features

- Paper trading mode for validation
- Live trading with safeguards
- Position synchronization
- Order verification via Playwright MCP
- Multi-broker support architecture

### Playwright Trade Verification

```python
class TradeVerifier:
    # Uses Playwright MCP for dynamic verification
    # Scrapes broker confirmations
    # Validates execution quality
```

---

## 13. Observability & Telemetry

### Monitoring Components

| Component | Location | Purpose |
|-----------|----------|---------|
| **OrchestratorTelemetry** | `src/orchestrator/telemetry.py` | Performance metrics |
| **AnomalyMonitor** | `src/orchestrator/anomaly_monitor.py` | Anomaly detection |
| **FailureIsolationManager** | `src/orchestrator/failure_isolation.py` | Error isolation |
| **Heartbeat** | `src/utils/heartbeat.py` | System health |

### Anomaly Detection

```python
class AnomalyMonitor:
    window: int = 40                    # Rolling window size
    rejection_threshold: float = 0.8    # Rejection rate threshold
    confidence_floor: float = 0.45      # Minimum confidence
```

### Daily Verification

```bash
python3 scripts/daily_verification.py  # Honest reporting
```

---

## 14. Go ADK Integration

### ADK Trading System

Located in `go/adk_trading/`:

| Component | Description |
|-----------|-------------|
| **Research Agent** | Gemini-powered research |
| **Signal Agent** | Signal generation |
| **Risk Agent** | Risk assessment |
| **Execution Agent** | Trade execution |

### Python Integration

```python
from src.orchestration.adk_integration import ADKTradeAdapter, summarize_adk_decision

class ADKTradeAdapter:
    # Bridges Go ADK agents with Python orchestrator
    # Parallel processing via Fan-Out/Gather pattern
```

### Parallel Processing

```python
class ParallelTickerProcessor:
    # Reduces latency from O(n) to O(1) for n tickers
    max_workers: int = 5
    enabled: bool = True  # PARALLEL_TICKER_PROCESSING env var
```

---

## 15. Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `MOMENTUM_MIN_SCORE` | 0.0 | Minimum momentum score |
| `RL_FILTER_ENABLED` | false | Enable RL filtering |
| `LLM_SENTIMENT_ENABLED` | true | Enable LLM sentiment |
| `PARALLEL_TICKER_PROCESSING` | true | Parallel ticker analysis |
| `PARALLEL_MAX_WORKERS` | 5 | Max parallel workers |
| `ANOMALY_WINDOW` | 40 | Anomaly detection window |
| `ANOMALY_REJECTION_THRESHOLD` | 0.8 | Rejection threshold |
| `ANOMALY_CONFIDENCE_FLOOR` | 0.45 | Confidence minimum |

### Configuration Files

```
config/
├── backtest_scenarios.yaml      # Backtest configurations
├── sandbox_config.json          # Sandbox settings
├── strategies.yaml              # Strategy definitions
└── strategy_registry.json       # Strategy registry
```

### Strategy Configuration

```yaml
# strategies.yaml
strategies:
  - name: cash_secured_put
    delta: 15-20
    dte: 30-45
    premium_target: 0.02
    symbols: [SPY, QQQ, AMD, NVDA]
```

---

## 16. Deployment

### Docker Support

```
Dockerfile                    # Main application
Dockerfile.webhook            # Webhook service
docker-compose.yml           # Multi-service deployment
```

### Cloud Build

```yaml
# cloudbuild-webhook.yaml
# Google Cloud Build configuration
```

### Systemd Service

```
trading-system.service        # Systemd unit file
supervisor-trading-system.conf # Supervisor config
```

### Scripts

```bash
# Run trading system
python3 scripts/autonomous_trader.py

# Check positions
python3 scripts/check_positions.py

# Daily verification
python3 scripts/daily_verification.py
```

---

## 17. Technical Dependencies

### Core Trading & Data

| Package | Version | Purpose |
|---------|---------|---------|
| alpaca-py | 0.43.2 | Brokerage API |
| yfinance | 0.2.58 | Market data |
| alpha-vantage | 2.3.1 | Technical indicators |
| pandas | 2.3.3 | Data manipulation |
| numpy | 1.26.4 | Numerical computing |

### AI & Machine Learning

| Package | Version | Purpose |
|---------|---------|---------|
| langchain | 1.2.4 | LLM orchestration |
| langchain-anthropic | 1.3.1 | Claude integration |
| langgraph | 1.0.6 | Workflow graphs |
| openai | 1.109.1 | OpenAI API |
| anthropic | 0.75.0 | Anthropic API |
| google-generativeai | 0.8.6 | Gemini API |
| torch | 2.9.1 | Deep learning |
| stable-baselines3 | 2.7.1 | RL algorithms |
| gymnasium | 0.29.1 | RL environments |

### Data & Analysis

| Package | Version | Purpose |
|---------|---------|---------|
| scikit-learn | 1.8.0 | ML utilities |
| scipy | 1.16.3 | Scientific computing |
| hmmlearn | 0.3.3 | Hidden Markov Models |
| vadersentiment | 3.3.2 | Sentiment analysis |

### Web & UI

| Package | Version | Purpose |
|---------|---------|---------|
| streamlit | 1.52.2 | Dashboard UI |
| beautifulsoup4 | 4.14.3 | Web scraping |
| praw | 7.8.1 | Reddit API |

### Infrastructure

| Package | Version | Purpose |
|---------|---------|---------|
| sqlalchemy | 2.0.44 | Database ORM |
| gspread | 5.12.4 | Google Sheets |
| slack-sdk | 3.39.0 | Slack notifications |
| loguru | 0.7.3 | Logging |

---

## 18. File Structure

```
options-trading-bot-main/
├── src/
│   ├── agents/                 # AI agents
│   │   ├── base_agent.py
│   │   ├── debate_agents.py    # Bull/Bear debate
│   │   ├── macro_agent.py
│   │   ├── momentum_agent.py
│   │   ├── rl_agent.py
│   │   └── execution_agent.py
│   ├── orchestrator/           # Main trading logic
│   │   ├── main.py            # TradingOrchestrator
│   │   ├── gates.py           # 15+ trading gates
│   │   ├── budget.py
│   │   ├── parallel_processor.py
│   │   ├── options_coordinator.py
│   │   └── telemetry.py
│   ├── risk/                   # Risk management
│   │   ├── risk_manager.py
│   │   ├── position_manager.py
│   │   ├── trade_gateway.py
│   │   └── options_risk_monitor.py
│   ├── learning/               # ML & memory
│   │   ├── trade_memory.py
│   │   └── failure_reflection.py
│   ├── rag/                    # RAG system
│   │   └── vector_db/
│   ├── execution/              # Trade execution
│   ├── strategies/             # Trading strategies
│   ├── signals/                # Signal generation
│   ├── safety/                 # Safety checks
│   └── utils/                  # Utilities
├── mcp/                        # MCP servers
│   ├── servers/
│   │   ├── alpaca/
│   │   ├── openrouter/
│   │   └── trade_agent.py
│   └── governance/
├── go/adk_trading/             # Go ADK agents
├── rag_knowledge/              # 134+ knowledge files
├── data/                       # Data storage
├── config/                     # Configuration
├── scripts/                    # 84 utility scripts
├── tests/                      # 65 test files
├── docs/                       # Documentation
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
```

---

## Summary

**options-trading-bot-main** is a production-grade AI options trading system that embodies "Radical Simplicity" - keeping only what works while providing sophisticated capabilities:

1. **Multi-Gate Pipeline**: 15+ sequential validation gates ensuring trade quality
2. **Thompson Sampling**: Mathematically optimal adaptive strategy selection
3. **Trade Memory**: SQLite-based pattern learning and recognition
4. **Bull/Bear Debate**: Multi-agent debate system based on academic research
5. **RAG Knowledge**: 134+ knowledge files for contextual decision-making
6. **MCP Servers**: Comprehensive tool ecosystem for AI agents
7. **Risk Management**: TradeGateway ensuring all trades pass validation
8. **Go ADK Integration**: High-performance parallel processing
9. **Full Observability**: Telemetry, anomaly detection, and monitoring

The system is designed for serious options traders who want AI assistance while maintaining full control through extensive safeguards and transparent reporting.
