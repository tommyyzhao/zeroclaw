# Multi-Agent Architecture & OpenFang "Hands" Feasibility Research

**Date:** 2026-03-04
**Status:** Research / Proposal (not a runtime-contract doc)
**Scope:** Investigate ZeroClaw's existing multi-agent capabilities and whether
OpenFang's "Hands" concept can be built on top of them.

---

## 1. ZeroClaw Multi-Agent Architecture Today

ZeroClaw already supports three distinct multi-agent communication patterns,
each at a different level of coupling and autonomy.

### 1.1 Pattern A — Synchronous Delegation (`delegate` tool)

**File:** `src/tools/delegate.rs`

One agent hands off a task to a **pre-configured named delegate agent** and
blocks until the delegate completes and returns a result.

- Delegates are declared in `config.toml` under `[agents]`.
- Each delegate has its own `provider`, `model`, `system_prompt`, `temperature`,
  `allowed_tools`, `max_iterations`, and `max_depth` (recursion limit, default 3).
- When `agentic = true`, the delegate runs its own tool-call loop and can invoke
  any tool in its allowlist.
- The caller receives a structured result string when the delegate finishes.

```toml
[agents]
researcher = { provider = "openrouter", model = "...", agentic = false }
coder      = { provider = "ollama",     model = "llama3", agentic = true,
               allowed_tools = ["shell", "file_read", "file_write"] }
```

**Characteristics:** synchronous, blocking, recursive depth-limited, config-driven.

### 1.2 Pattern B — Asynchronous Sub-Agent Spawning (`subagent_*` tools)

**Files:** `src/tools/subagent_spawn.rs`, `src/tools/subagent_list.rs`,
`src/tools/subagent_manage.rs`, `src/tools/subagent_registry.rs`

A parent agent launches a delegate agent **in the background** via
`tokio::spawn` and receives a session ID immediately. Separate tools allow
querying status and killing running sub-agents.

- `SubAgentRegistry` is an `Arc<RwLock<HashMap>>` tracking sessions: id,
  agent_name, task, status, timestamps, result, tokio `JoinHandle`.
- Lifecycle: `Running → Completed | Failed | Killed`.
- Concurrent limit: 10 sub-agents (configurable).
- Auto-cleanup of old sessions (1-hour TTL).
- Cancellation via `JoinHandle::abort()`.

**Characteristics:** asynchronous, non-blocking, fire-and-forget with polling,
bounded concurrency, registry-managed.

### 1.3 Pattern C — Inter-Process IPC (`agents_ipc` tools)

**File:** `src/tools/agents_ipc.rs`

Independent ZeroClaw processes on the **same host** discover each other and
exchange messages through a shared SQLite database (WAL mode, 5-second busy
timeout).

Three tables:
| Table | Purpose |
|---|---|
| `agents` | Agent registration (id = SHA256 of workspace path), role, status, heartbeat |
| `messages` | From/to agent, payload, timestamp, read flag |
| `shared_state` | Key-value pairs with owner + timestamp |

Five tools: `agents_list`, `agent_send`, `agent_receive`, `agent_status`,
`shared_state_patch`.

**Characteristics:** decoupled, process-level isolation, polling-based discovery,
no supervisor, no distributed coordination.

### 1.4 In-Memory Coordination Bus

**File:** `src/coordination/mod.rs`

An `InMemoryMessageBus` provides:
- Deterministic ordered message delivery.
- Per-agent inbox model with capacity limits.
- Idempotency guards on message IDs.
- Shared context with versioned entries and correlation tracking.
- Direct messages and broadcast payloads.
- Dead-letter queue for failed deliveries.

### 1.5 What Multi-Agent Does *Not* Have Today

| Gap | Description |
|---|---|
| No supervisor / pool manager | Agents are created/destroyed ad-hoc; no lifecycle orchestrator. |
| No schedule-driven activation | Agents run only when triggered by channel input or explicit delegation. |
| No proactive autonomous loop | The agent loop is reactive — it processes incoming messages. |
| No compiled-in operational playbooks | System prompts are config strings, not structured multi-phase SOPs. |
| No domain-knowledge injection system | No equivalent of structured skill documents loaded per capability. |
| No manifest signing / tamper verification | Agent configs are plain TOML; no cryptographic integrity chain. |

