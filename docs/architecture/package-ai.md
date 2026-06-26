# Package: AI (`@earendil-works/pi-ai`)

The AI package provides a unified, type-safe abstraction over 30+ LLM providers through 9 API protocol families. It handles model metadata, authentication, streaming, retries, and billing-aware usage tracking.

See also: [Architecture Overview](overview.md), [Package: Agent](package-agent.md).

## Module Map

```
src/
├── types.ts                    Core type definitions (Model, Message, Context, events)
├── models.ts                   Provider + Models interfaces, runtime registry
├── models.generated.ts         Auto-generated built-in model catalog (~30 providers)
├── index.ts                    Public API re-exports (types only, no factories)
├── compat.ts                   Batteries-included entry point (types + factories)
│
├── api/                        API protocol implementations
│   ├── openai-completions.ts   OpenAI chat completions (v1/chat/completions)
│   ├── openai-responses.ts     OpenAI responses API (v1/responses)
│   ├── openai-codex-responses.ts  OpenAI Codex responses API
│   ├── azure-openai-responses.ts  Azure OpenAI responses
│   ├── anthropic-messages.ts   Anthropic messages API
│   ├── bedrock-converse-stream.ts AWS Bedrock Converse
│   ├── google-generative-ai.ts Google Generative AI (Gemini)
│   ├── google-vertex.ts      Google Vertex AI (Gemini via Vertex)
│   ├── mistral-conversations.ts Mistral conversation API
│   ├── openrouter-images.ts    OpenRouter Images API
│   └── *.lazy.ts              Lazy-loaded wrappers
│
├── providers/                  Provider factories
│   ├── anthropic.ts, openai.ts, google.ts, ...
│   └── *.models.ts            Provider-specific model catalogs
│
├── auth/                       Authentication primitives
│   ├── context.ts             Auth context creation
│   ├── credential-store.ts    In-memory credential cache
│   ├── helpers.ts             envApiKeyAuth, lazyOAuth
│   ├── resolve.ts             Auth resolution with diagnostics
│   └── types.ts               AuthResult, ProviderAuth, CredentialStore
│
├── utils/                      Shared utilities
│   ├── event-stream.ts        Async generator event stream
│   ├── retry.ts              Retry logic with backoff
│   ├── diagnostics.ts        AssistantMessageDiagnostic
│   ├── validation.ts         Tool argument validation (typebox)
│   ├── oauth/                OAuth flows (device code, PKCE)
│   └── ...
│
├── images.ts                   Image generation API
├── images-models.ts           Image model registry
├── images-api-registry.ts     Image API registration
├── session-resources.ts       Per-session resource tracking
└── cli.ts                     CLI utilities (list-models, login, logout)
```

## Core Types

### Messages and Content

The system uses a flat message list where every message has a `role`, a polymorphic `content` array, and a `timestamp`:

```typescript
type Message = UserMessage | AssistantMessage | ToolResultMessage;

interface UserMessage {
  role: "user";
  content: string | (TextContent | ImageContent)[];
  timestamp: number;
}

interface AssistantMessage {
  role: "assistant";
  content: (TextContent | ThinkingContent | ToolCall)[];
  api: Api; provider: ProviderId; model: string;
  usage: Usage; stopReason: StopReason;
  errorMessage?: string;
  timestamp: number;
}

interface ToolResultMessage<TDetails = any> {
  role: "toolResult";
  toolCallId: string; toolName: string;
  content: (TextContent | ImageContent)[];
  details?: TDetails; isError: boolean;
  timestamp: number;
}
```

Content blocks are tagged unions: `TextContent` (`{type:"text", text}`), `ThinkingContent` (`{type:"thinking", thinking, redacted?, thinkingSignature?}`), `ImageContent` (`{type:"image", data, mimeType}`), `ToolCall` (`{type:"toolCall", id, name, arguments}`).

### Models

