# Data Flow

This document traces data through the Pi system end-to-end, from user input to the final rendered output. It covers three primary paths: interactive TUI mode, print mode, and tool execution.

See also: [Architecture Overview](overview.md), [Package: AI](package-ai.md), [Package: Agent](package-agent.md), [Package: TUI](package-tui.md), [Package: Coding Agent](package-coding-agent.md).

## Interactive Session Lifecycle

### 1. Startup Flow

```
User: pi [file1.ts] [file2.ts] ["prompt"]
    │
    ▼
main.ts :: main()
    ├─ parseArgs(argv)                          → Args
    ├─ readPipedStdin()                         → string | undefined
    ├─ runMigrations()                          → void
    ├─ resolveAppMode()                         → "interactive" | "print" | "rpc"
    │
    ├─ Create services:
    │   ├─ AuthStorage.create(agentDir/auth.json)
    │   ├─ SettingsManager.create(cwd, agentDir)
    │   ├─ ModelRegistry.create(authStorage, agentDir/models.json)
    │   ├─ DefaultResourceLoader.create({cwd, agentDir, settingsManager})
    │   └─ SessionManager.create(cwd, sessionDir)
    │
    ├─ createAgentSessionServices()             → AgentSessionServices
    ├─ resolveCliModel()                        → ScopedModel
    ├─ prepareInitialMessage()                  → {initialMessage, initialImages}
    │   └─ processFileArguments(fileArgs)       → {text, images}
    │
    ├─ createAgentSession()                     → {session, extensionsResult}
    │   ├─ Load extensions (discoverAndLoadExtensions)
    │   ├─ Create tools (builtin + extension + custom)
    │   ├─ Create Agent({streamFn, convertToLlm, transformContext, ...})
    │   ├─ Create AgentSession({agent, sessionManager, extensionRunner})
    │   └─ Activate extensions (ExtensionRunner.activate)
    │
    └─ new InteractiveMode({session, ...})
        ├─ initialize()        → TUI components, keybindings, theme
        └─ start()             → render loop + input handling
```

### 2. Prompt Flow (Interactive)

```
User types in editor → presses Enter
    │
    ▼
InteractiveMode.handleSubmit()
    ├─ Parse input for skills: parseSkillBlock(text)
    ├─ Resolve slash commands (e.g., /model claude-sonnet-4)
    ├─ Build prompt: systemPrompt construction + AgentMessage[]
    │
    ▼
AgentSession.prompt(messages)
    ├─ Pre-prompt hooks (beforeAgentStart)
    ├─ Agent.prompt(messages)
    │   │
    │   ▼
    │   runAgentLoop(prompts, context, config, emit, signal, streamFn)
    │       │
    │       ├─ emit("agent_start")
    │       ├─ emit("turn_start")
    │       ├─ Emit prompt messages (message_start → message_end)
    │       │
    │       └─ runLoop(context, newMessages, config, signal, emit, streamFn)
    │
    └─ Post-prompt hooks (agentEnd)
```

### 3. LLM Call Flow (Inside `runLoop`)

```
streamAssistantResponse(context, config, signal, emit, streamFn)
    │
    ├─ transformContext(messages, signal)       → AgentMessage[] (compaction, pruning)
    ├─ convertToLlm(messages)                   → Message[]
    ├─ Build Context: { systemPrompt, messages, tools }
    ├─ resolveApiKey(provider)                  → string | undefined
    │
    ├─ streamFn(model, context, options)        → AssistantMessageEventStream
    │   │
    │   ▼
    │   Models.stream(model, context, options)
    │       ├─ resolveProviderAuth(provider)     → { auth, apiKey?, credentials? }
    │       ├─ provider.stream(model, context, options)
    │       │   │
    │       │   ▼
    │       │   API implementation (e.g., anthropic-messages.ts)
    │       │       ├─ Build AnthropicMessagesRequest
    │       │       ├─ Fetch /v1/messages (streaming)
    │       │       ├─ Parse SSE events → text_delta, thinking_delta, etc.
    │       │       └─ Return AssistantMessageEventStream
    │       │
    │       └─ Wrap in provider-level error handling + retry
    │
    └─ Iterate stream events:
        ├─ "start"      → emit("message_start") to Agent listeners
        ├─ "text_delta" → emit("message_update") with partial message
        ├─ "toolcall_end" → accumulate tool call
        ├─ "done"       → emit("message_end")
        └─ "error"      → emit("message_end") with stopReason="error"
```