---

## 2. OpenFang "Hands" — Concept Summary

OpenFang (by RightNow-AI, launched 2026-02-24, v0.1.0) is a Rust-based "Agent
Operating System" (~137k lines, 14 crates, single ~32MB binary).

### 2.1 Three-Tier Capability Hierarchy

```
Hands   (proactive, scheduled, autonomous, multi-stage workflows)
  │
  ▼  invoke
Agents  (reactive, conversational, prompt-driven)
  │
  ▼  invoke
Tools   (passive primitives, sandboxed execution)
```

- **Tools** — 38 built-in primitives (search, file I/O, Docker, TTS, etc.).
  Passive; invoked by higher tiers.
- **Agents** — 30 conversational assistants. Reactive; require user prompts.
- **Hands** — 7 autonomous capability packages. Proactive; run on schedules,
  execute complete multi-stage pipelines, make decisions, recover from errors,
  and report results — all without user prompting.

### 2.2 Hand Definition (Three Components)

Each Hand is defined by three artifacts, compiled into the binary:

1. **`HAND.toml`** — Declarative manifest: required tools, user-configurable
   settings, dashboard metrics, system requirements.
2. **Operational Runbook (system prompt)** — Multi-phase playbook (500+ words)
   with procedures, decision trees, error recovery, and quality gates.
3. **`SKILL.md`** — Domain expertise document injected at runtime: best
   practices, evaluation criteria, known pitfalls.

### 2.3 Built-In Hands

| Hand | Function |
|---|---|
| Lead | Daily prospect discovery, enrichment, ICP scoring |
| Researcher | Cross-source evaluation (CRAAP method), cited reports |
| Collector | OSINT monitoring, sentiment tracking |
| Predictor | Superforecasting with Brier score calibration |
| Clip | Long-form video → short clips with captions |
| Twitter | Social content management with engagement workflows |
| Browser | Web automation with mandatory purchase approval gates |

### 2.4 Lifecycle Management

```
openfang hand activate <name>     # Start autonomous operation
openfang hand deactivate <name>   # Stop
openfang hand pause <name>        # Suspend without losing state
openfang hand resume <name>       # Resume
openfang hand status <name>       # Check progress
openfang hand list                # Show all available Hands
```

### 2.5 What Problems Hands Solve

1. **Reactivity gap** — Agents wait for prompts; Hands run autonomously on
   schedules.
2. **Behavioral drift** — Compiled-in manifests resist config drift and prompt
   injection.
3. **Operational completeness** — A Hand bundles the entire SOP (pipeline,
   branching, recovery, quality gates), not just a tool on a timer.
4. **Domain expertise** — `SKILL.md` injects structured specialist knowledge
   beyond the LLM's general training.
5. **Granular security** — Per-Hand tool permissions and approval gates for
   sensitive operations.

---

## 3. Feasibility: Building Hands on ZeroClaw

### 3.1 Architectural Alignment

ZeroClaw's trait-driven, factory-registered, config-first architecture is
**structurally well-suited** for a Hands-like extension. The mapping is
surprisingly direct:

| OpenFang Concept | ZeroClaw Equivalent / Extension Point |
|---|---|
| Hand trait / interface | New `Hand` trait in `src/hands/traits.rs` |
| `HAND.toml` manifest | TOML section in config schema (`[hands.<name>]`) |
| Operational runbook | Structured `HandRunbook` loaded from file or config |
| `SKILL.md` domain knowledge | Loaded as context documents, injected into provider calls |
| Tool invocation | Existing `Tool` trait + `allowed_tools` filtering |
| Lifecycle management | New `HandManager` with activate/deactivate/pause/resume |
| Schedule-driven activation | `tokio::time` or cron-like scheduler integration |
| Dashboard / metrics | Existing `Observer` trait + new Hand-specific events |
| Security boundaries | Existing `SecurityPolicy` + per-Hand tool allowlists |
| Agent delegation | Existing `delegate` tool or `subagent_spawn` |

### 3.2 Proposed `Hand` Trait

