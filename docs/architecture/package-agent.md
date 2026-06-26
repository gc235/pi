# Package: Agent (`@earendil-works/pi-agent-core`)

The agent package provides the core runtime loop that drives LLM interactions. It is structured as a pure async function with an event-based observer pattern — it owns no state, manages no I/O, and renders no UI. This makes it testable, composable, and embeddable.

See also: [Architecture Overview](overview.md), [Package: AI](package-ai.md), [Package: Coding Agent](package-coding-agent.md).

## Module Map

```
src/
├── types.ts                    Core types (AgentContext, AgentEvent, AgentLoopConfig, etc.)
├── agent.ts                    Agent class (stateful wrapper + lifecycle management)
├── agent-loop.ts              Pure loop functions (runAgentLoop, runAgentLoopContinue)
├── index.ts                   Re-exports agent + loop + harness
├── proxy.ts                   Proxy abstraction for tool execution delegation
├── node.ts                    Node.js environment registration
│
└── harness/                   Testing harness and utilities
    ├── agent-harness.ts       Test harness (faux provider, session setup)
    ├── compaction/            Compaction logic (shared with coding-agent)
    │   ├── compaction.ts      Context compaction algorithms
    │   ├── branch-summarization.ts  Branch summarization
    │   └── utils.ts           Serialization, file operation tracking
    ├── session/               Session storage backends
    │   ├── session.ts         Session interface + factory
    │   ├── jsonl-repo.ts      JSONL file-backed session repository
    │   ├── memory-repo.ts     In-memory session repository (tests)
    │   └── uuid.ts            UUIDv7 generator
    ├── messages.ts            Message construction helpers
    ├── prompt-templates.ts    Template expansion for slash commands
    ├── skills.ts              Skill loading and prompt formatting
    ├── system-prompt.ts       System prompt construction
    └── utils/                 Shell output, truncation
```

## Core Abstractions

### `AgentMessage` — Extended Message Type

Where `@earendil-works/pi-ai` defines `Message` for LLM I/O, the agent layer defines `AgentMessage` for agent-internal use:

```typescript
type AgentMessage = Message | CustomAgentMessages[keyof CustomAgentMessages];
```

`CustomAgentMessages` is an extensible interface using TypeScript declaration merging. Applications extend it to add domain-specific message types (e.g., artifact messages, notifications, status messages) that flow through the agent loop but may not be directly LLM-compatible.

### `AgentContext` — Input to the Loop

```typescript
interface AgentContext {
  systemPrompt: string;
  messages: AgentMessage[];     // Full transcript
  tools?: AgentTool<any>[];     // Available tools
}
```

### `AgentLoopConfig` — Configuration

```typescript
interface AgentLoopConfig extends SimpleStreamOptions {
  model: Model<any>;
  convertToLlm: (messages: AgentMessage[]) => Message[];
  transformContext?: (messages: AgentMessage[]) => Promise<AgentMessage[]>;
  getApiKey?: (provider: string) => Promise<string | undefined>;
  shouldStopAfterTurn?: (context) => boolean | Promise<boolean>;
  prepareNextTurn?: (context) => AgentLoopTurnUpdate | undefined;
  getSteeringMessages?: () => Promise<AgentMessage[]>;
  getFollowUpMessages?: () => Promise<AgentMessage[]>;
  toolExecution?: "sequential" | "parallel";
  beforeToolCall?: (context, signal) => Promise<BeforeToolCallResult | undefined>;
  afterToolCall?: (context, signal) => Promise<AfterToolCallResult | undefined>;
}
```

This config is the extension point for:
- **Message conversion**: Application-specific message types → LLM-compatible messages
- **Context transformation**: Pruning, compaction, injection before each request
- **Dynamic auth**: Per-request API key resolution (critical for OAuth token refresh)
- **Steering/follow-up queues**: User input injection mid-run
- **Tool hooks**: Pre-execution blocking and post-execution result overrides

### `AgentEvent` — Lifecycle Events

```typescript
type AgentEvent =
  | { type: "agent_start" }
  | { type: "agent_end"; messages: AgentMessage[] }
  | { type: "turn_start" }
  | { type: "turn_end"; message; toolResults }
  | { type: "message_start" | "message_update" | "message_end"; message }
  | { type: "tool_execution_start" | "tool_execution_update" | "tool_execution_end"; ... };
```

Events are emitted to subscribers in registration order. `agent_end` is always the final event for a run, but the agent does not become idle until all awaited `agent_end` listeners settle.

## The Agent Loop

### Structure: Nested Loops

The core logic lives in `runLoop()` in `agent-loop.ts`:

```
Outer loop: follow-up messages
  ├─ Inner loop: tool calls + steering
  │   ├─ Drain pendingMessages (initial prompts, steering, follow-up)
  │   ├─ streamAssistantResponse()  ──── LLM call
  │   ├─ If stopReason is error/aborted → emit agent_end, return
  │   ├─ executeToolCalls()        ──── run tools
  │   ├─ apply prepareNextTurn()   ──── model/thinking changes
  │   ├─ check shouldStopAfterTurn()
  │   └─ poll getSteeringMessages()
  └─ When inner loop would stop:
      ├─ poll getFollowUpMessages()
      └─ If messages exist → re-enter inner loop, else → agent_end
```

### Entry Points

