# OpenClaw Architecture

A detailed technical reference for how OpenClaw is structured, how its subsystems interact, and the key design decisions behind it.

---

## 1. What OpenClaw Is

OpenClaw is a **local-first personal AI assistant platform**. It runs a WebSocket gateway on your machine that connects a Claude-based agent runtime to many messaging channels (WhatsApp, Telegram, Slack, Discord, Signal, iMessage, Google Chat, Matrix, Teams, Zalo, and more) and device integrations (macOS menu bar app, iOS/Android node apps).

The core idea: one agent, many surfaces. You talk to it from WhatsApp, Telegram, Discord, or a web UI — it's the same agent with the same memory, personality, and tools.

---

## 2. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Your Machine                              │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              WebSocket Gateway (port 18789)               │   │
│  │                                                           │   │
│  │  ┌─────────┐  ┌──────────┐  ┌─────────┐  ┌──────────┐  │   │
│  │  │WhatsApp │  │Telegram  │  │ Slack   │  │ Discord  │  │   │
│  │  │(Baileys)│  │(grammY)  │  │ (Bolt)  │  │(disc.js) │  │   │
│  │  └────┬────┘  └────┬─────┘  └────┬────┘  └────┬─────┘  │   │
│  │       │             │             │             │         │   │
│  │       └─────────────┴──────┬──────┴─────────────┘         │   │
│  │                            │                              │   │
│  │                    ┌───────▼────────┐                     │   │
│  │                    │  Auto-Reply    │                     │   │
│  │                    │  Dispatcher    │                     │   │
│  │                    └───────┬────────┘                     │   │
│  │                            │                              │   │
│  │                    ┌───────▼────────┐                     │   │
│  │                    │  Pi Agent      │                     │   │
│  │                    │  (Claude RPC)  │                     │   │
│  │                    └───────┬────────┘                     │   │
│  │                            │                              │   │
│  │          ┌─────────────────┼─────────────────┐            │   │
│  │          │                 │                  │            │   │
│  │   ┌──────▼──┐  ┌──────────▼───┐  ┌──────────▼──────┐    │   │
│  │   │  Tools  │  │  Browser     │  │  Canvas (A2UI)  │    │   │
│  │   │  (exec, │  │  (Playwright │  │  (visual        │    │   │
│  │   │  read,  │  │   + CDP)     │  │   workspace)    │    │   │
│  │   │  write) │  │              │  │                  │    │   │
│  │   └─────────┘  └──────────────┘  └─────────────────┘    │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────────────┐  │
│  │ ~/.openclaw/  │  │  Plugins &   │  │  Apps (macOS menu    │  │
│  │ workspace/    │  │  Extensions  │  │  bar, iOS, Android)  │  │
│  │ (SOUL.md,     │  │  (40+)       │  │                      │  │
│  │  sessions,    │  │              │  │                      │  │
│  │  memory)      │  │              │  │                      │  │
│  └──────────────┘  └──────────────┘  └───────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

**Data flow**: Message arrives on a channel → gateway routes it to the auto-reply dispatcher → dispatcher runs the Pi agent → agent uses tools, generates a response → dispatcher sends the reply back through the originating channel.

---

## 3. The Gateway (`src/gateway/`)

The gateway is the **control plane**. It's a single Express + WebSocket server (default `ws://127.0.0.1:18789`) that orchestrates everything.

### Protocol

JSON-RPC-like frames with AJV schema validation:

```typescript
type RequestFrame  = { id: string; method: string; params?: Record<string, unknown> };
type ResponseFrame = { id: string; result?: unknown; error?: ErrorShape };
type EventFrame    = { event: string; payload?: unknown };
```

Protocol schemas are defined with TypeBox, then auto-generated into JSON Schema for validation and Swift codegen for the macOS/iOS apps. This gives end-to-end type safety from gateway → wire → native client.

### Connection Lifecycle

1. **Handshake** — extract headers, assign connection UUID, start timeout
2. **Auth** — sliding-window rate limiter (10 failures → 5min lockout, loopback exempt)
3. **Active** — dispatch request frames to method handlers, broadcast events
4. **Cleanup** — log close reason, decrement pending replies, remove subscriptions

### Key Design Decisions

- **Local-first**: Binds to loopback by default. Remote access via Tailscale or SSH tunnels — never exposed directly.
- **Stateless**: All persistent state lives in config files and the workspace directory. The gateway can restart cleanly.
- **Lane concurrency**: Operations are gated per resource lane (per agent, per channel) to prevent thundering herds.

