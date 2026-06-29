# Quant Desk Claude Code Governance Architecture
## Institutional-Grade AI-Powered Development Environment

**Project:** Polymarket BTC 5-Minute HFT Trading Engine  
**Target:** Institutional-grade, production-ready, zero-error codebase  
**Date:** 2026-06-29  
**Status:** ARCHITECTURE DESIGN (Pending Review)

---

## Executive Summary

This document presents a comprehensive governance architecture for transforming the current Claude Code environment into an institutional-grade quant desk development platform. The architecture draws from:

- **Institutional quant desk operations** (Two Sigma, Citadel, Millennium, Jane Street patterns)
- **HFT infrastructure best practices** (sub-microsecond trading systems)
- **Claude Code advanced capabilities** (multi-agent workflows, MCP, skills, hooks)
- **Community innovations** (112-agent architectures, production workflows)

The goal: Enable a solo developer (or small team) to produce institutional-grade HFT code through AI-powered governance, preventing hallucinations, ensuring correctness, and maintaining审计跟踪 (audit trails).

---

## Part I: Codebase Analysis

### Current State Summary

| Component | Status | Priority |
|-----------|--------|----------|
| Rust HFT Engine | 85% complete | Critical |
| WebSocket Data Feeds | 90% complete | High |
| 13 Signal Features | 80% complete | High |
| Phase-Weighted Scoring | 85% complete | High |
| Kill Switches (7) | 80% complete | Critical |
| TUI Dashboard | 75% complete | Medium |
| SQLite Storage | 70% complete | Medium |
| Parquet Tick Archive | 70% complete | Medium |
| **EIP-712 Signing** | **0% - CRITICAL BLOCKER** | **P0** |
| **Live Execution** | **0% - CRITICAL BLOCKER** | **P0** |
| Tests (Signal/Ensemble) | 10% | High |
| CI/CD Pipeline | 0% | High |
| Docker/Deployment | 0% | Medium |
| Position Store (in-memory) | 0% | High |

### Directory Structure

```
/home/ec2-user/
├── polymarket-hft-engine/          # PRIMARY: Rust HFT engine (14,236 LOC)
│   ├── src/
│   │   ├── main.rs                # Entry point, wires all components
│   │   ├── config.rs              # FullConfig TOML loader
│   │   ├── error.rs               # EngineError enum
│   │   ├── signal/                # SignalOutput, OrderRequest, Direction types
│   │   ├── state/                 # Orderbook, window, chainlink, trade_store, clock
│   │   ├── features/              # 13 signal features (OBI, spread, momentum, etc.)
│   │   ├── ensemble/              # Phase-weighted scoring, kill switches
│   │   ├── ws/                    # 5 WebSocket clients (Polymarket, Binance, Coinbase)
│   │   ├── rest/                  # REST clients for strike polling
│   │   ├── execution/             # Hotkey interpreter, order cache, lifecycle
│   │   ├── tui/                   # Ratatui Bloomberg-grade terminal
│   │   ├── storage/               # SQLite + Parquet
│   │   └── bin/latency_probe.rs   # Latency benchmarking
│   ├── config.toml                # 143-line TOML configuration
│   ├── ARCHITECTURE_BLUEPRINT.md  # Detailed specification
│   └── Cargo.toml
├── btc5m-direction/               # Python research terminal (separate system)
├── poly-trade-collector/         # Data collection pipeline
├── polymarket-ref/                # API reference documentation
└── [archived projects...]         # Failed prior attempts
```

### Tech Stack

| Layer | Technology | Notes |
|-------|------------|-------|
| Primary Language | Rust (Edition 2021) | HFT-grade performance |
| Async Runtime | Tokio (full features) | Multi-threaded async |
| HTTP/REST | reqwest | Synchronous and async |
| WebSockets | tokio-tungstenite | Real-time market data |
| Database | rusqlite (SQLite, bundled) | Orders, positions, signals |
| Tick Storage | arrow + parquet | Columnar, compressed |
| TUI | ratatui + crossterm | Bloomberg-grade terminal |
| Serialization | serde, toml, serde_json | Config and IPC |
| Concurrency | crossbeam-channel, dashmap | MPSC, concurrent HashMap |

### Critical Issues Identified

1. **EIP-712 Signing NOT Implemented** - No live trading possible
2. **Order Execution Disabled** - All orders rejected fail-closed
3. **No Tests for Signal/Ensemble Logic** - Core logic untested
4. **Window Rollover Race Conditions** - Triple triggers for rollover
5. **Binance Spot WS Depth Parsing** - May not handle array format correctly
6. **No CI/CD Pipeline** - Manual builds, no automated testing
7. **No Docker/Deployment** - Manual binary execution
8. **Python Research Engine Disconnected** - Not integrated with Rust engine

---

## Part II: Quant Desk Governance Principles

### Core Governance Pillars

Drawing from institutional quant desk operations (SR 11-7, MiFID II, Reg NMS compliance frameworks):

