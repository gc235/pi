# Package: Coding Agent (`@earendil-works/pi-coding-agent`)

The coding agent is the CLI application layer that wires together the agent runtime, LLM API, and terminal UI. It provides session management, extension loading, settings, tools, and three execution modes (interactive, print, RPC).

See also: [Architecture Overview](overview.md), [Package: AI](package-ai.md), [Package: Agent](package-agent.md), [Package: TUI](package-tui.md), [Data Flow](data-flow.md).

## Module Map

```
src/
├── main.ts                     Entry point: CLI parsing, service creation, mode dispatch
├── cli.ts                      Minimal CLI binary wrapper
├── config.ts                   Path resolution, install detection, version info
├── migrations.ts               Session format migrations, deprecation warnings
├── index.ts                    Public API re-exports
│
├── cli/                        CLI argument handling
│   ├── args.ts                Argument parsing
│   ├── file-processor.ts      File argument → ImageContent conversion
│   ├── initial-message.ts     First-message construction
│   ├── list-models.ts         --list-models output
│   ├── project-trust.ts       Trust decision flow
│   ├── session-picker.ts      Session selection UI
│   ├── startup-ui.ts          First-time setup, model picker
│   └── config-selector.ts     Config selection (themes, models, thinking)
│
├── core/                       Core application logic
│   ├── sdk.ts                 Programmatic API: createAgentSession()
│   ├── agent-session.ts       AgentSession: high-level session wrapper
│   ├── agent-session-runtime.ts  Runtime factory combining services + session
│   ├── agent-session-services.ts Service creation for cwd-bound resources
│   ├── session-manager.ts     Session persistence (JSONL), tree navigation
│   ├── settings-manager.ts    Global + project settings (JSON files)
│   ├── model-registry.ts      Model registry backed by pi-ai + auth
│   ├── auth-storage.ts        Credential persistence (API keys, OAuth tokens)
│   ├── auth-guidance.ts       User-facing auth setup messaging
│   ├── resource-loader.ts     Extension, skill, prompt, and theme discovery
│   │
│   ├── extensions/            Extension system
│   │   ├── types.ts          Extension type definitions (1200+ lines)
│   │   ├── loader.ts         Extension discovery and loading
│   │   ├── runner.ts         Extension lifecycle execution (1400+ lines)
│   │   ├── wrapper.ts        Tool wrapping for extensions
│   │   └── index.ts          Public extension API
│   │
│   ├── compaction/            Compaction and branch summarization
│   │   ├── index.ts           Re-exports
│   │   ├── compaction.ts      Compaction orchestrator (coding-agent specific)
│   │   ├── branch-summarization.ts  Branch summarization (coding-agent specific)
│   │   └── utils.ts           Serialization, file operation tracking
│   │
│   ├── tools/                 Built-in tool definitions
│   │   ├── bash.ts           Shell command execution
│   │   ├── edit.ts           File editing with diff generation
│   │   ├── read.ts           File reading with truncation
│   │   ├── write.ts          File writing
│   │   ├── ls.ts             Directory listing
│   │   ├── find.ts           File search
│   │   ├── grep.ts           Content search
│   │   ├── edit-diff.ts      Diff generation
│   │   ├── truncate.ts       Output truncation
│   │   ├── file-mutation-queue.ts  Ordered write + create operations
│   │   ├── tool-definition-wrapper.ts  Extension tool wrapping
│   │   └── index.ts          Tool factory functions
│   │
│   ├── messages.ts            Custom message type construction
│   ├── event-bus.ts           Typed event bus (pub/sub)
│   ├── exec.ts                Subprocess execution utilities
│   ├── bash-executor.ts       Bash tool execution with safety limits
│   ├── defaults.ts            Default values (thinking level, trust, etc.)
│   ├── diagnostics.ts         Diagnostic reporting
│   ├── experimental.ts        Experimental feature flags
│   ├── footer-data-provider.ts   Git branch + extension status data
│   ├── http-dispatcher.ts     HTTP client configuration (proxy, CA)
│   ├── keybindings.ts         Application keybinding definitions
│   ├── model-resolver.ts      Model lookup and scope resolution
│   ├── project-trust.ts       Trust decision management
│   ├── prompt-templates.ts    Slash command prompt expansion
│   ├── provider-attribution.ts   Provider attribution header merging
│   ├── provider-display-names.ts Provider display name mapping
│   ├── resolve-config-value.ts   Config value resolution with fusion
│   ├── session-cwd.ts         Session working directory validation
│   ├── slash-commands.ts      Built-in slash commands
│   ├── source-info.ts         Code source metadata
│   ├── system-prompt.ts       System prompt construction
│   ├── telemetry.ts           Install telemetry
│   ├── timings.ts             Performance timing
│   └── trust-manager.ts       Trust state persistence
│
├── modes/                      Execution modes
│   ├── index.ts               Mode re-exports
│   ├── interactive/           Interactive TUI mode
│   │   ├── interactive-mode.ts   5700-line main interactive controller
│   │   ├── model-search.ts    Model search and filtering
│   │   ├── theme/             Theme system
│   │   │   ├── theme.ts      Built-in themes, syntax highlighting
│   │   │   └── theme-controller.ts  Theme file watching
│   │   └── components/        UI components
│   │       ├── assistant-message.ts
│   │       ├── user-message.ts
│   │       ├── bash-execution.ts
│   │       ├── tool-execution.ts
│   │       ├── footer.ts
│   │       ├── model-selector.ts
│   │       ├── settings-selector.ts
│   │       ├── session-selector.ts
│   │       ├── diff.ts
│   │       └── ... (25+ components)
│   ├── print-mode.ts          Non-interactive text/JSON output
│   └── rpc/                   RPC mode (JSONL stdin/stdout)
│       ├── rpc-mode.ts        RPC server implementation
│       ├── rpc-client.ts      RPC client (for programmatic use)
│       ├── rpc-types.ts       RPC protocol types
│       └── jsonl.ts           JSONL I/O utilities
│
├── utils/                      Shared utilities
│   ├── paths.ts               Path resolution and normalization
│   ├── clipboard.ts           Clipboard integration
│   ├── git.ts                 Git operations
│   ├── shell.ts               Shell configuration detection
│   ├── syntax-highlight.ts    Code syntax highlighting
│   ├── frontmatter.ts         YAML frontmatter parsing
│   ├── image-convert.ts       Image format conversion
│   ├── image-resize.ts        Image resizing for LLM context
│   ├── version-check.ts       Update availability checking
│   └── ...
│
├── bun/                        Bun binary support
│   ├── cli.ts                 Bun-specific CLI entry
│   ├── register-bedrock.ts    Bedrock SDK registration
│   └── restore-sandbox-env.ts Environment restoration
│
└── package-manager-cli.ts      pi package install/uninstall/list
```