```typescript
interface Model<TApi extends Api> {
  id: string;           // e.g. "claude-sonnet-4-20250514"
  name: string;         // Display name
  api: TApi;            // Protocol family
  provider: ProviderId; // e.g. "anthropic"
  baseUrl: string;
  reasoning: boolean;   // Supports thinking/reasoning
  thinkingLevelMap?: ThinkingLevelMap;
  input: ("text" | "image")[];
  cost: { input, output, cacheRead, cacheWrite }; // $/1M tokens
  contextWindow: number;
  maxTokens: number;
  headers?: Record<string, string>;
  compat?: {...};       // API-specific compatibility overrides
}
```

The `compat` field carries API-family-specific compatibility settings (e.g., `OpenAICompletionsCompat`, `AnthropicMessagesCompat`) enabling URL-based auto-detection or manual override for custom providers.

### Event Stream Protocol

Every API implementation returns an `AssistantMessageEventStream`:

```typescript
type AssistantMessageEvent =
  | { type: "start"; partial: AssistantMessage }
  | { type: "text_start" | "text_delta" | "text_end"; contentIndex; partial }
  | { type: "thinking_start" | "thinking_delta" | "thinking_end"; contentIndex; partial }
  | { type: "toolcall_start" | "toolcall_delta" | "toolcall_end"; contentIndex; partial }
  | { type: "done"; reason; message: AssistantMessage }
  | { type: "error"; reason: "aborted" | "error"; error: AssistantMessage };
```

The contract: API implementations must not throw. Failures are encoded in the stream as `error` events. The `done` event carries the final successful message; `error` carries the final message with `stopReason: "error"` or `"aborted"` and `errorMessage`.

## Provider Architecture

### Factory Pattern

Each provider is a factory function returning a `Provider<TApi>`:

```typescript
export function anthropicProvider(): Provider<"anthropic-messages"> {
  return createProvider({
    id: "anthropic",
    name: "Anthropic",
    baseUrl: "https://api.anthropic.com",
    auth: {
      apiKey: envApiKeyAuth("Anthropic API key", ["ANTHROPIC_OAUTH_TOKEN", "ANTHROPIC_API_KEY"]),
      oauth: lazyOAuth({ name: "Anthropic (Claude Pro/Max)", load: loadAnthropicOAuth }),
    },
    models: Object.values(ANTHROPIC_MODELS),
    api: anthropicMessagesApi(),
  });
}
```

A provider declares:
- Identity (`id`, `name`, `baseUrl`)
- Auth methods (`apiKey` + optional `oauth`)
- Model catalog (static array or dynamic via `refreshModels`)
- API implementation (`anthropicMessagesApi()` returns `ProviderStreams`)

### `Models` Runtime Registry

The `Models` interface aggregates providers into a runtime registry:

```typescript
interface Models {
  getProviders(): readonly Provider[];
  getProvider(id: string): Provider | undefined;
  getModels(provider?: string): readonly Model<Api>[];
  getModel(provider: string, id: string): Model<Api> | undefined;
  refreshModels(provider?: string): Promise<void>;
  getAuth(model: Model<Api>): Promise<AuthResult | undefined>;
  stream(model, context, options?): AssistantMessageEventStream;
  complete(model, context, options?): Promise<AssistantMessage>;
  streamSimple(model, context, options?): AssistantMessageEventStream;
  completeSimple(model, context, options?): Promise<AssistantMessage>;
}
```

`Models.stream()` resolves auth (apiKey or OAuth token), finds the provider, and delegates to `provider.stream()`. This is the only entry point the agent layer uses.

### Authentication

Two auth schemes:

1. **API Key**: `envApiKeyAuth(displayName, envVarNames)` reads from environment variables, with fallback chain.
2. **OAuth**: `lazyOAuth({ name, load })` provides device-code or PKCE flows for subscription providers (Anthropic Claude Pro/Max, GitHub Copilot, OpenAI Codex).

`ProviderAuth` combines both. Resolution happens per-request via `resolveProviderAuth()`, which returns `{ auth: "apiKey" | "oauth" | "none", apiKey?, credentials?, diagnostics? }`.

## API Implementations

