# Options Management Engine (CrewAI) - Capability Map

## 🎯 Executive Summary

**Options Management Engine** is a sophisticated, audit-grade options portfolio management system designed to manage existing option positions through objective, data-driven analysis. Built on a strict three-cycle architecture (Perception → Drift → Decision), it separates observation, measurement, and decision-making into isolated, auditable cycles.

**RAG Authority**: McMillan, Hull, Passarelli, Natenberg (Options Canon)

### Core Philosophy
The system explicitly **does NOT**:
- Predict markets
- Infer intent
- Optimize entries
- Reconstruct missing historical data

Its core objective is to provide **audit-grade, emotion-free explanations and recommendations** based on frozen historical truth and measured drift.

---

## 🧠 Core Capabilities

### 1. Three-Cycle Pipeline Architecture

| Cycle | Purpose | Status |
|-------|---------|--------|
| **Cycle 1 - Perception** | Ledger of Truth (frozen broker data) | 🔒 LOCKED |
| **Cycle 2 - Drift** | Time-series measurement | 🟡 Design Pending |
| **Cycle 3 - Decision** | Action & Recommendation | 🔜 Future |

### 2. Phase-Based Data Pipeline

| Phase | Function | Key Operations |
|-------|----------|----------------|
| **Phase 1** | Clean raw broker data | `phase1_clean.py` |
| **Phase 2** | Parse & validate structures | `phase2_parse.py`, `phase2_validate_structures.py` |
| **Phase 3** | Enrich with analytics | 24+ enrichment modules |
| **Phase 4** | Snapshot capture | `phase4_snapshot.py` |
| **Phase 5** | Portfolio limits | `phase5_portfolio_limits.py` |
| **Phase 6** | Freeze & Archive | Entry field immutability |
| **Phase 7** | Recommendations | Strategy output |

### 3. Scan Engine Pipeline (12 Steps)

| Step | Function | Output |
|------|----------|--------|
| **Step 0** | Schwab snapshot | Live market data |
| **Step 2** | Load IV/HV snapshot | Raw volatility data |
| **Step 3** | Filter IVHV gap | Candidates with edge |
| **Step 5** | Chart signals | Technical analysis |
| **Step 6** | GEM filter | Data quality validation |
| **Step 7** | Strategy recommendation | Recommended strategies |
| **Step 7.5** | IV Demand emission | Demand-driven architecture |
| **Step 8** | Position sizing | Thesis capacity |
| **Step 9A** | Timeframe determination | Expiry selection |
| **Step 9B** | Schwab contract fetch | Real Greeks |
| **Step 10** | PCS recalibration | Position Confidence Score |
| **Step 11** | Independent evaluation | Strategy validation |
| **Step 12** | Acceptance logic | READY_NOW filtering |

### 4. CrewAI Agent System

| Agent | Function | Implementation |
|-------|----------|----------------|
| **Auditor Agent** | Compliance verification | `agents/auditor_agent.py` |
| **Chart Agent** | Technical analysis | `agents/chart_agent.py` |
| **Greek Agent** | Greek analysis | `agents/greek_agent.py` |
| **PCS Agent** | Position Confidence Scoring | `agents/pcs_agent.py` |
| **Pre-Freeze Agent** | Pre-freeze validation | `agents/pre_freeze_agent.py` |
| **Persona Engine** | Agent personality management | `agents/persona_engine.py` |

---

## 🏗️ Architecture

### Cycle 1 - Perception (LOCKED)

#### Identity Anchors (Frozen Once - "Birth Certificate")
- Symbol (OCC string, canonical primary key)
- Account
- Quantity
- Basis
- Strike
- Expiration
- CallPut
- Type (Cash / Margin)

#### Sensitivity Anchors (Frozen Per Snapshot - "Vital Signs")
- UL_Last
- Last
- Delta, Gamma, Vega, Theta, Rho
- AsOf_Timestamp

#### Explicitly Forbidden Data
- Strategy labels
- IV / IV Rank / Skew
- DTE
- Earnings proximity
- Broker-calculated P&L
- Risk judgments
- Recommendations

### Phase 3 Enrichment Modules (24+)

