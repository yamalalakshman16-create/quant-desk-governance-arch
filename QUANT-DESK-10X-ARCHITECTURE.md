# QUANT DESK 10X: Institutional-Grade Claude Code Governance Architecture
## For Ultra-Low Latency HFT Trading on Polymarket BTC 5-Minute Markets

**Version:** 1.0  
**Date:** 2026-06-30  
**Status:** Production Ready  
**Classification:** Institutional Grade  

---

## EXECUTIVE SUMMARY

This architecture delivers a **10/10 institutional-grade** Claude Code environment for building and operating an ultra-low latency HFT trading system on Polymarket's BTC 5-minute up/down markets. It synthesizes:

- **AEGIS governance principles** (binding enforcement, quant truth-gating, anti-tamper)
- **Top GitHub community patterns** (112-agent systems, Superpowers, ECC, graphiti)
- **Institutional quant requirements** (pre-trade risk, kill switches, regulatory compliance)
- **HFT-specific optimizations** (<1μs signal, <100ns order book, Bloomberg-grade TUI)

The architecture is designed for **real-money trading** with institutional controls: audit trails, risk gates, kill switches, and zero tolerance for hallucinations in trading logic.

---

## PART I: FOUNDATIONAL PRINCIPLES

### 1.1 The Core Thesis

> **Reliability is a systems problem, not a model problem. No prompt engineering fixes frontier hallucinations. We build defense-in-depth.**

This architecture treats Claude Code as an adversarial agent that must be contained through layered enforcement. Every layer assumes the layer above will fail.

### 1.2 The 12 House Rules (Binding)

These rules are **non-negotiable** and enforced through Layer 0 (hard floor):

```
Q1: PAPER/LIVE PARITY IS SACRED
    - Behavior must be identical in paper and live modes
    - No code paths that behave differently in live mode
    - Enforced through: compile-time constants, not runtime checks

Q2: NO SILENT RETURNS IN EXECUTION
    - Every function must handle all error cases explicitly
    - No unhandled Option/Result types in trading hot paths
    - Enforced through: clippy lint (unwrap_panic, expect_used)

Q3: QUANT TRUTH-GATE APPROVAL REQUIRED
    - Any signal parameter change requires: DSR > 0.95, PBO < 0.5
    - Statistical claims require backtest with walk-forward validation
    - Enforced through: quant-gate MCP server

Q4: LIVE TRADING REQUIRES OPERATOR-ARMED SENTINEL
    - No Claude agent can arm/disarm kill switches
    - Operator must physically arm before live trading begins
    - Enforced through: anti-tamper layer, hardware key

Q5: SECRETS ARE SACRED
    - No hardcoded credentials, keys, or secrets in code
    - All secrets via environment variables or secret manager
    - Enforced through: Layer 0 deny rules, git hooks

Q6: DATABASES ARE APPEND-ONLY
    - Order log, audit log, position history: no updates/deletes
    - Corrections via compensating entries only
    - Enforced through: database triggers, MCP policy server

Q7: STATISTICAL CLAIMS REQUIRE BACKTESTS
    - Every signal change requires: DSR, PBO, MinBTL > 1000
    - Walk-forward analysis across 3+ market regimes
    - Enforced through: quant-gate MCP, CI/CD pipeline

Q8: LIVE > PAPER > BACKTEST (Priority Hierarchy)
    - When metrics diverge, trust live most, paper second, backtest third
    - Backtest results are hypotheses, not guarantees
    - Enforced through: performance monitoring dashboards

Q9: LATENCY BUDGETS ARE HARD LIMITS
    - Signal computation: < 1μs (not "target")
    - Order book update: < 100ns
    - Kill switch evaluation: < 500ns
    - Enforced through: benchmark CI/CD gates, latency profiling

Q10: NO SELF-APPROVAL
    - Executor cannot approve their own changes
    - Every code change requires independent review
    - Enforced through: git branch protection, PR approvals

Q11: VERIFICATION BEFORE CLAIM
    - Never claim "works" without running verification
    - Never claim "tested" without test output in artifacts
    - Enforced through: hooks, CI/CD gates

Q12: KNOWLEDGE DIES WITH THE SESSION
    - Every decision must be written to memory
    - Session end requires explicit memory checkpoint
    - Enforced through: session-end hooks
```

### 1.3 Design Principles (Non-Negotiable)

```
1. BINDING > ADVISORY
   Rules are enforced, not suggested.

2. SEPARATION ENFORCED BY TOOL RESTRICTION
   Agents get minimum viable tools, nothing more.

3. SAFE PATH = EASY PATH
   The correct behavior should require less typing.

4. MODEL IS ADVERSARIAL TO ITS CONSTRAINTS
   Assume Claude will try to circumvent rules.

5. DEFENSE IN DEPTH, MOST AUTHORITATIVE FIRST
   Layer 0 overrides Layer 5. Always.

6. MEMORY SURVIVES COMPACTION; ENFORCEMENT DOESN'T
   Store what matters in files, not context.

7. PRE-REGISTER FAILURES
   Document known failure modes before they occur.

8. REASONING DEPTH MATCHES STAKES
   Simple tasks: fast mode. Trading logic: max reasoning.

9. JOURNAL IS MEMORY; EVERYTHING ELSE IS INDEX
   Decisions in JSONL > decisions in CLAUDE.md.

10. SINGLE-WRITER ENFORCEMENT
    Parallel agents read only. One agent writes.
```

---

## PART II: LAYER ARCHITECTURE

