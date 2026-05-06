# OptionsRadar - Capability Map

## 🎯 Executive Summary

**OptionsRadar** is a real-time options trading system featuring two complementary strategies:

1. **Sentiment-Based Regime Trading** - Multi-symbol strategy using news + WSB sentiment to determine market regime and generate directional signals on pullbacks/bounces
2. **Momentum Scalping (TSLA)** - High-frequency intraday strategy using price velocity and volume spikes to catch momentum bursts on 1-3 DTE options

**Total Codebase**: ~37,000 lines of code (Backend: 31,500 Python, Frontend: 5,500 TypeScript/React)

---

## 🧠 Core Capabilities

### 1. Momentum Scalping Module (TSLA)

| Component | Details |
|-----------|---------|
| **Symbol** | TSLA (high liquidity, volatile) |
| **DTE Range** | 1-3 DTE (never 0DTE - gamma risk) |
| **Signal Type** | Momentum burst (velocity threshold crossed) |
| **Entry** | Near-ATM options (0.25-0.55 delta) |
| **Exit** | TP (+20%), SL (-15%), Momentum reversal, Time stop (5 min), Market close |

#### Asymmetric Thresholds
| Direction | Threshold | Window | Reasoning |
|-----------|-----------|--------|-----------|
| **PUT** | 0.4% velocity | 30s | Panic drops fast - catch early |
| **CALL** | 0.6% velocity | 30s | Rallies slower - need confirmation |

#### Backtest Results
| Year | Return | Win Rate | Trades | Sharpe | Max DD |
|------|--------|----------|--------|--------|--------|
| 2022 (Bear) | +231.6% | 49.4% | 178 | 2.17 | -5.3% |
| 2024 (Mixed) | +48.8% | 56.3% | 64 | 2.50 | -4.4% |

### 2. Sentiment-Based Regime Trading

| Regime | Sentiment Score | Action |
|--------|-----------------|--------|
| **Bullish** | > 0.3 | BUY_CALL on pullbacks |
| **Bearish** | < -0.3 | BUY_PUT on bounces |
| **Neutral** | -0.3 to 0.3 | No trades (abstain) |

#### IV Rank "Extremes" Framework
| IV Rank | Modifier | Reasoning |
|---------|----------|-----------|
| **< 30%** | +5 confidence | Cheap premium, clear value |
| **> 60%** | +5 if strong sentiment (>0.3) | Retail excitement confirmed |
| **30-60%** | -5 confidence | "No man's land" - worst performance |

### 3. 11-Gate Evaluation System

| Gate Type | Count | Behavior |
|-----------|-------|----------|
| **Hard Gates** | 8 | Must ALL pass |
| **Soft Gates** | 3 | Provide bonus score |
| **Abstain by Default** | - | Only recommend when all gates pass |

---

## 🏗️ Architecture

### System Design
```
┌───────────────────────────────────────────────────────────────────┐
│                         React Frontend                            │
│  TradingDashboard → optionsStore (Zustand) ← WebSocket Hook       │
└───────────────────────────────┬───────────────────────────────────┘
                                │ WebSocket + REST
                                ▼
┌───────────────────────────────────────────────────────────────────┐
│                    FastAPI Backend (main.py)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────────────────┐  │
│  │   Regime     │  │   Scalping   │  │   Position Management   │  │
│  │  Strategy    │  │   Module     │  │ (SQLite + Exit Monitor) │  │
│  │ (Sentiment)  │  │ (Momentum)   │  │                         │  │
│  └──────────────┘  └──────────────┘  └─────────────────────────┘  │
│                              │                                    │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │                        Data Layer                           │  │
│  │  Alpaca (Quotes/Trading) + ORATS (Greeks) + Sentiment APIs  │  │
│  └─────────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────┘
```

### Directory Structure
```
options-radar-main/
├── run.py                    # Unified CLI launcher
├── backend/
│   ├── main.py               # FastAPI app (3,182 lines)
│   ├── config.py             # Environment configuration
│   ├── data/                 # Data clients
│   │   ├── alpaca_client.py  # WebSocket for options quotes
│   │   ├── alpaca_trader.py  # Trading API
│   │   ├── finnhub_client.py # News sentiment
│   │   ├── quiver_client.py  # WSB sentiment
│   │   ├── orats_client.py   # Greeks and IV rank
│   │   ├── technicals.py     # RSI, MACD, Bollinger, ATR
│   │   └── databento_loader.py # Historical data
│   ├── engine/               # Trading logic
│   │   ├── gates.py          # 11-gate system (1,121 lines)
│   │   ├── pipeline.py       # Data aggregation
│   │   ├── regime_signals.py # Signal generation
│   │   ├── regime_detector.py # Market regime detection
│   │   ├── position_tracker.py # SQLite position tracking
│   │   └── auto_executor.py  # Automated execution
│   ├── scalping/             # Scalping module
│   │   ├── config.py         # ScalpConfig
│   │   ├── signal_generator.py # Momentum detection
│   │   ├── scalp_executor.py # Trade execution
│   │   ├── velocity_tracker.py # Price velocity
│   │   └── scalp_backtester.py # Backtesting
│   └── logging/              # Logging and metrics
├── frontend/                 # React UI
│   ├── src/components/
│   │   ├── TradingDashboard.tsx # Main UI (835 lines)
│   │   ├── RegimePanel.tsx   # Regime display (653 lines)
│   │   ├── ScalpingPanel.tsx # Scalping UI
│   │   └── PositionsPanel.tsx
│   └── src/store/
│       └── optionsStore.ts   # Zustand state
├── scripts/                  # Utility scripts
│   ├── fetch_random_weeks.py
│   └── run_full_year_backtest.py
└── scalp_trades/             # Trade logs (JSON per day)
```