## Startup Sequence

```
main()
  ├─ parseArgs()
  ├─ resolve appMode (interactive, print, rpc, json)
  ├─ read piped stdin (if not TTY)
  ├─ runMigrations() + showDeprecationWarnings()
  ├─ create services:
  │   ├─ AuthStorage (from agentDir/auth.json)
  │   ├─ SettingsManager (from cwd + agentDir)
  │   ├─ ModelRegistry (from AuthStorage + agentDir/models.json)
  │   ├─ ResourceLoader (extensions, skills, prompts, themes)
  │   └─ SessionManager (from cwd/agentDir)
  ├─ resolve model (settings → session → default)
  ├─ resolve thinking level
  ├─ createAgentSession()
  │   ├─ create tools (built-in + extension + custom)
  │   ├─ create Agent + AgentSession
  │   └─ instantiate ExtensionRunner
  ├─ dispatch to mode:
  │   ├─ InteractiveMode → TUI render loop
  │   ├─ PrintMode → text/JSON output
  │   └─ RpcMode → JSONL stdin/stdout
  └─ handle shutdown (cleanup, session save, theme watcher stop)
```

## Service Architecture

### `AgentSessionServices`

Created per cwd change, `AgentSessionServices` bundles:

```typescript
interface AgentSessionServices {
  cwd: string;
  agentDir: string;
  authStorage: AuthStorage;
  settingsManager: SettingsManager;
  modelRegistry: ModelRegistry;
  resourceLoader: ResourceLoader;
  diagnostics: AgentSessionRuntimeDiagnostic[];
}
```