---

## 4. Channel System (`src/channels/`)

### The Plugin/Adapter Pattern

Every messaging platform implements a `ChannelPlugin` contract with composable adapters:

```typescript
type ChannelPlugin = {
  id: ChannelId;
  meta: ChannelMeta;
  capabilities: ChannelCapabilities;

  config:     ChannelConfigAdapter;      // Account management
  outbound?:  ChannelOutboundAdapter;    // Message delivery
  gateway?:   ChannelGatewayAdapter;     // Lifecycle (start/stop/login/logout)
  messaging?: ChannelMessagingAdapter;   // Message features
  threading?: ChannelThreadingAdapter;   // Thread support
  streaming?: ChannelStreamingAdapter;   // Streaming replies
  security?:  ChannelSecurityAdapter;    // Access control
  groups?:    ChannelGroupAdapter;       // Group management
  actions?:   ChannelMessageActionAdapter; // Reactions, buttons, polls
  // ... more adapters
};
```

This means adding a new channel is filling out the adapters you need. WhatsApp needs media normalization + QR login; Telegram needs throttling + forum topics; Discord needs guild permissions + slash commands. Each gets exactly the adapters it requires.

### Channel Implementations

| Channel | Framework | Key Features |
|---------|-----------|-------------|
| WhatsApp | Baileys (Web API) | QR login, media handling, group/private distinction |
| Telegram | grammY | Throttler + sequentializer middleware, forum topics, /commands |
| Slack | Bolt | Event API, thread_ts threading, actions/buttons, scopes auth |
| Discord | discord.js | Guild channels, DMs, threads, slash commands, reactions |
| Signal | signal-cli | Secure messaging, group v2 |
| iMessage | BlueBubbles | macOS-native, media bridging |
| Google Chat | API | Spaces, cards, app commands |
| Matrix | matrix-js-sdk | E2E encryption, rooms |

### Plugin Loading

Plugins are lazy-loaded from a registry, cached per instance, deduplicated by channel ID, and sorted by `meta.order`. The registry supports hot-swapping without gateway restart (in some cases).

---

## 5. Message Flow (Inbound → Agent → Outbound)

### Inbound

1. Channel monitor receives a platform event (Telegram update, Discord message, Slack event, etc.)
2. Platform-specific handler normalizes it into an `AgentEnvelopeParams`:
   ```
   [telegram/alice@user_123 @ 2024-02-15 10:30:45 UTC]
   Hey, can you check the weather?
   ```
3. `dispatchInboundMessage()` finalizes the context, parses inline directives (model overrides, elevated execution, etc.), and creates a `ReplyDispatcher`.

### Agent Execution

4. The dispatcher calls `getReplyFromConfig()` which runs the Pi agent (embedded Claude).
5. The agent streams its response — tool calls, block replies, and final replies flow through event handlers.

### Outbound

6. The `ReplyDispatcher` serializes outbound delivery:
   - Maintains a `sendChain: Promise<void>` for ordering
   - Adds human-like delays between block replies (800-2500ms)
   - Strips internal tokens (heartbeat markers, silent reply tokens)
   - Deduplicates messages the agent already sent via the `message` tool
7. The channel's `outbound.sendPayload()` adapter delivers to the platform.

### Queue & Batching

When the agent is busy, incoming messages are queued:
- **Collect mode**: Batches multiple messages into a single agent run
- **Queue mode**: Processes individually in order
- **Drop mode**: Discards excess

The drain strategy detects cross-channel messages and forces individual processing to preserve routing integrity.

---

## 6. Agent Runtime (`src/agents/`)

### System Prompt Assembly

`buildAgentSystemPrompt()` constructs the full system prompt from ~30 parameters. It's built in sections, each conditional:

1. **Tooling** — canonical tool list from `coreToolSummaries` (23 built-in) + custom tools, ordered by `toolOrder`
2. **Safety** — hardcoded constitution-inspired rules
3. **Skills** — scans available skills, instructs agent to read SKILL.md only after selection
4. **Memory** — recall section (if `memory_search`/`memory_get` tools available)
5. **Identity** — owner numbers, agent ID
6. **Time** — current date/time + timezone
7. **Messaging** — channel-specific message tool hints, inline buttons per channel capability
8. **Workspace** — absolute workspace directory + notes
9. **Sandbox** — Docker runtime info if sandboxed
10. **Model Aliases** — configured alias→model mappings
11. **Project Context** — SOUL.md + other workspace bootstrap files (truncated to 20K chars)
12. **Runtime Info** — host, OS, arch, node version, model, shell, channel, capabilities