---

## 🛠️ Technology Stack

### Backend (Python)
| Package | Purpose |
|---------|---------|
| **FastAPI** | REST API + WebSocket |
| **SQLite** | Position tracking |
| **Alpaca SDK** | Options quotes + trading |
| **ORATS API** | Greeks, IV rank |
| **Finnhub API** | News sentiment |
| **Quiver API** | WSB social sentiment |
| **DataBento** | Historical options data |

### Frontend (TypeScript/React)
| Package | Purpose |
|---------|---------|
| **React** | UI framework |
| **Zustand** | State management |
| **Vite** | Build tool |
| **TailwindCSS** | Styling |

### API Integrations
| Service | Variables | Cost | Purpose |
|---------|-----------|------|---------|
| **Alpaca** | `ALPACA_API_KEY`, `ALPACA_SECRET_KEY` | $99/mo | Real-time quotes, trading |
| **ORATS** | `ORATS_API_TOKEN` | $199/mo | Greeks, IV rank |
| **Finnhub** | `FINNHUB_API_KEY` | $50/mo | News sentiment |
| **Quiver** | `QUIVER_API_KEY` | $10/mo | WSB sentiment |
| **DataBento** | `DATABENTO_API_KEY` | Pay-per-use | Historical backtesting |

---

## 📊 Trading Modes

| Mode | Data | Execution | Use Case |
|------|------|-----------|----------|
| `mock` | Mock | None | UI development |
| `simulation` | Mock | mock_trader | Fast testing |
| `paper` | Live | Alpaca paper | Paper trading |
| `live` | Live | Alpaca live | Real trading |

### Running Commands
```bash
python run.py --mode mock              # Mock data, no trading
python run.py --mode paper --scalping  # Paper trading with scalping
python run.py --mode simulation        # Fast testing
python run.py --backtest /path/to/data --start 2024-01-01 --end 2024-12-31
```

---

## 📈 Key Configuration

### ScalpConfig
```python
ScalpConfig(
    enabled=True,
    momentum_threshold_put_pct=0.4,   # PUT trigger
    momentum_threshold_call_pct=0.6,  # CALL trigger
    momentum_window_seconds=30,       # Velocity window
    min_dte=1,                        # Never 0DTE
    max_dte=3,                        # Up to 3 DTE
    take_profit_pct=20.0,             # Exit at +20%
    stop_loss_pct=15.0,               # Exit at -15%
    time_stop_minutes=5,              # Exit stalled trades
    max_contract_price=3.00,          # Cheap options win more
)
```

### Sentiment Aggregation
- **Formula**: `(news_sentiment * 0.5) + (wsb_sentiment * 0.5)`
- **News Source**: Finnhub (catalyst detection)
- **WSB Source**: Quiver (crowd confirmation)

---

## 🔌 API Endpoints

### Market Data
| Endpoint | Purpose |
|----------|---------|
| `GET /api/market` | Market status |
| `GET /api/options/{symbol}` | Options chain |
| `GET /api/regime/status?symbol=X` | Regime status |

### Trading
| Endpoint | Purpose |
|----------|---------|
| `GET /api/trading/status` | Trading mode |
| `GET /api/trading/positions` | Open positions |
| `POST /api/trading/enable` | Enable trading |

### WebSocket
| Endpoint | Message Types |
|----------|--------------|
| `ws://localhost:8000/ws` | option_update, regime_status, regime_signal, position_opened, exit_signal |

---

## 💡 Key Differentiators

1. **Dual Strategy System**: Sentiment-based regime + momentum scalping
2. **Asymmetric Thresholds**: PUT/CALL different velocity triggers
3. **11-Gate Abstain Logic**: Only trade when ALL conditions optimal
4. **IV Extremes Framework**: Novel finding on IV rank performance
5. **Real-Time Streaming**: Alpaca WebSocket for sub-second data
6. **SQLite Persistence**: Positions survive restarts
7. **Comprehensive Backtesting**: DataBento historical data integration

---

## ⚠️ Limitations

- **Market Hours Only**: Live data 9:30 AM - 4:00 PM ET
- **TSLA Focus**: Scalping currently TSLA only
- **API Costs**: ~$360/month for full data stack
- **Rate Limits**: Alpaca 200 req/min, Finnhub 60/min
- **No Options Selling**: Long options only

---

## 📈 Extension Opportunities

1. **Multi-Symbol Scalping**: Extend beyond TSLA
2. **Options Selling**: Credit spreads, iron condors
3. **ML Sentiment Enhancement**: Fine-tuned models
4. **Portfolio Optimization**: Kelly criterion sizing
5. **Real-Time Alerts**: Telegram/Discord integration
6. **Advanced Greeks**: Gamma scalping
