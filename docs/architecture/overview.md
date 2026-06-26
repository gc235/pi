# Pi Architecture Overview

Pi is a TypeScript monorepo implementing an extensible terminal-based coding agent. This document provides a high-level map of the system, its design principles, and how the four packages fit together.

## Design Philosophy

1. **Layered architecture with clear boundaries.** Each package has a well-defined responsibility and dependency direction. Upper layers depend on lower layers; circular dependencies are absent.
2. **Separation of protocol (types) from mechanics (implementations).** Type-only imports from `@earendil-works/pi-ai` keep the contract stable while implementations are tree-shakeable.
3. **Extension-first extensibility.** The coding agent is intentionally thin at its core; nearly all behavior (tools, UI, commands, event hooks) is injected through TypeScript extensions.
4. **Unified multi-provider LLM abstraction.** One model type, one context shape, one event-based stream protocol across 30+ providers and 9 API protocol families.
5. **Pure-function loop with stateful wrapper.** The core loop functions (`runAgentLoop`/`runAgentLoopContinue`) are pure async functions. The `Agent` class wraps them with state management (tools, messages, queues) and lifecycle control. Session persistence and UI rendering live in `packages/coding-agent`.

## Package Map

```
packages/
├── ai/              @earendil-works/pi-ai         Unified multi-provider LLM API
├── agent/           @earendil-works/pi-agent-core  Agent runtime loop + compaction
├── tui/             @earendil-works/pi-tui          Terminal UI with differential rendering
└── coding-agent/    @earendil-works/pi-coding-agent  Interactive CLI application
```

### Dependency Direction

```
coding-agent  ──depends on──>  agent, ai, tui
       │
agent         ──depends on──>  ai
tui           (zero deps, self-contained)
ai            (zero internal deps; uses node:http, SDKs)
```

- `ai` has no internal deps except Node.js built-ins and provider SDKs.
- `agent` depends only on `ai` (types + stream functions).
- `tui` is a self-contained terminal rendering library with no project-internal deps.
- `coding-agent` depends on all three: it uses `agent` for the runtime loop, `ai` for model/auth management, and `tui` for terminal rendering.

## Layer Diagram

```
┌────────────────────────────────────────────────────────┐
│                 coding-agent (CLI + SDK)                │
│  main.ts ─> modes/ ─> core/ (sessions, extensions,     │
│  tools, settings, compaction)                          │
├────────────────────────────────────────────────────────┤
│  agent (Runtime Loop)         │  tui (Terminal UI)     │
│  Agent, AgentLoop, Compaction  │  TUI, Components,      │
│  Harness, Proxy               │  Keybindings, Images   │
├───────────────────────────────┴────────────────────────┤
│                    ai (LLM API)                         │
│  Models, Providers, APIs, Auth, Types, Utils           │
└────────────────────────────────────────────────────────┘
```

## Runtime Flow (Simplified)

```
User Input  
  │
  ▼
coding-agent/main.ts
  ├─ Parse CLI args, resolve config
  ├─ Create services (auth, models, settings, sessions)
  ├─ Create AgentSession
  └─ Route to mode
       ├─ InteractiveMode  ──── TUI rendering + user interaction
       ├─ PrintMode        ──── JSON/text output
       └─ RpcMode          ──── JSONL stdin/stdout protocol
              │
              ▼
         AgentSession
              │
              ▼
         agent/Agent.prompt() / .continue()
              │
              ▼
         agent/agent-loop.ts
              │
    ┌─────────┼─────────┐
    ▼         ▼         ▼
  Convert    Stream    Execute
  Messages   LLM       Tools
    │         │         │
    │    ai/streamSimple()  │
    │    ai/Models.stream() │
    │    ai/providers/      │
    │    ai/api/            │
    └─────────┴─────────┘
              │
              ▼
         AgentEvent → UI
```

## Key Architectural Concepts

### 1. Unified Message Protocol (`ai`)

All LLM interactions use a single event-based protocol. Every API implementation (`src/api/`) exports `stream()` and `streamSimple()` functions that produce an `AssistantMessageEventStream`. This stream emits granular events (`text_start`, `text_delta`, `thinking_start`, `toolcall_start`, `done`, `error`) and resolves to a complete `AssistantMessage`.

See [Package: AI](package-ai.md) for details.

### 2. Agent Loop (`agent`)

The agent loop is a pure async function (`runAgentLoop` / `runAgentLoopContinue`) that:
- Maintains an inner/outer loop structure (inner: tool calls + steering, outer: follow-up messages)
- Converts `AgentMessage[]` to LLM-compatible `Message[]` at the model boundary
- Executes tool calls sequentially or in parallel with `beforeToolCall`/`afterToolCall` hooks
- Emits lifecycle events (`agent_start`, `turn_start`, `message_start`, `tool_execution_start`, etc.)

See [Package: Agent](package-agent.md) for details.

### 3. Extension System (`coding-agent`)

Extensions are TypeScript modules that hook into the agent lifecycle. They can:
- Register LLM-callable tools (`defineTool()`)
- Subscribe to events (`agent_start`, `turn_end`, `beforeProviderRequest`, `message_end`, etc.)
- Register slash commands, keyboard shortcuts, and CLI flags
- Render custom UI components in the TUI
- Participate in compaction, project trust, and context building

Extensions are loaded from `~/.pi/agent/extensions/` and project-local `extensions/` directories. See [Package: Coding Agent](package-coding-agent.md) for details.

### 4. Session Model

Sessions are persisted as JSONL files (`session.jsonl`) in `~/.pi/agent/sessions/`. Each entry (`SessionEntry`) has a type (`message`, `model_change`, `compaction`, `branch_summary`, `custom`) and a parent-child relationship forming a tree structure. Session branching and navigation enable parallel exploration of different approaches.

### 5. Compaction

When conversations exceed the context window, the compaction system generates structured summaries, preserving file operation tracking across compaction boundaries. Branch summarization compresses diverged conversation branches into single entries for efficient context reuse.

## What Each Package Exports

| Package | Primary Exports |
|---------|----------------|
| `@earendil-works/pi-ai` | `Models`, `Provider`, `Model<T>`, `streamSimple()`, `completeSimple()`, auth primitives, type definitions for messages, contexts, tools, streaming events |
| `@earendil-works/pi-agent-core` | `Agent` class, `agentLoop()`/`agentLoopContinue()`, compaction functions, `StreamFn` type, agent event types |
| `@earendil-works/pi-tui` | `TUI` class, components (`Box`, `Editor`, `Markdown`, `SelectList`, `Input`, ...), keybinding system, terminal image support, fuzzy matching |
| `@earendil-works/pi-coding-agent` | `main()`, `createAgentSession()`, `AgentSession`, extension types, tool definitions, `SessionManager`, `SettingsManager`, `ModelRegistry`, `InteractiveMode` |

## Where to Go Next

- [Package: AI](package-ai.md) — Deep dive into the unified LLM API layer
- [Package: Agent](package-agent.md) — The agent runtime loop and compaction
- [Package: TUI](package-tui.md) — Terminal UI rendering and components
- [Package: Coding Agent](package-coding-agent.md) — The CLI application, extensions, and SDK
- [Data Flow](data-flow.md) — End-to-end data flow through the system
