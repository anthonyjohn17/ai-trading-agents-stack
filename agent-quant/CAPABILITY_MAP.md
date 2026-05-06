# AgentQuant - Capability Map

## 🎯 Executive Summary

**AgentQuant** is an AI-powered autonomous quantitative research platform that leverages Google Gemini 2.5 Flash LLM to generate, optimize, and validate trading strategies. It replaces the manual workflow of a junior quant researcher by automating market regime detection, strategy generation, walk-forward validation, and backtesting.

---

## 🧠 Core Capabilities

### 1. AI-Powered Strategy Generation
| Capability | Description | Implementation |
|------------|-------------|----------------|
| **LLM Strategy Planner** | Uses Gemini 2.5 Flash to propose optimal strategy parameters based on market context | `src/agent/langchain_planner.py` |
| **Context-Aware Reasoning** | Analyzes technical indicators (RSI, MACD, Volatility) and market regime to propose strategies | LangChain + Pydantic output parsing |
| **Fallback Logic** | Graceful degradation to random strategy generation if API unavailable | Random baseline generator |

### 2. Market Regime Detection
| Regime Type | VIX Range | Momentum Condition | Trading Implication |
|-------------|-----------|-------------------|---------------------|
| **Crisis-Bear** | VIX > 30 | Momentum < -10% | Defensive positioning |
| **HighVol-Uncertain** | VIX > 30 | Momentum ≥ -10% | Reduced exposure |
| **MidVol-Bull** | 20 < VIX ≤ 30 | Momentum > 5% | Trend following |
| **MidVol-Bear** | 20 < VIX ≤ 30 | Momentum < -5% | Mean reversion |
| **MidVol-MeanRevert** | 20 < VIX ≤ 30 | -5% ≤ Momentum ≤ 5% | Range trading |
| **LowVol-Bull** | VIX ≤ 20 | Momentum > 5% | Aggressive momentum |
| **LowVol-MeanRevert** | VIX ≤ 20 | Momentum ≤ 5% | Mean reversion |

### 3. Strategy Library
| Strategy Type | Signal Logic | Parameters |
|---------------|--------------|------------|
| **Momentum** | MA crossover (fast vs slow) | `fast_window`, `slow_window` |
| **Mean Reversion** | Bollinger Bands (buy below lower, sell above upper) | `window`, `num_std` |
| **Volatility** | Buy in low volatility environments | `window`, `vol_threshold` |
| **Trend Following** | Triple MA alignment (short > medium > long) | `short_window`, `medium_window`, `long_window` |
| **Breakout** | Price breaks rolling high/low range | `window`, `threshold_pct` |
| **Regime-Based** | Dynamic strategy switching based on market regime | Combines momentum + mean reversion params |

### 4. Feature Engineering Pipeline
| Feature | Computation | Timeframe |
|---------|-------------|-----------|
| `volatility_21d` | Annualized rolling std of returns | 21 days |
| `volatility_63d` | Annualized rolling std of returns | 63 days (quarterly) |
| `momentum_21d` | Price return | 21 days |
| `momentum_63d` | Price return | 63 days (quarterly) |
| `momentum_252d` | Price return | 252 days (annual) |
| `sma_21` | Simple Moving Average | 21 days |
| `sma_63` | Simple Moving Average | 63 days |
| `price_vs_sma63` | Relative price to 63-day SMA | N/A |
| `vix_close` | VIX Index level | Real-time |

---

## 🔬 Scientific Validation Framework

### Walk-Forward Analysis
- **Purpose**: Validate strategy adaptability to changing markets
- **Method**: Agent re-trains every 6 months using only historical data
- **Implementation**: `experiments/walk_forward.py`, `experiments/walk_forward_context.py`
- **Output**: Rolling performance metrics across regime transitions

### Ablation Study
- **Purpose**: Prove that market context improves AI performance
- **Hypothesis**: Context-aware agents outperform "blind" agents
- **Implementation**: `experiments/ablation_study.py`
- **Comparison**: Agent with market data vs. baseline without context

### Baseline Experiments
| Experiment | File | Purpose |
|------------|------|---------|
| Random Baseline | `experiments/random_baseline.py` | Random strategy generation benchmark |
| Static Baseline | `experiments/static_baseline.py` | Fixed parameter benchmark |
| Rigorous Baselines | `experiments/rigorous_baselines.py` | Comprehensive baseline suite |

---

## 🏗️ Architecture

### System Components
```
┌─────────────────────────────────────────────────────────────────┐
│                     STREAMLIT DASHBOARD                         │
│                        (run_app.py)                             │
└─────────────────────────────────────────────────────────────────┘
                              │
         ┌────────────────────┼────────────────────┐
         ▼                    ▼                    ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   DATA LAYER    │  │   AGENT CORE    │  │ STRATEGY LAYER  │
│  (yfinance)     │  │ (Gemini 2.5)    │  │  (Registry)     │
│  - ingest.py    │  │ - planner.py    │  │ - momentum.py   │
│  - schemas.py   │  │ - policy.py     │  │ - multi_strat.  │
└─────────────────┘  └─────────────────┘  └─────────────────┘
         │                    │                    │
         └────────────────────┼────────────────────┘
                              ▼
         ┌────────────────────────────────────────┐
         │          FEATURE ENGINE                │
         │  - Technical indicators                │
         │  - Regime detection (VIX/Momentum)     │
         └────────────────────────────────────────┘
                              │
                              ▼
         ┌────────────────────────────────────────┐
         │          BACKTEST ENGINE               │
         │  - Vectorized execution (pandas)       │
         │  - Performance metrics (empyrical)     │
         │  - Multi-asset portfolio simulation    │
         └────────────────────────────────────────┘
```