Result: ~3,000-8,000 lines depending on workspace + tools + context.

### Workspace (`~/.openclaw/workspace/`)

The workspace is the agent's persistent identity layer. Key files:

| File | Purpose |
|------|---------|
| `SOUL.md` | Persona, tone, boundaries — the agent's personality |
| `AGENTS.md` | Agent registry (multi-agent setups) |
| `IDENTITY.md` | Agent identity config |
| `USER.md` | User profile |
| `TOOLS.md` | User-facing tool documentation |
| `HEARTBEAT.md` | Periodic check-in prompt template |
| `MEMORY.md` | Long-term memory index |

On first run, `ensureAgentWorkspace()` creates the directory, copies templates, and optionally `git init`s it. Users are encouraged to keep this as a **separate private git repo** for backup.

### Bootstrap Flow

```
ensureAgentWorkspace()
  ├─ mkdir workspace recursively
  ├─ writeFileIfMissing() each template file (flag "wx" = fail if exists)
  ├─ ensureGitRepo() if brand new
  └─ Return paths for all files

buildBootstrapContextFiles(files)
  ├─ For each file: read, trim to maxChars (20K default)
  ├─ Truncation: head(70%) + ellipsis marker + tail(20%)
  └─ Return [{path, content}] for system prompt injection
```

Subagent sessions get a filtered subset: only `AGENTS.md` and `TOOLS.md`.

### Agent Execution Loop

```
runEmbeddedPiAgent()
  1. Resolve workspace + session lanes
  2. Resolve model + context window + auth profiles
  3. MAIN LOOP with overflow handling:
     ├─ runEmbeddedAttempt() — single model call
     ├─ Track usage (input/output/cache tokens)
     ├─ Auto-compaction on context overflow (up to 3 attempts)
     ├─ Fallback: truncate oversized tool results
     ├─ Auth failover: advance to next profile on auth errors
     ├─ Thinking level downgrade on capability mismatch
     └─ Return result or continue loop
```

### Per-Attempt Lifecycle

Each `runEmbeddedAttempt()`:

1. Setup sandbox context (Docker if enabled)
2. Load workspace skill entries + bootstrap context files
3. Build machine info (hostname, OS, arch, node, shell)
4. Resolve channel capabilities (buttons, reactions, etc.)
5. Create tools via `createOpenClawCodingTools()` — 23+ tools with policy filtering
6. Build system prompt string
7. Acquire session write lock
8. Load/repair session file (JSONL transcript)
9. Create `SessionManager` + `SettingsManager`
10. Stream agent response — process tool calls, block replies, partial replies
11. Return messages + usage + status

---

## 7. Tool System

### Tool Creation

`createOpenClawCodingTools()` produces the agent's tool set:

**Core tools** (from pi-coding-agent library):
- `read`, `write`, `edit`, `apply_patch`, `grep`, `find`, `ls`, `exec`, `process`

**OpenClaw-specific tools**:
- `browser` — Playwright/CDP automation
- `canvas` — A2UI visual workspace
- `message` — send messages across channels
- `gateway` — restart/config management
- `cron` — schedule jobs
- `web_search`, `web_fetch` — internet access
- `image` — image generation
- `sessions_*` — manage agent sessions
- `nodes` — mobile device control
- Channel-specific tools (Discord actions, Slack actions, etc.)

### Tool Policy Pipeline

Tools pass through a multi-layer policy filter before reaching the agent:

```
1. Global profile (basic/advanced/pro/expert)
2. Provider profile
3. Global allow/deny
4. Provider-specific allow/deny
5. Agent-level allow/deny
6. Group policy (channel/group aware)
7. Sandbox policy (Docker restrictions)
8. Subagent policy (hardcoded denials for sessions/gateway/memory)
```

### Tool Wrapping

Each tool is wrapped in several layers:

```
Base Tool
  → wrapToolWithBeforeToolCallHook    (trigger pre-execution hooks)
  → wrapToolParamNormalization        (Claude/Gemini compat)
  → patchToolSchemaForClaudeCompatibility
  → cleanToolSchemaForGemini
  → wrapToolWorkspaceRootGuard        (fs tools only)
  → wrapToolWithAbortSignal
  → Final Tool Definition
```