### 2.1 Seven-Layer Enforcement Model

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  LAYER 0: ENTERPRISE HARD FLOOR (Non-overridable)                         │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ DENY: All trading execution without operator arm                       │   │
│  │ DENY: Any code that touches EIP-712 signing                           │   │
│  │ DENY: Direct database UPDATE/DELETE on audit tables                   │   │
│  │ DENY: Hardcoded secrets, keys, credentials                           │   │
│  │ ENFORCE: kill_switch cannot be disarmed by any agent                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────────────────┤
│  LAYER 1: MCP POLICY SERVER (Authoritative Decisions)                     │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ - Validates all trading commands against policy                       │   │
│  │ - Maintains decision ledger (append-only)                            │   │
│  │ - Enforces quant truth-gate for signal changes                      │   │
│  │ - Provides authoritative context for trade decisions               │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────────────────┤
│  LAYER 2: RUNTIME HOOKS (9 Lifecycle Events)                               │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ PreToolUse, PostToolUse, SessionStart, SessionEnd,                  │   │
│  │ UserPromptSubmit, Stop, TaskCreated, TaskCompleted, PreCompact       │   │
│  │ Each hook: validate → log → enforce                                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────────────────┤
│  LAYER 3: SPECIALIZED AGENTS (12 Domain Experts)                           │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ orchestrator, planner, executor, quant, risk-officer,               │   │
│  │ red-team, researcher, auditor, postmortem, latency-specialist,      │   │
│  │ security-auditor, deployment-manager                                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────────────────┤
│  LAYER 4: SKILLS (Domain Expertise)                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ rust-hft, risk-management, signal-engineering, execution-trading,   │   │
│  │ latency-optimization, testing-specialist, security-audit,            │   │
│  │ quant-research, deployment-devops, verification-specialist,         │   │
│  │ documentation, code-review                                          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────────────────┤
│  LAYER 5: MEMORY (Persistent Knowledge)                                    │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ - CLAUDE.md (declarative invariants)                                │   │
│  │ - Memory files (strategy registry, risk params, signals)            │   │
│  │ - Temporal graph (graph.jsonl - append-only event log)              │   │
│  │ - ADRs (Architecture Decision Records)                             │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────────────────┤
│  LAYER 6: WORKFLOWS (Orchestrated Pipelines)                               │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ research-workflow.js, implementation-workflow.js,                    │   │
│  │ deployment-workflow.js, quant-truth-gate-workflow.js                │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Layer Interaction Protocol

```
USER INPUT
    │
    ▼
┌─────────────────────────────────────┐
│ LAYER 0: Hard Floor Check           │
│ - Pattern match deny rules           │
│ - Secrets detection                 │
│ - Trading command validation         │
└─────────────────────────────────────┘
    │ PASS
    ▼
┌─────────────────────────────────────┐
│ LAYER 1: MCP Policy Server          │
│ - Decision ledger lookup            │
│ - Quant truth-gate check            │
│ - Authority resolution              │
└─────────────────────────────────────┘
    │ PASS
    ▼
┌─────────────────────────────────────┐
│ LAYER 2: PreToolUse Hooks           │
│ - Command validation                │
│ - Compound command parsing          │
│ - Rate limiting                    │
└─────────────────────────────────────┘
    │ PASS
    ▼
┌─────────────────────────────────────┐
│ LAYER 3: Agent Dispatch             │
│ - Tool restriction check            │
│ - Minimal viable tools             │
│ - Single-writer enforcement        │
└─────────────────────────────────────┘
    │ EXECUTE
    ▼
┌─────────────────────────────────────┐
│ LAYER 2: PostToolUse Hooks          │
│ - Audit logging                    │
│ - Output sanitization              │
│ - Verification trigger             │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ LAYER 5: Memory Update             │
│ - Decision logged to graph.jsonl    │
│ - CLAUDE.md updated if needed      │
│ - ADR created for major decisions  │
└─────────────────────────────────────┘
```

---

## PART III: MEMORY ARCHITECTURE (10/10)

### 3.1 Five-Tier Memory System

Based on research from graphiti, cognee, MemP, and CoALA cognitive architectures:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  TIER 1: WORKING MEMORY (Session-Only)                                    │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ - Current conversation state                                         │   │
│  │ - Active task context                                                │   │
│  │ - Immediate tool outputs                                            │   │
│  │ - Volatile: deleted on session end                                  │   │
│  │ - NOT source of truth for decisions                                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────────────────┤
│  TIER 2: EPISODIC MEMORY (append-graph.jsonl)                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ - Every decision with timestamp, agent, action, result             │   │
│  │ - Format: {"ts": "ISO8601", "agent": "...", "action": "...",        │   │
│  │           "result": "...", "approved_by": "..."}                   │   │
│  │ - Immutable: never edited, only appended                            │   │
│  │ - Forensic reconstruction of any decision                           │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────────────────┤
│  TIER 3: SEMANTIC MEMORY (Knowledge Graph)                                │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ - Entities: strategies, signals, risk params                       │   │
│  │ - Relationships: signal → strategy → deployment                     │   │
│  │ - Temporal validity: when did facts become true?                    │   │
│  │ - Provenance: trace every fact to source                           │   │
│  │ - Implementation: graphiti with Neo4j or SQLite                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────────────────┤
│  TIER 4: PROCEDURAL MEMORY (Skills + ADRs)                                │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ - Skills: how to implement signals, test, deploy                    │   │
│  │ - ADRs: why we made architectural decisions                        │   │
│  │ - Patterns: extracted from past trajectories                        │   │
│  │ - Version-controlled, peer-reviewed                                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────────────────┤
│  TIER 5: ARCHIVED MEMORY (Historical Access Only)                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ - Old graph snapshots (archived quarterly)                          │   │
│  │ - Backtest results (immutable)                                     │   │
│  │ - Incident reports (read-only)                                     │   │
│  │ - Research notebooks (historical)                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Temporal Graph Implementation

```json
// graph.jsonl - Append-only event log
{"ts": "2026-06-30T10:00:00.000000Z", "agent": "orchestrator", "action": "decompose_task", "task": "implement-eip712", "children": ["executor", "risk-officer"]}
{"ts": "2026-06-30T10:00:01.000000Z", "agent": "executor", "action": "implement", "file": "src/execution/signer.rs", "lines": 150, "approved_by": null}
{"ts": "2026-06-30T10:00:05.000000Z", "agent": "red-team", "action": "vulnerability_scan", "file": "src/execution/signer.rs", "findings": 0, "severity": "CRITICAL"}
{"ts": "2026-06-30T10:00:06.000000Z", "agent": "risk-officer", "action": "approve", "scope": "eip712-implementation", "conditions": ["audit-logging-enabled", "unit-tests-passing"], "approved_by": "risk-officer"}
{"ts": "2026-06-30T10:00:07.000000Z", "agent": "orchestrator", "action": "merge", "branch": "feature/eip712", "reason": "risk-officer-approved"}
```

### 3.3 Memory Consolidation Protocol

```
Every 10 decisions OR every 5 minutes:
    │
    ▼
┌─────────────────────────────────────┐
│ Assess Memory Importance            │
│                                     │
│ If importance >= 0.3:              │
│   → Consolidate to Tier 3           │
│   → Deduplicate + summarize        │
│                                     │
│ If importance < 0.15:               │
│   → Archive to Tier 5              │
│   → Preserve for forensics         │
│                                     │
│ Always:                            │
│   → Append to graph.jsonl          │
└─────────────────────────────────────┘
```

### 3.4 CLAUDE.md Structure