This is the injection layer: CLI arguments, settings, and resource discovery flow through services into `AgentSession`.

### `AgentSession`

The high-level session wrapper:

```typescript
class AgentSession {
  // Core agent
  readonly agent: Agent;

  // Extension runtime
  readonly extensionRunner: ExtensionRunner;

  // Session state
  readonly id: string;
  readonly sessionManager: SessionManager;
  readonly modelRegistry: ModelRegistry;

  // Prompt management
  prompt(input, options?): Promise<void>;
  continue(): Promise<void>;
  steer(message): void;
  followUp(message): void;

  // Session operations
  compact(): Promise<CompactionResult>;
  fork(newSessionId?): Promise<SessionContext>;
  switch(newSessionId): Promise<void>;
  save(): Promise<void>;
  close(): Promise<void>;

  // Event subscription
  subscribe(listener): () => void;

  // State access
  getMessages(): AgentMessage[];
  getStats(): SessionStats;
}
```

### SDK: `createAgentSession()`

The programmatic entry point for embedding pi:

```typescript
function createAgentSession(options: CreateAgentSessionOptions): Promise<CreateAgentSessionResult>;
```

Key options: `cwd`, `agentDir`, `model`, `thinkingLevel`, `tools`/`excludeTools`, `customTools`, `authStorage`, `modelRegistry`, `sessionManager`, `settingsManager`, `resourceLoader`.

## Extension System

Extensions are the primary extensibility mechanism. Each extension is a TypeScript module exporting an `activate` function:

```typescript
interface Extension {
  id: string;
  name: string;
  description?: string;
  version?: string;

  activate(api: ExtensionAPI): void | Promise<void>;
}
```

### `ExtensionAPI`

The API surface exposed to extensions:

```typescript
interface ExtensionAPI {
  // Tool registration
  registerTool(tool: RegisteredTool): void;
  registerTools(tools: RegisteredTool[]): void;

  // Event subscriptions
  on(event, handler): void;

  // Command registration
  registerCommand(command: RegisteredCommand): void;

  // Keyboard shortcuts
  registerShortcut(shortcut: ExtensionShortcut): void;

  // CLI flags
  registerFlag(name: string, config: ExtensionFlag): void;

  // UI (interactive mode only)
  ui: ExtensionUIContext;

  // Message rendering
  registerMessageRenderer(renderer: MessageRenderer): void;

  // Compaction hooks
  getCompactionHooks(): CompactionHooks;

  // Project trust
  getProjectTrustHandler(): ProjectTrustHandler;

  // Provider configuration
  registerProvider(config: ProviderConfig): void;

  // Access to services
  modelRegistry: ModelRegistry;
  sessionManager: ReadonlySessionManager;
  settings: SettingsAccessor;
  footerData: ReadonlyFooterDataProvider;
  eventBus: EventBus;
}
```

### Event Hooks

Extensions subscribe to lifecycle events:

| Event | When | Shape |
|-------|------|-------|
| `beforeAgentStart` | Before agent processes a prompt | `{ message, context, abortController }` |
| `agentStart` | Agent run begins | `{ sessionId, modelId, provider, thinkingLevel }` |
| `agentEnd` | Agent run ends | `{ messages, abortReason? }` |
| `turnStart` | Each turn begins | `{ turnIndex, messageCount }` |
| `turnEnd` | Each turn ends | `{ message, toolResults }` |
| `messageStart` / `messageEnd` | Per-message lifecycle | `{ message }` |
| `beforeProviderRequest` | Before LLM API call | `{ model, context, options }` |
| `toolCall` / `toolResult` | Tool execution lifecycle | `{ toolCallId, toolName, args, result }` |
| `context` | Context window usage update | `{ usage: ContextUsage }` |
| `sessionBeforeCompact` | Before compaction | `{ preparation }` |
| `sessionCompact` | After compaction | `{ result }` |
| `sessionBeforeFork` / `sessionBeforeSwitch` / `sessionBeforeTree` | Session operations | `{ sessionId, ... }` |
| `sessionShutdown` | Session closing | `{ sessionId }` |
| `projectTrust` | Trust decision needed | `{ resources }` |
| `resourcesDiscover` | Resource discovery | `{ resources }` |
| `input` | User input received | `{ text, source }` |
| `userBash` | `!` command executed | `{ command, result }` |

