# CAPABILITY_MAP.md — reddit-ai-stock-research-agent-main

## Executive Summary

**Reddit Stock AI Recommendation System** is a sophisticated multi-agent AI system that scrapes r/wallstreetbets, analyzes posts using specialized GPT-5 agents with web search capabilities, and generates high-conviction stock BUY recommendations. The system features a custom workflow engine, parallel AI agent execution, PostgreSQL persistence via Supabase, automated portfolio management, and Discord integration for real-time notifications.

---

## Table of Contents

1. [Overview](#1-overview)
2. [System Architecture](#2-system-architecture)
3. [AI Agents](#3-ai-agents)
4. [Workflow Engine](#4-workflow-engine)
5. [Data Pipeline](#5-data-pipeline)
6. [Portfolio Management](#6-portfolio-management)
7. [Persistence Layer](#7-persistence-layer)
8. [Discord Integration](#8-discord-integration)
9. [Technical Implementation](#9-technical-implementation)
10. [Configuration](#10-configuration)
11. [Deployment](#11-deployment)
12. [File Structure](#12-file-structure)

---

## 1. Overview

| Attribute | Value |
|-----------|-------|
| **Primary Use Case** | AI-powered stock recommendations from Reddit sentiment |
| **Data Source** | r/wallstreetbets (WSB) |
| **AI Model** | OpenAI GPT-5 with Web Search |
| **Persistence** | PostgreSQL (Supabase) |
| **Notification** | Discord |
| **Automation** | GitHub Actions (3 workflows) |
| **Language** | Python 3.12+ |

### Key Features

1. **Multi-Agent Analysis with Web Search**: Three specialized agents analyze different Reddit post types with real-time web verification
2. **Stock Picker Agent**: Senior institutional investor AI selecting top 1-3 highest-conviction picks
3. **Trading Decision AI Agent**: Automated buy/sell/hold decisions for virtual portfolio
4. **Memory Persistence**: Full state tracking in PostgreSQL for idempotent execution
5. **Custom Workflow Engine**: Modular, extensible orchestration framework

---

## 2. System Architecture

```mermaid
flowchart TB
    Start([Start Workflow])
    
    Start --> RunMeta[Insert Run Metadata]
    RunMeta --> Scrape[Scrape Reddit Posts<br/>r/wallstreetbets]
    
    Scrape --> Filter[Filter Posts<br/>by Engagement & Quality]
    
    Filter --> Split{Split by<br/>Flair Type}
    
    Split -->|News| NewsAgent[News Agent<br/>+ Web Search]
    Split -->|DD| DDAgent[DD Agent<br/>+ Web Search]
    Split -->|YOLO| YOLOAgent[YOLO Agent<br/>+ Web Search]
    
    NewsAgent --> NewsRec[(News<br/>Recommendations)]
    DDAgent --> DDRec[(DD<br/>Recommendations)]
    YOLOAgent --> YOLORec[(YOLO<br/>Recommendations)]
    
    NewsRec --> Merge[Merge All<br/>Recommendations]
    DDRec --> Merge
    YOLORec --> Merge
    
    Merge --> Picker[Stock Picker Agent<br/>Senior Investor<br/>20+ Years Experience]
    
    Picker --> Final[(Final<br/>Recommendations<br/>Top 1-3 Picks)]
    
    Final --> Discord[Discord Notifier]
    
    Discord --> End([End])
```

### Three Integrated Workflows

| Workflow | Schedule | Purpose |
|----------|----------|---------|
| **Reddit Stock Recommendation** | Weekly | Scrape, analyze, generate BUY recommendations |
| **Weekly Trade** | Weekly | Execute buy/sell/hold decisions on virtual portfolio |
| **Daily Performance** | Daily | Track and report portfolio performance |

---

## 3. AI Agents

### Agent Architecture

All agents inherit from `BaseAgent` and use GPT-5 with structured output parsing:

```python
class BaseAgent:
    COMMON_PROMPTS = {
        "AGENTIC_BALANCE": "...",  # Common prompt fragments
    }
    
    @property
    def system_prompt(self) -> str: ...
    def user_prompt(self, *args) -> str: ...
    def act(self, *args) -> ResponseModel: ...
    def evaluate(self, result, **kwargs) -> bool: ...
```

### Reddit Analysis Agents

#### News Agent (`stock_ai/agents/reddit_agents/news_agent.py`)

| Attribute | Description |
|-----------|-------------|
| **Purpose** | Extract stock mentions from news posts |
| **Web Search** | Verify recent catalysts, earnings, market developments |
| **Output** | List of `StockRecommendation` with BUY/HOLD/SELL decisions |

#### DD Agent (`stock_ai/agents/reddit_agents/dd_agent.py`)

| Attribute | Description |
|-----------|-------------|
| **Purpose** | Analyze due diligence (DD) posts |
| **Web Search** | Cross-reference claims with market data, filings, news |
| **Output** | List of `StockRecommendation` with conviction levels |

#### YOLO Agent (`stock_ai/agents/reddit_agents/yolo_agent.py`)

| Attribute | Description |
|-----------|-------------|
| **Purpose** | Identify high-risk/reward opportunities from YOLO posts |
| **Web Search** | Validate momentum through real-time searches |
| **Output** | List of `StockRecommendation` for speculative plays |

### Stock Plan Agents

#### Stock Picker Agent (`stock_ai/agents/stock_plan_agents/stock_picker_agent.py`)

The senior institutional investor AI with 20+ years experience:

```python
class StockPickerAgent(BaseAgent):
    @property
    def system_prompt(self) -> str:
        return """# Role & Objective
        You are a seasoned institutional investor with 20+ years 
        of experience in equity markets. You've weathered multiple 
        market cycles, bull runs, crashes, and everything in between.
        
        Your task: Select the top 1-3 stocks that you would 
        actually put capital behind.
        
        # Your Investment Philosophy
        - Quality over quantity
        - Conviction matters
        - Risk-adjusted thinking
        - Catalysts drive returns
        - Contrarian when appropriate
        """
    
    def act(self, recommendations: list[StockRecommendation]):
        resp = self.open_ai_client.responses.parse(
            model="gpt-5",
            instructions=self.system_prompt,
            input=self.user_prompt(recommendations),
            text_format=StockRecommendationTickerList,
            reasoning={"effort": "high"},  # High reasoning effort
        )
        return resp.output_parsed
```

**Evaluation Criteria:**

1. **Strength of Investment Thesis** - Comprehensive research, specific catalysts, sustainable growth drivers
2. **Risk Profile** - Key risks, conviction level, research quality match
3. **Market Timing** - Clear near-term catalyst (3-6 months), entry timing
4. **Relative Attractiveness** - Risk-reward balance, portfolio diversification

#### Portfolio Planner Agent (`stock_ai/agents/stock_plan_agents/portfolio_planner_agent.py`)

| Attribute | Description |
|-----------|-------------|
| **Purpose** | Strategic portfolio allocation decisions |
| **Inputs** | Final recommendations, current holdings, market prices |
| **Output** | Allocation weights, position sizing |

### Trade Agent (`stock_ai/agents/trade_agents/trade_agent.py`)

| Attribute | Description |
|-----------|-------------|
| **Purpose** | Execute buy/sell/hold decisions |
| **Inputs** | Recommendations, portfolio state, market prices |
| **Output** | Trade actions with reasoning |
| **Integration** | Yahoo Finance API for current prices |

---

## 4. Workflow Engine

### Custom Workflow Framework

The system implements a custom, modular workflow engine:

```python
class Workflow:
    run_id: str
    persistence: SqlAlchemyPersistence
    steps: list[Step]
    
    def execute(self):
        for step in self.steps:
            step.execute(self.persistence, self.run_id)

class Step:
    name: str
    step_fns: StepFns | StepFnFactories
    
class StepFns:
    functions: list[StepFn]  # Static step functions
    
class StepFnFactories:
    factories: list[Factory]  # Dynamic step function generators
```

### Reddit Stock Workflow

```python
def init_workflow(run_id: str, persistence: SqlAlchemyPersistence) -> Workflow:
    return Workflow(
        run_id=run_id,
        persistence=persistence,
        steps=[
            Step("insert run metadata", StepFns(functions=[s_insert_run_metadata])),
            Step("scrape reddit", StepFns(functions=[s_scrape])),
            Step("filter posts", StepFns(functions=[s_filter])),
            Step("run stock agents", StepFnFactories(
                factories=[a_news_factory, a_dd_factory, a_yolo_factory]
            )),
            Step("run stock picker agent", StepFnFactories(
                factories=[a_picker_factory]
            )),
            Step("merge and notify discord", StepFns(functions=[s_notify_discord])),
        ]
    )
```

### Workflow Features

| Feature | Description |
|---------|-------------|
| **Idempotency** | SQL-based state prevents duplicate processing |
| **Parallel Execution** | Agents run concurrently via factories |
| **Persistence** | Every step persisted to PostgreSQL |
| **Extensibility** | Easy to add new agents or data sources |
| **Error Recovery** | Steps can be re-run safely |

---

## 5. Data Pipeline

### Reddit Scraping

```python
class RedditScraper:
    def scrape(
        self,
        subreddit_name: str,        # "wallstreetbets"
        flairs_want: set[str],      # {"News", "DD", "YOLO"}
        skip_empty_selftext: bool,  # Filter empty posts
        cut_off_days: int           # 7 days lookback
    ) -> dict[str, list[RedditPost]]:
        # Uses PRAW (Python Reddit API Wrapper)
        ...
```

### Post Filtering

```python
class AfterScrapeFilter:
    def __call__(
        self, 
        posts: dict[str, list[RedditPost]]
    ) -> dict[str, list[RedditPost]]:
        # Filter by engagement & quality
        # Remove duplicates
        # Apply quality thresholds
        ...
```

### Data Classes

```python
@dataclass
class RedditPost:
    id: str
    title: str
    selftext: str
    url: str
    flair: str
    score: int
    num_comments: int
    created_utc: datetime

@dataclass
class StockRecommendation:
    ticker: str
    reason: str
    confidence: str  # high/medium/low
    reddit_post_url: str
    decision: str    # BUY/HOLD/SELL
```

---

## 6. Portfolio Management

### Virtual Portfolio

The system maintains a simulated portfolio for paper trading:

| Component | Description |
|-----------|-------------|
| **Holdings** | Current stock positions |
| **Cash** | Available capital |
| **Trades** | Transaction history |
| **Performance** | Daily P/L tracking |

### Trade Execution Flow

1. **Weekly Trade Workflow**:
   - Load latest recommendations
   - Fetch current portfolio state
   - Get current market prices (Yahoo Finance)
   - Run Trade Agent for decisions
   - Execute simulated trades
   - Update portfolio state
   - Send trade summary to Discord

2. **Daily Performance Workflow**:
   - Fetch current prices for holdings
   - Calculate daily P/L
   - Track cumulative performance
   - Send performance update to Discord

### Yahoo Finance Integration

```python
class YahooFinanceClient:
    def get_current_price(self, ticker: str) -> float
    def get_historical_data(self, ticker: str, period: str)
    def get_stock_info(self, ticker: str) -> dict
```

---

## 7. Persistence Layer

### Database Architecture

PostgreSQL via Supabase with SQLAlchemy ORM:

```
stock_ai/db/
├── base.py              # SQLAlchemy base
├── session.py           # Session management
└── models/              # 16 ORM models
    ├── reddit_posts.py
    ├── filtered_posts.py
    ├── news_recommendations.py
    ├── dd_recommendations.py
    ├── yolo_recommendations.py
    ├── final_recommendations.py
    ├── portfolio.py
    ├── trades.py
    ├── performance.py
    └── run_metadata.py
```

### Persistence Interface

```python
class SqlAlchemyPersistence:
    def get(self, table: str, **filters) -> list[Model]
    def set(self, table: str, rows: list[dict])
    def query(self, sql: text, params: dict) -> list[Row]
```

### Idempotency Check

```python
def idempotency_check(
    persistence: SqlAlchemyPersistence, 
    run_id: str, 
    table: str
) -> bool:
    """Return True if data already exists for this run_id."""
    existing = persistence.get(table, run_id=run_id)
    return len(existing) > 0
```

### Database Migrations

Uses Alembic for schema migrations:

```bash
# Create new migration
uv run alembic revision --autogenerate -m "your message"

# Apply migration
DB_TARGET=REMOTE uv run alembic upgrade head
```

---

## 8. Discord Integration

### Notification System

```python
def send_stock_recommendations_to_discord(
    recommendations: list[dict]
) -> None:
    """Send formatted recommendations to Discord channel."""
    # Format message with ticker, reason, confidence, source
    # Include analysis highlights
    # Post to #stock-recommendations channel
```

### Discord Output Types

| Notification | Trigger | Content |
|--------------|---------|---------|
| **Recommendations** | Weekly workflow | Top 1-3 picks with rationale |
| **Trade Summary** | Weekly trade | Buy/sell actions executed |
| **Performance** | Daily | Portfolio P/L update |

### Example Discord Output

```
📊 Weekly Stock Recommendations

🎯 Top Picks:
1. $NVDA - Strong AI catalyst, high conviction
2. $AMD - Semiconductor momentum, DD verified

📈 Analysis Summary:
- Analyzed 47 WSB posts
- 12 passed quality filters
- 3 agents processed findings
- Senior investor selected top 2

💡 Rationale: Both picks show strong 
fundamental backing with near-term catalysts...
```

---

## 9. Technical Implementation

### OpenAI GPT-5 Integration

```python
from openai import OpenAI

class BaseAgent:
    def __init__(self, openai_client: OpenAI):
        self.open_ai_client = openai_client
    
    def act(self, *args):
        resp = self.open_ai_client.responses.parse(
            model="gpt-5",
            instructions=self.system_prompt,
            input=self.user_prompt(*args),
            text_format=OutputModel,
            reasoning={"effort": "high"},
        )
        return resp.output_parsed
```

### Pydantic Models for Structured Output

```python
class StockRecommendationTickerList(BaseModel):
    tickers: list[str]
    reason: str

class StockRecommendationList(BaseModel):
    recommendations: list[StockRecommendationItem]

class StockRecommendationItem(BaseModel):
    ticker: str
    reason: str
    confidence: str
    decision: str
```

### Web Search Integration

GPT-5's built-in web search capabilities are leveraged for:
- Verifying recent news and catalysts
- Cross-referencing DD claims
- Validating momentum trends
- Checking current market conditions

---

## 10. Configuration

### Environment Variables

| Variable | Description |
|----------|-------------|
| `OPENAI_API_KEY` | OpenAI API key for GPT-5 |
| `DATABASE_URL_REMOTE` | Supabase PostgreSQL connection |
| `REDDIT_CLIENT_ID` | Reddit API client ID |
| `REDDIT_CLIENT_SECRET` | Reddit API secret |
| `REDDIT_USER_AGENT` | Reddit API user agent |
| `DISCORD_WEBHOOK_URL` | Discord webhook for notifications |

### Dependencies

```toml
# pyproject.toml
[project]
name = "stock-ai"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "alembic>=1.16.5",
    "openai>=1.106.1",
    "praw>=7.8.1",
    "psycopg2>=2.9.10",
    "pydantic>=2.11.7",
    "pytest>=8.4.2",
    "python-dotenv>=1.1.1",
    "sqlalchemy>=2.0.43",
    "yfinance>=0.2.65",
]
```

---

## 11. Deployment

### GitHub Actions Workflows

#### 1. Reddit Stock Recommendation Workflow
```yaml
name: Reddit Stock Recommendation
on:
  schedule:
    - cron: '0 14 * * 0'  # Weekly, Sunday 2pm UTC
  workflow_dispatch:
```

#### 2. Weekly Trade Workflow
```yaml
name: Weekly Trade
on:
  schedule:
    - cron: '0 15 * * 0'  # Weekly, Sunday 3pm UTC
  workflow_dispatch:
```

#### 3. Daily Performance Workflow
```yaml
name: Daily Performance
on:
  schedule:
    - cron: '0 21 * * *'  # Daily, 9pm UTC
  workflow_dispatch:
```

### Running Locally

```bash
# Install dependencies
uv sync

# Run recommendation workflow
python -m stock_ai.main

# Run trade workflow  
python -m stock_ai.main_trade

# Run performance tracking
python -m stock_ai.main_daily_performance
```

---

## 12. File Structure

```
reddit-ai-stock-research-agent-main/
├── stock_ai/
│   ├── __init__.py
│   ├── main.py                          # Recommendation workflow entry
│   ├── main_trade.py                    # Trade workflow entry
│   ├── main_daily_performance.py        # Performance workflow entry
│   ├── agents/
│   │   ├── base_agent.py                # Abstract agent class
│   │   ├── reddit_agents/
│   │   │   ├── reddit_base_agent.py
│   │   │   ├── news_agent.py            # News post analyzer
│   │   │   ├── dd_agent.py              # DD post analyzer
│   │   │   ├── yolo_agent.py            # YOLO post analyzer
│   │   │   ├── data_classes.py
│   │   │   └── pydantic_models.py
│   │   ├── stock_plan_agents/
│   │   │   ├── stock_picker_agent.py    # Senior investor agent
│   │   │   ├── portfolio_planner_agent.py
│   │   │   ├── data_classes.py
│   │   │   └── pydantic_models.py
│   │   └── trade_agents/
│   │       ├── trade_agent.py           # Trade execution agent
│   │       └── pydantic_models.py
│   ├── workflows/
│   │   ├── workflow_base.py             # Custom workflow engine
│   │   ├── reddit_stock_workflow.py     # Main recommendation workflow
│   │   ├── weekly_trade_workflow.py     # Trade execution workflow
│   │   ├── daily_performance_workflow.py
│   │   ├── run_id_generator.py
│   │   ├── common/
│   │   │   ├── api_clients.py
│   │   │   ├── common_step_fns.py
│   │   │   └── utils.py
│   │   └── persistence/
│   │       └── sql_alchemy_persistence.py
│   ├── db/
│   │   ├── __init__.py
│   │   ├── base.py                      # SQLAlchemy base
│   │   ├── session.py
│   │   └── models/                      # 16 ORM models
│   ├── reddit/
│   │   ├── __init__.py
│   │   ├── reddit_scraper.py            # PRAW scraper
│   │   ├── post_scrape_filter.py        # Quality filtering
│   │   └── types.py
│   ├── yahoo_finance/
│   │   ├── yahoo_finance_client.py
│   │   └── types.py
│   └── notifiers/
│       └── discord/
│           └── reddit_stock_notifier.py
├── alembic/
│   ├── env.py
│   ├── versions/                        # 16 migration files
│   └── alembic.ini
├── tests/
│   └── unit/
├── debug/                               # Debug outputs
├── readme_resources/                    # Documentation images
├── pyproject.toml
├── uv.lock
├── LICENSE
└── README.md
```

---

## Summary

**reddit-ai-stock-research-agent-main** is a fully automated, production-ready AI stock recommendation system that:

1. **Scrapes Reddit**: Pulls posts from r/wallstreetbets with News, DD, and YOLO flairs
2. **Multi-Agent Analysis**: Three specialized GPT-5 agents analyze posts in parallel with web search verification
3. **Senior Investor Selection**: Stock Picker agent with "20+ years experience" selects top 1-3 high-conviction picks
4. **Automated Trading**: Trade Agent executes buy/sell/hold decisions on virtual portfolio
5. **Full Persistence**: PostgreSQL via Supabase ensures idempotent, recoverable execution
6. **Discord Notifications**: Real-time updates on recommendations, trades, and performance
7. **GitHub Actions**: Fully automated weekly/daily workflows

The system demonstrates sophisticated use of LLMs for financial analysis while maintaining production-grade reliability through its custom workflow engine and comprehensive persistence layer.