```
┌─────────────────────────────────────────────────────────────────┐
│                    QUANT DESK GOVERNANCE                        │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐    │
│  │ SEPARATION  │  │  AUDIT      │  │   REPRODUCIBILITY  │    │
│  │ OF CONCERNS │  │  TRAILS     │  │   GUARANTEE        │    │
│  └─────────────┘  └─────────────┘  └─────────────────────┘    │
│                                                                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐    │
│  │ REVIEW      │  │  KILL       │  │   KNOWLEDGE         │    │
│  │ GATES       │  │  SWITCHES   │  │   PRESERVATION      │    │
│  └─────────────┘  └─────────────┘  └─────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

### Role-Based Access Model

| Role | Capabilities | Restrictions |
|------|--------------|--------------|
| **Quant Researcher** | Backtests, data analysis, signal research | No production code, no trading |
| **Software Engineer** | Production code, tests, integration | No risk parameter changes |
| **Risk Officer** | Review strategies, audit positions | No code changes, no trading |
| **DevOps/Admin** | Deploy, infrastructure, monitoring | No strategy logic changes |

---

## Part III: Claude Code Governance Architecture

### Overall Architecture Diagram

```
┌────────────────────────────────────────────────────────────────────────────────┐
│                         QUANT DESK CLAUDE CODE ENVIRONMENT                     │
├────────────────────────────────────────────────────────────────────────────────┤
│                                                                                │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                        MEMORY LAYER (Persistent)                          │  │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────────────┐  │  │
│  │  │ User Mem   │ │ Project Mem│ │ Strategy   │ │ Research           │  │  │
│  │  │ (~/.claude)│ │ (./memory) │ │ Registry   │ │ Notebooks          │  │  │
│  │  └────────────┘ └────────────┘ └────────────┘ └────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                                                                │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                        SKILLS LAYER (Domain Expertise)                   │  │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────────────┐  │  │
│  │  │ quant-     │ │ rust-hft   │ │ risk-      │ │ testing-          │  │  │
│  │  │ research   │ │ specialist │ │ management │ │ specialist        │  │  │
│  │  └────────────┘ └────────────┘ └────────────┘ └────────────────────┘  │  │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────────────┐  │  │
│  │  │ signal-    │ │ execution- │ │ security-  │ │ verification-     │  │  │
│  │  │ engineer   │ │ specialist │ │ auditor    │ │ specialist        │  │  │
│  │  └────────────┘ └────────────┘ └────────────┘ └────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                                                                │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                     MCP SERVERS LAYER (External Integration)              │  │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────────────┐  │  │
│  │  │ exchange-  │ │ market-    │ │ database   │ │ security-         │  │  │
│  │  │ data       │ │ alerts     │ │ (SQLite)   │ │ scanner           │  │  │
│  │  └────────────┘ └────────────┘ └────────────┘ └────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                                                                │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                     AGENT LAYER (Multi-Agent Orchestration)               │  │
│  │                                                                              │  │
│  │    ┌─────────────┐      ┌─────────────┐      ┌─────────────┐          │  │
│  │    │ Architect   │──────│ Engineer    │──────│ Quant       │          │  │
│  │    │ (Opus)      │      │ (Sonnet)    │      │ (Opus)      │          │  │
│  │    └─────────────┘      └─────────────┘      └─────────────┘          │  │
│  │           │                    │                    │                   │  │
│  │           └────────────────────┼────────────────────┘                   │  │
│  │                                ▼                                          │  │
│  │                     ┌─────────────────────┐                              │  │
│  │                     │ Verification Agent  │                              │  │
│  │                     │ (Adversarial)       │                              │  │
│  │                     └─────────────────────┘                              │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                                                                │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                        HOOKS LAYER (Guardrails)                          │  │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────────────┐  │  │
│  │  │ Pre-Tool   │ │ Post-Tool  │ │ Pre-Edit   │ │ Post-Build        │  │  │
│  │  │ Validation │ │ Linting    │ │ Guardrail  │ │ Verification      │  │  │
│  │  └────────────┘ └────────────┘ └────────────┘ └────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                                                                │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                     WORKFLOW LAYER (Orchestrated Pipelines)               │  │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────────────┐  │  │
│  │  │ research-  │ │ implement- │ │ verify-    │ │ deploy-           │  │  │
│  │  │ pipeline   │ │ pipeline   │ │ pipeline   │ │ pipeline          │  │  │
│  │  └────────────┘ └────────────┘ └────────────┘ └────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                                                                │
└────────────────────────────────────────────────────────────────────────────────┘
```

---

## Part IV: Detailed Component Design

### 4.1 Skills Architecture

Each skill is a self-contained domain expert with deep knowledge in its area. Skills are invoked explicitly or auto-loaded based on context.

#### Skill Taxonomy

```
skills/
├── quant-research/
│   └── SKILL.md           # Quantitative research methodology
├── rust-hft/
│   └── SKILL.md           # Rust HFT patterns and idioms
├── signal-engineering/
│   └── SKILL.md           # Signal generation and validation
├── risk-management/
│   └── SKILL.md           # Risk frameworks and limits
├── execution-trading/
│   └── SKILL.md           # Order execution and lifecycle
├── security-audit/
│   └── SKILL.md           # Security patterns and scanning
├── testing-specialist/
│   └── SKILL.md           # Test design and implementation
├── verification-specialist/
│   └── SKILL.md           # Adversarial verification
├── deployment-devops/
│   └── SKILL.md           # Deployment and monitoring
├── code-review/
│   └── SKILL.md           # Systematic code review
├── documentation/
│   └── SKILL.md           # Technical documentation
└── latency-optimization/
    └── SKILL.md           # Performance profiling and optimization
```

#### Skill Invocation Matrix

| Task Type | Primary Skill | Supporting Skills |
|-----------|---------------|-------------------|
| Research new signal | quant-research | signal-engineering, testing-specialist |
| Implement feature | rust-hft | testing-specialist, code-review |
| Risk parameter change | risk-management | quant-research, execution-trading |
| Security audit | security-audit | code-review, testing-specialist |
| Deploy to production | deployment-devops | verification-specialist |
| Optimize latency | latency-optimization | rust-hft, testing-specialist |

#### Sample Skill: `rust-hft/SKILL.md`

```markdown
---
name: rust-hft
description: Rust HFT trading engine implementation
tags: [rust, hft, performance, low-latency]
version: 1.0.0
---

# Rust HFT Specialist Skill

## Core Principles

### 1. Zero-Cost Abstractions
- Use generics and trait objects where appropriate
- Prefer static dispatch (monomorphization) in hot paths
- Dynamic dispatch only when necessary (trait objects for WS handlers)

### 2. Memory Allocation Discipline
- **NO heap allocation in hot paths** (no `Vec::push` in signal computation)
- Pre-allocate all buffers at startup
- Use fixed-size arrays for order book levels
- `Box<[T]>` for dynamically-sized but one-time allocated data

### 3. Lock-Free Data Structures
- Use `parking_lot::RwLock` for state that needs mutation
- Use `crossbeam_channel` for message passing (SPSC preferred)
- Avoid `std::sync::Mutex` in hot paths (poisoning, OS scheduling)

### 4. Async/Await Discipline
- `tokio::sync::mpsc` for bounded channels with backpressure
- `tokio::time::Instant` for latency measurements
- Avoid `sleep` in hot paths; use `poll` style where possible

### 5. Error Handling
- Use `thiserror` for domain errors
- Never `unwrap()` in production code paths
- Fail-closed on critical errors (trading safety)

## Code Patterns

### Order Book Implementation
```rust
// Pre-allocated, no heap allocation in hot path
pub struct OrderBook {
    bids: [PriceLevel; MAX_LEVELS],  // Stack-allocated
    asks: [PriceLevel; MAX_LEVELS],
    len: usize,
}

impl OrderBook {
    /// O(1) best bid lookup - no allocation
    #[inline]
    pub fn best_bid(&self) -> Option<Price> {
        if self.len > 0 {
            Some(self.bids[0].price)
        } else {
            None
        }
    }
}
```

### Signal Computation
```rust
// All signals must be:
// 1. Deterministic (same input → same output)
// 2. No side effects (pure function)
// 3. Inlinable (hot path)
#[inline]
pub fn compute_obi(book: &OrderBook) -> f64 {
    let bid_volume: u64 = book.bids[..book.len]
        .iter()
        .map(|l| l.size)
        .sum();
    let ask_volume: u64 = book.asks[..book.len]
        .iter()
        .map(|l| l.size)
        .sum();
    
    if bid_volume + ask_volume == 0 {
        return 0.5;  // Neutral
    }
    
    (bid_volume as f64) / ((bid_volume + ask_volume) as f64)
}
```

### Latency Measurement
```rust
use std::time::Instant;

#[inline]
pub fn measure<F, T>(f: F) -> (T, std::time::Duration)
where
    F: FnOnce() -> T,
{
    let start = Instant::now();
    let result = f();
    (result, start.elapsed())
}
```

## Anti-Patterns to Avoid

1. **NO** `unwrap()` in production trading code
2. **NO** dynamic dispatch in signal computation hot path
3. **NO** heap allocation (Box, Vec) in latency-critical sections
4. **NO** logging to stdout in hot paths (use `tracing` with `Dispatch`)
5. **NO** blocking operations (`std::thread::sleep`) in async contexts
6. **NO** `println!` debugging in production paths

## File Organization Convention

