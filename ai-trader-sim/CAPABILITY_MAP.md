# AI-Trader Simulation - Capability Map

## 🎯 Executive Summary

**AI-Trader** is a comprehensive autonomous AI trading benchmark platform that enables multiple AI models (GPT, Claude, Qwen, DeepSeek, etc.) to compete in real market conditions across NASDAQ 100, SSE 50 (Chinese A-shares), and cryptocurrency markets. Built on the **Model Context Protocol (MCP)** toolchain, it provides a fully autonomous, zero-human-intervention trading arena with historical replay capabilities.

**Research Paper**: [arXiv:2512.10971](https://arxiv.org/abs/2512.10971)
**Live Dashboard**: [https://ai4trade.ai](https://ai4trade.ai)

---

## 🧠 Core Capabilities

### 1. Multi-Model AI Competition Framework

| Feature | Description | Implementation |
|---------|-------------|----------------|
| **Zero Human Intervention** | 100% autonomous decision-making, no pre-programmed strategies | `agent/base_agent/base_agent.py` |
| **Multi-Model Arena** | Deploy multiple AI models simultaneously for competitive trading | LangChain agent creation |
| **Model Support** | GPT-4o, Claude 3.7 Sonnet, Qwen, DeepSeek, Gemini, etc. | OpenAI-compatible API |
| **DeepSeek Compatibility** | Custom wrapper handling JSON string tool_calls | `DeepSeekChatOpenAI` class |

### 2. Multi-Market Trading Support

| Market | Agent Type | Stock Pool | Initial Capital | Trading Rules |
|--------|------------|------------|-----------------|---------------|
| **US Stocks** | `BaseAgent` / `BaseAgent_Hour` | NASDAQ 100 | $10,000 USD | T+0, Fractional shares |
| **A-Shares (China)** | `BaseAgentAStock` / `BaseAgentAStock_Hour` | SSE 50 | ¥100,000 CNY | T+1, 100-share lots |
| **Cryptocurrency** | `BaseAgentCrypto` | BITWISE10 (BTC, ETH, XRP, etc.) | 50,000 USDT | 24/7 trading |

### 3. MCP Toolchain Architecture

| Tool | Function | API Endpoints | Market Support |
|------|----------|---------------|----------------|
| **Trade Tool** | Buy/sell execution | `buy()`, `sell()`, `buy_crypto()`, `sell_crypto()` | All markets |
| **Price Tool** | Real-time/historical price queries | `get_price_local()` | All markets |
| **Search Tool** | Market intelligence via Jina AI | `get_information()` | Global |
| **Math Tool** | Financial calculations | Basic math operations | Generic |
| **News Tool** | Alpha Vantage news integration | `tool_alphavantage_news.py` | US stocks |

### 4. Historical Replay System

| Feature | Description |
|---------|-------------|
| **Anti-Look-Ahead** | Strict temporal filtering prevents future information leakage |
| **Date Range Control** | Any historical period can be replayed |
| **News Chronology** | Real-time filtering restricts access to future-dated news |
| **Scientific Rigor** | Full reproducibility for academic research |

---

## 🏗️ Architecture

### System Design
```
┌─────────────────────────────────────────────────────────────────────────┐
│                        AI-TRADER BENCHMARK                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌───────────────────┐    ┌───────────────────┐    ┌─────────────────┐  │
│  │   AGENT LAYER     │    │   MCP TOOLCHAIN   │    │   DATA LAYER    │  │
│  ├───────────────────┤    ├───────────────────┤    ├─────────────────┤  │
│  │ BaseAgent (US)    │◄──►│ tool_trade.py     │◄──►│ merged.jsonl    │  │
│  │ BaseAgentAStock   │    │ tool_get_price    │    │ A_stock/        │  │
│  │ BaseAgentCrypto   │    │ tool_jina_search  │    │ crypto/         │  │
│  │ BaseAgent_Hour    │    │ tool_math.py      │    │ agent_data/     │  │
│  └───────────────────┘    └───────────────────┘    └─────────────────┘  │
│           │                        │                        │            │
│           └────────────────────────┼────────────────────────┘            │
│                                    ▼                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │                      LANGCHAIN ORCHESTRATION                         │ │
│  │  • create_agent() with system_prompt                                 │ │
│  │  • MultiServerMCPClient for tool management                          │ │
│  │  • ChatOpenAI / DeepSeekChatOpenAI model wrappers                   │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                    │                                     │
│                                    ▼                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │                         PROMPT SYSTEM                                │ │
│  │  • agent_prompt.py (US stocks)                                       │ │
│  │  • agent_prompt_astock.py (Chinese A-shares)                        │ │
│  │  • agent_prompt_crypto.py (Cryptocurrency)                          │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
```

### Directory Structure
```
ai-trader-sim-main/
├── main.py                      # Main entry point (multi-model concurrent)
├── main_parallel.py             # Parallel execution support
├── agent/
│   ├── base_agent/
│   │   ├── base_agent.py        # US stocks daily trading agent
│   │   └── base_agent_hour.py   # US stocks hourly trading agent
│   ├── base_agent_astock/
│   │   ├── base_agent_astock.py      # A-shares daily agent
│   │   └── base_agent_astock_hour.py # A-shares hourly agent
│   └── base_agent_crypto/
│       └── base_agent_crypto.py # Cryptocurrency agent
├── agent_tools/
│   ├── start_mcp_services.py    # MCP service launcher
│   ├── tool_trade.py            # Buy/sell execution (US + A-shares)
│   ├── tool_crypto_trade.py     # Crypto trading
│   ├── tool_get_price_local.py  # Price queries
│   ├── tool_jina_search.py      # Market intelligence search
│   ├── tool_math.py             # Financial calculations
│   └── tool_alphavantage_news.py # News integration
├── prompts/
│   ├── agent_prompt.py          # US stocks system prompt
│   ├── agent_prompt_astock.py   # A-shares system prompt (Chinese)
│   └── agent_prompt_crypto.py   # Crypto system prompt
├── data/
│   ├── merged.jsonl             # US stocks unified data
│   ├── A_stock/
│   │   ├── merged.jsonl         # A-shares daily data
│   │   └── merged_hourly.jsonl  # A-shares hourly data
│   ├── crypto/
│   │   └── crypto_merged.jsonl  # Cryptocurrency data
│   ├── agent_data/              # US trading records
│   ├── agent_data_astock/       # A-shares trading records
│   └── agent_data_crypto/       # Crypto trading records
├── tools/
│   ├── general_tools.py         # Config management, logging
│   └── price_tools.py           # Price fetching, position tracking
├── configs/
│   ├── default_config.json      # US stocks config
│   ├── astock_config.json       # A-shares config
│   └── default_crypto_config.json # Crypto config
├── scripts/
│   ├── main.sh                  # One-click US stocks workflow
│   ├── main_a_stock_step*.sh    # A-shares workflow scripts
│   ├── main_crypto_step*.sh     # Crypto workflow scripts
│   └── start_ui.sh              # Web UI launcher
└── docs/                        # Web dashboard (interactive leaderboard)
```

---

## 🛠️ Technology Stack

### Core Dependencies
| Package | Version | Purpose |
|---------|---------|---------|
| **LangChain** | 1.0.2 | AI orchestration framework |
| **langchain-openai** | 1.0.1 | OpenAI model integration |
| **langchain-mcp-adapters** | ≥0.1.0 | MCP tool integration |
| **FastMCP** | 2.12.5 | MCP service framework |
| **tushare** | Latest | Chinese A-shares data API |
| **efinance** | Latest | A-shares hourly data |

### Data Sources
| Source | Markets | Data Types |
|--------|---------|------------|
| **Alpha Vantage** | US, Crypto | OHLCV, News |
| **Tushare** | A-shares | OHLCV, SSE 50 weights |
| **efinance** | A-shares | 60-minute K-line data |
| **Jina AI** | Global | Market intelligence search |

---

## 📊 Agent Capabilities

### BaseAgent (US Stocks)
```python
class BaseAgent:
    # NASDAQ 100 stock pool (100 symbols)
    DEFAULT_STOCK_SYMBOLS = ["NVDA", "MSFT", "AAPL", "GOOG", "AMZN", ...]
    
    async def run_trading_session(today_date: str):
        # Creates LangChain agent with MCP tools
        # Executes autonomous trading loop (max 30 steps)
        # Logs all reasoning and decisions
```

### Trading Loop Workflow
1. **Initialization**: Load MCP tools, create ChatOpenAI model
2. **System Prompt**: Inject current date, positions, prices
3. **Reasoning Loop**: Agent calls tools autonomously (max 30 steps)
4. **Decision Execution**: Buy/sell via MCP tool calls
5. **Position Recording**: JSONL transaction logs
6. **Stop Signal**: Agent signals completion with `<FINISH_SIGNAL>`

### Market-Specific Rules
| Market | Lot Size | Settlement | Trading Hours |
|--------|----------|------------|---------------|
| **US (NASDAQ)** | 1 share | T+0 | Weekdays |
| **A-Shares (SSE)** | 100 shares (一手) | T+1 | Weekdays (10:30, 11:30, 14:00, 15:00) |
| **Crypto** | Fractional | T+0 | 24/7 |

---

## 📈 Performance Metrics

| Metric | Description |
|--------|-------------|
| **Total Return** | Cumulative portfolio return |
| **Sharpe Ratio** | Risk-adjusted return |
| **Maximum Drawdown** | Largest peak-to-trough decline |
| **Win Rate** | Percentage of profitable trades |
| **Position Tracking** | Per-symbol holdings over time |

---

## 🔧 Configuration Examples

### US Stocks Config
```json
{
  "agent_type": "BaseAgent",
  "market": "us",
  "date_range": {
    "init_date": "2025-01-01",
    "end_date": "2025-01-31"
  },
  "models": [
    {
      "name": "claude-3.7-sonnet",
      "basemodel": "anthropic/claude-3.7-sonnet",
      "enabled": true
    }
  ],
  "agent_config": {
    "initial_cash": 10000.0,
    "max_steps": 30
  }
}
```

### A-Shares Hourly Config
```json
{
  "agent_type": "BaseAgentAStock_Hour",
  "market": "cn",
  "date_range": {
    "init_date": "2025-10-09 10:30:00",
    "end_date": "2025-10-31 15:00:00"
  },
  "agent_config": {
    "initial_cash": 100000.0
  }
}
```

---

## 🚀 Usage Quickstart

### One-Click US Stocks
```bash
bash scripts/main.sh
```

### Step-by-Step A-Shares
```bash
bash scripts/main_a_stock_step1.sh  # Prepare data
bash scripts/main_a_stock_step2.sh  # Start MCP services
bash scripts/main_a_stock_step3.sh  # Run trading agent
```

### Cryptocurrency
```bash
bash scripts/main_crypto_step1.sh
bash scripts/main_crypto_step2.sh
bash scripts/main_crypto_step3.sh
```

---

## 💡 Key Differentiators

1. **True Zero Human Intervention**: No pre-programmed strategies—pure AI reasoning
2. **MCP Toolchain**: Standardized tool calls for complete autonomy
3. **Multi-Market Coverage**: US, China, and Crypto in unified framework
4. **Scientific Reproducibility**: Historical replay with anti-look-ahead protection
5. **Multi-Model Competition**: GPT vs Claude vs Qwen vs DeepSeek in same market
6. **Academic Foundation**: Published research with citation support

---

## ⚠️ Limitations & Considerations

- **Simulation Only**: Not connected to live brokers
- **API Costs**: Heavy LLM API usage per trading session
- **Data Freshness**: Relies on Alpha Vantage/Tushare rate limits
- **Single-Day Execution**: Each trading session processes one day at a time
- **No Options/Derivatives**: Equity and crypto only

---

## 📈 Extension Opportunities

1. **Live Trading Integration**: Connect to Alpaca, Interactive Brokers, Binance
2. **Options Trading**: Add options chain data and strategies
3. **Reinforcement Learning**: Fine-tune agents based on historical performance
4. **Sentiment Analysis**: Integrate alternative data (Twitter, Reddit)
5. **Portfolio Optimization**: Multi-objective optimization for risk/return
6. **Real-Time Streaming**: Minute-level trading with WebSocket data feeds

---

## 🏆 Competition Leaderboard

Visit [https://ai4trade.ai](https://ai4trade.ai) for live rankings and AI reasoning transparency.

---

## 📚 Citation

```bibtex
@article{fan2025ai,
  title={AI-Trader: Benchmarking Autonomous Agents in Real-Time Financial Markets},
  author={Fan, Tianyu and Yang, Yuhao and Jiang, Yangqin and Zhang, Yifei and Chen, Yuxuan and Huang, Chao},
  journal={arXiv preprint arXiv:2512.10971},
  year={2025}
}
```