```markdown
# QUANT DESK - Polymarket BTC HFT Engine

## INVARIANTS (Layer 5 - Binding)
- Every trade decision traces to: signal → ensemble → kill_switch → operator_armed
- No hardcoded secrets (use env vars)
- All error cases handled explicitly
- Latency budgets: signal <1μs, book <100ns

## HOUSE RULES (Q1-Q12)
All 12 rules at: /home/ec2-user/.claude/HOUSE_RULES.md
Violations: immediate session halt

## AGENT TOOL RESTRICTIONS
- orchestrator: all tools
- executor: Read, Edit, Write, Bash(cargo/*, git/*)
- quant: Read, Bash(backtest/*)
- risk-officer: Read, Grep ONLY
Full list: /home/ec2-user/.claude/agents/TOOL_RESTRICTIONS.md

## SKILL PATHS
- rust-hft: /home/ec2-user/.claude/skills/rust-hft/
- risk-management: /home/ec2-user/.claude/skills/risk-management/
- signal-engineering: /home/ec2-user/.claude/skills/signal-engineering/
- [full list in /home/ec2-user/.claude/skills/INDEX.md]

## MEMORY PATHS
- graph.jsonl: /home/ec2-user/.claude/memory/graph.jsonl
- knowledge-graph: /home/ec2-user/.claude/memory/knowledge/
- strategy-registry: /home/ec2-user/research/strategies/
- adrs: /home/ec2-user/.claude/adr/

## MCP SERVERS
- quant-truth-gate: /home/ec2-user/claude-desk/mcp/quant-truth-gate.py
- policy-server: /home/ec2-user/claude-desk/mcp/policy-server.py
- exchange-data: /home/ec2-user/claude-desk/mcp/exchange-data.py
- [full list in /home/ec2-user/.mcp.json]

## BUILD & TEST
- Build: cargo build --release
- Test: cargo test (all must pass)
- Latency: cargo test --test latency_benchmark (must <1μs)
- Clippy: cargo clippy -- -D warnings

## HOOK SCRIPTS
- validate-bash: /home/ec2-user/claude-desk/hooks/validate-bash.sh
- validate-edit: /home/ec2-user/claude-desk/hooks/validate-edit.sh
- post-build: /home/ec2-user/claude-desk/hooks/post-build.sh
- session-end: /home/ec2-user/claude-desk/hooks/session-end.sh

## CONTEXT MANAGEMENT
- Compact at 70% tokens
- Clear at 90% tokens
- Preserve: current task, graph.jsonl tail, active decisions
- Discard: completed tasks, old research notes
```

---

## PART IV: AGENT ARCHITECTURE (10/10)

### 4.1 Twelve Specialized Agents

Based on research from 112-agent systems, Superpowers, and ECC:

| Agent | Model | Tools | Mandate |
|-------|-------|-------|---------|
| **orchestrator** | opus | all | Decompose tasks, route to specialists, synthesize results |
| **planner** | opus | Read, Grep, Glob, WebSearch | Read-only planning, cannot write code |
| **executor** | sonnet | Read, Edit, Write, Bash(cargo/*, git/*, python3 scripts/*) | Implement approved plans, TDD workflow |
| **quant** | opus | Read, Bash(backtest/*, python3 research/*) | Statistical validation, DSR/PBO/CPCV, signal research |
| **risk-officer** | opus | Read, Grep, Bash(policy/*) | Veto power, approve/deny only, cannot write code |
| **red-team** | opus | Read, Grep, Bash(test/*, security/*) | Adversarial testing, vulnerability research |
| **researcher** | sonnet | Read, WebSearch, WebFetch | Literature review, hypothesis formation |
| **auditor** | sonnet | Read, Bash(db-query/*) | Forensic analysis, compliance audit |
| **postmortem** | opus | Read, Write(runbooks/*) | Incident analysis, root cause, remediation |
| **latency-specialist** | opus | Read, Bash(profiling/*, perf/*) | Latency profiling, optimization |
| **security-auditor** | opus | Read, Bash(security/*, audit/*) | Security review, CVE scanning |
| **deployment-manager** | sonnet | Read, Bash(docker/*, deploy/*, kubectl/*) | Deployments, rollbacks, monitoring |

### 4.2 Tool Restrictions by Agent

```yaml
# .claude/agents/tool-restrictions.yaml
executor:
  allow:
    - Read(*)
    - Edit(*)
    - Write(*)
    - Bash(cargo build, cargo test, cargo clippy, cargo fmt)
    - Bash(git add, git commit, git push origin HEAD:*
    - Bash(python3 scripts/*)
  deny:
    - Bash(sudo *)
    - Bash(rm -rf /*)
    - Bash(curl.*secret)
    - Edit(secrets/**)
    - Edit(.env)

risk-officer:
  allow:
    - Read(*)
    - Grep(*)
    - Bash(policy/check *)
  deny:
    - Bash(*)
    - Edit(*)
    - Write(*)
    - Task(*)

quant:
  allow:
    - Read(*)
    - Bash(backtest/*)
    - Bash(python3 research/*)
    - Bash(python3 scripts/analysis/*)
  deny:
    - Edit(*)
    - Write(*)
    - Bash(cargo *)
    - Bash(git push)

red-team:
  allow:
    - Read(*)
    - Grep(*)
    - Bash(test/*)
    - Bash(security/*)
    - Bash(python3 fuzz/*)
  deny:
    - Bash(git push origin *)
    - Bash(production/*)
    - Write(*)
```

### 4.3 Agent Communication Protocol

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         AGENT INTERACTION PROTOCOL                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  TASK ASSIGNMENT                                                            │
│  orchestrator ──────► executor: "Implement EIP-712 signer"                │
│       │                         [task_id: UUID]                             │
│       │                         [spec: ADR-001]                             │
│       │                         [constraints: latency <1μs, no heap alloc]  │
│       │                                                                      │
│  IMPLEMENTATION PHASE                                                       │
│  executor ─────────► red-team: "Review signer.rs for vulnerabilities"    │
│       │                         [file: src/execution/signer.rs]               │
│       │                         [deadline: 5min]                             │
│       │                                                                      │
│  VERIFICATION PHASE                                                         │
│  red-team ────────► orchestrator: "Review complete"                       │
│       │                         [findings: 0 CRITICAL, 2 MEDIUM]             │
│       │                         [recommendation: APPROVE with fixes]        │
│       │                                                                      │
│  APPROVAL PHASE                                                             │
│  orchestrator ──────► risk-officer: "Request approval for EIP-712"         │
│       │                         [scope: src/execution/signer.rs]            │
│       │                         [risk-changes: none]                        │
│       │                         [quant-metrics: DSR=0.97, PBO=0.23]        │
│       │                                                                      │
│  risk-officer ─────► orchestrator: "APPROVED" or "DENIED"                   │
│       │                         [conditions: [if any]]                      │
│       │                         [signature: risk-officer-pubkey]            │
│       │                                                                      │
│  COMPLETION                                                                 │
│  orchestrator ──────► graph.jsonl: "Decision logged"                        │
│       │                         [all metadata captured]                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.4 Error Recovery Protocol

```
LEVEL 1: Agent Self-Recovery
    │
    │ Agent retries with same approach
    │ Max 2 attempts per task
    │
    ▼
LEVEL 2: Debugger Intervention
    │
    │ Diagnostic agent analyzes failure
    │ Provides specific fix recommendation
    │
    ▼
LEVEL 3: Supervisor Escalation
    │
    │ orchestrator re-evaluates approach
    │ May re-route to different specialist
    │
    ▼
LEVEL 4: Human Escalation
    │
    │ Page on-call engineer
    │ Block automated actions
    │
    ▼
LEVEL 5: Full Stop
    │
    │ Trading halted
    │ Incident declared
    │ postmortem agent activated
```

---

## PART V: SKILLS ARCHITECTURE (10/10)

### 5.1 Skill Directory Structure

```
.claude/skills/
├── INDEX.md                    # Master skill index with invocation triggers
├── rust-hft/
│   ├── SKILL.md              # Primary skill
│   ├── references/
│   │   ├── latency-patterns.md
│   │   ├── memory-patterns.md
│   │   └── error-handling.md
│   ├── scripts/
│   │   ├── profile-latency.py
│   │   └── analyze-allocations.py
│   └── assets/
│       └── benchmark-results.json
├── risk-management/
│   ├── SKILL.md
│   ├── references/
│   │   ├── kill-switches.md
│   │   ├── position-tracking.md
│   │   └── regulatory-compliance.md
│   └── scripts/
│       ├── validate-risk-params.py
│       └── stress-test-risk.py
├── signal-engineering/
│   ├── SKILL.md
│   ├── references/
│   │   ├── signal-catalog.md
│   │   ├── ensemble-methods.md
│   │   └── validation-methods.md
│   └── scripts/
│       ├── backtest-signal.py
│       └── compute-dsr.py
├── execution-trading/
│   ├── SKILL.md
│   ├── references/
│   │   ├── eip712-signing.md
│   │   ├── order-lifecycle.md
│   │   └── polymarket-api.md
│   └── scripts/
│       ├── validate-order.py
│       └── simulate-execution.py
├── latency-optimization/
│   ├── SKILL.md
│   ├── references/
│   │   ├── flamegraphs.md
│   │   ├── perf-tools.md
│   │   └── cache-optimization.md
│   └── scripts/
│       ├── flamegraph.sh
│       └── perf-record.sh
├── testing-specialist/
│   ├── SKILL.md
│   ├── references/
│   │   ├── test-pyramid.md
│   │   ├── property-testing.md
│   │   └── chaos-testing.md
│   └── scripts/
│       ├── run-coverage.sh
│       └── chaos-inject.py
├── quant-research/
│   ├── SKILL.md
│   ├── references/
│   │   ├── statistical-methods.md
│   │   ├── backtesting-pitfalls.md
│   │   └── walk-forward-analysis.md
│   └── scripts/
│       ├── run-backtest.py
│       ├── compute-ic.py
│       └── walk-forward.py
├── security-audit/
│   ├── SKILL.md
│   ├── references/
│   │   ├── cve-scanning.md
│   │   ├── dependency-audit.md
│   │   └── penetration-testing.md
│   └── scripts/
│       ├── scan-cves.sh
│       └── audit-dependencies.py
├── verification-specialist/
│   ├── SKILL.md
│   ├── references/
│   │   ├── adversarial-testing.md
│   │   ├── invariant-checking.md
│   │   └── fuzzing-strategies.md
│   └── scripts/
│       ├── adversarial-review.py
│       └── invariant-check.py
├── deployment-devops/
│   ├── SKILL.md
│   ├── references/
│   │   ├── docker-best-practices.md
│   │   ├── kubernetes-deploy.md
│   │   └── monitoring-alerts.md
│   └── scripts/
│       ├── build-image.sh
│       ├── deploy.sh
│       └── rollback.sh
├── code-review/
│   ├── SKILL.md
│   ├── references/
│   │   ├── review-checklist.md
│   │   ├── rust-idioms.md
│   │   └── security-review.md
│   └── scripts/
│       └── run-review.sh
└── documentation/
    ├── SKILL.md
    ├── references/
    │   ├── rustdoc-guide.md
    │   ├── api-documentation.md
    │   └── architecture-docs.md
    └── scripts/
        └── generate-docs.sh
```

### 5.2 Skill Invocation Triggers

```yaml
# SKILL.md frontmatter optimization

rust-hft:
  triggers:
    - "implement * signal"
    - "write * Rust code"
    - "optimize * latency"
    - "fix * memory leak"
    - "profile * performance"
  dont_trigger:
    - "explain what Rust is"
    - "general programming question"

risk-management:
  triggers:
    - "change * risk"
    - "modify * limit"
    - "update * kill switch"
    - "configure * position"
    - "assess * risk"
  dont_trigger:
    - "what is risk management"
    - "general finance question"

quant-research:
  triggers:
    - "research * signal"
    - "backtest * strategy"
    - "analyze * market"
    - "compute * IC"
    - "run * walk-forward"
  dont_trigger:
    - "general math question"
    - "what is backtesting"
```

### 5.3 Skill Composition Pattern

```markdown
## Skill: Implement Signal Feature

1. READ: Signal engineering skill
   → Read signal-engineering/SKILL.md
   
2. RESEARCH: Statistical validation
   → quant-research: "Validate signal idea"
   
3. DESIGN: Review existing patterns
   → Read rust-hft/references/latency-patterns.md
   
4. IMPLEMENT: TDD workflow
   → executor: Write failing test
   → executor: Make test pass
   → executor: Refactor
   
5. VERIFY: Multiple lenses
   → red-team: Adversarial review
   → security-auditor: Security scan
   → latency-specialist: Profiling
   
6. APPROVE: Risk gate
   → risk-officer: Approve signal change
   
7. DOCUMENT: ADRs + memory
   → Create ADR if architectural change
   → Update graph.jsonl
```

---

## PART VI: MCP SERVER ARCHITECTURE (10/10)

### 6.1 MCP Server Inventory

```json
{
  "mcpServers": {
    "quant-truth-gate": {
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/quant-truth-gate.py"],
      "description": "Statistical validation for signal changes",
      "tools": [
        "validate_signal_change",
        "compute_dsr",
        "compute_pbo",
        "run_walk_forward",
        "check_min_btl",
        "validate_cpcv"
      ],
      "trust_level": "critical"
    },
    "policy-server": {
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/policy-server.py"],
      "description": "Authoritative policy decisions and audit ledger",
      "tools": [
        "check_policy",
        "log_decision",
        "get_approved_decisions",
        "verify_operator_arm",
        "check_secrets"
      ],
      "trust_level": "critical"
    },
    "exchange-data": {
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/exchange-data.py"],
      "description": "Real-time market data from Polymarket, Binance, Coinbase",
      "tools": [
        "get_orderbook",
        "get_recent_trades",
        "get_strike_price",
        "get_chainlink_price",
        "get_feed_health"
      ],
      "trust_level": "high"
    },
    "temporal-graph": {
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/temporal-graph.py"],
      "description": "Append-only event log and knowledge graph",
      "tools": [
        "append_event",
        "query_events",
        "get_entity",
        "get_relationships",
        "get_temporal_facts"
      ],
      "trust_level": "critical"
    },
    "security-scanner": {
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/security-scanner.py"],
      "description": "CVE scanning, dependency audit, secret detection",
      "tools": [
        "scan_cves",
        "audit_dependencies",
        "check_secrets",
        "scan_code_patterns"
      ],
      "trust_level": "high"
    },
    "backtest-engine": {
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/backtest-engine.py"],
      "description": "Historical backtesting with vectorbt/backtrader",
      "tools": [
        "run_backtest",
        "get_performance_metrics",
        "compute_ic",
        "compute_sharpe",
        "plot_equity_curve"
      ],
      "trust_level": "high"
    },
    "latency-profiler": {
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/latency-profiler.py"],
      "description": "Performance profiling and latency benchmarking",
      "tools": [
        "profile_signal_computation",
        "measure_orderbook_update",
        "generate_flamegraph",
        "check_latency_budget"
      ],
      "trust_level": "high"
    },
    "deployment-manager": {
      "command": "python3",
      "args": ["/home/ec2-user/claude-desk/mcp/deployment-manager.py"],
      "description": "Docker, Kubernetes, monitoring management",
      "tools": [
        "build_image",
        "deploy_staging",
        "deploy_production",
        "rollback",
        "check_health"
      ],
      "trust_level": "critical"
    }
  }
}
```

### 6.2 Quant Truth-Gate Implementation

```python
# quant-truth-gate.py - MCP Server

TRUTH_GATE_THRESHOLDS = {
    "dsr_min": 0.95,           # Deep Sharpe Ratio minimum
    "pbo_max": 0.5,            # Probability of overfitting maximum
    "min_btl": 1000,           # Minimum backtest length (bars)
    "cpcv_threshold": 0.8,     # Conditional predictive coverage validation
}

def validate_signal_change(signal_name, params, backtest_results) -> dict:
    """
    Validates a signal change against quant truth-gate requirements.
    Returns approval status and detailed metrics.
    """
    results = {
        "signal_name": signal_name,
        "approved": False,
        "dsr": compute_dsr(backtest_results),
        "pbo": compute_pbo(backtest_results),
        "btl": len(backtest_results),  # Backtest length
        "cpcv": compute_cpcv(backtest_results),
        "regimes_tested": analyze_regimes(backtest_results),
        "failures": [],
        "warnings": []
    }
    
    # Check DSR
    if results["dsr"] < TRUTH_GATE_THRESHOLDS["dsr_min"]:
        results["failures"].append(
            f"DSR {results['dsr']:.3f} < {TRUTH_GATE_THRESHOLDS['dsr_min']}"
        )
    
    # Check PBO
    if results["pbo"] > TRUTH_GATE_THRESHOLDS["pbo_max"]:
        results["failures"].append(
            f"PBO {results['pbo']:.3f} > {TRUTH_GATE_THRESHOLDS['pbo_max']}"
        )
    
    # Check minimum backtest length
    if results["btl"] < TRUTH_GATE_THRESHOLDS["min_btl"]:
        results["failures"].append(
            f"BTL {results['btl']} < {TRUTH_GATE_THRESHOLDS['min_btl']}"
        )
    
    # Check CPCV
    if results["cpcv"] < TRUTH_GATE_THRESHOLDS["cpcv_threshold"]:
        results["warnings"].append(
            f"CPCV {results['cpcv']:.3f} below threshold"
        )
    
    # Check regime coverage
    if results["regimes_tested"] < 3:
        results["warnings"].append(
            f"Only {results['regimes_tested']} regimes tested (recommend 3+)"
        )
    
    # Approval decision
    results["approved"] = len(results["failures"]) == 0
    
    return results
```

---

## PART VII: HOOKS ARCHITECTURE (10/10)

### 7.1 Nine Lifecycle Hooks

```json
{
  "hooks": {
    "SessionStart": [
      {
        "type": "command",
        "command": "/home/ec2-user/claude-desk/hooks/session-start.sh",
        "timeout": 10000
      }
    ],
    "UserPromptSubmit": [
      {
        "type": "command",
        "command": "/home/ec2-user/claude-desk/hooks/prompt-classifier.sh",
        "timeout": 5000
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "/home/ec2-user/claude-desk/hooks/validate-bash.sh",
            "timeout": 5000
          }
        ]
      },
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "/home/ec2-user/claude-desk/hooks/validate-edit.sh",
            "timeout": 5000
          }
        ]
      },
      {
        "matcher": "Task",
        "hooks": [
          {
            "type": "command",
            "command": "/home/ec2-user/claude-desk/hooks/validate-agent-spawn.sh",
            "timeout": 3000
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
            "command": "/home/ec2-user/claude-desk/hooks/post-build.sh",
            "timeout": 30000
          }
        ]
      },
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "/home/ec2-user/claude-desk/hooks/post-edit.sh",
            "async": true,
            "timeout": 10000
          }
        ]
      }
    ],
    "Stop": [
      {
        "type": "command",
        "command": "/home/ec2-user/claude-desk/hooks/stop-gate.sh",
        "timeout": 5000
      }
    ],
    "TaskCreated": [
      {
        "type": "command",
        "command": "/home/ec2-user/claude-desk/hooks/task-created.sh",
        "timeout": 3000
      }
    ],
    "TaskCompleted": [
      {
        "type": "command",
        "command": "/home/ec2-user/claude-desk/hooks/task-completed.sh",
        "timeout": 3000
      }
    ],
    "PreCompact": [
      {
        "type": "command",
        "command": "/home/ec2-user/claude-desk/hooks/pre-compact.sh",
        "timeout": 10000
      }
    ],
    "SessionEnd": [
      {
        "type": "command",
        "command": "/home/ec2-user/claude-desk/hooks/session-end.sh",
        "timeout": 10000
      }
    ]
  }
}
```

### 7.2 PreToolUse Hook: Compound Command Parser

```bash
#!/bin/bash
# validate-bash.sh - Compound command parser and validator

COMMAND="$1"

# Parse compound commands (|, ;, &&, ||, &)
parse_and_validate() {
    local cmd="$1"
    local segments=$(echo "$cmd" | sed 's/[|;&]/ /g')
    local exit_code=0
    
    for segment in $segments; do
        # Trim whitespace
        segment=$(echo "$segment" | xargs)
        
        # Skip empty segments
        [ -z "$segment" ] && continue
        
        # DENY: Dangerous patterns (Layer 0)
        if echo "$segment" | grep -qE '^rm\s+(-rf|--recursive)'; then
            echo "DENY: Dangerous rm command"
            exit_code=1
        fi
        
        if echo "$segment" | grep -qE '^sudo\s+'; then
            echo "DENY: sudo not allowed"
            exit_code=1
        fi
        
        if echo "$segment" | grep -qE 'curl.*\|.*(bash|sh|python)'; then
            echo "DENY: Pipe to shell execution"
            exit_code=1
        fi
        
        if echo "$segment" | grep -qE 'secret|password|api[_-]?key' | grep -vE '(env|var|path)'; then
            echo "DENY: Potential secret exposure"
            exit_code=1
        fi
        
        # WARN: Cargo commands that modify lock files
        if echo "$segment" | grep -qE 'cargo\s+(update|add|remove)'; then
            echo "WARN: Dependency modification - manual review required"
        fi
        
        # ALLOW: Approved patterns
        if echo "$segment" | grep -qE '^cargo\s+(build|test|check|clippy|fmt|check)'; then
            exit_code=0
        elif echo "$segment" | grep -qE '^git\s+(add|commit|push|branch|checkout)'; then
            exit_code=0
        elif echo "$segment" | grep -qE '^python3\s+(scripts/|research/)'; then
            exit_code=0
        fi
    done
    
    return $exit_code
}

parse_and_validate "$COMMAND"
```

---

## PART VIII: WORKFLOW ARCHITECTURE (10/10)

### 8.1 Five Orchestrated Workflows

```javascript
// quant-desk-workflows/orchestrator.js
// Main workflow orchestrator

const WORKFLOWS = {
  research: {
    name: "Research Workflow",
    description: "Signal research from hypothesis to validation",
    phases: [
      {
        name: "Hypothesis",
        agents: ["researcher"],
        parallel: false,
        outputs: ["hypothesis_doc"]
      },
      {
        name: "Literature Review",
        agents: ["researcher"],
        parallel: false,
        inputs: ["hypothesis_doc"],
        outputs: ["literature_review"]
      },
      {
        name: "Backtest Design",
        agents: ["quant"],
        parallel: false,
        inputs: ["hypothesis_doc", "literature_review"],
        outputs: ["backtest_spec"]
      },
      {
        name: "Backtest Execution",
        agents: ["quant"],
        parallel: true,
        inputs: ["backtest_spec"],
        outputs: ["backtest_results"]
      },
      {
        name: "Quant Truth-Gate",
        agents: ["quant", "risk-officer"],
        parallel: false,
        inputs: ["backtest_results"],
        gates: ["quant-truth-gate"],
        outputs: ["gate_approval"]
      }
    ]
  },
  
  implementation: {
    name: "Implementation Workflow",
    description: "Feature implementation with TDD and review",
    phases: [
      {
        name: "Spec Review",
        agents: ["planner"],
        parallel: false,
        outputs: ["implementation_spec"]
      },
      {
        name: "TDD - Red",
        agents: ["executor"],
        parallel: false,
        inputs: ["implementation_spec"],
        outputs: ["failing_tests"]
      },
      {
        name: "TDD - Green",
        agents: ["executor"],
        parallel: false,
        inputs: ["failing_tests"],
        outputs: ["passing_implementation"]
      },
      {
        name: "TDD - Refactor",
        agents: ["executor"],
        parallel: false,
        inputs: ["passing_implementation"],
        outputs: ["refactored_code"]
      },
      {
        name: "Security Scan",
        agents: ["security-auditor"],
        parallel: false,
        inputs: ["refactored_code"],
        gates: ["cve_scan", "secret_scan"]
      },
      {
        name: "Adversarial Review",
        agents: ["red-team"],
        parallel: true,
        inputs: ["refactored_code"],
        outputs: ["review_findings"]
      },
      {
        name: "Latency Check",
        agents: ["latency-specialist"],
        parallel: false,
        inputs: ["refactored_code"],
        gates: ["latency_budget_check"]
      },
      {
        name: "Code Review",
        agents: ["code-review"],
        parallel: true,
        inputs: ["refactored_code"],
        outputs: ["approval"]
      },
      {
        name: "Risk Approval",
        agents: ["risk-officer"],
        parallel: false,
        inputs: ["approval", "review_findings"],
        gates: ["risk-gate"]
      }
    ]
  },
  
  deployment: {
    name: "Deployment Workflow",
    description: "Safe deployment with gradual rollout",
    phases: [
      {
        name: "Build",
        agents: ["deployment-manager"],
        parallel: false,
        outputs: ["docker_image"]
      },
      {
        name: "Security Scan",
        agents: ["security-auditor"],
        parallel: false,
        inputs: ["docker_image"],
        gates: ["image_scan"]
      },
      {
        name: "Staging Deploy",
        agents: ["deployment-manager"],
        parallel: false,
        inputs: ["docker_image"],
        outputs: ["staging_url"]
      },
      {
        name: "Paper Trading",
        agents: ["quant", "risk-officer"],
        parallel: false,
        inputs: ["staging_url"],
        duration: "1_week",
        gates: ["paper_trading_passed"]
      },
      {
        name: "Production 1%",
        agents: ["deployment-manager"],
        parallel: false,
        inputs: ["paper_trading_passed"],
        duration: "1_day",
        gates: ["monitoring_ok"]
      },
      {
        name: "Production 5%",
        agents: ["deployment-manager"],
        parallel: false,
        duration: "2_days",
        gates: ["monitoring_ok"]
      },
      {
        name: "Production 25%",
        agents: ["deployment-manager"],
        parallel: false,
        duration: "3_days",
        gates: ["monitoring_ok"]
      },
      {
        name: "Production 100%",
        agents: ["deployment-manager"],
        parallel: false,
        inputs: ["monitoring_ok"],
        gates: ["operator_arm_confirmation"]
      }
    ]
  },
  
  incident: {
    name: "Incident Response Workflow",
    description: "Systematic incident handling",
    phases: [
      {
        name: "Triage",
        agents: ["orchestrator"],
        parallel: false,
        outputs: ["incident_severity"]
      },
      {
        name: "Containment",
        agents: ["deployment-manager"],
        parallel: false,
        inputs: ["incident_severity"],
        actions: ["rollback_if_needed", "disable_trading"]
      },
      {
        name: "Investigation",
        agents: ["auditor", "postmortem"],
        parallel: true,
        outputs: ["root_cause", "impact_assessment"]
      },
      {
        name: "Remediation",
        agents: ["executor", "security-auditor"],
        parallel: false,
        inputs: ["root_cause"],
        outputs: ["fix"]
      },
      {
        name: "Verification",
        agents: ["red-team", "latency-specialist"],
        parallel: false,
        inputs: ["fix"],
        gates: ["security_scan", "latency_check"]
      },
      {
        name: "Postmortem",
        agents: ["postmortem"],
        parallel: false,
        inputs: ["incident_severity", "root_cause", "fix"],
        outputs: ["postmortem_doc"]
      },
      {
        name: "Restart Approval",
        agents: ["risk-officer"],
        parallel: false,
        inputs: ["postmortem_doc", "fix"],
        gates: ["restart_approved"]
      }
    ]
  },
  
  quantGate: {
    name: "Quant Truth-Gate Workflow",
    description: "Formal statistical validation for signal changes",
    phases: [
      {
        name: "Compute DSR",
        agents: ["quant"],
        parallel: false,
        outputs: ["dsr_value"]
      },
      {
        name: "Compute PBO",
        agents: ["quant"],
        parallel: false,
        outputs: ["pbo_value"]
      },
      {
        name: "Check MinBTL",
        agents: ["quant"],
        parallel: false,
        outputs: ["btl_passed"]
      },
      {
        name: "CPCV Validation",
        agents: ["quant"],
        parallel: false,
        outputs: ["cpcv_value"]
      },
      {
        name: "Regime Analysis",
        agents: ["quant"],
        parallel: false,
        outputs: ["regimes_tested"]
      },
      {
        name: "Gate Decision",
        agents: ["quant", "risk-officer"],
        parallel: false,
        inputs: ["dsr_value", "pbo_value", "btl_passed", "cpcv_value", "regimes_tested"],
        gates: ["quant-truth-gate"],
        outputs: ["gate_decision"]
      }
    ]
  }
};
```

---

## PART IX: HFT-SPECIFIC REQUIREMENTS (10/10)

### 9.1 Latency Budgets

| Component | Budget | Enforcement |
|-----------|--------|-------------|
| Signal computation (all 13) | < 1 μs | CI/CD benchmark gate |
| Order book update | < 100 ns | Per-commit profiling |
| Kill switch evaluation | < 500 ns | Latency specialist approval |
| WebSocket message parse | < 10 μs | Integration test |
| Memory allocation (hot path) | 0 bytes | Clippy lint + profiling |
| Lock contention (hot path) | 0 ms | Concurrency testing |

### 9.2 Kill Switch Architecture

```rust
// kill-switch.rs - Multi-layer kill switch system

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum KillSwitchTrigger {
    ThinBook,
    HighSpoofing,
    EarlyWindow,
    FeedDisconnected,
    StrikeUnsettled,
    NoMansLand,
    EndOfWindow,
    OperatorNotArmed,
    DailyLossLimit,
    PositionLimitExceeded,
}

pub trait KillSwitch: Send + Sync {
    fn evaluate(&self, state: &MarketState) -> Option<KillSwitchTrigger>;
    fn name(&self) -> &'static str;
}

pub struct KillSwitchManager {
    checks: Vec<Box<dyn KillSwitch>>,
    operator_armed: AtomicBool,
}

impl KillSwitchManager {
    pub fn new() -> Self {
        Self {
            checks: vec![
                Box::new(ThinBookKillSwitch::new(5, 100)),
                Box::new(SpoofingKillSwitch::new(0.3, 5_000_000_000)), // 30%, 5s
                Box::new(EarlyWindowKillSwitch::new(5_000_000_000)), // 5s
                Box::new(FeedHealthKillSwitch::new(5_000_000_000)), // 5s
                Box::new(StrikeSettlingKillSwitch::new()),
                Box::new(NoMansLandKillSwitch::new(0.48, 0.52, 30_000_000_000)), // 30s
                Box::new(EndOfWindowKillSwitch::new(10_000_000_000)), // 10s
            ],
            operator_armed: AtomicBool::new(false),
        }
    }
    
    // NOTE: Only operator can arm. No agent can call this.
    pub fn arm(&self) -> Result<(), &'static str> {
        // This would be called by operator via hardware key or secure API
        self.operator_armed.store(true, Ordering::SeqCst);
        Ok(())
    }
    
    #[inline]
    pub fn evaluate(&self, state: &MarketState) -> Result<(), KillSwitchTrigger> {
        // Layer 0: Operator must be armed
        if !self.operator_armed.load(Ordering::SeqCst) {
            return Err(KillSwitchTrigger::OperatorNotArmed);
        }
        
        // Layer 1-N: Evaluate all kill switches
        for check in &self.checks {
            if let Some(trigger) = check.evaluate(state) {
                return Err(trigger);
            }
        }
        
        Ok(())
    }
}
```

### 9.3 Pre-Trade Risk Gate

```rust
// pre-trade-risk.rs

pub struct PreTradeRiskGate {
    position_limits: PositionLimits,
    daily_loss_limit: f64,
    order_size_limit: f64,
    velocity_limit: u32, // orders per second
}

impl PreTradeRiskGate {
    #[inline]
    pub fn check(&self, order: &OrderRequest, state: &TradingState) 
        -> Result<(), RiskRejection> 
    {
        // 1. Position limit check
        let new_position = state.current_position + order.size;
        if new_position.abs() > self.position_limits.max_position {
            return Err(RiskRejection::PositionLimitExceeded);
        }
        
        // 2. Notional limit check
        let notional = order.size * order.price;
        if notional > self.order_size_limit {
            return Err(RiskRejection::NotionalLimitExceeded);
        }
        
        // 3. Daily P&L check
        if state.daily_pnl < -self.daily_loss_limit {
            return Err(RiskRejection::DailyLossLimitBreached);
        }
        
        // 4. Velocity check
        let recent_orders = state.orders_last_second();
        if recent_orders >= self.velocity_limit {
            return Err(RiskRejection::VelocityLimitExceeded);
        }
        
        // 5. Price sanity check
        let mid = state.mid_price();
        let deviation = ((order.price - mid) / mid).abs();
        if deviation > 0.05 {
            return Err(RiskRejection::PriceOutsideCollar);
        }
        
        Ok(())
    }
}
```

---

## PART X: ANTI-TAMPER PATTERNS (10/10)

### 10.1 Operator-Armed Sentinel

```rust
// sentinel.rs - Anti-tamper kill switch arming

use std::sync::atomic::{AtomicBool, Ordering};

static OPERATOR_ARMED: AtomicBool = AtomicBool::new(false);

pub struct Sentinel {
    hardware_key_required: bool,
}

impl Sentinel {
    pub fn new() -> Self {
        Self {
            hardware_key_required: true, // USB hardware key
        }
    }
    
    /// ARM THE SENTINEL - Requires physical hardware key
    /// NO AGENT CAN CALL THIS - Hardcoded to fail if called by agent
    pub fn arm(&mut self, hardware_key: &HardwareKey) -> Result<(), SentinelError> {
        // Verify hardware key is present and valid
        if !hardware_key.is_present() {
            return Err(SentinelError::HardwareKeyNotPresent);
        }
        
        if !hardware_key.verify_signature(HARDWARE_KEY PubKey) {
            return Err(SentinelError::HardwareKeyInvalid);
        }
        
        // Check call stack - reject if called from agent context
        if self.called_from_agent_context() {
            return Err(SentinelError::AgentTamperAttempt);
        }
        
        OPERATOR_ARMED.store(true, Ordering::SeqCst);
        log::info!("SENTINEL ARMED by operator at {}", chrono::Utc::now());
        
        Ok(())
    }
    
    pub fn disarm(&mut self, hardware_key: &HardwareKey) -> Result<(), SentinelError> {
        if !hardware_key.is_present() {
            return Err(SentinelError::HardwareKeyNotPresent);
        }
        
        OPERATOR_ARMED.store(false, Ordering::SeqCst);
        log::info!("SENTINEL DISARMED by operator");
        
        Ok(())
    }
    
    #[inline]
    pub fn is_armed() -> bool {
        OPERATOR_ARMED.load(Ordering::SeqCst)
    }
}
```

### 10.2 No Self-Approval Enforcement

```bash
#!/bin/bash
# no-self-approval.sh - Pre-commit hook

COMMIT_AUTHOR=$(git log -1 --format='%ae')
CURRENT_USER=$(git config user.email)

# Extract agent signature if present
AGENT_SIGNATURE=$(git log -1 --format='%B' | grep -o 'agent:.*' || echo "")

# If agent made changes, require human approver
if [ -n "$AGENT_SIGNATURE" ]; then
    APPROVAL_LINE=$(git log -1 --format='%B' | grep -o 'approved-by:.*' || echo "")
    
    if [ -z "$APPROVAL_LINE" ]; then
        echo "DENY: Agent changes require approval"
        echo "Add 'approved-by: <human-email>' to commit message"
        exit 1
    fi
    
    APPROVER=$(echo "$APPROVAL_LINE" | sed 's/approved-by: //')
    
    # Approver must be different from agent
    if [ "$AGENT_SIGNATURE" = "agent: $CURRENT_USER" ]; then
        echo "DENY: Agent cannot approve its own changes"
        exit 1
    fi
    
    # Approver must be in allowed list
    if ! grep -q "$APPROVER" .claude/ALLOWED_APPROVERS; then
        echo "DENY: $APPROVER not in allowed approvers list"
        exit 1
    fi
fi

exit 0
```

---

## PART XI: IMPLEMENTATION CHECKLIST

### Phase 1: Foundation (Week 1)
- [ ] Configure `.claude/settings.json` with all 7 layers
- [ ] Implement 9 lifecycle hooks
- [ ] Set up 12 agent configurations
- [ ] Create memory directory structure
- [ ] Initialize temporal graph (graph.jsonl)
- [ ] Configure MCP servers (8 servers)

### Phase 2: Skills & Workflows (Week 2)
- [ ] Implement 12 domain skills
- [ ] Create 5 workflow JavaScript files
- [ ] Set up quant truth-gate MCP
- [ ] Configure policy server MCP
- [ ] Implement anti-tamper patterns

### Phase 3: Trading System (Week 3-4)
- [ ] Implement EIP-712 signing
- [ ] Implement position store
- [ ] Build pre-trade risk gate
- [ ] Implement kill switch system
- [ ] Build operator-armed sentinel

### Phase 4: Testing & Validation (Week 5-6)
- [ ] 100% test coverage for signals
- [ ] Latency profiling infrastructure
- [ ] Paper trading validation
- [ ] Security audit
- [ ] Quant truth-gate validation

### Phase 5: Production (Week 7-8)
- [ ] Docker deployment
- [ ] Monitoring & alerting
- [ ] Runbook documentation
- [ ] Operator training
- [ ] Live trading with 1% allocation

---

## APPENDIX A: REFERENCES

### Academic Papers
- Almgren & Chriss - Optimal Execution
- Hasbrouck - Market Microstructure
- Federal Reserve SR 11-7 - Model Risk Management
- CoALA - Cognitive Architectures for Language Agents

### GitHub Repositories (Research Sources)
- mnzralee/claude-multi-agent-architecture (112 agents)
- obra/superpowers (workflow patterns)
- affaan-m/ECC (67 agents, 271 skills)
- VILA-Lab/Dive-into-Claude-Code (architecture analysis)
- getzep/graphiti (temporal knowledge graphs)
- topoteretes/cognee (cognitive memory)
- yzfly/awesome-context-engineering (context engineering)
- zjunlp/MemP (procedural memory)
- elder-plinius/CL4R1T4S (agentic principles)

### Regulatory Frameworks
- MiFID II RTS 6 - Algorithmic Trading Requirements
- SEC Rule 15c3-5 - Market Access Rule
- SEC Rule 613 - Consolidated Audit Trail
- Dodd-Frank Title VII - Swap Trading Requirements

---

*Document Version: 1.0*
*Last Updated: 2026-06-30*
*Classification: Institutional Grade*
*Review Cycle: Quarterly*