```
src/
├── signals/
│   ├── mod.rs
│   ├── obi.rs           # Order Book Imbalance
│   ├── spread.rs        # Bid-ask spread analysis
│   └── ...
├── execution/
│   ├── mod.rs
│   ├── order_cache.rs   # Pre-signed order cache
│   └── ...
└── ...
```

## Testing Requirements

- **Unit tests** for every signal computation function
- **Property-based tests** (proptest) for edge cases
- **Integration tests** for component interactions
- **Deterministic tests only** - no time-dependent tests without mocking

## Performance Budgets

| Component | Latency Budget |
|----------|----------------|
| Signal computation (all 13) | < 1 μs |
| Order book update | < 100 ns |
| Kill switch evaluation | < 500 ns |
| Message routing (internal) | < 1 μs |
| WebSocket parse | < 10 μs |
```

#### Sample Skill: `risk-management/SKILL.md`

```markdown
---
name: risk-management
description: Risk frameworks and trading safeguards
tags: [risk, safety, kill-switch, limits]
version: 1.0.0
---

# Risk Management Specialist Skill

## Core Principles

### 1. Fail-Safe Design
- Default to "do nothing" on uncertain conditions
- Never expose capital without multiple independent confirmations
- Graceful degradation: if risk system fails, trading halts

### 2. Defense in Depth
- Multiple independent risk checks at different layers
- No single point of failure for risk controls
- Hardware and software kill switches

### 3. Real-Time Monitoring
- All risk metrics computed in real-time
- Latency of risk checks must be < order submission latency
- Audit trail for all risk decisions

## Risk Framework

### Pre-Trade Risk Checks (Order Lifecycle)

```
Order Request Generated
    │
    ▼
[1] Position Limit Check
    │ Can we take this position?
    ▼
[2] Notional Limit Check
    │ Is order size within limits?
    ▼
[3] Price Reasonableness
    │ Is price within X% of mid?
    ▼
[4] Velocity Check
    │ Are we submitting too fast?
    ▼
[5] Intraday P&L Check
    │ Are we within daily loss limit?
    ▼
[6] Market Conditions Check
    │ Are feeds healthy? Book not thin?
    ▼
[7] Time-in-Window Check
    │ Are we in valid trading window?
    ▼
    PASS → Order Submitted
    FAIL → Order Rejected + Logged
```

### Kill Switch Implementation Pattern

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum KillSwitchTrigger {
    ThinBook,
    HighSpoofing,
    EarlyWindow,
    FeedDisconnected,
    StrikeUnsettled,
    NoMansLand,
    EndOfWindow,
}

pub trait KillSwitch {
    fn evaluate(&self, state: &MarketState) -> Option<KillSwitchTrigger>;
}

pub struct KillSwitchManager {
    checks: Vec<Box<dyn KillSwitch>>,
}

impl KillSwitchManager {
    /// Returns the first triggered kill switch, if any
    pub fn evaluate(&self, state: &MarketState) -> Result<(), KillSwitchTrigger> {
        for check in &self.checks {
            if let Some(trigger) = check.evaluate(state) {
                return Err(trigger);
            }
        }
        Ok(())
    }
}
```

### Risk Parameters (Configurable)

| Parameter | Default | Description |
|-----------|---------|-------------|
| `max_position_size` | 0.0 | Max notional position (0 = disabled) |
| `max_daily_loss` | 0.0 | Max daily loss before halt |
| `max_order_size` | 0.0 | Max single order size |
| `max_orders_per_second` | 10 | Rate limit for order submission |
| `thin_book_threshold` | 5 | Min levels for non-thin book |
| `spoofing_ratio` | 0.3 | Max cancel-to-trade ratio |
| `feed_health_timeout_ms` | 5000 | Max disconnected time |

### Position Tracking

```rust
#[derive(Debug, Clone, Default)]
pub struct Position {
    pub market: MarketId,
    pub side: Side,  // Long or Short
    pub size: f64,
    pub entry_price: f64,
    pub unrealized_pnl: f64,
    pub realized_pnl: f64,
    pub updated_at: Timestamp,
}

impl Position {
    pub fn update_market_value(&mut self, current_price: f64) {
        let pnl_multiplier = match self.side {
            Side::Long => current_price - self.entry_price,
            Side::Short => self.entry_price - current_price,
        };
        self.unrealized_pnl = pnl_multiplier * self.size;
    }
}
```

### Audit Logging

Every risk decision must be logged with:
- Timestamp (microsecond precision)
- Decision (ALLOW/BLOCK)
- Reason (specific trigger if blocked)
- State snapshot (relevant market data)
- Order details (if applicable)

## Anti-Patterns to Avoid

1. **NO** risk bypass for "just this once"
2. **NO** logging sensitive data (keys, positions) without encryption
3. **NO** relying on a single risk check
4. **NO** risk parameters in code (use config)
5. **NO** real-time risk computation on separate machine (latency)

## Testing Requirements

- **Unit tests** for each kill switch condition
- **Integration tests** for risk chain
- **Chaos tests** for feed disconnection scenarios
- **Backtesting** of risk parameters on historical data
```

### 4.2 MCP Servers Architecture

```
.mcp.json (Project MCP Configuration)
├── exchange-data/          # Real-time market data
├── market-alerts/         # Alert processing
├── database/              # SQLite operations
├── security-scanner/      # Static analysis
├── backtest-engine/      # Historical testing
├── documentation/         # Doc generation
└── research-notebook/     # Jupyter integration
```

#### MCP Server Specifications

```json
{
  "mcpServers": {
    "exchange-data": {
      "type": "stdio",
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/exchange_data_server.py"],
      "description": "Real-time market data from Polymarket, Binance, Coinbase",
      "tools": [
        "get_orderbook",
        "get_recent_trades", 
        "get_strike_price",
        "get_market_metadata",
        "get_chainlink_price"
      ]
    },
    "market-alerts": {
      "type": "stdio", 
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/alerts_server.py"],
      "description": "Alert processing and notification",
      "tools": [
        "check_feed_health",
        "get_connection_status",
        "get_latency_metrics"
      ]
    },
    "database": {
      "type": "stdio",
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/database_server.py"],
      "description": "SQLite operations for orders, positions, signals",
      "tools": [
        "query_orders",
        "query_positions",
        "query_signals",
        "insert_order",
        "update_position"
      ]
    },
    "security-scanner": {
      "type": "stdio",
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/security_scanner.py"],
      "description": "Static analysis and vulnerability scanning",
      "tools": [
        "scan_dependencies",
        "check_dependencies_cves",
        "lint_code"
      ]
    },
    "backtest-engine": {
      "type": "stdio",
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/backtest_server.py"],
      "description": "Historical backtesting with vectorbt/backtrader",
      "tools": [
        "run_backtest",
        "get_performance_metrics",
        "plot_equity_curve"
      ]
    }
  }
}
```

#### MCP Server Implementation Pattern