### 4. Tool Execution Flow

```
executeToolCalls(context, assistantMessage, config, signal, emit)
    │
    ├─ Determine mode: sequential | parallel
    │
    └─ For each tool call:
        │
        ├─ prepareToolCall()
        │   ├─ Find tool definition in context.tools
        │   ├─ prepareArguments() if defined (legacy compat)
        │   ├─ validateToolArguments(tool, toolCall)   → validated args
        │   └─ beforeToolCall hook (extension + app)
        │       ├─ Can block execution → create error result
        │       └─ Can modify args?
        │
        ├─ emit("tool_execution_start")
        │
        ├─ executePreparedToolCall()
        │   ├─ tool.execute(toolCallId, args, signal, onUpdate)
        │   │   └─ onUpdate → emit("tool_execution_update")
        │   ├─ catch → create error result with isError=true
        │   └─ return { result, isError }
        │
        ├─ finalizeExecutedToolCall()
        │   └─ afterToolCall hook → can override result content, details, error flag, terminate
        │
        ├─ emit("tool_execution_end")
        │
        └─ createToolResultMessage + emit("message_start"/"message_end")
```

### 5. Steering and Follow-up Flow

```
Inner loop exit condition: no more tool calls AND no pending steering messages
    │
    ├─ poll getSteeringMessages()
    │   └─ Agent.steeringQueue.drain()
    │       ├─ mode="all" → drain all
    │       └─ mode="one-at-a-time" → drain one
    │
    ├─ If messages exist → re-enter inner loop (new turn with injected messages)
    │
    └─ If no messages:
        ├─ poll getFollowUpMessages()
        │   └─ Agent.followUpQueue.drain()
        │
        ├─ If messages exist → re-enter inner loop (new turn with injected messages)
        │
        └─ If no messages → emit("agent_end"), return
```

### 6. Event → UI Rendering Flow

```
AgentEvent emitted
    │
    ▼
AgentSession listener (subscription #1)
    ├─ Forward to session manager (append to JSONL)
    └─ Forward to ExtensionRunner
        └─ Dispatch to all extension hooks in registration order
    │
    ▼
InteractiveMode listener (subscription #2)
    ├─ "message_start" (assistant)
    │   └─ Create AssistantMessageComponent → add to message list
    │
    ├─ "message_update"
    │   ├─ Update partial message in component
    │   └─ Trigger live re-render
    │
    ├─ "tool_execution_start"
    │   └─ Create ToolExecutionComponent → show spinner
    │
    ├─ "tool_execution_update"
    │   └─ Update partial result in component
    │
    ├─ "tool_execution_end"
    │   └─ Finalize component with result/diff
    │
    ├─ "message_end"
    │   └─ Finalize message component, move to history
    │
    ├─ "turn_end"
    │   └─ Reset streaming state, update footer
    │
    └─ "agent_end"
        ├─ Finalize all components
        ├─ Re-enable editor
        └─ Focus input
    │
    ▼
TUI.render()
    ├─ Layout pass (constraint solving)
    ├─ Render pass (component.render() → TerminalOutput)
    ├─ Diff against previous frame
    └─ Write changed lines to terminal
```

## Print Mode Flow

```
User: pi -p "summarize this" file.ts
    │
    ▼
main() → runPrintMode()
    │
    ├─ createAgentSession()                    → session
    ├─ session.prompt(initialMessage)
    │   └─ Agent.prompt() → runAgentLoop()
    └─ await session.waitForIdle()
    │
    ├─ --json: Output structured JSON with messages, stats, errors
    │
    └─ Default: Output final assistant text to stdout
        ├─ Errors on stderr (with diagnostic detail)
        └─ Non-zero exit code on error
```

## RPC Mode Flow

```
RPC Client                          RPC Server (pi --rpc)
    │                                   │
    ├─ {"cmd":"createSession",...} ────►│
    │                                   ├─ create services + session
    │   ◄──── {"type":"sessionCreated", │
    │          sessionId, authStatus}    │
    │                                   │
    ├─ {"cmd":"prompt", text:"..."} ───►│
    │                                   ├─ session.prompt(text)
    │   ◄──── {"type":"agentStart"}     │
    │   ◄──── {"type":"messageStart"}   │
    │   ◄──── {"type":"messageUpdate"}  │  (streaming)
    │   ◄──── {"type":"messageEnd"}     │
    │   ◄──── {"type":"agentEnd"}       │
    │                                   │
    ├─ {"cmd":"abort"} ────────────────►│
    │                                   ├─ session.abort()
    │                                   │
    ├─ {"cmd":"deleteSession"} ────────►│
    │                                   ├─ session.close()
    │   ◄──── {"type":"sessionClosed"}  │
    └─                                  └─
```