Before/after hooks fire on every tool call, enabling plugins to intercept, modify, or block tool execution.

---

## 8. Skills System (`src/agents/skills/`)

Skills are specialized agent behaviors, loaded from a hierarchy (highest priority last):

```
openclaw-extra (config + plugin skills)
  ↓
openclaw-bundled (shipped with install)         ← 53 bundled skills
  ↓
openclaw-managed (~/.openclaw/config/skills)
  ↓
agents-skills-personal (~/.agents/skills)
  ↓
agents-skills-project (workspace/.agents/skills)
  ↓
openclaw-workspace (workspace/skills)           ← HIGHEST PRIORITY
```

Each skill has a `SKILL.md` with frontmatter metadata:

```typescript
SkillEntry {
  skill: { name, description, filePath, instructions }
  frontmatter: ParsedSkillFrontmatter
  metadata?: {
    always: boolean,        // auto-load
    skillKey: string,
    requires: { bins, env, config },
    install: SkillInstallSpec[]
  }
  invocation?: {
    userInvocable: boolean,
    disableModelInvocation: boolean
  }
}
```

The system prompt lists available skills; the agent reads a specific `SKILL.md` only after selecting one (prevents bloating context with all skill instructions).

---

## 9. Memory & Sessions

### Memory Search

Vector-based memory with hybrid search:

```typescript
ResolvedMemorySearchConfig {
  sources: ["memory" | "sessions"]
  provider: "openai" | "local" | "gemini" | "voyage" | "auto"
  store: { driver: "sqlite", path: "~/.openclaw/state/memory/{agentId}.sqlite" }
  chunking: { tokens: 400, overlap: 80 }
  query: {
    maxResults: 6,
    minScore: 0.35,
    hybrid: { vectorWeight: 0.7, textWeight: 0.3 }
  }
}
```

Sources:
- **"memory"**: `MEMORY.md` + `memory/*.md` files in workspace
- **"sessions"**: session transcript history (experimental)

### Session Persistence

Sessions are stored as JSONL files with a header:

```json
{"type":"session","version":2,"id":"<sessionId>","timestamp":"...","cwd":"..."}
```

Session keys encode routing:
```
slack:dm:U123456
slack:group:C123456
agent:agentId:slack:group:C123456
agent:agentId:subagent:slack:group:C123456
```

DM scoping modes:
- **Main session** — one session per agent (default)
- **Per-peer** — isolate by sender across channels
- **Per-channel-peer** — isolate by channel + sender (recommended for multi-user)

### Context Management

When the context window overflows:
1. Detect overflow error (up to 3 retry attempts)
2. `compactEmbeddedPiSessionDirect()` — use the model to summarize conversation history
3. Replace N turns with `{role: "user", content: summary}`
4. If compaction fails, fall back to truncating oversized tool results

Usage tracking avoids inflation from tool-loop rounds by reporting the last attempt's prompt context size separately.

---

## 10. Plugin & Extension System (`src/plugins/`)

### Plugin API

Plugins register capabilities through `OpenClawPluginApi`:

```typescript
type OpenClawPluginApi = {
  registerTool(tool, opts?)           // Add agent tools
  registerHook(events, handler)       // React to lifecycle events
  registerHttpHandler(handler)        // Add HTTP endpoints
  registerHttpRoute({path, handler})  // Add HTTP routes
  registerChannel(plugin)             // Add messaging channels
  registerGatewayMethod(method, fn)   // Add RPC methods
  registerCli(registrar)              // Add CLI commands
  registerService(service)            // Background tasks
  registerProvider(provider)          // LLM auth providers
  registerCommand(command)            // Agent commands
  on(hookName, handler)               // Lifecycle hooks
};
```

### Plugin Lifecycle Hooks

- `before_agent_start` / `agent_end`
- `before_compaction` / `after_compaction`
- `message_received` / `message_sending` / `message_sent`
- `before_tool_call` / `after_tool_call`
- `session_start` / `session_end`
- `gateway_start` / `gateway_stop`

### Extension Count

40+ bundled extensions covering:
- **Channels**: Slack, Discord, Telegram, Signal, iMessage, Matrix, Mattermost, Feishu, IRC, Nostr, etc.
- **Memory**: core memory, LanceDB vector store
- **Auth**: Google Gemini, Qwen, MiniMax portal auth
- **Infra**: OpenTelemetry diagnostics, device pairing, copilot proxy

---

## 11. Hooks System (`src/hooks/`)