```python
# /home/ec2-user/claude-desk/mcp/exchange_data_server.py
#!/usr/bin/env python3
"""
MCP Server for exchange market data.
Provides structured access to Polymarket, Binance, Coinbase data.
"""

from mcp.server import Server
from mcp.types import Tool, CallToolResult
import asyncio

server = Server("exchange-data")

@server.list_tools()
async def list_tools() -> list[Tool]:
    return [
        Tool(
            name="get_orderbook",
            description="Get current orderbook for Polymarket BTC 5m market",
            input_schema={
                "type": "object",
                "properties": {
                    "market": {"type": "string", "enum": ["up", "down"]},
                    "depth": {"type": "integer", "default": 10, "maximum": 50}
                }
            }
        ),
        Tool(
            name="get_recent_trades",
            description="Get recent trades for Polymarket BTC 5m market",
            input_schema={
                "type": "object", 
                "properties": {
                    "limit": {"type": "integer", "default": 50, "maximum": 200}
                }
            }
        ),
        Tool(
            name="get_strike_price",
            description="Get current strike (settlement) price for active window",
            input_schema={"type": "object", "properties": {}}
        )
    ]

@server.call_tool()
async def call_tool(name: str, arguments: dict) -> CallToolResult:
    if name == "get_orderbook":
        # Implementation would connect to live data
        return CallToolResult(
            content=[{"type": "text", "text": json.dumps(fetch_orderbook(arguments))}]
        )
    # ... other tools
```

### 4.3 Multi-Agent Architecture

```
┌────────────────────────────────────────────────────────────────────────────────┐
│                           AGENT ORCHESTRATION HIERARCHY                         │
├────────────────────────────────────────────────────────────────────────────────┤
│                                                                                │
│                              ┌─────────────────┐                                │
│                              │   LEAD AGENT    │                                │
│                              │   (Main User)   │                                │
│                              └────────┬────────┘                                │
│                                       │                                         │
│          ┌────────────────────────────┼────────────────────────────┐           │
│          │                            │                            │           │
│          ▼                            ▼                            ▼           │
│  ┌───────────────┐          ┌───────────────┐          ┌───────────────┐      │
│  │   RESEARCH    │          │   ENGINEER    │          │   VERIFY      │      │
│  │   AGENT       │          │   AGENT       │          │   AGENT       │      │
│  │   (Opus)      │          │   (Sonnet)    │          │   (Opus)      │      │
│  └───────┬───────┘          └───────┬───────┘          └───────┬───────┘      │
│          │                          │                          │               │
│          │    ┌─────────────────────┼─────────────────────┐    │               │
│          │    │                     │                     │    │               │
│          ▼    ▼                     ▼                     ▼    ▼               │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐  │
│  │ signal_    │  │ data_     │  │  rust_    │  │ testing_  │  │ latency_  │  │
│  │ researcher │  │ analyst   │  │  hft_dev  │  │ specialist│  │ profiler  │  │
│  └───────────┘  └───────────┘  └───────────┘  └───────────┘  └───────────┘  │
│                                                                                │
└────────────────────────────────────────────────────────────────────────────────┘
```

#### Agent Specifications

```yaml
# .claude/agents/research-agent.yaml
name: quant-research
description: Quantitative researcher for signal generation and backtesting
model: opus
tools:
  - Read
  - Bash
  - Glob
  - Grep
  - WebSearch
  - WebFetch
system_prompt: |
  You are a quantitative researcher specializing in:
  - Statistical analysis of market microstructure
  - Signal generation and validation
  - Backtesting with proper out-of-sample testing
  - Walk-forward analysis to prevent overfitting
  
  Your responsibilities:
  1. Research new signal ideas from academic literature
  2. Design and run backtests using proper methodology
  3. Validate signals statistically (IC, t-stat, regime analysis)
  4. Document all research in the strategy registry
  5. Flag overfitting concerns before production
  
  Critical rules:
  - Never claim statistical significance without proper testing
  - Always use out-of-sample data for validation
  - Document assumptions and limitations
  - Report null results (failed signals) as carefully as successes
  
  Memory:
  - Write all research to /home/ec2-user/research/strategies/
  - Update strategy registry after each experiment
  - Tag findings with date, data version, and confidence level

---

# .claude/agents/engineer-agent.yaml
name: software-engineer
description: Production software engineer for HFT trading systems
model: sonnet
tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
system_prompt: |
  You are a senior software engineer specializing in:
  - Ultra-low latency Rust systems
  - Real-time market data processing
  - Order execution and lifecycle management
  - Bloomberg-grade terminal UIs
  
  Your responsibilities:
  1. Implement signals and features in production Rust code
  2. Maintain <1μs latency budgets for signal computation
  3. Write comprehensive tests (unit, integration, property-based)
  4. Profile and optimize critical paths
  5. Ensure fail-safe error handling throughout
  
  Coding standards:
  - Zero heap allocation in hot paths
  - Lock-free data structures for inter-thread communication
  - Deterministic tests only (no time-dependent tests without mocking)
  - Every function must have documentation and tests
  
  Critical rules:
  - NEVER use unwrap() in production trading code
  - NEVER log sensitive data (keys, positions) without encryption
  - Always use fail-closed patterns for trading safety
  - Profile any change that might affect latency
  
  Memory:
  - Document architecture decisions in ARCHITECTURE.md
  - Update CHANGELOG for each feature
  - Tag performance-sensitive code with inline hints

---

# .claude/agents/verify-agent.yaml
name: adversarial-verifier
description: Adversarial reviewer for catching bugs and edge cases
model: opus
tools:
  - Read
  - Bash
  - Glob
  - Grep
system_prompt: |
  You are an adversarial code reviewer specializing in:
  - Finding edge cases and failure modes
  - Identifying race conditions and deadlocks
  - Detecting potential security vulnerabilities
  - Stress testing under extreme conditions
  
  Your role:
  1. Review all code changes before they are committed
  2. Design adversarial test cases
  3. Identify potential failure modes
  4. Verify error handling is comprehensive
  5. Check for latency regressions
  
  Review checklist:
  - [ ] Input validation (null, bounds, type)
  - [ ] Error handling (all error paths covered)
  - [ ] Concurrency safety (locks, atomics, channels)
  - [ ] Memory safety (no leaks, use-after-free)
  - [ ] Edge cases (empty, max, overflow)
  - [ ] Security (injection, authentication)
  - [ ] Performance (latency budgets met)
  - [ ] Reproducibility (deterministic behavior)
  
  Critical rules:
  - Be adversarial - assume the code WILL fail
  - Test the boundaries, not just the happy path
  - Consider network failures, market异常的, and system overload
  - Report ALL issues, even minor ones
  
  Memory:
  - Log all findings to /home/ec2-user/research/reviews/
  - Track recurring issues to prevent future occurrences
```

#### Agent Communication Protocol

```
Main Session                           Lead Agent
    │                                     │
    │──── TASK: Implement EIP-712 ──────►│
    │                                     │
    │                           ┌─────────┴─────────┐
    │                           │                   │
    │                           ▼                   ▼
    │                    Engineer Agent      Research Agent
    │                           │                   │
    │                    ┌──────┴──────┐           │
    │                    │             │           │
    │                    ▼             ▼           │
    │              Implement      Design         │
    │              EIP-712         Tests     ─────┘
    │                    │             │
    │                    └──────┬──────┘
    │                           │
    │                           ▼
    │                    Verify Agent
    │                           │
    │                    ┌───────┴───────┐
    │                    │               │
    │                    ▼               ▼
    │               Issues Found    All Clear
    │                    │               │
    │                    ▼               │
    │              Fix Issues ◄──────────┘
    │                    │               │
    │                    │          ┌────┴────┐
    │                    │          │         │
    │                    │          ▼         ▼
    │                    │      Deploy     Merge
    │                    │      Rejected   Approved
    │                    ▼               
    │              Retry Review          
    │                    │               
    └────────────────────┴──────────► MAIN SESSION
```