## Compaction Flow

```
Trigger: before LLM call, estimateContextTokens() exceeds threshold
    │
    ▼
shouldCompact(entries, model)
    │
    ├─ estimateTokens(sessionManager, model)
    ├─ compare against model.contextWindow * threshold
    └─ return { should, firstKeepIndex }
    │
    ▼
compact(sessionManager, sessionId, model, streamFn)
    │
    ├─ prepareCompaction(entries, firstKeepIndex)
    │   ├─ Serialize pre-cut messages → conversation text
    │   ├─ Extract file operations (read/edit/write sets)
    │   └─ sessionBeforeCompact hook → extensions may add context
    │
    ├─ generateSummary(preparation, model, streamFn)
    │   ├─ Call LLM: "Summarize this conversation"
    │   └─ Return compaction summary string
    │
    ├─ Create CompactionEntry
    │   ├─ summary (LLM output)
    │   ├─ firstKeptEntryId
    │   ├─ tokensBefore
    │   └─ details (file operations)
    │
    ├─ Rewrite session file
    │   ├─ Remove entries before cut point
    │   ├─ Insert CompactionEntry + CompactionSummaryMessage
    │   └─ sessionCompact hook → extensions process result
    │
    └─ Return CompactionResult
```

## Extension Event Flow

```
Extension activation during load:
    extension.activate(api)
        └─ api.on("toolCall", handler)

During session:
    AgentEvent "tool_execution_end"
        │
        ▼
    ExtensionRunner.emit("toolCall", {toolCallId, toolName, args, result, isError})
        │
        ├─ Extension A handler → modifies result details, sets terminate=true
        ├─ Extension B handler → records analytics
        └─ Extension C handler → creates artifact from result
    │
    ▼
    Accumulated results merged into final tool result
```

### Before/After Hooks Flow

```
beforeProviderRequest:
    Extensions receive model + context + options
    → Can modify system prompt, add messages, set headers
    → Accumulated changes applied before API call

context:
    Extensions receive current context window usage
    → Can trigger compaction, show warnings, log telemetry

messageEnd:
    Extensions receive final assistant message
    → Can create custom message entries, trigger side effects
    → Return values merged into session entries

resourcesDiscover:
    Extensions receive discovered project resources
    → Can add trust requirements, categorize resources
    → Results influence project trust decision
```

## Token Flow Through the System

```
User Message (text)
    │
    ▼
convertToLlm() → Message[]                (filter + transform custom types)
    │
    ▼
API-specific message transform             (role mapping, content format)
    │
    ▼
Provider API request                       (tokens consumed)
    │
    ▼
Provider response                          (tokens generated)
    │
    ▼
AssistantMessageEventStream               (text_delta, thinking_delta, etc.)
    │  Usage included in final message
    ▼
AgentMessage stored in session.jsonl      (full content + usage metadata)
    │
    ▼
Subsequent turns: messages replayed
    → Cache hits (cacheRead tokens tracked)
    → No cache (input tokens consumed)
```

## Key Data Transformations

| Stage | Input Type | Output Type | Transformer |
|-------|-----------|-------------|-------------|
| User input → Prompt | string + images | `AgentMessage[]` | `buildInitialMessage()`, `parseSkillBlock()` |
| Prompt → LLM input | `AgentMessage[]` | `Message[]` | `convertToLlm()` |
| LLM output → Stream | HTTP response | `AssistantMessageEventStream` | API impl (`stream()`) |
| Stream → Message | `AssistantMessageEventStream` | `AssistantMessage` | `response.result()` |
| Message → UI | `AgentEvent` | Terminal output | TUI components (render pass) |
| Session → Context | `SessionEntry[]` | `AgentMessage[]` | `buildSessionContext()` |
| Context → Compaction | `AgentMessage[]` | `CompactionEntry` | `compact()` |

## Related Documents

- [Architecture Overview](overview.md) — Package map and design philosophy
- [Package: AI](package-ai.md) — Stream protocol details
- [Package: Agent](package-agent.md) — Agent loop structure
- [Package: TUI](package-tui.md) — Rendering pipeline
- [Package: Coding Agent](package-coding-agent.md) — Extension system and modes
