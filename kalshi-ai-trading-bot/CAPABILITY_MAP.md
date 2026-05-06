# Kalshi AI Trading Bot - Capability Map

## 🎯 Executive Summary

**Kalshi AI Trading Bot** is a sophisticated, multi-agent AI-powered trading system designed specifically for Kalshi prediction markets. It uses advanced LLM reasoning (Grok-4 primary), portfolio optimization with Kelly Criterion, and real-time market analysis to make intelligent trading decisions autonomously.

This system implements a "Beast Mode" unified trading framework combining:
- **Multi-Agent Decision Engine** (Forecaster, Critic, Trader)
- **Kelly Criterion Portfolio Optimization**
- **Market Making & Spread Trading**
- **Dynamic Exit Strategies**

---

## 🧠 Core Capabilities

### 1. Multi-Agent AI Decision Engine

| Agent Role | Function | Implementation |
|------------|----------|----------------|
| **Forecaster** | Estimates true probability using market data and news | `src/jobs/decide.py` |
| **Critic** | Identifies potential flaws or missing context | XAI Client integration |
| **Trader** | Makes final BUY/SKIP decisions with position sizing | Decision engine with edge filtering |

### 2. Portfolio Optimization (Kelly Criterion Extension)

| Feature | Description | Parameters |
|---------|-------------|------------|
| **Standard Kelly** | `f* = (bp - q) / b` | p=win prob, b=odds |
| **Fractional Kelly** | Conservative Kelly with multiplier | 0.75 multiplier (configurable) |
| **Kelly Criterion Extension (KCE)** | Adapts to market regime and time decay | Regime multiplier × time decay factor |
| **Risk Parity** | Equal risk allocation across positions | Volatility-weighted |
| **Correlation Adjustment** | Reduces allocation for correlated markets | Max 50% penalty |

### 3. Edge Filtering System

| Filter | Threshold | Purpose |
|--------|-----------|---------|
| **Minimum Edge** | 10% | Reject trades with insufficient edge |
| **Confidence Minimum** | 50% | AI confidence threshold |
| **Volume Filter** | 200+ contracts | Liquidity requirement |
| **Time to Expiry** | ≤30 days | Temporal constraint |

### 4. Dynamic Exit Strategy Calculator

| Parameter | Calculation | Default |
|-----------|-------------|---------|
| **Stop Loss** | Volatility × confidence adjusted | 15¢ base |
| **Take Profit** | Volatility × confidence scaled | 25¢ base |
| **Max Hold Time** | Time factor × 80% of expiry | 72 hours default |
| **Confidence Decay** | Edge magnitude adjusted | 0.2 threshold |

---

## 🏗️ Architecture