| Module | Function |
|--------|----------|
| `compute_breakeven` | Break-even price calculation |
| `compute_moneyness` | ITM/ATM/OTM classification |
| `compute_dte` | Days to expiration |
| `compute_iv_rank` | IV percentile rank |
| `compute_earnings_proximity` | Earnings calendar integration |
| `compute_capital_deployed` | Capital at risk |
| `compute_trade_aggregates` | Multi-leg aggregation |
| `compute_pnl_metrics` | P&L calculation |
| `compute_pnl_attribution` | Greek attribution |
| `compute_assignment_risk` | Early assignment risk |
| `score_confidence_tier` | Confidence classification |
| `tag_strategy_metadata` | Strategy labeling |
| `tag_earnings_flags` | Earnings event flags |
| `calculate_pcs` | Position Confidence Score |
| `calculate_entry_pcs` | Entry baseline scoring |
| `compute_current_pcs_v2` | RAG-compliant multi-factor PCS |
| `compute_pcs_drift_v2` | PCS drift measurement |

### System Design
```
┌──────────────────────────────────────────────────────────────────────────────┐
│                      OPTIONS MANAGEMENT ENGINE                                │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐          │
│  │  CYCLE 1:       │    │  CYCLE 2:       │    │  CYCLE 3:       │          │
│  │  PERCEPTION     │───▶│  DRIFT          │───▶│  DECISION       │          │
│  │  (LOCKED)       │    │  (Design)       │    │  (Future)       │          │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘          │
│           │                       │                       │                  │
│           ▼                       ▼                       ▼                  │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                      SCAN ENGINE PIPELINE                            │    │
│  │  Step 0 → Step 2 → Step 3 → Step 5 → Step 6 → Step 7 → Step 8 →    │    │
│  │  Step 9A → Step 9B → Step 10 → Step 11 → Step 12                    │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│           │                                                                  │
│           ▼                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                      CREWAI AGENT LAYER                              │    │
│  │  Auditor Agent | Chart Agent | Greek Agent | PCS Agent              │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                               │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Directory Structure
```
options-engine-crewai-main/
├── agents/                    # CrewAI Agents
│   ├── auditor_agent.py
│   ├── chart_agent.py
│   ├── greek_agent.py
│   ├── pcs_agent.py
│   ├── persona_engine.py
│   └── pre_freeze_agent.py
├── core/
│   ├── _engines/              # Specialized Engines
│   │   ├── chart_engine/     # Technical analysis
│   │   ├── management_engine/ # Portfolio management
│   │   └── monitoring/       # Position monitoring
│   ├── _support/              # Support modules
│   │   ├── pcs_engine/       # PCS calculation
│   │   ├── rec_engine_v6/    # Recommendation engine
│   │   └── ml_training/      # ML training utilities
│   ├── data_contracts/       # Data schema contracts
│   ├── data_layer/           # Data loaders
│   │   ├── earnings_calendar.py
│   │   ├── ivhv_timeseries_loader.py
│   │   ├── market_stress_detector.py
│   │   └── price_history_loader.py
│   ├── governance/           # Audit harness
│   ├── phase1_clean.py       # Data cleaning
│   ├── phase2_*.py           # Parsing & validation
│   ├── phase3_enrich/        # 24+ enrichment modules
│   ├── phase4_snapshot.py    # Snapshot capture
│   ├── phase5_portfolio_limits.py
│   ├── phase6_freeze/        # Entry freeze layer
│   ├── phase7_*/             # Recommendations & export
│   ├── scan_engine/          # 12-step pipeline
│   ├── scraper/              # Data scraping
│   └── volatility/           # IV/HV computation
├── cli/                       # Command-line tools
├── knowledge/                 # RAG knowledge base
│   ├── chunks/               # Text chunks
│   └── rag/                  # RAG implementation
├── streamlit_app/            # Dashboard
│   └── dashboard/            # Dashboard components
├── tools/                    # Auth & utility tools
│   ├── reauth_schwab.py
│   └── solve_schwab_auth.py
├── audit/                    # Audit traces
├── output/                   # 1200+ CSV outputs
└── test/                     # 2616 test files
```

---

## 🛠️ Technology Stack

### Core Dependencies
| Package | Version | Purpose |
|---------|---------|---------|
| **crewai** | 0.150.0 | Multi-agent orchestration |
| **langchain** | 0.3.27 | LLM chain integration |
| **litellm** | 1.74.3 | Multi-LLM router |
| **openai** | 1.97.1 | OpenAI API |
| **pandas** | 2.3.1 | Data manipulation |
| **numpy** | 2.3.1 | Numerical computation |
| **chromadb** | 1.0.15 | Vector database (RAG) |
| **pdfplumber** | 0.11.7 | PDF extraction |
| **pydantic** | 2.11.7 | Data validation |
| **SQLAlchemy** | 2.0.41 | Database ORM |

### Broker Integration
| Broker | Integration | Purpose |
|--------|-------------|---------|
| **Charles Schwab** | Trader API | Live positions, market data, chains |
| **Tradier** | Options API | Alternative chain data |

---

## 📊 Key Metrics & Scores

### Position Confidence Score (PCS)
Multi-factor scoring system:
- **PCS_Entry**: Baseline score at position entry
- **PCS_Current**: Current score
- **PCS_Drift**: Change since entry

### Market Stress Detection
- **Stress Level**: LOW / MEDIUM / HIGH
- **Median IV**: Cross-market volatility
- **Market Regime**: Bull / Bear / Sideways / Volatile

### Pipeline Health Metrics
- Step 9B Success Rate (contract selection)
- Step 12 Acceptance Rate (READY_NOW ratio)
- Step 8 Annotation Rate (thesis capacity)
- End-to-End Rate (complete pipeline)

---

## 🔐 Governance & Audit

### Global Architecture Laws
1. No cycle may mutate data owned by a prior cycle
2. No inferred historical data may be persisted
3. Observation ≠ Measurement ≠ Decision
4. All freezes must be explicit
5. All phase creep must hard-fail

### RAG Canon (Non-Negotiable)
| Authority | Domain |
|-----------|--------|
| **McMillan** | Contract identity & mechanics |
| **Hull** | Economics & valuation neutrality |
| **Passarelli / Natenberg** | Greeks & attribution |
| **Lean Data Mandate** | Persist only what cannot be recreated |

### Audit Mechanisms
- Ingest whitelist (hard-fail on unknown columns)
- Snapshot schema hash (detects phase creep)
- Immutable DuckDB append-only ledger
- Dashboard is strictly read-only

---

## 🚀 Usage

### Run Full Scan Pipeline
```bash
python cli/run_step0_to_step3.py
```

### Launch Dashboard
```bash
streamlit run streamlit_app/dashboard.py
```

### Re-authenticate Schwab
```bash
python tools/reauth_schwab.py
```

---

## 💡 Key Differentiators

1. **Audit-Grade Architecture**: Strict separation of observation, measurement, decision
2. **RAG-Validated**: Backed by McMillan, Hull, Passarelli, Natenberg canon
3. **Entry Freeze Layer**: Immutable historical truth
4. **Multi-Agent System**: CrewAI agents for specialized analysis
5. **12-Step Scan Pipeline**: Comprehensive opportunity discovery
6. **2616 Test Files**: Rigorous test coverage
7. **1200+ Output CSVs**: Extensive audit trails

---

## ⚠️ Limitations & Constraints

- **Existing Positions Only**: Does not optimize entries
- **No Market Prediction**: Purely observational
- **Schwab Dependency**: Requires Schwab API credentials
- **Manual Reauth**: 7-day token refresh requirement
- **Read-Only Dashboard**: No modification capability

---

## 📈 Extension Opportunities

1. **Cycle 2 Implementation**: Drift measurement
2. **Cycle 3 Implementation**: Automated recommendations
3. **Multi-Broker Support**: IBKR, Fidelity integration
4. **ML-Enhanced PCS**: Machine learning confidence scoring
5. **Real-Time Monitoring**: WebSocket position tracking
6. **Options Chain Scanner**: Entry discovery (separate system)

---

## 📚 Knowledge Base

### RAG Chunks
- 10 text chunks for retrieval
- PDF knowledge: McMillan, Hull, Passarelli, Natenberg

### Documentation
- 188 documentation files in `docs/misc/`
- Architecture Roadmap locked at 2026-01-14

---

## ⚖️ Disclaimer

This system is designed for managing **existing** option positions only. It does not provide entry recommendations or market predictions. Always consult a licensed financial advisor before making trading decisions.