### Directory Structure
```
agent-quant-main/
├── src/
│   ├── agent/              # AI Agent Components
│   │   ├── langchain_planner.py    # Gemini 2.5 Flash LLM integration
│   │   ├── simple_planner.py       # Basic strategy planner
│   │   ├── policy.py               # Policy management
│   │   └── runner.py               # Agent execution runner
│   ├── data/               # Data Pipeline
│   │   ├── ingest.py              # yfinance data fetching
│   │   └── schemas.py             # Data structures
│   ├── features/           # Feature Engineering
│   │   ├── engine.py              # Technical indicator computation
│   │   └── regime.py              # Market regime detection
│   ├── strategies/         # Strategy Library
│   │   ├── momentum.py            # Momentum strategies
│   │   ├── multi_strategy.py      # 6+ strategy implementations
│   │   └── strategy_registry.py   # Strategy catalog
│   ├── backtest/           # Backtesting Engine
│   │   ├── runner.py              # Backtest execution
│   │   ├── metrics.py             # Performance analytics
│   │   └── simple_backtest.py     # Basic backtesting
│   ├── visualization/      # Charts & Reports
│   │   └── plots.py               # matplotlib/plotly visualizations
│   └── app/                # User Interface
│       └── streamlit_app.py       # Web dashboard
├── experiments/            # Validation experiments
├── data_store/             # Parquet data cache
├── figures/                # Generated charts (36 PNGs)
└── notebooks/              # Jupyter notebooks
```

---

## 🛠️ Technology Stack

### Core Dependencies
| Package | Version | Purpose |
|---------|---------|---------|
| **LangChain** | 0.2.16 | LLM orchestration |
| **LangGraph** | 0.0.69 | Agent workflow graphs |
| **langchain-google-genai** | 1.0.10 | Gemini 2.5 Flash integration |
| **yfinance** | 0.2.28 | Market data fetching |
| **pandas** | Latest | Data manipulation |
| **numpy** | 1.26.4 | Numerical computation |
| **streamlit** | 1.39.0 | Web dashboard |
| **plotly** | 5.17.0 | Interactive charts |
| **matplotlib** | 3.8.4 | Static visualizations |
| **empyrical** | 0.5.5 | Performance metrics |
| **scikit-learn** | 1.5.0 | ML utilities |
| **backtrader** | 1.9.78 | Alternative backtesting |

### Data Storage
- **Format**: Parquet files for efficient compression
- **Location**: `data_store/` directory
- **Assets**: 6 parquet files for cached market data

---

## 📊 Performance Metrics Calculated

| Metric | Formula | Description |
|--------|---------|-------------|
| **Total Return** | `(final_value / initial_value) - 1` | Cumulative return |
| **Annual Return** | `(1 + total_return)^(252/days) - 1` | Annualized return |
| **Sharpe Ratio** | `sqrt(252) * mean(returns) / std(returns)` | Risk-adjusted return |
| **Max Drawdown** | `min(value / peak_value - 1)` | Maximum peak-to-trough decline |
| **Number of Trades** | `sum(weight changes)` | Trading activity |

---

## 🔌 API Integration Points

| API | Purpose | Authentication |
|-----|---------|----------------|
| **Google Gemini** | LLM strategy generation | `GOOGLE_API_KEY` in `.env` |
| **yfinance** | Market data (OHLCV) | No auth required |
| **FRED** (optional) | Macroeconomic data | `FRED_API_KEY` (optional) |

---

## 🚀 Usage Examples

### Run Walk-Forward Validation
```bash
python experiments/walk_forward.py
```

### Run Ablation Study
```bash
python experiments/ablation_study.py
```

### Launch Dashboard
```bash
streamlit run run_app.py
```

---

## 💡 Key Differentiators

1. **True AI-Driven Research**: Not just ML prediction—uses LLM reasoning to propose strategies
2. **Regime-Aware**: Dynamically adapts strategy selection based on market conditions
3. **Scientific Validation**: Walk-forward analysis prevents overfitting
4. **Transparent Reasoning**: LLM provides rationale for parameter choices
5. **Multi-Strategy Support**: 6+ strategy types with unified interface

---

## ⚠️ Limitations & Considerations

- **Educational Purpose**: Not designed for live trading
- **API Dependency**: Requires valid Google Gemini API key for full functionality
- **Backtesting Only**: No live trading integration
- **US Equities Focus**: Primarily tested on SPY, QQQ, major ETFs
- **Transaction Costs**: Simplified modeling (fixed percentage)

---

## 📈 Potential Extensions

1. **Options & Derivatives**: Extend to options trading strategies
2. **Crypto Markets**: Add cryptocurrency data sources
3. **Live Trading**: Integrate with brokers (Alpaca, Interactive Brokers)
4. **Advanced Risk Models**: VaR, CVaR, factor analysis
5. **Alternative Data**: Sentiment, news, social signals
6. **Multi-Agent Systems**: Specialized agents for different asset classes