Each API module under `src/api/` implements the `ProviderStreams` interface:

```typescript
interface ProviderStreams {
  stream(model, context, options?): AssistantMessageEventStream;
  streamSimple(model, context, options?): AssistantMessageEventStream;
}
```

- `stream()`: Full typed options for the specific API family.
- `streamSimple()`: Simplified interface accepting `{ reasoning?: ThinkingLevel, thinkingBudgets? }`.

API modules are loaded lazily via `lazyApi()` wrappers to avoid bundling unused provider SDKs.

### Stream Options

```typescript
interface StreamOptions {
  temperature?: number;
  maxTokens?: number;
  signal?: AbortSignal;
  apiKey?: string;
  transport?: "sse" | "websocket" | "websocket-cached" | "auto";
  cacheRetention?: "none" | "short" | "long";
  sessionId?: string;
  onPayload?: (payload, model) => unknown | undefined;
  onResponse?: (response, model) => void;
  headers?: ProviderHeaders;
  timeoutMs?: number;
  maxRetries?: number;
  maxRetryDelayMs?: number;
  metadata?: Record<string, unknown>;
  env?: ProviderEnv;
}
```

### API Families

| API | Key Feature |
|-----|-------------|
| `openai-completions` | Widest compatibility; most providers use this via compat layer |
| `openai-responses` | OpenAI's next-gen responses API with `reasoning` support |
| `openai-codex-responses` | OpenAI Codex (Coding Agent SDK) with WebSocket streaming |
| `azure-openai-responses` | Azure-hosted OpenAI responses |
| `anthropic-messages` | Anthropic's native API with prompt caching and extended thinking |
| `bedrock-converse-stream` | AWS Bedrock Converse API with SigV4 signing |
| `google-generative-ai` | Google Gemini via Generative Language API |
| `google-vertex` | Google Gemini via Vertex AI |
| `mistral-conversations` | Mistral conversation API |

### Compatibility Layer

`OpenAICompletionsCompat` provides fine-grained control for providers using the OpenAI-compatible protocol with differences:

```typescript
interface OpenAICompletionsCompat {
  supportsStore?: boolean;
  supportsDeveloperRole?: boolean;
  supportsReasoningEffort?: boolean;
  supportsUsageInStreaming?: boolean;
  maxTokensField?: "max_completion_tokens" | "max_tokens";
  requiresToolResultName?: boolean;
  thinkingFormat?: "openai" | "openrouter" | "deepseek" | "together" | "zai" | ...
  cacheControlFormat?: "anthropic";
  // ... plus routing preferences for OpenRouter, Vercel AI Gateway
}
```

URL-based auto-detection handles most providers; the compat object allows overriding individual fields for custom endpoints.

## Model Catalog

The built-in model catalog is generated from `scripts/generate-models.ts` into `models.generated.ts` and `image-models.generated.ts`. Each model entry includes metadata (API, provider, cost, context window, thinking support, image support) sourced from provider APIs and documentation.

Dynamic providers (those with `refreshModels()`) fetch model lists at runtime, enabling model additions without package updates.

## Thinking / Reasoning

The thinking system maps human-readable levels to provider-specific values:

```
"off" | "minimal" | "low" | "medium" | "high" | "xhigh"
```

Each model can define a `thinkingLevelMap` translating these to provider-specific strings or null (unsupported). For token-based providers, `ThinkingBudgets` provides numerical token limits per level.

## Usage Tracking

`Usage` carries both token counts and estimated costs:

```typescript
interface Usage {
  input: number; output: number;
  cacheRead: number; cacheWrite: number; cacheWrite1h?: number;
  totalTokens: number;
  cost: { input, output, cacheRead, cacheWrite, total };
}
```

Costs are computed from the model's `cost` metadata (per-million-token prices).

## Related Documents

- [Package: Agent](package-agent.md) — How the agent loop consumes `Models.stream()`
- [Package: Coding Agent](package-coding-agent.md) — How model/auth management is exposed to the CLI
- [Architecture Overview](overview.md) — Package relationships and data flow
