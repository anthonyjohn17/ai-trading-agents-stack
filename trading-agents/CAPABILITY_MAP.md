# CAPABILITY_MAP.md — trading-agents-main (TradingAgents by Tauric Research)

## Executive Summary

**TradingAgents** is an open-source, research-grade multi-agent LLM financial trading framework developed by Tauric Research. Published in arXiv (2412.20138), this framework mirrors the dynamics of real-world trading firms by deploying specialized LLM-powered agents—fundamental analysts, sentiment experts, technical analysts, traders, and risk management teams—that collaboratively evaluate market conditions and make trading decisions through structured debates. Built with LangGraph for flexibility and modularity.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Research Foundation](#2-research-foundation)
3. [System Architecture](#3-system-architecture)
4. [Agent Teams](#4-agent-teams)
5. [Data Flows](#5-data-flows)
6. [Graph Orchestration](#6-graph-orchestration)
7. [Configuration](#7-configuration)
8. [CLI Interface](#8-cli-interface)
9. [Memory & Reflection](#9-memory--reflection)
10. [Technical Implementation](#10-technical-implementation)
11. [Installation & Usage](#11-installation--usage)
12. [File Structure](#12-file-structure)

---

## 1. Overview

| Attribute | Value |
|-----------|-------|
| **Primary Use Case** | Multi-agent LLM financial trading framework |
| **Research Publication** | arXiv:2412.20138 |
| **Organization** | Tauric Research |
| **Framework** | LangGraph (LangChain ecosystem) |
| **Default LLMs** | `o4-mini` (deep thinking), `gpt-4o-mini` (quick thinking) |
| **Data Sources** | yfinance, Alpha Vantage (default) |
| **Language** | Python 3.13+ |

### Key Features

1. **Multi-Agent Architecture**: Mirrors real-world trading firm dynamics
2. **Structured Debates**: Bullish vs Bearish researchers debate positions
3. **Risk Management**: Portfolio Manager with risk team approval
4. **Flexible Data Vendors**: Pluggable data source configuration
5. **Memory System**: Financial situation memory for learning
6. **LLM Provider Agnostic**: OpenAI, Anthropic, Google Gemini support

---

## 2. Research Foundation

### arXiv Publication

**TradingAgents: Multi-Agents LLM Financial Trading Framework**

- **arXiv**: [2412.20138](https://arxiv.org/abs/2412.20138)
- **Authors**: Yijia Xiao, Edward Sun, Di Luo, Wei Wang
- **Year**: 2025
- **Primary Class**: q-fin.TR (Quantitative Finance - Trading)

### Citation

```bibtex
@misc{xiao2025tradingagentsmultiagentsllmfinancial,
      title={TradingAgents: Multi-Agents LLM Financial Trading Framework}, 
      author={Yijia Xiao and Edward Sun and Di Luo and Wei Wang},
      year={2025},
      eprint={2412.20138},
      archivePrefix={arXiv},
      primaryClass={q-fin.TR},
      url={https://arxiv.org/abs/2412.20138}, 
}
```

---

## 3. System Architecture

```
┌────────────────────────────────────────────────────────────────────────────┐
│                           TradingAgentsGraph                                │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│   ┌──────────────────────────────────────────────────────────────────┐    │
│   │                        ANALYST TEAM                               │    │
│   │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐    │    │
│   │  │Fundamentals│ │ Sentiment  │ │   News     │ │  Technical │    │    │
│   │  │  Analyst   │ │  Analyst   │ │  Analyst   │ │  (Market)  │    │    │
│   │  └────────────┘ └────────────┘ └────────────┘ └────────────┘    │    │
│   └──────────────────────────────────────────────────────────────────┘    │
│                                    │                                       │
│                                    ▼                                       │
│   ┌──────────────────────────────────────────────────────────────────┐    │
│   │                       RESEARCHER TEAM                             │    │
│   │         ┌──────────────┐           ┌──────────────┐              │    │
│   │         │    Bull      │ ←─────→   │    Bear      │              │    │
│   │         │  Researcher  │  DEBATE   │  Researcher  │              │    │
│   │         └──────────────┘           └──────────────┘              │    │
│   │                          │                                        │    │
│   │                          ▼                                        │    │
│   │                 ┌────────────────┐                                │    │
│   │                 │ Research Judge │                                │    │
│   │                 └────────────────┘                                │    │
│   └──────────────────────────────────────────────────────────────────┘    │
│                                    │                                       │
│                                    ▼                                       │
│   ┌──────────────────────────────────────────────────────────────────┐    │
│   │                         TRADER AGENT                              │    │
│   │                    Makes Investment Plan                          │    │
│   └──────────────────────────────────────────────────────────────────┘    │
│                                    │                                       │
│                                    ▼                                       │
│   ┌──────────────────────────────────────────────────────────────────┐    │
│   │                    RISK MANAGEMENT TEAM                           │    │
│   │    ┌───────────┐    ┌───────────┐    ┌───────────┐               │    │
│   │    │ Aggressive│ ←→ │  Neutral  │ ←→ │Conservative│  DEBATE      │    │
│   │    │  Debator  │    │  Debator  │    │  Debator  │               │    │
│   │    └───────────┘    └───────────┘    └───────────┘               │    │
│   │                          │                                        │    │
│   │                          ▼                                        │    │
│   │                 ┌────────────────┐                                │    │
│   │                 │  Risk Manager  │                                │    │
│   │                 └────────────────┘                                │    │
│   └──────────────────────────────────────────────────────────────────┘    │
│                                    │                                       │
│                                    ▼                                       │
│                        ┌────────────────────┐                              │
│                        │  Portfolio Manager │                              │
│                        │   FINAL DECISION   │                              │
│                        └────────────────────┘                              │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Agent Teams

### Analyst Team

| Agent | Location | Purpose | Data Tools |
|-------|----------|---------|------------|
| **Fundamentals Analyst** | `agents/analysts/fundamentals_analyst.py` | Company financials, performance metrics, intrinsic values | `get_fundamentals`, `get_balance_sheet`, `get_cashflow`, `get_income_statement` |
| **Sentiment Analyst** | `agents/analysts/social_media_analyst.py` | Social media sentiment, short-term market mood | `get_news` |
| **News Analyst** | `agents/analysts/news_analyst.py` | Global news, macroeconomic indicators, event impact | `get_news`, `get_global_news`, `get_insider_sentiment`, `get_insider_transactions` |
| **Market (Technical) Analyst** | `agents/analysts/market_analyst.py` | Technical indicators, trading patterns, price forecasts | `get_stock_data`, `get_indicators` |

### Researcher Team

| Agent | Location | Purpose |
|-------|----------|---------|
| **Bull Researcher** | `agents/researchers/bull_researcher.py` | Builds bullish cases, identifies upside catalysts |
| **Bear Researcher** | `agents/researchers/bear_researcher.py` | Builds bearish cases, identifies risks and red flags |
| **Research Manager** | `agents/managers/research_manager.py` | Judges debate between bull and bear researchers |

### Risk Management Team

| Agent | Location | Purpose |
|-------|----------|---------|
| **Aggressive Debator** | `agents/risk_mgmt/aggresive_debator.py` | Argues for more aggressive risk-taking |
| **Neutral Debator** | `agents/risk_mgmt/neutral_debator.py` | Presents balanced risk assessment |
| **Conservative Debator** | `agents/risk_mgmt/conservative_debator.py` | Argues for risk-averse positions |
| **Risk Manager** | `agents/managers/risk_manager.py` | Final risk assessment, evaluates portfolio risk |

### Trader Agent

| Agent | Location | Purpose |
|-------|----------|---------|
| **Trader** | `agents/trader/trader.py` | Composes analyst/researcher reports, determines trade timing and magnitude |

### Portfolio Manager

Approves or rejects transaction proposals. If approved, order is sent to simulated exchange.

---

## 5. Data Flows

### Data Vendor Architecture

The framework implements a pluggable data vendor system:

```python
# Category-level configuration
"data_vendors": {
    "core_stock_apis": "yfinance",       # Options: yfinance, alpha_vantage, local
    "technical_indicators": "yfinance",  # Options: yfinance, alpha_vantage, local
    "fundamental_data": "alpha_vantage", # Options: openai, alpha_vantage, local
    "news_data": "alpha_vantage",        # Options: openai, alpha_vantage, google, local
}

# Tool-level overrides
"tool_vendors": {
    "get_stock_data": "alpha_vantage",  # Override category default
    "get_news": "openai",               # Override category default
}
```

### Data Source Files

| File | Purpose |
|------|---------|
| `dataflows/y_finance.py` | yfinance integration |
| `dataflows/alpha_vantage.py` | Alpha Vantage API |
| `dataflows/alpha_vantage_fundamentals.py` | Fundamental data from AV |
| `dataflows/alpha_vantage_indicator.py` | Technical indicators from AV |
| `dataflows/alpha_vantage_news.py` | News data from AV |
| `dataflows/alpha_vantage_stock.py` | Stock data from AV |
| `dataflows/openai.py` | OpenAI-powered data search |
| `dataflows/google.py` | Google search integration |
| `dataflows/local.py` | Local data (Tauric TradingDB) |
| `dataflows/interface.py` | Abstract data interface |

### Available Data Tools

```python
from tradingagents.agents.utils.agent_utils import (
    get_stock_data,          # Core price data
    get_indicators,          # Technical indicators
    get_fundamentals,        # Company overview
    get_balance_sheet,       # Balance sheet
    get_cashflow,            # Cash flow statement
    get_income_statement,    # Income statement
    get_news,                # Company news
    get_insider_sentiment,   # Insider sentiment
    get_insider_transactions,# Insider trades
    get_global_news          # Global market news
)
```

---

## 6. Graph Orchestration

### LangGraph Implementation

The framework uses LangGraph for agent orchestration:

```python
from tradingagents.graph.trading_graph import TradingAgentsGraph

class TradingAgentsGraph:
    def __init__(
        self,
        selected_analysts=["market", "social", "news", "fundamentals"],
        debug=False,
        config: Dict[str, Any] = None,
    ):
        # Initialize LLMs based on provider
        if config["llm_provider"] == "openai":
            self.deep_thinking_llm = ChatOpenAI(model=config["deep_think_llm"])
            self.quick_thinking_llm = ChatOpenAI(model=config["quick_think_llm"])
        elif config["llm_provider"] == "anthropic":
            self.deep_thinking_llm = ChatAnthropic(model=config["deep_think_llm"])
            self.quick_thinking_llm = ChatAnthropic(model=config["quick_think_llm"])
        elif config["llm_provider"] == "google":
            self.deep_thinking_llm = ChatGoogleGenerativeAI(model=config["deep_think_llm"])
            self.quick_thinking_llm = ChatGoogleGenerativeAI(model=config["quick_think_llm"])
        
        # Initialize memories
        self.bull_memory = FinancialSituationMemory("bull_memory", config)
        self.bear_memory = FinancialSituationMemory("bear_memory", config)
        self.trader_memory = FinancialSituationMemory("trader_memory", config)
        self.invest_judge_memory = FinancialSituationMemory("invest_judge_memory", config)
        self.risk_manager_memory = FinancialSituationMemory("risk_manager_memory", config)
        
        # Set up the graph
        self.graph = self.graph_setup.setup_graph(selected_analysts)
    
    def propagate(self, company_name: str, trade_date: str):
        """Run the trading agents graph for a company on a specific date."""
        init_state = self.propagator.create_initial_state(company_name, trade_date)
        final_state = self.graph.invoke(init_state, **args)
        return final_state, self.process_signal(final_state["final_trade_decision"])
```

### Graph Components

| Component | File | Purpose |
|-----------|------|---------|
| **TradingAgentsGraph** | `graph/trading_graph.py` | Main orchestration class |
| **GraphSetup** | `graph/setup.py` | Graph construction |
| **Propagator** | `graph/propagation.py` | State propagation |
| **Reflector** | `graph/reflection.py` | Post-trade reflection |
| **SignalProcessor** | `graph/signal_processing.py` | Signal extraction |
| **ConditionalLogic** | `graph/conditional_logic.py` | Routing decisions |

### Agent States

```python
from tradingagents.agents.utils.agent_states import (
    AgentState,         # Main agent state
    InvestDebateState,  # Bull/Bear debate state
    RiskDebateState,    # Risk team debate state
)
```

### Tool Nodes

```python
tool_nodes = {
    "market": ToolNode([get_stock_data, get_indicators]),
    "social": ToolNode([get_news]),
    "news": ToolNode([get_news, get_global_news, get_insider_sentiment, get_insider_transactions]),
    "fundamentals": ToolNode([get_fundamentals, get_balance_sheet, get_cashflow, get_income_statement]),
}
```

---

## 7. Configuration

### Default Configuration

```python
# tradingagents/default_config.py
DEFAULT_CONFIG = {
    "project_dir": "...",
    "results_dir": "./results",
    "data_dir": "...",
    "data_cache_dir": ".../dataflows/data_cache",
    
    # LLM settings
    "llm_provider": "openai",
    "deep_think_llm": "o4-mini",        # For complex reasoning
    "quick_think_llm": "gpt-4o-mini",   # For fast responses
    "backend_url": "https://api.openai.com/v1",
    
    # Debate and discussion settings
    "max_debate_rounds": 1,
    "max_risk_discuss_rounds": 1,
    "max_recur_limit": 100,
    
    # Data vendor configuration
    "data_vendors": {
        "core_stock_apis": "yfinance",
        "technical_indicators": "yfinance",
        "fundamental_data": "alpha_vantage",
        "news_data": "alpha_vantage",
    },
    
    # Tool-level overrides
    "tool_vendors": {},
}
```

### Custom Configuration Example

```python
from tradingagents.graph.trading_graph import TradingAgentsGraph
from tradingagents.default_config import DEFAULT_CONFIG

# Create custom config
config = DEFAULT_CONFIG.copy()
config["deep_think_llm"] = "gpt-4.1-nano"
config["quick_think_llm"] = "gpt-4.1-nano"
config["max_debate_rounds"] = 3  # More debate rounds

# Configure data vendors
config["data_vendors"] = {
    "core_stock_apis": "alpha_vantage",
    "technical_indicators": "alpha_vantage",
    "fundamental_data": "openai",
    "news_data": "google",
}

ta = TradingAgentsGraph(debug=True, config=config)
```

### Required API Keys

```bash
export OPENAI_API_KEY=$YOUR_OPENAI_API_KEY
export ALPHA_VANTAGE_API_KEY=$YOUR_ALPHA_VANTAGE_API_KEY
```

Or use `.env` file:

```bash
cp .env.example .env
# Edit .env with your actual API keys
```

---

## 8. CLI Interface

### Running the CLI

```bash
python -m cli.main
```

### CLI Features

The CLI provides an interactive interface for:
- Selecting tickers
- Choosing trade dates
- Configuring LLMs
- Setting research depth
- Viewing real-time agent progress

### CLI Files

| File | Purpose |
|------|---------|
| `cli/main.py` | Main CLI entry point |
| `cli/models.py` | CLI data models |
| `cli/utils.py` | CLI utilities |
| `cli/static/welcome.txt` | Welcome screen |

### Python Usage

```python
from tradingagents.graph.trading_graph import TradingAgentsGraph
from tradingagents.default_config import DEFAULT_CONFIG

ta = TradingAgentsGraph(debug=True, config=DEFAULT_CONFIG.copy())

# Forward propagate
_, decision = ta.propagate("NVDA", "2024-05-10")
print(decision)  # BUY/HOLD/SELL with rationale
```

---

## 9. Memory & Reflection

### Financial Situation Memory

Each key agent has persistent memory for learning:

```python
class FinancialSituationMemory:
    def __init__(self, name: str, config: dict):
        self.name = name  # "bull_memory", "bear_memory", etc.
        self.config = config
```

### Memory Types

| Memory | Agent | Purpose |
|--------|-------|---------|
| `bull_memory` | Bull Researcher | Remember bullish patterns |
| `bear_memory` | Bear Researcher | Remember bearish patterns |
| `trader_memory` | Trader | Remember trade outcomes |
| `invest_judge_memory` | Research Judge | Remember debate outcomes |
| `risk_manager_memory` | Risk Manager | Remember risk assessments |

### Reflection System

```python
class Reflector:
    def reflect_bull_researcher(self, state, returns_losses, memory):
        # Update bull memory based on returns
        
    def reflect_bear_researcher(self, state, returns_losses, memory):
        # Update bear memory based on returns
        
    def reflect_trader(self, state, returns_losses, memory):
        # Update trader memory based on returns
        
    def reflect_invest_judge(self, state, returns_losses, memory):
        # Update judge memory based on returns
        
    def reflect_risk_manager(self, state, returns_losses, memory):
        # Update risk manager memory based on returns
```

### Usage

```python
# After trade execution, reflect on results
ta.reflect_and_remember(returns_losses=0.05)  # 5% return
```

---

## 10. Technical Implementation

### LLM Provider Support

| Provider | Models | Configuration |
|----------|--------|---------------|
| **OpenAI** | `o1-preview`, `o4-mini`, `gpt-4o`, `gpt-4o-mini` | Default |
| **Anthropic** | Claude models | Set `llm_provider: "anthropic"` |
| **Google** | Gemini models | Set `llm_provider: "google"` |
| **Ollama** | Local models | Set `llm_provider: "ollama"` |
| **OpenRouter** | Various | Set `llm_provider: "openrouter"` |

### State Logging

Every propagation logs full state to JSON:

```python
def _log_state(self, trade_date, final_state):
    log = {
        "company_of_interest": final_state["company_of_interest"],
        "trade_date": final_state["trade_date"],
        "market_report": final_state["market_report"],
        "sentiment_report": final_state["sentiment_report"],
        "news_report": final_state["news_report"],
        "fundamentals_report": final_state["fundamentals_report"],
        "investment_debate_state": {
            "bull_history": ...,
            "bear_history": ...,
            "judge_decision": ...,
        },
        "trader_investment_decision": final_state["trader_investment_plan"],
        "risk_debate_state": {
            "risky_history": ...,
            "safe_history": ...,
            "neutral_history": ...,
            "judge_decision": ...,
        },
        "investment_plan": final_state["investment_plan"],
        "final_trade_decision": final_state["final_trade_decision"],
    }
    
    # Save to: eval_results/{ticker}/TradingAgentsStrategy_logs/
```

### Signal Processing

```python
class SignalProcessor:
    def process_signal(self, full_signal: str) -> str:
        """Extract core decision (BUY/HOLD/SELL) from full signal."""
```

---

## 11. Installation & Usage

### Installation

```bash
# Clone repository
git clone https://github.com/TauricResearch/TradingAgents.git
cd TradingAgents

# Create virtual environment
conda create -n tradingagents python=3.13
conda activate tradingagents

# Install dependencies
pip install -r requirements.txt
```

### Required APIs

1. **OpenAI API** (Required): For all agents
2. **Alpha Vantage API** (Default for fundamentals/news): [Get free key](https://www.alphavantage.co/support/#api-key)

```bash
export OPENAI_API_KEY=$YOUR_OPENAI_API_KEY
export ALPHA_VANTAGE_API_KEY=$YOUR_ALPHA_VANTAGE_API_KEY
```

### Running

```bash
# CLI mode
python -m cli.main

# Python script
python main.py
```

### Quick Example

```python
from tradingagents.graph.trading_graph import TradingAgentsGraph
from tradingagents.default_config import DEFAULT_CONFIG

# Initialize
ta = TradingAgentsGraph(debug=True, config=DEFAULT_CONFIG.copy())

# Get trading decision
_, decision = ta.propagate("NVDA", "2024-05-10")
print(decision)
```

---

## 12. File Structure

```
trading-agents-main/
├── tradingagents/
│   ├── agents/
│   │   ├── __init__.py
│   │   ├── analysts/
│   │   │   ├── fundamentals_analyst.py    # Financial analysis
│   │   │   ├── market_analyst.py          # Technical analysis
│   │   │   ├── news_analyst.py            # News analysis
│   │   │   └── social_media_analyst.py    # Sentiment analysis
│   │   ├── researchers/
│   │   │   ├── bull_researcher.py         # Bullish case builder
│   │   │   └── bear_researcher.py         # Bearish case builder
│   │   ├── managers/
│   │   │   ├── research_manager.py        # Research judge
│   │   │   └── risk_manager.py            # Risk assessment
│   │   ├── risk_mgmt/
│   │   │   ├── aggresive_debator.py       # Aggressive risk stance
│   │   │   ├── conservative_debator.py    # Conservative risk stance
│   │   │   └── neutral_debator.py         # Balanced risk stance
│   │   ├── trader/
│   │   │   └── trader.py                  # Trade execution
│   │   └── utils/
│   │       ├── agent_states.py            # State definitions
│   │       ├── agent_utils.py             # Data tool functions
│   │       └── memory.py                  # Financial memory
│   ├── dataflows/
│   │   ├── __init__.py
│   │   ├── config.py                      # Data config
│   │   ├── interface.py                   # Abstract interface
│   │   ├── y_finance.py                   # yfinance integration
│   │   ├── alpha_vantage.py               # Alpha Vantage base
│   │   ├── alpha_vantage_common.py
│   │   ├── alpha_vantage_fundamentals.py
│   │   ├── alpha_vantage_indicator.py
│   │   ├── alpha_vantage_news.py
│   │   ├── alpha_vantage_stock.py
│   │   ├── openai.py                      # OpenAI data search
│   │   ├── google.py                      # Google search
│   │   ├── local.py                       # Local data
│   │   └── utils.py
│   ├── graph/
│   │   ├── __init__.py
│   │   ├── trading_graph.py               # Main graph class
│   │   ├── setup.py                       # Graph construction
│   │   ├── propagation.py                 # State propagation
│   │   ├── reflection.py                  # Post-trade reflection
│   │   ├── signal_processing.py           # Signal extraction
│   │   └── conditional_logic.py           # Routing logic
│   └── default_config.py                  # Configuration
├── cli/
│   ├── __init__.py
│   ├── main.py                            # CLI entry point
│   ├── models.py                          # CLI models
│   ├── utils.py                           # CLI utilities
│   └── static/
│       └── welcome.txt                    # Welcome screen
├── assets/
│   ├── TauricResearch.png                 # Logo
│   ├── schema.png                         # Architecture diagram
│   ├── analyst.png                        # Analyst team diagram
│   ├── researcher.png                     # Researcher team diagram
│   ├── trader.png                         # Trader diagram
│   ├── risk.png                           # Risk team diagram
│   └── cli/                               # CLI screenshots
├── main.py                                # Main entry point
├── test.py                                # Test script
├── setup.py                               # Package setup
├── pyproject.toml                         # Project config
├── requirements.txt                       # Dependencies
├── uv.lock                                # UV lock file
├── LICENSE
└── README.md
```

---

## Summary

**TradingAgents (trading-agents-main)** is a research-grade multi-agent LLM financial trading framework that:

1. **Mirrors Real Trading Firms**: Specialized agents for analysis, research, trading, and risk management
2. **Structured Debates**: Bull vs Bear researchers debate positions; Risk team debates risk tolerance
3. **LangGraph Architecture**: Flexible, modular graph-based orchestration
4. **Multi-Provider LLM Support**: OpenAI, Anthropic, Google, Ollama, OpenRouter
5. **Pluggable Data Vendors**: yfinance, Alpha Vantage, OpenAI, Google, local data
6. **Memory & Reflection**: Agents learn from past decisions
7. **Academic Foundation**: Published research (arXiv:2412.20138)

The framework is designed for research purposes and provides a sophisticated simulation of institutional trading workflows through collaborative multi-agent decision-making.