```rust
// src/hands/traits.rs

#[async_trait]
pub trait Hand: Send + Sync {
    /// Unique identifier (lowercase, stable, user-facing).
    fn name(&self) -> &str;

    /// Human-readable description for CLI/dashboard.
    fn description(&self) -> &str;

    /// Tool names this Hand requires.
    fn required_tools(&self) -> &[&str];

    /// The structured operational runbook (multi-phase SOP).
    fn runbook(&self) -> &HandRunbook;

    /// Optional domain-knowledge document.
    fn skill_document(&self) -> Option<&str> { None }

    /// Execute one cycle of the Hand's autonomous workflow.
    /// Called by the scheduler on each activation tick.
    async fn execute_cycle(
        &self,
        ctx: &HandContext,
    ) -> Result<HandCycleResult>;

    /// Called when the Hand is activated. Setup, state restoration.
    async fn on_activate(&self, ctx: &HandContext) -> Result<()> {
        Ok(())
    }

    /// Called when the Hand is deactivated. Cleanup, state persistence.
    async fn on_deactivate(&self, ctx: &HandContext) -> Result<()> {
        Ok(())
    }

    /// Health check for dashboard reporting.
    async fn health_check(&self) -> Result<HandHealth>;
}
```

### 3.3 Proposed Module Layout

```
src/hands/
├── traits.rs        # Hand trait, HandRunbook, HandContext, HandCycleResult
├── mod.rs           # Factory registration, re-exports
├── manager.rs       # HandManager: lifecycle (activate/deactivate/pause/resume)
├── scheduler.rs     # Cron/interval scheduler driving execute_cycle()
├── runbook.rs       # HandRunbook parser (TOML phases, decision trees)
└── built_in/        # Built-in Hand implementations
    ├── mod.rs
    └── ...
```

### 3.4 Config Schema Extension

```toml
[hands.researcher]
enabled = true
schedule = "0 */6 * * *"          # Every 6 hours (cron syntax)
provider = "anthropic"
model = "claude-sonnet-4-20250514"
allowed_tools = ["web_search", "file_read", "file_write", "memory_store"]
runbook_path = "hands/researcher/runbook.toml"
skill_path = "hands/researcher/SKILL.md"
max_iterations_per_cycle = 50
approval_required_tools = ["shell"]  # Gate sensitive tools

[hands.researcher.settings]         # Hand-specific user config
output_format = "markdown"
max_sources = 10
```

### 3.5 Lifecycle Integration

The `HandManager` would integrate with existing ZeroClaw infrastructure:

```
CLI (zeroclaw hand activate researcher)
  │
  ▼
HandManager
  ├── Loads Hand config from schema
  ├── Resolves provider via existing factory
  ├── Filters tools via existing SecurityPolicy + allowed_tools
  ├── Loads runbook + skill document
  ├── Spawns scheduler task (tokio::spawn)
  │     └── On each tick: Hand::execute_cycle(ctx)
  │           ├── Builds message with runbook phase + skill context
  │           ├── Calls provider.chat() / provider.chat_with_tools()
  │           ├── Runs tool-call loop (reuses agent/loop_ logic)
  │           ├── Persists state to Memory backend
  │           └── Emits events to Observer
  ├── Tracks state in SubAgentRegistry (or new HandRegistry)
  └── Exposes status via CLI + IPC tools
```

### 3.6 Key Reusable Components

These existing ZeroClaw subsystems require **zero modification** to support
Hands:

| Component | Reuse |
|---|---|
| `Provider` trait + factories | Hand gets its own provider instance from config |
| `Tool` trait + factories | Hand receives filtered tool set |
| `SecurityPolicy` | Enforced per-tool at execution time |
| `Memory` trait | Persist Hand state between cycles |
| `Observer` trait | Emit Hand lifecycle and progress events |
| `run_tool_call_loop()` | Core agentic loop, already generic |
| `SubAgentRegistry` | Track running Hand sessions (or derive `HandRegistry`) |
| Config schema (`serde` + TOML) | Extend with `[hands]` section |
| CLI command routing | Add `hand` subcommand alongside existing ones |

### 3.7 What Needs to Be Built New

