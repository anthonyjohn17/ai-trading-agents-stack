# CAPABILITY_MAP.md — trading-agents-claude-dev

## Executive Summary

**Trading Agents (Claude Code Edition)** is a comprehensive AI trading agents toolkit designed specifically for Claude Code IDE integration. The system provides 24 specialized AI agents organized into functional teams, 15 slash commands for interactive trading operations, and Python scripts for real-time market data fetching. Built for paper trading and educational purposes, it enables sophisticated multi-agent stock analysis, portfolio management, and trade execution workflows.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Agent Teams](#2-agent-teams)
3. [Commands System](#3-commands-system)
4. [Data Fetching](#4-data-fetching)
5. [Skills System](#5-skills-system)
6. [Trading Rules](#6-trading-rules)
7. [Workflow Patterns](#7-workflow-patterns)
8. [Configuration](#8-configuration)
9. [Data Files](#9-data-files)
10. [MCP Integration](#10-mcp-integration)
11. [Installation & Usage](#11-installation--usage)
12. [File Structure](#12-file-structure)

---

## 1. Overview

| Attribute | Value |
|-----------|-------|
| **Primary Use Case** | AI-assisted paper trading & investment analysis |
| **IDE Integration** | Claude Code (via `.claude/` directory) |
| **Agent Count** | 24 specialized agents |
| **Commands** | 15 slash commands |
| **Markets Supported** | Stocks, Crypto, Forex (generic framework) |
| **Data Sources** | yfinance (free), Alpha Vantage, Finnhub, Twelve Data (optional) |
| **Language** | Python 3.x |

### Key Features

1. **Multi-Agent Architecture**: 24 agents organized into 8 functional teams
2. **Interactive Commands**: 15 slash commands for trading operations
3. **Real-Time Data**: Python scripts for live market data (no API keys required for basic use)
4. **Configurable Rules**: JSON-based trading rules and screening presets
5. **Regional Specialists**: ASX and US market expertise
6. **Educational Focus**: Paper trading for learning without real money risk

---

## 2. Agent Teams

### Agent Workflow Diagram

```
         ┌─────────────────────────────────────────────────────────────┐
         │                    DISCOVERY & BRIEFING                     │
         │         market-analyst  ←→  stock-picker                    │
         └─────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
         ┌─────────────────────────────────────────────────────────────┐
         │                      ANALYSIS TEAM                          │
         │  fundamental  │  technical  │  sentiment  │  news  │ macro │
         └─────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
         ┌─────────────────────────────────────────────────────────────┐
         │                      RESEARCH TEAM                          │
         │    bullish-researcher  ←→  bearish-researcher               │
         │                          ↓                                  │
         │                   equity-researcher                         │
         └─────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
         ┌─────────────────────────────────────────────────────────────┐
         │                     STRATEGY LAYER                          │
         │ value │ growth │ momentum │ dividend │ options │ specialist │
         └─────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
         ┌─────────────────────────────────────────────────────────────┐
         │                     EXECUTION TEAM                          │
         │       portfolio-manager → risk-manager → trade-executor     │
         └─────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
         ┌─────────────────────────────────────────────────────────────┐
         │                    COACHING & REVIEW                        │
         │           trading-coach  ←→  trade-reviewer                 │
         └─────────────────────────────────────────────────────────────┘
```

### Analysis Team (5 Agents)

| Agent | File | Purpose | Score Range |
|-------|------|---------|-------------|
| **fundamental-analyst** | `fundamental-analyst.md` | Company financials, valuations, moat analysis, DCF models | 0-100 |
| **technical-analyst** | `technical-analyst.md` | Chart patterns, RSI, MACD, Bollinger, support/resistance | 0-100 |
| **sentiment-analyst** | `sentiment-analyst.md` | Social media, options flow, positioning data, contrarian signals | -100 to +100 |
| **news-analyst** | `news-analyst.md` | News monitoring, event classification, market impact assessment | -100 to +100 |
| **macro-strategist** | `macro-strategist.md` | Central bank policy, economic indicators, sector rotation | 0-100 |

### Research Team (3 Agents)

| Agent | File | Purpose |
|-------|------|---------|
| **bullish-researcher** | `bullish-researcher.md` | Builds bull cases, identifies upside catalysts, growth drivers |
| **bearish-researcher** | `bearish-researcher.md` | Identifies risks, red flags, bear cases, downside scenarios |
| **equity-researcher** | `equity-researcher.md` | Synthesises all analysis into comprehensive research reports |

### Execution Team (3 Agents)

| Agent | File | Purpose |
|-------|------|---------|
| **risk-manager** | `risk-manager.md` | Position sizing, policy enforcement, stop-loss management (**MUST APPROVE all trades**) |
| **portfolio-manager** | `portfolio-manager.md` | CIO role - synthesises inputs, makes final decisions, portfolio construction |
| **trade-executor** | `trade-executor.md` | Order execution, execution quality, trade implementation |

### Strategy Specialists (5 Agents)

| Agent | File | Purpose |
|-------|------|---------|
| **value-investor** | `value-investor.md` | Deep value, margin of safety, intrinsic value, Buffett/Graham style |
| **growth-investor** | `growth-investor.md` | High growth stocks, TAM analysis, GARP, Rule of 40 |
| **momentum-trader** | `momentum-trader.md` | Price momentum, relative strength, trend following |
| **dividend-hunter** | `dividend-hunter.md` | Income investing, dividend safety, yield analysis, franking |
| **options-strategist** | `options-strategist.md` | Options strategies, volatility trading, hedging, Greeks |

### Market Specialists (2 Agents)

| Agent | File | Purpose |
|-------|------|---------|
| **crypto-analyst** | `crypto-analyst.md` | Cryptocurrency analysis, on-chain metrics, tokenomics, DeFi |
| **forex-analyst** | `forex-analyst.md` | Currency pairs, interest rate differentials, central bank analysis |

### Regional Specialists (2 Agents)

| Agent | File | Purpose |
|-------|------|---------|
| **asx-specialist** | `asx-specialist.md` | Australian Stock Exchange expertise, franking, commodities, China exposure |
| **us-market-specialist** | `us-market-specialist.md` | US markets, Fed policy, earnings, options liquidity |

### Coaching & Review (2 Agents)

| Agent | File | Purpose |
|-------|------|---------|
| **trading-coach** | `trading-coach.md` | Trading psychology, behavioural biases, discipline, journaling |
| **trade-reviewer** | `trade-reviewer.md` | Post-trade analysis, performance attribution, skill vs luck |

### Discovery & Briefing (2 Agents)

| Agent | File | Purpose |
|-------|------|---------|
| **market-analyst** | `market-analyst.md` | Daily briefings, overnight markets, sector views, macro context |
| **stock-picker** | `stock-picker.md` | Stock screening, opportunity discovery, idea generation |

---

## 3. Commands System

The toolkit provides 15 slash commands for interactive trading operations:

### Available Commands

| Command | File | Description |
|---------|------|-------------|
| `/briefing` | `briefing.md` | Daily market briefing |
| `/discover` | `discover.md` | Find new opportunities |
| `/opinion` | `opinion.md` | Get analysis on a stock |
| `/trade` | `trade.md` | Execute a paper trade |
| `/portfolio` | `portfolio.md` | View portfolio status |
| `/watchlist` | `watchlist.md` | Manage watchlist |
| `/news` | `news.md` | Get news for holdings |
| `/sector` | `sector.md` | Sector analysis |
| `/journal` | `journal.md` | Trade journaling |
| `/performance` | `performance.md` | Portfolio performance |
| `/research` | `research.md` | Deep research |
| `/scan` | `scan.md` | Run screening presets |
| `/allocate` | `allocate.md` | Position sizing |
| `/price` | `price.md` | Get current price |
| `/ask` | `ask.md` | Ask trading coach |

### Command Workflow Examples

#### Stock Analysis (`/opinion {TICKER}`)

```
1. fundamental-analyst → Fundamentals score (0-100)
2. technical-analyst → Technical score (0-100)
3. sentiment-analyst → Sentiment score (-100 to +100)
4. news-analyst → News impact score (-100 to +100)
5. macro-strategist → Macro context score (0-100)
6. bullish-researcher + bearish-researcher → Bull/bear cases
7. equity-researcher → Synthesised recommendation
8. risk-manager → Risk assessment
9. portfolio-manager → Final decision
```

#### Trade Execution (`/trade`)

```
1. Run full analysis workflow
2. risk-manager MUST approve
3. Check policy gates (position, sector, cash)
4. trade-executor implements if approved
5. trading-coach + trade-reviewer post-trade review
```

#### Discovery (`/discover`)

```
1. market-analyst → Market context
2. stock-picker → Run screens
3. Apply strategy filters (value, growth, momentum, dividend)
4. Prioritise by conviction score
```

---

## 4. Data Fetching

### Python Scripts

Located in `scripts/`:

| Script | Purpose |
|--------|---------|
| `fetch_price.py` | Fetch current price and key metrics |
| `fetch_fundamentals.py` | Fetch income statement, balance sheet, ratios |
| `fetch_technicals.py` | Fetch RSI, MACD, Bollinger Bands, support/resistance |
| `fetch_news.py` | Fetch news with sentiment analysis |
| `fetch_portfolio.py` | Fetch portfolio valuation |

### Usage

```bash
# Install dependencies
pip install -r scripts/requirements.txt

# Fetch current price
python scripts/fetch_price.py AAPL

# Fetch fundamentals
python scripts/fetch_fundamentals.py AAPL

# Fetch technicals
python scripts/fetch_technicals.py AAPL

# Fetch news with sentiment
python scripts/fetch_news.py AAPL

# Fetch portfolio valuation
python scripts/fetch_portfolio.py

# JSON output (programmatic)
python scripts/fetch_price.py AAPL --json
```

### Data Providers

| Provider | Free Tier | Best For | API Key Required |
|----------|-----------|----------|------------------|
| **yfinance** | Unlimited | Basic data | No |
| **Alpha Vantage** | 500/day | Technical indicators | Yes |
| **Finnhub** | 60/min | Real-time + sentiment | Yes |
| **Twelve Data** | 800/day | Global coverage | Yes |

---

## 5. Skills System

Located in `claude/skills/`:

### Skill Files

| Skill | File | Purpose |
|-------|------|---------|
| **API Providers** | `api-providers.md` | API integration documentation |
| **Portfolio Management** | `portfolio-management.md` | Portfolio operations |
| **Stock Data** | `stock-data.md` | Market data handling |

### Skills define reusable capabilities that agents can invoke during analysis.

---

## 6. Trading Rules

### Default Rules (Enforced by risk-manager)

| Rule | Limit | Description |
|------|-------|-------------|
| **Max Position Size** | 10% of portfolio | Single position limit |
| **Max Sector Exposure** | 30% of portfolio | Sector concentration limit |
| **Min Cash Reserve** | 10% of portfolio | Liquidity buffer |
| **Default Stop-Loss** | 8% below entry | Required on all positions |

### Configuration File

```json
// config/trading-rules.json
{
  "max_position_pct": 10,
  "max_sector_pct": 30,
  "min_cash_pct": 10,
  "default_stop_loss_pct": 8,
  "trailing_stop_enabled": true
}
```

---

## 7. Workflow Patterns

### Full Analysis Workflow

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  Discovery  │ →  │   Analysis  │ →  │   Research  │
│  & Briefing │    │    Team     │    │    Team     │
└─────────────┘    └─────────────┘    └─────────────┘
                                              │
                                              ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  Coaching   │ ←  │  Execution  │ ←  │  Strategy   │
│  & Review   │    │    Team     │    │    Layer    │
└─────────────┘    └─────────────┘    └─────────────┘
```

### Trade Approval Flow

```
[Portfolio Manager] 
        │
        ▼
[Risk Manager] ──── MUST APPROVE ──── [Trade Executor]
        │                                    │
        │ (if rejected)                      │ (if approved)
        ▼                                    ▼
   [Feedback]                           [Execution]
        │                                    │
        ▼                                    ▼
[Trading Coach]                      [Trade Reviewer]
```

---

## 8. Configuration

### Configuration Files

| File | Purpose |
|------|---------|
| `config/trading-rules.json` | Position limits, stop-loss rules |
| `config/screening-presets.json` | Stock screening criteria |
| `config/api-keys.example.json` | API key template |
| `config/alerts.json` | Alert configuration |
| `config/ai-settings.json` | Agent settings |

### AI Settings

```json
// config/ai-settings.json
{
  "default_model": "claude",
  "analysis_depth": "comprehensive",
  "risk_tolerance": "moderate"
}
```

### Screening Presets

```json
// config/screening-presets.json
{
  "value_screen": {
    "pe_ratio_max": 15,
    "pb_ratio_max": 2,
    "dividend_yield_min": 2
  },
  "growth_screen": {
    "revenue_growth_min": 20,
    "earnings_growth_min": 15
  },
  "momentum_screen": {
    "rsi_min": 50,
    "rsi_max": 70,
    "above_200_sma": true
  }
}
```

---

## 9. Data Files

### Portfolio Data (Gitignored)

| File | Purpose |
|------|---------|
| `data/portfolio.json` | Current portfolio state |
| `data/positions.json` | Current holdings |
| `data/trades.json` | Trade history |
| `data/watchlist.json` | Stocks being monitored |

### Example Templates

| Template | Copy To |
|----------|---------|
| `data/portfolio.example.json` | `data/portfolio.json` |
| `data/positions.example.json` | `data/positions.json` |
| `data/trades.example.json` | `data/trades.json` |
| `data/watchlist.example.json` | `data/watchlist.json` |

### First-Time Setup

```bash
cp data/portfolio.example.json data/portfolio.json
cp data/positions.example.json data/positions.json
cp data/trades.example.json data/trades.json
cp data/watchlist.example.json data/watchlist.json
```

---

## 10. MCP Integration

### MCP Configuration

```json
// mcp.json
{
  "servers": {
    // MCP server configurations
  }
}
```

The toolkit is designed to work with Model Context Protocol (MCP) servers for enhanced capabilities.

---

## 11. Installation & Usage

### Option 1: Clone and Use Directly

```bash
git clone https://github.com/anthonyjohn17/ai-trading-agents-stack.git
cd trading-agents

# Set up personal data files (one-time)
cp data/portfolio.example.json data/portfolio.json
cp data/positions.example.json data/positions.json
cp data/trades.example.json data/trades.json
cp data/watchlist.example.json data/watchlist.json

# Install data fetching dependencies
pip install -r scripts/requirements.txt

# Start Claude Code
claude
```

### Option 2: Add to Existing Project

```bash
# Add as submodule
git submodule add https://github.com/anthonyjohn17/ai-trading-agents-stack.git .ai-trading-agents-stack

# Copy agents
cp -r .trading-agents/.claude/agents/* .claude/agents/
```

### Option 3: Copy Specific Agents

```bash
# Example: Copy only the analysis team
cp .trading-agents/.claude/agents/fundamental-analyst.md .claude/agents/
cp .trading-agents/.claude/agents/technical-analyst.md .claude/agents/
cp .trading-agents/.claude/agents/sentiment-analyst.md .claude/agents/
```

### Quick Start

```
# In Claude Code:
/briefing
/discover
/opinion AAPL
```

---

## 12. File Structure

```
trading-agents-claude-dev/
├── claude/
│   ├── agents/                      # 24 trading agents
│   │   ├── fundamental-analyst.md
│   │   ├── technical-analyst.md
│   │   ├── sentiment-analyst.md
│   │   ├── news-analyst.md
│   │   ├── macro-strategist.md
│   │   ├── bullish-researcher.md
│   │   ├── bearish-researcher.md
│   │   ├── equity-researcher.md
│   │   ├── risk-manager.md
│   │   ├── portfolio-manager.md
│   │   ├── trade-executor.md
│   │   ├── value-investor.md
│   │   ├── growth-investor.md
│   │   ├── momentum-trader.md
│   │   ├── dividend-hunter.md
│   │   ├── options-strategist.md
│   │   ├── crypto-analyst.md
│   │   ├── forex-analyst.md
│   │   ├── asx-specialist.md
│   │   ├── us-market-specialist.md
│   │   ├── trading-coach.md
│   │   ├── trade-reviewer.md
│   │   ├── market-analyst.md
│   │   └── stock-picker.md
│   ├── commands/                    # 15 slash commands
│   │   ├── allocate.md
│   │   ├── ask.md
│   │   ├── briefing.md
│   │   ├── discover.md
│   │   ├── journal.md
│   │   ├── news.md
│   │   ├── opinion.md
│   │   ├── performance.md
│   │   ├── portfolio.md
│   │   ├── price.md
│   │   ├── research.md
│   │   ├── scan.md
│   │   ├── sector.md
│   │   ├── trade.md
│   │   └── watchlist.md
│   └── skills/                      # Reusable skills
│       ├── api-providers.md
│       ├── portfolio-management.md
│       └── stock-data.md
├── config/
│   ├── trading-rules.json           # Position limits, stops
│   ├── screening-presets.json       # Stock screening criteria
│   ├── api-keys.example.json        # API key template
│   ├── alerts.json                  # Alert configuration
│   └── ai-settings.json             # Agent settings
├── data/
│   ├── portfolio.example.json       # Template
│   ├── positions.example.json       # Template
│   ├── trades.example.json          # Template
│   └── watchlist.example.json       # Template
├── scripts/
│   ├── fetch_price.py               # Price fetching
│   ├── fetch_fundamentals.py        # Fundamental data
│   ├── fetch_technicals.py          # Technical indicators
│   ├── fetch_news.py                # News with sentiment
│   ├── fetch_portfolio.py           # Portfolio valuation
│   └── requirements.txt             # Script dependencies
├── CLAUDE.md                        # Claude Code instructions
├── mcp.json                         # MCP configuration
├── gitignore
└── README.md
```

---

## Summary

**trading-agents-claude-dev** is a comprehensive AI trading agents toolkit designed for Claude Code integration:

1. **24 Specialized Agents**: Organized into 8 functional teams covering analysis, research, execution, strategy, and coaching
2. **15 Slash Commands**: Interactive trading operations from `/briefing` to `/trade`
3. **Risk-First Design**: Risk manager must approve all trades
4. **Real-Time Data**: Python scripts using yfinance (free) with optional premium providers
5. **Configurable Rules**: JSON-based trading rules and screening presets
6. **Multi-Market Support**: Stocks, crypto, forex with regional specialists
7. **Educational Focus**: Paper trading for learning without financial risk

The system enables sophisticated multi-agent stock analysis workflows while maintaining strict risk management through the mandatory risk-manager approval gate.