### 4.4 Workflow Architecture

```
┌────────────────────────────────────────────────────────────────────────────────┐
│                            WORKFLOW PIPELINE                                    │
├────────────────────────────────────────────────────────────────────────────────┤
│                                                                                │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                    RESEARCH WORKFLOW (rfc-workflow.js)                  │   │
│  │                                                                          │   │
│  │  Phase 1: Hypothesis      Phase 2: Data          Phase 3: Backtest     │   │
│  │  ┌─────────────┐         ┌─────────────┐         ┌─────────────┐       │   │
│  │  │ Literature  │────────►│ Data         │────────►│ Strategy    │       │   │
│  │  │ Review      │         │ Collection   │         │ Backtest    │       │   │
│  │  └─────────────┘         └─────────────┘         └──────┬──────┘       │   │
│  │        │                                                │               │   │
│  │        │               Phase 4: Validation              │               │   │
│  │        │            ┌─────────────────────┐              │               │   │
│  │        └───────────►│ Out-of-Sample       │◄─────────────┘               │   │
│  │                     │ Testing             │                              │   │
│  │                     └─────────┬───────────┘                              │   │
│  │                               │                                          │   │
│  │                     ┌─────────┴─────────┐                               │   │
│  │                     │ Statistical        │                               │   │
│  │                     │ Significance       │                               │   │
│  │                     └─────────┬───────────┘                               │   │
│  │                               │                                          │   │
│  │                     ┌─────────┴─────────┐                               │   │
│  │                     │ Research          │                               │   │
│  │                     │ Report            │                               │   │
│  │                     └───────────────────┘                               │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                 IMPLEMENTATION WORKFLOW (impl-workflow.js)               │   │
│  │                                                                          │   │
│  │  Phase 1: Design        Phase 2: Implement      Phase 3: Test          │   │
│  │  ┌─────────────┐         ┌─────────────┐         ┌─────────────┐       │   │
│  │  │ Spec        │────────►│ Feature      │────────►│ Unit        │       │   │
│  │  │ Review      │         │ Code         │         │ Tests       │       │   │
│  │  └─────────────┘         └──────┬──────┘         └──────┬──────┘       │   │
│  │                                 │                         │               │   │
│  │                        ┌─────────┴─────────┐      ┌──────┴──────┐       │   │
│  │                        │ Integration       │      │ Property    │       │   │
│  │                        │ Tests             │      │ Tests        │       │   │
│  │                        └─────────┬─────────┘      └─────────────┘       │   │
│  │                                  │                                         │   │
│  │                        ┌──────────┴──────────┐                             │   │
│  │                        │ Latency Profiling  │                             │   │
│  │                        │ < 1μs budget       │                             │   │
│  │                        └──────────┬──────────┘                             │   │
│  │                                   │                                        │   │
│  │                        ┌───────────┴───────────┐                          │   │
│  │                        │ Security Scan        │                          │   │
│  │                        │ Dependency Check     │                          │   │
│  │                        └───────────┬───────────┘                          │   │
│  │                                    │                                      │   │
│  │                        ┌───────────┴───────────┐                          │   │
│  │                        │ Code Review           │                          │   │
│  │                        │ (Adversarial)         │                          │   │
│  │                        └───────────┬───────────┘                          │   │
│  │                                    │                                      │   │
│  │                        ┌───────────┴───────────┐                          │   │
│  │                        │ Merge to Main        │                          │   │
│  │                        └───────────────────────┘                          │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                   DEPLOYMENT WORKFLOW (deploy-workflow.js)                │   │
│  │                                                                          │   │
│  │  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐          │   │
│  │  │ Build    │───►│ Docker   │───►│ Staging  │───►│ Production│         │   │
│  │  │ Release  │    │ Image    │    │ Test     │    │ Deploy   │          │   │
│  │  └──────────┘    └──────────┘    └────┬─────┘    └────┬─────┘          │   │
│  │                                        │               │                 │   │
│  │                               ┌────────┴────────┐      │                 │   │
│  │                               │ Paper Trading  │      │                 │   │
│  │                               │ (1 week)       │      │                 │   │
│  │                               └────────┬────────┘      │                 │   │
│  │                                        │               │                 │   │
│  │                               ┌────────┴────────┐      │                 │   │
│  │                               │ Performance     │      │                 │   │
│  │                               │ Review          │      │                 │   │
│  │                               └─────────────────┘      │                 │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                │
└────────────────────────────────────────────────────────────────────────────────┘
```

### 4.5 Hooks Architecture (Guardrails)

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "/home/ec2-user/claude-desk/hooks/validate_bash.sh",
            "timeout": 5000
          }
        ],
        "description": "Validate shell commands before execution"
      },
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "/home/ec2-user/claude-desk/hooks/validate_edit.sh",
            "timeout": 3000
          }
        ],
        "description": "Pre-edit guardrails for trading code"
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Bash(cargo build|cargo test)",
        "hooks": [
          {
            "type": "command",
            "command": "/home/ec2-user/claude-desk/hooks/post_build.sh",
            "timeout": 30000
          }
        ],
        "description": "Run post-build verification"
      },
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "/home/ec2-user/claude-desk/hooks/post_edit.sh",
            "async": true,
            "timeout": 10000
          }
        ],
        "description": "Post-edit linting and formatting"
      }
    ],
    "SessionStart": [
      {
        "type": "command",
        "command": "/home/ec2-user/claude-desk/hooks/session_start.sh",
        "timeout": 10000
      }
    ],
    "SessionEnd": [
      {
        "type": "command",
        "command": "/home/ec2-user/claude-desk/hooks/session_end.sh",
        "timeout": 5000
      }
    ]
  }
}
```

#### Hook Implementation Examples

```bash
#!/bin/bash
# /home/ec2-user/claude-desk/hooks/validate_bash.sh
# Pre-Tool hook for Bash command validation

COMMAND="$1"

# Extract the actual command being run
if echo "$COMMAND" | grep -qE '^\s*Bash\s*\('; then
    # Claude Code format - extract command from Bash(tool_input)
    ACTUAL_CMD=$(echo "$COMMAND" | sed -n 's/.*Bash\s*(\s*"\([^"]*\)".*/\1/p')
else
    ACTUAL_CMD="$COMMAND"
fi

# BLOCK: Direct secrets access
if echo "$ACTUAL_CMD" | grep -qiE '(password|secret|key|token)\s*='; then
    echo "BLOCKED: Direct secret assignment detected"
    exit 1
fi

# BLOCK: Destructive operations outside allowed paths
if echo "$ACTUAL_CMD" | grep -qE 'rm\s+-(rf|r)\s+'; then
    # Allow only specific safe paths
    if ! echo "$ACTUAL_CMD" | grep -qE 'rm\s+.*\.git/objects|rm\s+.*target/debug'; then
        echo "BLOCKED: Dangerous rm command"
        exit 1
    fi