```typescript
// Fresh prompt
runAgentLoop(
  prompts: AgentMessage[],        // New user messages
  context: AgentContext,          // Current state snapshot
  config: AgentLoopConfig,       // Configuration
  emit: AgentEventSink,          // Event callback
  signal?: AbortSignal,
  streamFn?: StreamFn,           // Defaults to streamSimple from pi-ai
): Promise<AgentMessage[]>        // Returns only messages added in this run

// Continuation (no new prompt)
runAgentLoopContinue(
  context, config, emit, signal, streamFn?
): Promise<AgentMessage[]>
```

### Message Conversion

The `convertToLlm` callback transforms `AgentMessage[]` → `Message[]` at the LLM call boundary:

```typescript
// Default implementation: filter to standard roles
function defaultConvertToLlm(messages: AgentMessage[]): Message[] {
  return messages.filter(m =>
    m.role === "user" || m.role === "assistant" || m.role === "toolResult"
  );
}
```

Applications override this to handle custom message types (e.g., convert "artifact" messages to text, filter out "notification" messages).

### Tool Execution

Tools can execute in two modes:

- **Sequential**: Each tool call is prepared, executed, and finalized before the next starts. The loop processes them in model-output order.
- **Parallel** (default): Tool calls are prepared sequentially (for `beforeToolCall` hooks), then concurrent execution for tools whose `executionMode` is not `"sequential"`. Completion events (`tool_execution_end`) fire in completion order; result messages are emitted in model-output order to preserve interleaving semantics.

Per-tool `executionMode` override takes precedence over the global config.

#### Tool Execution Hooks

```
prepareToolCall:
  find tool → validate args → beforeToolCall (can block)
    → execute()
    → afterToolCall (can override result)
    → emit tool_execution_end
    → create/emit ToolResultMessage
```

`beforeToolCall` can return `{ block: true, reason: "..." }` to prevent execution and create an error result. `afterToolCall` can replace the result content, details, error flag, or `terminate` hint.

## The `Agent` Class

The `Agent` class in `agent.ts` is a stateful wrapper around the pure loop functions. It:

1. **Owns state**: `systemPrompt`, `model`, `thinkingLevel`, `tools[]`, `messages[]`
2. **Manages queues**: `steeringQueue` and `followUpQueue` for mid-run message injection
3. **Manages lifecycle**: `ActiveRun` with `AbortController`, ensures one run at a time
4. **Dispatches events**: Forwards loop events to subscribers, manages `isStreaming`/`streamingMessage`/`pendingToolCalls` mirrors

```typescript
class Agent {
  prompt(input): Promise<void>;       // Start a new prompt
  continue(): Promise<void>;          // Continue from current state
  steer(message): void;               // Queue mid-run message
  followUp(message): void;            // Queue post-run message
  subscribe(listener): () => void;    // Event subscription
  abort(): void;                      // Cancel current run
  waitForIdle(): Promise<void>;      // Resolve when idle
  reset(): void;                      // Clear all state
}
```

The class enforces single-run semantics: if `prompt()` or `continue()` is called while a run is active, it throws. Use `steer()`/`followUp()` for mid-run messages.

## Event Stream Wrappers

`agentLoop()` and `agentLoopContinue()` are `EventStream`-based wrappers that return an `EventStream<AgentEvent, AgentMessage[]>`:

```typescript
function agentLoop(...): EventStream<AgentEvent, AgentMessage[]>
function agentLoopContinue(...): EventStream<AgentEvent, AgentMessage[]>
```

They resolve when the stream's terminal event (`agent_end`) fires. The callback-based `runAgentLoop`/`runAgentLoopContinue` variants are alternatives for callers that prefer direct `Promise<AgentMessage[]>` return values over `EventStream` consumption.

## Compaction

The compaction module lives in `harness/compaction/` and provides pure algorithm functions exported by `@earendil-works/pi-agent-core`: The `coding-agent` package has its own extended copies that add session-manager integration and extension hooks on top of these primitives.

- **`shouldCompact()`**: Decides if compaction is needed based on token estimates
- **`findCutPoint()`**: Finds the optimal cut point in the message list
- **`prepareCompaction()`**: Extracts file operations, serializes conversation
- **`compact()`**: Runs the LLM summarization, creates `CompactionEntry`
- **`generateSummary()`**: Low-level summary generation using `completeSimple()`
- **`serializeConversation()`**: Converts messages to text for the summarizer

Branch summarization (`branch-summarization.ts`) handles compressing diverged conversation branches:

- **`collectEntriesForBranchSummary()`**: Gathers all entries after a common ancestor
- **`generateBranchSummary()`**: LLM call to produce a concise branch summary
- **`prepareBranchEntries()`**: Structures entries for the summarizer

### Compaction Entry

```typescript
interface CompactionEntry<T = unknown> {
  type: "compaction";
  id: string;
  parentId: string;
  timestamp: string;
  summary: string;               // LLM-generated summary
  firstKeptEntryId: string;      // First entry after the cut point
  tokensBefore: number;          // Tokens before compaction
  details?: T;                   // Extension-specific data
  fromHook?: boolean;            // Generated by extension hook
}
```

## Proxy Mode

`proxy.ts` provides a proxy abstraction for delegating tool execution to a separate process. This enables sandboxing (executing tools in a VM/container while the agent runs on the host) and parallel tool execution with isolation.

## Related Documents

- [Package: AI](package-ai.md) — The LLM API layer consumed by the agent loop
- [Package: Coding Agent](package-coding-agent.md) — How `coding-agent` configures and uses the `Agent` class
- [Data Flow](data-flow.md) — End-to-end message flow through the layers
- [Architecture Overview](overview.md) — Package relationships