Event-driven execution for agent lifecycle events. Two-level routing:

- `event.type` (e.g., `"command"`) matches all command events
- `event.type:event.action` (e.g., `"command:new"`) matches specific actions

Hook loading:
1. Scan bundled/managed/workspace directories
2. Filter by eligibility (OS, env, binary deps)
3. Dynamic import with cache-busting (`?t=${Date.now()}`)
4. Register for specified events

Bundled hooks include: boot-md, session-memory, command-logger, bootstrap-extra-files.

---

## 12. Browser & Canvas

### Browser Automation (`src/browser/`)

Chrome DevTools Protocol (CDP) + Playwright integration:
- `captureScreenshot()` — page screenshots
- `evaluateJavaScript()` — execute JS in page context
- `createTargetViaCdp()` — open new tabs
- Sandbox-aware: browser bridged through Docker network when sandboxed

### Canvas / A2UI (`src/canvas-host/`)

Agent-editable visual workspace:
- HTML/CSS/JS UI the agent can create and modify
- Real-time updates via WebSocket
- Cross-platform action bridge:
  - iOS: `window.webkit.messageHandlers.openclawCanvasA2UIAction.postMessage(...)`
  - Android: `window.openclawCanvasA2UIAction.postMessage(...)`

Canvas tool actions: `present`, `hide`, `navigate`, `eval`, `snapshot`, `a2ui_push`, `a2ui_reset`

---

## 13. Mobile & Desktop Apps (`apps/`)

| Platform | Tech | Connection |
|----------|------|-----------|
| macOS | Swift, SPM | IPC via WebSocket to local gateway |
| iOS | Swift, WebKit | WebSocket to gateway (local/Tailscale) |
| Android | WebView | WebSocket to gateway |

All apps connect to the gateway as "nodes" — registered in the node registry, supporting browser proxy, canvas, and camera commands. The shared `OpenClawKit` package provides cross-platform protocol definitions.

---

## 14. Configuration

### Config Sources (precedence order)

1. `openclaw.json` (or `.js/.ts/.cjs/.mjs`) — primary config
2. Environment variable overrides
3. Agent-specific overrides
4. Runtime parameter overrides

### Key Config Sections

```
agents:
  defaults:
    model: "claude-opus-4-6"         # or alias
    models: { fast: { alias: "sonnet-4.5" } }
    bootstrapMaxChars: 20000
  [agentId]:                          # per-agent overrides
    model, tools, memory, messaging

tools:
  profile: "advanced"                 # basic|advanced|pro|expert
  allow: [...], deny: [...]
  exec: { host, security, ask, timeoutSec }
  fs: { workspaceOnly: true }

memory:
  enabled: true
  provider: "auto"
  sources: ["memory"]

skills:
  load: { extraDirs: [...] }
```

### Model Resolution

```
1. Check agents.defaults.model (string or {primary})
2. Check alias index (agents.defaults.models)
3. Parse "provider/model" (default provider: anthropic)
4. Normalize IDs ("opus-4.6" → "claude-opus-4-6")
5. Resolve from model registry
6. Fallback chain: inline models → forward-compat → generic provider
```

Auth profile rotation: if one API key hits rate limits, the system cycles to the next configured profile with cooldown tracking.

---

## 15. Build & Tooling

### Build Pipeline

```bash
pnpm build
  ├─ pnpm canvas:a2ui:bundle         # Bundle A2UI assets
  ├─ tsdown                            # TypeScript → JS (multiple entry points)
  ├─ pnpm build:plugin-sdk:dts        # Generate plugin SDK .d.ts
  ├─ node scripts/canvas-a2ui-copy.ts  # Copy bundled assets to dist/
  ├─ node scripts/copy-hook-metadata.ts
  └─ node scripts/write-build-info.ts  # Inject git hash + timestamp
```

### Quality Tools

| Tool | Purpose |
|------|---------|
| `oxlint` | Type-aware linting (Oxc-based) |
| `oxfmt` | Code formatting |
| `tsgo` | Type checking (TypeScript native preview) |
| `vitest` | Test runner (5 configs: base, unit, e2e, live, coverage) |
| `detect-secrets` | Pre-commit secret scanning |

### Test Strategy

- **Unit** (`vitest.unit.config.ts`): Process fork isolation, max 16 workers, excludes gateway/extensions
- **E2E** (`vitest.e2e.config.ts`): VM fork isolation (stronger), full gateway integration
- **Live** (`vitest.live.config.ts`): Real API keys, sequential, provider integration
- **Coverage**: V8 provider, thresholds: 70% lines/functions/statements, 55% branches