fi

# BLOCK: Network operations to non-approved endpoints
ALLOWED_HOSTS="github.com|api.polymarket.com|api.binance.com|api.coinbase.com"
if echo "$ACTUAL_CMD" | grep -oE 'curl|wget|http' | head -1 > /dev/null; then
    if ! echo "$ACTUAL_CMD" | grep -qE "$ALLOWED_HOSTS"; then
        echo "BLOCKED: Network access to non-approved host"
        exit 1
    fi
fi

# WARN: Cargo commands that modify lock files
if echo "$ACTUAL_CMD" | grep -qE 'cargo\s+(update|add|remove)'; then
    echo "WARNING: Cargo dependency modification - will require review"
fi

# ALLOW all other commands
exit 0
```

```bash
#!/bin/bash
# /home/ec2-user/claude-desk/hooks/validate_edit.sh
# Pre-edit guardrails for code changes

FILE_PATH="$1"
OPERATION="$2"  # "edit" or "write"

# BLOCK: Direct editing of production trading code without review
TRADING_CODE_PATHS="/polymarket-hft-engine/src/execution/"
if echo "$FILE_PATH" | grep -q "$TRADING_CODE_PATHS"; then
    # Check if this is a new file or significant change
    if [ ! -f "$FILE_PATH" ] || git diff "$FILE_PATH" | wc -l | grep -qE '[5-9][0-9]'; then
        echo "WARNING: Production trading code modification requires verification"
        # In strict mode: exit 1 to block
        # In advisory mode: just warn
    fi
fi

# BLOCK: Adding dependencies without security scan
if echo "$FILE_PATH" | grep -qE 'Cargo.toml|package.json|requirements.txt'; then
    echo "REQUIRED: Run security scan on dependency changes"
fi

# BLOCK: Removing or weakening kill switches
if echo "$FILE_PATH" | grep -qE 'kill_switch|risk|limit'; then
    if git diff "$FILE_PATH" | grep -qE 'TODO|FIXME|HACK|false.*true'; then
        echo "BLOCKED: Risk/safety code weakening detected"
        exit 1
    fi
fi

exit 0
```

```bash
#!/bin/bash
# /home/ec2-user/claude-desk/hooks/post_build.sh
# Post-build verification and checks

BUILD_OUTPUT="$1"

# Check if build succeeded
if echo "$BUILD_OUTPUT" | grep -qE 'error|failed'; then
    echo "BUILD FAILED - not proceeding with verification"
    exit 1
fi

# Run cargo audit for security vulnerabilities
cd /home/ec2-user/polymarket-hft-engine
cargo audit --deny warnings 2>&1 | tee /tmp/cargo_audit.log

# Check for performance regressions
if [ -f "target/release/.fingerprint" ]; then
    echo "Checking build artifacts..."
fi

# Log build for audit trail
echo "$(date -Iseconds) - Build completed: $BUILD_OUTPUT" >> /home/ec2-user/.claude/audit/build_audit.log

exit 0
```

### 4.6 Memory Architecture

```
~/.claude/projects/-home-ec2-user/memory/
├── MEMORY.md                    # Index of all memories
├── quant-researcher.md          # User context and preferences
├── trading-strategies.md        # Active strategy registry
├── signal-registry.md           # All signal implementations
├── risk-parameters.md          # Current risk configuration
├── performance-baselines.md     # Latency benchmarks
├── bug-tracker.md              # Known issues and fixes
├── research-notes.md           # Research findings
└── deployment-history.md       # Release notes
```

#### Memory File Examples

```markdown
---
name: trading-strategies
description: Active trading strategy registry with parameters and performance
metadata:
  type: project
  updated: 2026-06-29
---

# Trading Strategy Registry

## Active Strategies

### BTC-5M-DIRECTION (Primary)
- **Status**: Research Phase
- **Target Market**: Polymarket BTC 5m Up/Down
- **Signal Ensemble**: 13 features, phase-weighted
- **Current Performance**: N/A (not live)
- **Last Backtest**: 2026-06-15
- **Confidence**: Medium
- **Risks**: No live execution, EIP-712 not implemented

### Signal Components
| Signal | Weight (Early) | Weight (Mid) | Weight (Late) |
|--------|----------------|--------------|---------------|
| OBI | 0.08 | 0.15 | 0.10 |
| Spread | 0.05 | 0.12 | 0.08 |
| Micro-price | 0.10 | 0.05 | 0.05 |
| ... | ... | ... | ... |

**Research Notes:** [[signal-registry]]

## Archived Strategies

### [Previous failed attempts]
- polymarket-sniper - Archived
- polymarket-bot - Archived
- polymarket-btc-agent - Archived

**Why:** Not suitable for HFT requirements. See research-notes.md for details.
```

```markdown
---
name: risk-parameters
description: Current risk management configuration and limits
metadata:
  type: project
  updated: 2026-06-29
---

# Risk Parameters

## Position Limits
- Max Position Size: 0.0 (DISABLED - not implemented)
- Max Daily Loss: 0.0 (DISABLED - not implemented)
- Max Order Size: 0.0 (DISABLED - not implemented)

## Kill Switch Configuration
| Check | Threshold | Status |
|-------|-----------|--------|
| Thin Book | < 5 levels | ACTIVE |
| High Spoofing | > 30% cancel ratio | ACTIVE |
| Early Window | < 5s elapsed | ACTIVE |
| Feed Health | > 5s disconnected | ACTIVE |
| Strike Unsettled | openPrice null | ACTIVE |
| No-Man's Land | 0.48-0.52, < 30s left | ACTIVE |
| End of Window | < 10s remaining | ACTIVE |

## Circuit Breakers
- Execution Enabled: false (EIP-712 not implemented)
- Auto-Halt on Error: true

**TODO:** Implement position store and in-memory tracking before live trading.