### Extension Lifecycle (Runner)

The `ExtensionRunner` (`runner.ts`, ~1400 lines) manages:

1. **Loading**: `discoverAndLoadExtensions()` scans `~/.pi/agent/extensions/` and project `extensions/` or `pi_modules/` directories
2. **Activation**: Each extension's `activate(api)` is called
3. **Event dispatch**: Hooks fire in registration order. Some hooks (`beforeAgentStart`, `beforeProviderRequest`, `toolCall`, `toolResult`, `messageEnd`, `context`, `resourcesDiscover`) allow extensions to return results that accumulate or transform data
4. **Tool execution**: Registered tools are wrapped (`wrapRegisteredTool`) with lifecycle hooks and execution management
5. **UI integration**: Extensions receive `ExtensionUIContext` for rendering custom components, opening dialogs, showing widgets

## Session Management

### Session Format

Sessions are stored as JSONL files (one JSON object per line). Each line is a `SessionEntry`:

```typescript
type SessionEntry =
  | SessionMessageEntry       // { type: "message", message: AgentMessage }
  | ModelChangeEntry          // { type: "model_change", provider, modelId }
  | ThinkingLevelChangeEntry  // { type: "thinking_level_change", thinkingLevel }
  | CompactionEntry           // { type: "compaction", summary, firstKeptEntryId, ... }
  | BranchSummaryEntry        // { type: "branch_summary", summary, fromId, ... }
  | CustomEntry              // { type: "custom", customType, data }
  | CustomMessageEntry       // { type: "custom_message", message: CustomMessage }
  | FileEntry                // { type: "file", ... } (used during compaction)
  | SessionInfoEntry;        // { type: "session_info", ... }
```

Every entry has `id`, `parentId` (for tree structure), and `timestamp`.

### SessionManager

```typescript
class SessionManager {
  // CRUD
  createSession(cwd: string, options?): Promise<SessionContext>;
  getSession(sessionId): Promise<SessionContext | undefined>;
  listSessions(cwd?: string): Promise<SessionInfo[]>;
  deleteSession(sessionId): Promise<void>;

  // Navigation
  getParentSession(sessionId): Promise<SessionContext | undefined>;
  getChildSessions(sessionId): Promise<SessionContext[]>;
  getSessionTree(sessionId): Promise<SessionTree>;
  forkSession(sessionId, newSessionId?): Promise<SessionContext>;

  // Entry management
  appendEntry(sessionId, entry): Promise<void>;
  getEntries(sessionId): Promise<SessionEntry[]>;

  // Context building
  buildSessionContext(sessionId, options?): Promise<SessionContext>;

  // Compaction
  compactSession(sessionId, options?): Promise<CompactionResult>;
}
```

### Session Tree

Sessions form a tree through `parentSession` references. The tree structure enables branching (explore alternatives from any point) and navigation between sessions. `TreeSelectorComponent` provides the interactive session tree browser.

## Compaction

When the conversation exceeds the context window, compaction reduces token usage:

1. **`shouldCompact()`** checks if estimated tokens exceed threshold
2. **`findCutPoint()`** finds the optimal split in the message list
3. **`prepareCompaction()`** extracts file operations, serializes pre-cut messages
4. **`compact()`** calls the LLM to summarize pre-cut conversation, creates `CompactionEntry`
5. Session is rewritten: messages before the cut point are removed, a compaction summary message is inserted

Extension hooks (`sessionBeforeCompact`, `sessionCompact`) let extensions participate — they can inject custom context into the summary, persist structured data in `CompactionEntry.details`, or suppress default compaction.

### Branch Summarization

When navigating to a parent or sibling session, branch summarization can compress the current branch:

1. **`collectEntriesForBranchSummary()`** gathers entries after the common ancestor
2. **`generateBranchSummary()`** produces a concise summary via LLM
3. **`BranchSummaryEntry`** is appended to the target session

This keeps context small when switching between branched sessions.

## Tool System

### Built-in Tools