### System Design
```
┌──────────────────────────────────────────────────────────────────────────┐
│                    KALSHI AI TRADING SYSTEM                               │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐      │
│  │  MARKET DATA    │    │   AI ANALYSIS   │    │   TRADE EXEC    │      │
│  │  INGESTION      │───▶│   ENGINE        │───▶│   & TRACKING    │      │
│  │  (Kalshi API)   │    │   (Grok-4)      │    │                 │      │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘      │
│           │                       │                       │              │
│           ▼                       ▼                       ▼              │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐      │
│  │   DATABASE      │    │   PORTFOLIO     │    │   PERFORMANCE   │      │
│  │   (SQLite)      │    │   OPTIMIZATION  │    │   ANALYTICS     │      │
│  │                 │    │   (Kelly + KCE) │    │                 │      │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘      │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### Directory Structure
```
kalshi-ai-trading-bot-main/
├── beast_mode_bot.py          # Main trading system (unified strategy)
├── beast_mode_dashboard.py    # Real-time dashboard
├── launch_dashboard.py        # Dashboard launcher
├── performance_analysis.py    # Performance analytics
├── src/
│   ├── clients/
│   │   ├── kalshi_client.py   # Kalshi API integration
│   │   ├── xai_client.py      # Grok-4 (xAI) integration
│   │   └── openai_client.py   # OpenAI fallback
│   ├── config/
│   │   └── settings.py        # Configuration (trading params, risk limits)
│   ├── jobs/
│   │   ├── decide.py          # AI decision engine
│   │   ├── evaluate.py        # Market evaluation
│   │   ├── execute.py         # Order execution
│   │   ├── ingest.py          # Market data ingestion
│   │   ├── track.py           # Position tracking
│   │   ├── trade.py           # Trading operations
│   │   └── performance_analyzer.py  # Performance analytics
│   ├── strategies/
│   │   ├── portfolio_optimization.py  # Kelly + KCE optimization
│   │   ├── market_making.py   # Spread trading
│   │   ├── quick_flip_scalping.py    # Scalping strategy
│   │   └── unified_trading_system.py # Beast mode unified system
│   └── utils/
│       ├── database.py        # SQLite database management
│       ├── edge_filter.py     # Edge filtering logic
│       ├── stop_loss_calculator.py  # Dynamic exit calculator
│       ├── position_limits.py # Position limit management
│       ├── cash_reserves.py   # Cash reserve management
│       └── prompts.py         # AI prompt templates
├── tests/                     # Test suite
└── trading_dashboard.py       # Web dashboard
```

---

## 🛠️ Technology Stack

### Core Dependencies
| Package | Version | Purpose |
|---------|---------|---------|
| **httpx** | 0.27.0 | Async HTTP client |
| **aiosqlite** | 0.19.0 | Async SQLite database |
| **openai** | 1.51.2 | AI model integration |
| **anthropic** | Latest | Claude fallback |
| **pandas** | ≥2.0.0 | Data analysis |
| **numpy** | ≥1.24.0 | Numerical computation |
| **scipy** | ≥1.12.0 | Portfolio optimization |
| **pydantic** | 2.8.2 | Data validation |
| **structlog** | 23.2.0 | Structured logging |
| **xai_sdk** | ≥1.0.0 | Grok-4 API client |

### API Integrations
| API | Purpose | Authentication |
|-----|---------|----------------|
| **Kalshi** | Prediction market trading | `KALSHI_API_KEY` |
| **xAI (Grok-4)** | Primary AI model | `XAI_API_KEY` |
| **OpenAI** | Fallback AI model | `OPENAI_API_KEY` |

---

## 📊 Trading Strategies

### 1. Directional Trading (50% allocation)
- AI-powered probability estimation
- Multi-agent decision validation
- Dynamic position sizing via Kelly Criterion
- Edge filtering (minimum 10% edge)

### 2. Market Making (40% allocation)
- Spread trading on liquid markets
- Inventory risk management
- Order refresh every 15 minutes
- Maximum 4 orders per market

### 3. Arbitrage (10% allocation)
- Cross-market price discrepancies
- Quick execution for price convergence
- Future: Multi-market correlation analysis

---

## ⚙️ Configuration Parameters

### Trading Parameters
| Parameter | Default | Description |
|-----------|---------|-------------|
| `max_position_size_pct` | 5.0% | Maximum per-position allocation |
| `max_daily_loss_pct` | 15.0% | Daily loss limit |
| `max_positions` | 15 | Maximum concurrent positions |
| `min_confidence_to_trade` | 50% | Minimum AI confidence |
| `kelly_fraction` | 0.75 | Fractional Kelly multiplier |
| `max_single_position` | 5% | Position cap |

### AI Cost Controls
| Parameter | Default | Description |
|-----------|---------|-------------|
| `daily_ai_budget` | $15.00 | Daily AI API budget |
| `max_ai_cost_per_decision` | $0.12 | Per-decision cost limit |
| `analysis_cooldown_hours` | 2 | Market analysis cooldown |
| `max_analyses_per_market_per_day` | 6 | Analysis limit per market |

### Risk Management
| Parameter | Default | Description |
|-----------|---------|-------------|
| `max_volatility` | 80% | Portfolio volatility limit |
| `max_correlation` | 95% | Correlation limit |
| `max_drawdown` | 50% | Maximum drawdown tolerance |
| `target_sharpe` | 0.3 | Target Sharpe ratio |

---

## 📈 Performance Metrics

| Metric | Description |
|--------|-------------|
| **Total P&L** | Cumulative profit/loss |
| **Win Rate** | Percentage of profitable trades |
| **Sharpe Ratio** | Risk-adjusted return |
| **Sortino Ratio** | Downside deviation adjusted return |
| **Maximum Drawdown** | Largest peak-to-trough decline |
| **AI Confidence Calibration** | Accuracy vs stated confidence |
| **Cost per Trade** | AI API cost per trade |

---

## 🚀 Usage

### Start Beast Mode Trading
```bash
python beast_mode_bot.py
```

### Launch Dashboard
```bash
python launch_dashboard.py
```

### Run Performance Analysis
```bash
python performance_analysis.py
```

### Run Tests
```bash
python run_tests.py
```

---

## 💡 Key Differentiators

1. **Grok-4 Primary**: Uses xAI's Grok-4 for superior reasoning in prediction markets
2. **Kelly Criterion Extension**: Advanced position sizing adapting to market regime
3. **Multi-Agent Validation**: Forecaster + Critic + Trader architecture
4. **Dynamic Exit Strategies**: Volatility and time-aware exit calculations
5. **Cost Optimization**: Budget controls prevent runaway AI API costs
6. **Edge Filtering**: 10% minimum edge requirement prevents weak trades
7. **Live Trading Ready**: Direct Kalshi API integration for real execution

---

## ⚠️ Limitations & Risks

- **Prediction Markets Only**: Designed specifically for Kalshi
- **API Rate Limits**: Subject to Kalshi and xAI rate limits
- **AI Cost**: Significant AI API usage per trading session
- **Market Hours**: Kalshi market availability constraints
- **Regulatory**: US prediction market regulations apply

---

## 📈 Extension Opportunities

1. **Options Strategies**: Complex spread/straddle strategies
2. **Multi-Model Ensemble**: Combine Grok-4 + Claude + GPT
3. **Sentiment Analysis**: News sentiment integration
4. **Algorithmic Execution**: Smart order routing
5. **Cross-Market Arbitrage**: Multi-platform trading
6. **Machine Learning**: Historical pattern recognition
7. **Real-Time Dashboard**: Enhanced visualization

---

## 📚 Documentation

- `README.md` - Main documentation
- `README_DASHBOARD.md` - Dashboard documentation
- `README_PERFORMANCE_SYSTEM.md` - Performance analytics
- `README_QUICK_FLIP_STRATEGY.md` - Scalping strategy
- `COMMANDS_REFERENCE.md` - CLI commands

---

## ⚖️ Disclaimer

**This is experimental software for educational and research purposes only.**
- Trading involves substantial risk of loss
- Only trade with capital you can afford to lose
- Past performance does not guarantee future results
- This software is not financial advice