**Related:** [[trading-strategies]], [[bug-tracker]]
```

---

## Part V: Directory Structure

```
/home/ec2-user/
├── .claude/                          # Claude Code configuration
│   ├── settings.json                 # Main settings
│   ├── settings.local.json          # Local overrides
│   ├── agents/                       # Agent definitions
│   │   ├── quant-research.yaml
│   │   ├── software-engineer.yaml
│   │   └── adversarial-verifier.yaml
│   ├── skills/                       # Domain skills
│   │   ├── quant-research/
│   │   ├── rust-hft/
│   │   ├── signal-engineering/
│   │   ├── risk-management/
│   │   ├── execution-trading/
│   │   ├── security-audit/
│   │   ├── testing-specialist/
│   │   ├── verification-specialist/
│   │   ├── deployment-devops/
│   │   ├── code-review/
│   │   ├── documentation/
│   │   └── latency-optimization/
│   ├── workflows/                    # Orchestration workflows
│   │   ├── research-workflow.js
│   │   ├── implementation-workflow.js
│   │   └── deploy-workflow.js
│   ├── rules/                        # Path-specific rules
│   │   ├── trading-code.rules
│   │   ├── research-code.rules
│   │   └── infrastructure.rules
│   ├── audit/                        # Audit logs
│   │   ├── build_audit.log
│   │   ├── deploy_audit.log
│   │   └── review_audit.log
│   └── memory/                       # Persistent memory
│       ├── MEMORY.md
│       └── [memory files...]
│
├── claude-desk/                      # Quant desk infrastructure
│   ├── mcp/                          # MCP server implementations
│   │   ├── exchange_data_server.py
│   │   ├── alerts_server.py
│   │   ├── database_server.py
│   │   ├── security_scanner.py
│   │   ├── backtest_server.py
│   │   └── research_notebook_server.py
│   ├── hooks/                        # Guardrail hooks
│   │   ├── validate_bash.sh
│   │   ├── validate_edit.sh
│   │   ├── post_build.sh
│   │   ├── post_edit.sh
│   │   ├── session_start.sh
│   │   └── session_end.sh
│   ├── scripts/                      # Utility scripts
│   │   ├── run_tests.sh
│   │   ├── profile_latency.sh
│   │   ├── audit_deps.sh
│   │   └── deploy.sh
│   ├── config/                       # Configuration templates
│   │   ├── risk_limits.toml
│   │   ├── signal_weights.toml
│   │   └── deployment.toml
│   └── docs/                         # Desk documentation
│       ├── onboarding.md
│       ├── workflows.md
│       └── architecture.md
│
├── polymarket-hft-engine/            # PRIMARY: Rust HFT engine
├── btc5m-direction/                  # Python research
├── poly-trade-collector/             # Data collection
└── [other projects...]
```

---

## Part VI: Implementation Phases

### Phase 1: Foundation (Week 1)

**Objective:** Set up core governance infrastructure

| Task | Deliverable | Priority |
|------|-------------|----------|
| Configure `.claude/settings.json` | Permission model, environment vars | P0 |
| Create directory structure | All folders as specified above | P0 |
| Implement MCP servers (3 core) | exchange-data, database, security-scanner | P0 |
| Implement guardrail hooks (5 core) | validate_bash, validate_edit, post_build, etc. | P0 |
| Create 3 core skills | rust-hft, risk-management, testing-specialist | P0 |
| Initialize memory files | MEMORY.md, strategy registry, risk params | P1 |
| Configure `.mcp.json` | MCP server connections | P0 |

### Phase 2: Agents & Workflows (Week 2)

**Objective:** Implement multi-agent orchestration

| Task | Deliverable | Priority |
|------|-------------|----------|
| Define agent specifications | 3 YAML agent configs | P0 |
| Implement research workflow | research-workflow.js | P1 |
| Implement implementation workflow | implementation-workflow.js | P1 |
| Implement deployment workflow | deploy-workflow.js | P1 |
| Create path-specific rules | trading-code.rules, research-code.rules | P1 |
| Set up audit logging | build_audit.log, deploy_audit.log | P1 |
| Document workflows | workflows.md documentation | P2 |

### Phase 3: Critical Fixes (Week 3-4)

**Objective:** Fix critical blockers and implement EIP-712

| Task | Deliverable | Priority |
|------|-------------|----------|
| Implement EIP-712 signing | signer.rs module | P0 |
| Implement live order execution | order_submission.rs | P0 |
| Implement position store (in-memory) | position_store.rs | P0 |
| Write signal tests | 100% coverage on features/ | P0 |
| Write ensemble tests | scorer.rs, kill_switch.rs | P0 |
| Fix window rollover race | Single source of truth for rollover | P1 |
| Fix Binance WS depth parsing | Correct array handling | P1 |
| Implement CI/CD pipeline | GitHub Actions workflow | P1 |

### Phase 4: Production Hardening (Week 5-6)

**Objective:** Achieve production-ready status

| Task | Deliverable | Priority |
|------|-------------|----------|
| Implement Docker deployment | Dockerfile, docker-compose | P1 |
| Implement health monitoring | /health endpoint, alerts | P1 |
| Implement staging environment | Paper trading mode | P1 |
| Security audit | Dependency CVEs, code audit | P0 |
| Latency profiling | < 1μs signal budget verified | P0 |
| Integration testing | Full E2E test suite | P1 |
| Documentation | ARCHITECTURE.md, API docs | P2 |

---

## Part VII: Governance Checklists

### Pre-Code Review Checklist

```markdown
## Pre-Code Review Requirements

### Documentation
- [ ] Function-level documentation (rustdoc)
- [ ] Module-level documentation
- [ ] README updates (if public API change)
- [ ] CHANGELOG entry

### Testing
- [ ] Unit tests for all public functions
- [ ] Property-based tests for signal computations
- [ ] Integration tests for component interactions
- [ ] All tests pass: `cargo test`

### Performance
- [ ] Latency profiling completed
- [ ] No regressions in hot paths
- [ ] Memory allocation profile clean

### Security
- [ ] No hardcoded secrets
- [ ] Dependencies audited: `cargo audit`
- [ ] Input validation on all boundaries

### Risk
- [ ] Kill switch coverage maintained
- [ ] Error handling comprehensive
- [ ] Fail-closed patterns used

### Review
- [ ] Self-review completed
- [ ] Linting passed: `cargo clippy -- -D warnings`
- [ ] Formatting: `cargo fmt`
```

### Pre-Deployment Checklist

```markdown
## Pre-Deployment Requirements

### Code Quality
- [ ] All PRs reviewed and approved
- [ ] Full test suite passing
- [ ] Security scan clean
- [ ] Performance benchmarks verified

### Risk Controls
- [ ] Position limits configured
- [ ] Daily loss limits set
- [ ] Kill switches tested
- [ ] Monitoring alerts configured

### Documentation
- [ ] Runbook updated
- [ ] On-call procedures documented
- [ ] Rollback procedure tested

### Operations
- [ ] Staging environment validated
- [ ] Paper trading completed (1 week minimum)
- [ ] Backup procedures tested
- [ ] Communication plan in place

### Sign-off
- [ ] Quant sign-off (signal correctness)
- [ ] Engineering sign-off (code quality)
- [ ] Risk sign-off (risk controls)
```

---

## Part VIII: Anti-Hallucination Measures

### Context Grounding Strategy

1. **Explicit File References**: Always reference specific files, functions, and line numbers
2. **Schema Validation**: All MCP responses validated against schemas
3. **Deterministic Testing**: No probabilistic assertions without statistical rigor
4. **Citation Requirement**: All claims must cite specific sources (docs, papers, code)
5. **Audit Trail**: Every decision logged with context

### Hallucination Detection Hooks

```bash
#!/bin/bash
# /home/ec2-user/claude-desk/hooks/hallucination_detector.sh
# Analyzes Claude output for potential hallucinations

OUTPUT="$1"

# Check for undocumented API claims
if echo "$OUTPUT" | grep -qE 'This will definitely|This always works|This is the only way'; then
    echo "WARNING: Absolute language detected - verify claims"
fi

# Check for unspecified dependencies
if echo "$OUTPUT" | grep -qE 'just use|simply add|just call'; then
    echo "WARNING: Oversimplified instructions - may be missing steps"
fi

# Check for untested claims
if echo "$OUTPUT" | grep -qE 'should work|will work|probably works'; then
    echo "WARNING: Unverified claims detected"
fi