| Tool | Function | Key Features |
|------|----------|-------------|
| `Read` | Read file contents | Truncation, offset/limit, multiple paths |
| `Write` | Create/overwrite files | File mutation queue (ordered writes) |
| `Edit` | Precise text replacement | Diff generation, multi-edit in one call |
| `Bash` | Execute shell commands | Timeout, output limit, background support, shell config detection |
| `Ls` | List directory contents | Recursive, file filtering |
| `Find` | Recursive file search | Glob patterns, exclude patterns |
| `Grep` | Content search | Regex, file type filtering |

Each tool is defined with schema validation (TypeBox), `prepareArguments()` for compat shims, and `execute()` for the actual operation.

### Tool Factories

SDK consumers can create tools with custom working directories:

```typescript
createReadTool({ operations: customOps })
createWriteTool({ operations: customOps })
createEditTool({ operations: customOps })
createBashTool({ operations: customOps })
createLsTool({ ... })
createFindTool({ ... })
createGrepTool({ ... })
createCodingTools({ ... })     // All coding tools
createReadOnlyTools({ ... })   // Read-only subset
```

`withFileMutationQueue()` wraps write tools to ensure ordered execution of create-before-write operations.

## Settings System

`SettingsManager` manages configuration from three sources, with fusion/semantic merging:

| Source | Priority | Location |
|--------|----------|----------|
| Project settings | Highest | `{cwd}/.pi/settings.json` |
| User settings | Medium | `~/.pi/agent/settings.json` |
| Defaults | Lowest | Hardcoded in `defaults.ts` |

Settings include: model, thinking level, theme, keybindings, image handling, compaction thresholds, and extension-specific settings.

## Model Registry

`ModelRegistry` wraps `@earendil-works/pi-ai`'s `Models` with:

- **Auth resolution**: Checks stored credentials and environment variables
- **Model filtering**: Scoped model lists (project/user/custom), searchable
- **Session defaults**: Remembers last-used model per session
- **Provider activation**: Supports oauth-based subscription providers

## Execution Modes

### Interactive Mode (`interactive-mode.ts`, ~5700 lines)

The full TUI interface:
- Multi-component layout (header, messages area, editor, footer)
- Real-time streaming display of assistant responses
- Tool execution visualization with diff rendering
- Session selector (Ctrl+S), model selector (Ctrl+P)
- Slash command handling (`/help`, `/model`, `/compact`, `/login`, etc.)
- `!` command execution
- Extension UI integration (custom editors, widgets, dialogs)
- Theme switching
- First-time setup wizard

### Print Mode

Non-interactive output:
- `pi -p "question"` prints the assistant response and exits
- `pi -p --json "question"` outputs structured JSON
- File arguments `pi -p file1.ts file2.ts "analyze these"`
- Piped stdin: `cat file.ts | pi -p "review this"`

### RPC Mode

JSONL-based stdin/stdout protocol for programmatic integration:
- Bidirectional: client sends commands, server sends events
- Session creation, prompt, continuation, abort
- Extension UI proxying
- Used by editor plugins and external integrations

## Security and Trust

### Project Trust

Before executing tools that access the filesystem or network in a new project, pi prompts for trust:

```typescript
interface ProjectTrustDecision {
  level: "untrusted" | "trusted";
  remember: boolean;
}
```

Trusted: tools run automatically. Untrusted: tools require per-invocation confirmation.

`ProjectTrustStore` persists trust decisions in `{cwd}/.pi/trust.json`.

### API Key Security

- API keys from environment variables take precedence
- OAuth tokens are stored encrypted (when available) in `auth.json`
- No API keys appear in session files (session JSONL only stores message content)
- `--ignore-scripts` install prevents dependency lifecycle script abuse

### Containerization

For stronger isolation, pi supports three sandboxing patterns:
- **Gondolin extension**: Host pi + provider auth, tools in Linux micro-VM
- **Docker**: Full pi process in a container
- **OpenShell**: Policy-controlled sandbox

See [Containerization](containerization.md) for details.

## Related Documents

- [Architecture Overview](overview.md) — High-level package map and data flow
- [Package: AI](package-ai.md) — LLM API layer
- [Package: Agent](package-agent.md) — Agent runtime loop
- [Package: TUI](package-tui.md) — Terminal UI library
- [Data Flow](data-flow.md) — End-to-end message flow