Test isolation: each test gets a temporary `~/.openclaw/` via `withIsolatedTestHome()`. Env vars and globals are unstubbed per test.

### Versioning

Calendar-based: `YYYY.M.D` (e.g., `2026.2.13`). Pre-releases: `vYYYY.M.D-beta.N`. npm dist-tags: `latest`, `beta`, `dev`.

---

## 16. How SOUL.md Privacy Works

Since this was the original question — here's the full picture:

**SOUL.md defines the agent's personality, tone, and boundaries.** It's the most personal file in the system.

**It stays private through location, not encryption:**

1. **Not in the repo** — lives at `~/.openclaw/workspace/SOUL.md`, outside version control entirely
2. **Generated during onboarding** — `ensureAgentWorkspace()` copies from templates on first run
3. **Injected at runtime** — `bootstrap.ts` reads it from disk every session, `system-prompt.ts` detects it by filename and adds persona guidance
4. **Excluded from npm** — `package.json` `"files"` array only ships `dist/`, `docs/`, `assets/`, `skills/`, `extensions/`
5. **Separate git** — users are encouraged to keep workspace in a private git repo

The repo contains only **templates** (`docs/reference/templates/SOUL.md`) showing how to write your own. The actual SOUL.md is local user data — like SSH keys or shell config.

```typescript
// src/agents/system-prompt.ts:557-566
const hasSoulFile = validContextFiles.some((file) => {
  const baseName = file.path.trim().replace(/\\/g, "/").split("/").pop();
  return baseName?.toLowerCase() === "soul.md";
});
if (hasSoulFile) {
  lines.push(
    "If SOUL.md is present, embody its persona and tone. ..."
  );
}
```

---

## 17. Error Handling & Resilience

### Error Classification

```typescript
classifyFailoverReason(message) →
  "rate_limit" | "auth" | "billing" | "context_overflow" |
  "timeout" | "network" | "unknown"
```

### Failover Chain

1. Auth profile fails → mark in cooldown → advance to next profile → retry
2. All profiles exhausted → throw `FailoverError`
3. If fallback model configured → cascade to next model
4. Context overflow → auto-compaction (up to 3 attempts) → truncate tool results → propagate

### Provider-Specific Handling

- **Anthropic**: Thought signature stripping, refusal token scrubbing
- **Google**: Turn order fix (prepend synthetic user message), tool schema sanitization
- **OpenAI**: `apply_patch` tool gating
- **Ollama**: Native streaming bypass for tool call reliability

---

## 18. Cron & Automation (`src/cron/`)

Schedule types:
- `{ kind: "at", at: "2024-03-01T09:00:00Z" }` — one-shot
- `{ kind: "every", everyMs: 3600000 }` — interval
- `{ kind: "cron", expr: "0 9 * * *", tz: "America/New_York" }` — cron expression

Payloads can be system events or full agent turns with model/thinking/timeout config. Delivery modes: none (silent) or announce (send result to channel).

### Heartbeat System

Periodic agent check-in (default: 30min interval):
1. Only runs if `HEARTBEAT.md` has actionable content
2. Agent responds with `HEARTBEAT_OK` (stripped before delivery) or action text
3. Handles markup wrapping (`**HEARTBEAT_OK**`, `<b>HEARTBEAT_OK</b>`)

---

## 19. Security Model

- **DM pairing**: Unknown senders require approval before messages are processed
- **Secure DM mode**: Per-channel-peer session isolation prevents context leakage
- **Auth rate limiting**: Sliding window on WebSocket auth (loopback exempt)
- **Tool policies**: Multi-layer filter prevents unauthorized tool access
- **Sandbox**: Optional Docker isolation for tool execution (workspace mount ro/rw)
- **Secret detection**: Pre-commit hooks + `.secrets.baseline`
- **External content wrapping**: Untrusted content marked with source warnings

---

## 20. Key Numbers

| Metric | Value |
|--------|-------|
| TypeScript lines | ~360K |
| Test files | 1,100+ |
| Bundled extensions | 40+ |
| Bundled skills | 53 |
| Supported channels | 13+ |
| Monorepo packages | 43+ |
| Core agent tools | 23+ |
| Min Node version | 22.12.0 |
| Default gateway port | 18789 |
| Bootstrap max chars | 20,000 |