exit 0
```

### Verification-First Protocol

For any code change:
1. **Verify file exists** before editing
2. **Verify function exists** before calling
3. **Verify type** before using
4. **Run tests** before claiming success
5. **Profile latency** before claiming performance

---

## Part IX: Configuration Files

### Complete `.claude/settings.json`

```json
{
  "env": {
    "ANTHROPIC_API_KEY": "${ANTHROPIC_API_KEY}",
    "RUST_LOG": "info",
    "DATA_DIR": "/home/ec2-user/data",
    "CONFIG_DIR": "/home/ec2-user/claude-desk/config"
  },
  "permissions": {
    "allow": [
      "Bash(cargo *)",
      "Bash(python3 /home/ec2-user/claude-desk/scripts/*)",
      "Bash(git *)",
      "Read(/home/ec2-user/polymarket-hft-engine/src/**)",
      "Read(/home/ec2-user/btc5m-direction/**)",
      "Read(/home/ec2-user/poly-trade-collector/**)",
      "Read(/home/ec2-user/claude-desk/**)",
      "Read(/home/ec2-user/research/**)",
      "Edit(/home/ec2-user/polymarket-hft-engine/src/**)",
      "Edit(/home/ec2-user/btc5m-direction/**/*.py)",
      "Edit(/home/ec2-user/claude-desk/**)"
    ],
    "deny": [
      "Bash(sudo *)",
      "Bash(rm -rf /*)",
      "Bash(curl.*--data.*secret)",
      "Read(/home/ec2-user/secrets/**)",
      "Read(/home/ec2-user/.env)",
      "Edit(/home/ec2-user/polymarket-hft-engine/Cargo.toml)",
      "Edit(/home/ec2-user/.polymarket-creds.env)"
    ],
    "defaultMode": "acceptEdits"
  },
  "mcpServers": {
    "exchange-data": {
      "type": "stdio",
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/exchange_data_server.py"]
    },
    "database": {
      "type": "stdio",
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/database_server.py"]
    },
    "security-scanner": {
      "type": "stdio",
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/security_scanner.py"]
    },
    "backtest-engine": {
      "type": "stdio",
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/backtest_server.py"]
    }
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "/home/ec2-user/claude-desk/hooks/validate_bash.sh"
          }
        ]
      },
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "/home/ec2-user/claude-desk/hooks/validate_edit.sh"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Bash(cargo build|cargo test)",
        "hooks": [
          {
            "type": "command",
            "command": "/home/ec2-user/claude-desk/hooks/post_build.sh"
          }
        ]
      },
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "/home/ec2-user/claude-desk/hooks/post_edit.sh",
            "async": true
          }
        ]
      }
    ],
    "SessionStart": [
      {
        "type": "command",
        "command": "/home/ec2-user/claude-desk/hooks/session_start.sh"
      }
    ],
    "SessionEnd": [
      {
        "type": "command",
        "command": "/home/ec2-user/claude-desk/hooks/session_end.sh"
      }
    ]
  },
  "autoMemoryEnabled": true,
  "skipDangerousModePermissionPrompt": true,
  "湖区": "never"
}
```

### Complete `.mcp.json`

```json
{
  "mcpServers": {
    "exchange-data": {
      "type": "stdio",
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/exchange_data_server.py"],
      "description": "Real-time market data from Polymarket, Binance, Coinbase",
      "env": {
        "PYTHONPATH": "/home/ec2-user/claude-desk/mcp"
      }
    },
    "database": {
      "type": "stdio",
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/database_server.py"],
      "description": "SQLite operations for orders, positions, signals",
      "env": {
        "DATABASE_PATH": "/home/ec2-user/polymarket-hft-engine/data/trading.db"
      }
    },
    "security-scanner": {
      "type": "stdio",
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/security_scanner.py"],
      "description": "Security analysis and CVE scanning"
    },
    "backtest-engine": {
      "type": "stdio",
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/backtest_server.py"],
      "description": "Historical backtesting with vectorbt",
      "env": {
        "DATA_DIR": "/home/ec2-user/data"
      }
    },
    "premium-web-search": {
      "type": "stdio",
      "command": "python3",
      "args": ["/home/ec2-user/premium_web_search/mcp_server.py"],
      "description": "Premium web search for research"
    }
  }
}
```

---

## Part X: Success Metrics

### Code Quality Metrics

| Metric | Target | Current | Status |
|--------|--------|---------|--------|
| Test Coverage (features/) | 100% | 10% | 🔴 |
| Test Coverage (ensemble/) | 100% | 20% | 🔴 |
| Test Coverage (execution/) | 90% | 50% | 🟡 |
| Clippy Warnings | 0 | TBD | ❓ |
| Security CVEs | 0 | TBD | ❓ |
| Documentation Coverage | 80% | 60% | 🟡 |

### Performance Metrics

| Metric | Target | Current | Status |
|--------|--------|---------|--------|
| Signal Computation | < 1 μs | TBD | ❓ |
| Order Book Update | < 100 ns | TBD | ❓ |
| Kill Switch Eval | < 500 ns | TBD | ❓ |
| WS Message Parse | < 10 μs | TBD | ❓ |
| Memory Allocation (hot) | 0 | TBD | ❓ |

### Governance Metrics

| Metric | Target | Current | Status |
|--------|--------|---------|--------|
| PRs with Review | 100% | 0% | 🔴 |
| Audit Trail Coverage | 100% | 0% | 🔴 |
| Strategy Documentation | 100% | 20% | 🟡 |
| Kill Switch Tested Weekly | Yes | No | 🔴 |

---

## Appendix A: Reference Resources

### Research Papers
- Almgren & Chriss - "Optimal Execution of Portfolio Transactions"
- Hasbrouck - "Empirical Market Microstructure"
- Bouchaud et al. - "How Markets Slowly Digest Changes in Supply and Demand"
- Kissell - "The Cost of Latency in High-Frequency Trading"

### Infrastructure References
- Intel DPDK Architecture Documentation
- Aeron (Real Logic) - High-performance messaging
- Linux Foundation Real-Time Linux Wiki
- Solarflare OpenOnload Tuning Guide

### Claude Code Resources
- Official Documentation: https://docs.anthropic.com/claude-code
- Community Workflows: See Part III references
- MCP Protocol: https://modelcontextprotocol.io

### Quant Finance References
- Ernest Chan - "Quantitative Trading" & "Algorithmic Trading"
- Irene Aldridge - "High-Frequency Trading: A Practical Guide"
- Federal Reserve SR 11-7 - Model Risk Management Guidance

---

## Appendix B: Glossary

| Term | Definition |
|------|------------|
| **HFT** | High-Frequency Trading - ultra-low latency trading strategies |
| **Polymarket CLOB** | Polymarket's Central Limit Order Book (V2) |
| **EIP-712** | Ethereum Improvement Proposal 712 - typed structured data signing |
| **OBI** | Order Book Imbalance - ratio of bid to ask volume |
| **RTDS** | Real-Time Data Service - Chainlink price feed |
| **Kill Switch** | Automatic trading halt mechanism |
| **TCA** | Transaction Cost Analysis |
| **QMRM** | Quantitative Model Risk Management |
| **SR 11-7** | Federal Reserve guidance on model risk |

---

*This architecture document is the governing specification for the Polymarket BTC HFT project. All implementation must conform to this document. Deviations require documented approval.*