| Component | Effort | Notes |
|---|---|---|
| `Hand` trait + types | Small | Trait definition, context structs, result types |
| `HandManager` | Medium | Lifecycle state machine (Active/Paused/Stopped) |
| `HandScheduler` | Small | Cron parser + `tokio::time` interval loop |
| `HandRunbook` parser | Medium | Multi-phase SOP structure from TOML |
| Skill document loader | Small | Read markdown, inject into provider context |
| CLI `hand` subcommand | Small | activate/deactivate/pause/resume/status/list |
| Config schema extension | Small | `[hands.<name>]` section in schema.rs |
| Factory registration | Small | Register built-in Hands in `src/hands/mod.rs` |

**Estimated total:** ~1,500–2,500 lines of new Rust code, primarily in a new
`src/hands/` module. No cross-cutting rewrites needed.

### 3.8 What ZeroClaw Hands Would *Not* Need from OpenFang

| OpenFang Feature | ZeroClaw Position |
|---|---|
| WASM sandbox for tools | ZeroClaw uses SecurityPolicy + OS-level isolation; WASM is not needed unless threat model changes |
| Ed25519 manifest signing | Useful for marketplace distribution; not needed for local Hands |
| Compiled-in artifacts | ZeroClaw's config-driven approach is more flexible; compile-time rigidity trades flexibility for tamper resistance |
| FangHub marketplace | Out of scope for initial implementation |
| 14-crate workspace | ZeroClaw's single-crate design is simpler; `src/hands/` module is sufficient |

---

## 4. Comparison: ZeroClaw Hands vs. OpenFang Hands

| Dimension | OpenFang | ZeroClaw (proposed) |
|---|---|---|
| Definition | Compiled into binary (HAND.toml + runbook + SKILL.md) | Config-driven (TOML + file paths), hot-reloadable |
| Scheduling | Built-in cron | `tokio::time` + cron parser |
| Tool access | WASM-sandboxed | SecurityPolicy-gated, OS-isolated |
| Domain knowledge | `SKILL.md` compiled in | Loaded from file path at activation time |
| Lifecycle | CLI activate/deactivate/pause/resume | Same CLI surface, backed by HandManager |
| Security | 16-layer stack including manifest signing | Existing SecurityPolicy + per-Hand allowlists |
| Agent coordination | Hands invoke tools and agents downward | Hands can use delegate/subagent/IPC tools |
| State persistence | Not documented | Existing Memory trait (SQLite, markdown, postgres, qdrant) |
| Extensibility | Custom Hands via HAND.toml | Custom Hands via `Hand` trait implementation + factory registration |
| Maturity | v0.1.0, no production deployments | Would build on proven, tested subsystems |

---

## 5. Risks and Open Questions

1. **Schedule reliability** — Long-running Hands need robust error recovery and
   restart semantics. The agent loop today assumes short-lived interactions.
2. **Resource management** — Multiple Hands running concurrently consume
   provider API credits and system resources. Need budget/rate controls per Hand.
3. **State management** — Hands that run across many cycles need durable,
   versioned state. The Memory trait supports this but patterns need validation.
4. **Observability** — Dashboard/reporting for autonomous Hands is more critical
   than for interactive agents. Observer trait needs Hand-specific event types.
5. **Testing** — Autonomous scheduled workflows are harder to test
   deterministically than request/response patterns.
6. **Scope creep** — Hands blur the line between "agent runtime" and "workflow
   orchestration engine." Keep initial scope narrow (YAGNI).

---

## 6. Recommendation

**Yes, Hands can be built on ZeroClaw, and the architecture actively supports
it.**

ZeroClaw's trait-driven, factory-registered, config-first design means a Hands
implementation would be a **natural extension** rather than an architectural
deviation. The core agent loop, provider abstraction, tool system, security
policy, memory backend, and observer infrastructure are all directly reusable.

**Suggested approach:**

1. Start with a minimal `Hand` trait + `HandManager` + cron scheduler.
2. Implement one proof-of-concept Hand (e.g., a Researcher that runs periodic
   web searches and stores findings).
3. Validate the lifecycle (activate → execute cycles → pause → resume →
   deactivate) end-to-end.
4. Iterate on runbook structure and skill-document injection based on real usage.
5. Defer marketplace, manifest signing, and WASM sandboxing until needed.

This follows ZeroClaw's own principles: KISS, YAGNI, rule-of-three, and
trait-driven extensibility.
