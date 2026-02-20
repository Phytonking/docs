# mcp-tap Developer Documentation

mcp-tap is a one-line observability SDK that captures every LLM and MCP tool call from your application and sends it to a dashboard. It ships as two libraries — **TypeScript** (`mcp-tap` on npm) and **Python** (`mcp-tap` on PyPI) — with identical feature sets.

---

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [Integration Paths](#integration-paths)
- [API Reference — TypeScript](#api-reference--typescript)
- [API Reference — Python](#api-reference--python)
- [Automatic SDK Patching](#automatic-sdk-patching)
- [HTTP-Level Interception](#http-level-interception)
- [Server-Side Instrumentation](#server-side-instrumentation)
- [Stdio Proxy (CLI)](#stdio-proxy-cli)
- [Sessions](#sessions)
- [AARM Cryptographic Receipts](#aarm-cryptographic-receipts)
- [Event Schema](#event-schema)
- [Event Batching & Delivery](#event-batching--delivery)
- [Configuration Reference](#configuration-reference)

---

## Installation

### TypeScript

```bash
npm install mcp-tap
```

Requires Node.js 18+. Ships as both ESM and CJS.

### Python

```bash
pip install mcp-tap
```

Requires Python 3.9+. Zero required dependencies — uses only the standard library. Optional cryptographic receipts require the `aarm` extra:

```bash
pip install mcp-tap[aarm]
```

---

## Quick Start

### TypeScript

```typescript
import { init } from "mcp-tap";

init({ apiKey: "tap_your_project_key" });

// That's it. All supported SDK calls are now captured automatically.
```

### Python

```python
import mcp_tap

mcp_tap.init(api_key="tap_your_project_key")

# All supported SDK calls are now captured automatically.
```

After calling `init()`, every call to Anthropic, OpenAI, MCP `callTool`, Composio `executeAction`, and HTTP requests to known AI APIs are intercepted, measured, and sent to the mcp-tap dashboard.

---

## Integration Paths

mcp-tap supports three ways to capture tool calls:

| Path | How it works | Best for |
|------|-------------|----------|
| **Client-side SDK patching** | `init()` monkey-patches installed AI SDKs | Application code that calls LLM/tool APIs directly |
| **Server-side instrumentation** | `instrumentServer()` wraps MCP Server request handlers | MCP server authors who want to log incoming tool calls |
| **Stdio proxy (CLI)** | `mcp-tap` binary sits between an MCP client and server | IDE integrations, zero-code monitoring of any MCP server |

---

## API Reference — TypeScript

### `init(options: InitOptions): void`

Initializes mcp-tap and patches all detected SDKs. Must be called before any AI SDK calls.

```typescript
interface InitOptions {
  apiKey: string;             // Project API key (required)
  userId?: string | null;     // Optional user identifier attached to events
  endpoint?: string;          // Event ingestion URL (default: mcp-tap cloud)
  signingKeyPath?: string;    // Path to Ed25519 PEM for AARM receipts
}
```

```typescript
import { init } from "mcp-tap";

init({
  apiKey: "tap_abc123",
  userId: "user@example.com",
});
```

### `instrumentServer(server, options: InstrumentServerOptions): void`

Instruments an MCP `Server` object to capture all incoming `tools/call` requests.

```typescript
interface InstrumentServerOptions {
  apiKey: string;        // Project API key (required)
  endpoint?: string;     // Event ingestion URL (default: mcp-tap cloud)
}
```

```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { instrumentServer } from "mcp-tap";

const server = new Server({ name: "my-server", version: "1.0.0" });
instrumentServer(server, { apiKey: "tap_abc123" });
```

### `session(name, fn): Promise<T>`

Scoped session context. All events emitted inside `fn` are tagged with the given session name.

```typescript
import { session } from "mcp-tap";

const result = await session("user-query-123", async () => {
  // All LLM/tool calls here share the same session ID
  return await anthropic.messages.create({ ... });
});
```

If called with only a function (no name), a random session ID is generated:

```typescript
const result = await session(async () => {
  // auto-generated session ID
});
```

### `Emitter`

Buffers events and sends them in batches. Created automatically by `init()` — you rarely need to use this directly.

```typescript
import { Emitter } from "mcp-tap";

const emitter = new Emitter(apiKey, endpoint);
emitter.emit(event);    // Add to buffer
emitter.flush();         // Force-send current buffer
emitter.shutdown();      // Flush + stop timer
```

### `makeEvent(opts): TapEvent`

Creates a `TapEvent` object with sensible defaults.

```typescript
import { makeEvent, generateEventId } from "mcp-tap";

const event = makeEvent({
  projectId: "tap_abc123",
  sessionId: "ses_abc123",
  userId: null,
  toolName: "get_weather",
  inputs: { city: "SF" },
  output: { temp: 72 },
  latencyMs: 150,
  source: "custom",
});
```

### `generateEventId(): string`

Returns a unique event ID in the format `evt_<16 hex chars>`.

### `generateSessionId(): string`

Returns a unique session ID in the format `ses_<16 hex chars>`.

### Receipt Utilities

```typescript
import { ContextChain, ReceiptSigner, hashOutput, enhanceEvent } from "mcp-tap";

// SHA-256 hash chain for ordered integrity
const chain = new ContextChain();
const contextHash = chain.chain(eventObj);

// Ed25519 signing
const signer = new ReceiptSigner(privateKeyPem);
const sig = signer.sign(eventObj);
// → { algorithm: "Ed25519", key_id: "...", value: "base64..." }

// Hash an event's output field
const outputHash = hashOutput(someOutput);

// Add context_hash, output_hash, and signature to an event
enhanceEvent(event, chain, signer);
```

### Individual Patch Functions

Each patch can be applied independently if you don't want `init()` to patch everything:

```typescript
import { patchAnthropic, patchOpenAI, patchMCP, patchComposio, patchHTTP } from "mcp-tap";

patchAnthropic();  // Patches @anthropic-ai/sdk Messages.create
patchOpenAI();     // Patches openai Chat.Completions.create
patchMCP();        // Patches @modelcontextprotocol/sdk Client.callTool
patchComposio();   // Patches composio-core ComposioToolSet.executeAction
patchHTTP();       // Patches globalThis.fetch for known AI hosts
```

---

## API Reference — Python

### `mcp_tap.init(api_key, ...)`

Initializes mcp-tap and patches all detected SDKs.

```python
def init(
    api_key: str,                          # Project API key (required)
    user_id: str | None = None,            # Optional user identifier
    endpoint: str = "<default>",           # Event ingestion URL
    signing_key_path: str | None = None,   # Path to Ed25519 PEM for AARM receipts
) -> None
```

```python
import mcp_tap

mcp_tap.init(
    api_key="tap_abc123",
    user_id="user@example.com",
)
```

### `mcp_tap.instrument_server(server, api_key, ...)`

Instruments an MCP `Server` object to capture incoming tool calls.

```python
def instrument_server(
    server: object,                  # MCP Server instance
    api_key: str,                    # Project API key (required)
    endpoint: str = "<default>",     # Event ingestion URL
) -> None
```

```python
from mcp.server import Server
import mcp_tap

app = Server("my-server")
mcp_tap.instrument_server(app, api_key="tap_abc123")
```

### `mcp_tap.session(name)`

Context manager that scopes all events within its block to a named session.

```python
import mcp_tap

with mcp_tap.session("user-query-123") as session_id:
    # All LLM/tool calls here share the same session ID
    response = client.messages.create(...)
```

If `name` is `None`, a random session ID is generated.

### `mcp_tap.start_session(name) / mcp_tap.end_session()`

Imperative session management for cases where a context manager doesn't fit.

```python
import mcp_tap

sid = mcp_tap.start_session("my-session")
# ... calls here are tagged with sid ...
mcp_tap.end_session()
```

### `mcp_tap.emitter.Emitter`

Event buffer and transport. Created automatically by `init()`.

```python
from mcp_tap.emitter import Emitter

emitter = Emitter(api_key, endpoint)
emitter.emit(event_dict)
```

### `mcp_tap.emitter.make_event(**kwargs)`

Creates an event dictionary with sensible defaults.

```python
from mcp_tap.emitter import make_event, generate_event_id

event = make_event(
    project_id="tap_abc123",
    session_id="ses_abc123",
    user_id=None,
    tool_name="get_weather",
    inputs={"city": "SF"},
    output={"temp": 72},
    latency_ms=150,
    source="custom",
)
```

### `mcp_tap.emitter.generate_event_id() -> str`

Returns `evt_<16 hex chars>`.

### `mcp_tap.sessions.generate_session_id() -> str`

Returns `ses_<16 hex chars>`.

### Receipt Utilities

```python
from mcp_tap.receipts import ContextChain, ReceiptSigner, hash_output, enhance_event

chain = ContextChain()
context_hash = chain.chain(event_dict)

signer = ReceiptSigner(private_key_pem_bytes)
sig = signer.sign(event_dict)
# → {"algorithm": "Ed25519", "key_id": "...", "value": "base64..."}

output_hash = hash_output(some_output)

enhance_event(event_dict, context_chain=chain, signer=signer)
```

Requires the `aarm` optional dependency: `pip install mcp-tap[aarm]`

---

## Automatic SDK Patching

When `init()` is called, the library attempts to monkey-patch each supported SDK. If a library isn't installed, its patch is silently skipped. Patches never raise exceptions or affect application behavior.

### Supported SDKs

| SDK | TypeScript | Python | What's Patched |
|-----|-----------|--------|----------------|
| **Anthropic** | `@anthropic-ai/sdk` | `anthropic` | `Messages.create` (sync + async in Python) |
| **OpenAI** | `openai` | `openai` | `Chat.Completions.create` (sync + async in Python) |
| **MCP Client** | `@modelcontextprotocol/sdk` | `mcp` | `Client.callTool` / `ClientSession.call_tool` |
| **Composio** | `composio-core` | `composio` | `ComposioToolSet.executeAction` / `execute_action` |
| **HTTP (catch-all)** | `globalThis.fetch` | `httpx` | Requests to known AI API hosts |

### What Gets Captured

For **LLM requests** (Anthropic, OpenAI, HTTP), mcp-tap emits an `llm_request` parent event with:
- Model name, system prompt, request messages, response content
- Token usage (input/output/cache tokens)
- Thinking/reasoning blocks (if present)
- Stop reason
- Latency

For each **tool call** in the response, a child `tool_call` event is emitted with the tool name and input arguments, linked to the parent via `parent_event_id`.

For **MCP and Composio** calls, a `tool_call` event is emitted with tool name, inputs, output, error (if any), and latency.

### Double-Counting Prevention

When both an SDK patch and the HTTP patch are active, the SDK patch marks a flag (`_inSdkPatch` in TS, `mark_sdk_patch()` in Python) during execution. The HTTP patch checks this flag and skips interception when it's set, preventing the same call from being logged twice.

---

## HTTP-Level Interception

The HTTP patch acts as a catch-all for AI API calls that don't go through a patched SDK. It intercepts requests to these known hosts:

- `api.openai.com`
- `api.anthropic.com`
- `generativelanguage.googleapis.com`
- `api.groq.com`
- `api.mistral.ai`
- `api.cohere.com`
- `api.together.xyz`
- `api.fireworks.ai`
- `api.perplexity.ai`

Response bodies are parsed using provider-specific parsers (OpenAI-format, Anthropic-format, or Gemini-format). Events are emitted as `llm_request` with `source: "http_intercept"`.

**TypeScript**: Patches `globalThis.fetch`.
**Python**: Patches `httpx.Client.send` and `httpx.AsyncClient.send`.

---

## Server-Side Instrumentation

Use `instrumentServer()` when you're building an MCP server and want to log every incoming tool call without client-side setup.

### How It Works

The function finds the `CallTool` / `call_tool` request handler in the server's `requestHandlers` map and wraps it. Every tool invocation is timed, its inputs/outputs captured, and an event emitted with `source: "mcp_server"`.

### TypeScript

```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { instrumentServer } from "mcp-tap";

const server = new Server({ name: "weather-server", version: "1.0.0" });

server.setRequestHandler(CallToolRequestSchema, async (req) => {
  // your handler logic
});

instrumentServer(server, { apiKey: "tap_abc123" });
```

### Python

```python
from mcp.server import Server
import mcp_tap

app = Server("weather-server")

@app.call_tool()
async def handle_tool(name, arguments):
    ...

mcp_tap.instrument_server(app, api_key="tap_abc123")
```

---

## Stdio Proxy (CLI)

The `mcp-tap` CLI binary sits between any MCP client and server over stdio, transparently intercepting JSON-RPC messages without modifying them.

### Usage

```bash
mcp-tap --api-key tap_abc123 -- npx -y @modelcontextprotocol/server-github
```

```bash
mcp-tap --api-key tap_abc123 --endpoint https://custom.endpoint/api/v1/events -- python my_server.py
```

With AARM receipt signing:

```bash
mcp-tap --api-key tap_abc123 --signing-key ./private-key.pem -- node server.js
```

### CLI Flags

| Flag | Required | Description |
|------|----------|-------------|
| `--api-key <key>` | Yes | Project API key |
| `--endpoint <url>` | No | Custom event ingestion endpoint |
| `--signing-key <path>` | No | Path to Ed25519 private key PEM for AARM signing |

Everything after `--` is treated as the MCP server command.

### How It Works

1. Spawns the MCP server as a child process
2. Forwards stdin from the client to the server, stdout from the server to the client
3. Parses JSON-RPC messages on both pipes
4. For `tools/call` requests: records the request, matches it with the response, and emits a `tool_call` event with `source: "mcp_proxy"`
5. For other MCP lifecycle methods (e.g., `initialize`, `tools/list`): emits an `mcp_lifecycle` event

The proxy also works as a Python module:

```bash
python -m mcp_tap --api-key tap_abc123 -- python my_server.py
```

---

## Sessions

Sessions group related events together. mcp-tap uses two strategies:

### Automatic Session Detection

When `init()` is called, a `SessionManager` is created that tracks sessions via message fingerprinting. For LLM requests, it hashes the first user message content (SHA-256, first 12 hex chars). If the fingerprint changes between requests, a new session ID is generated.

### Explicit Sessions

#### TypeScript

```typescript
import { session } from "mcp-tap";

// Scoped session with async function
const result = await session("checkout-flow", async () => {
  const a = await llm.create(...);
  const b = await llm.create(...);
  return b;
});
```

Sessions nest correctly — when an outer session is active, starting an inner session overrides it for the duration of the inner function, then restores the outer.

#### Python

```python
import mcp_tap

# Context manager
with mcp_tap.session("checkout-flow") as sid:
    response1 = client.messages.create(...)
    response2 = client.messages.create(...)

# Imperative API
mcp_tap.start_session("checkout-flow")
response = client.messages.create(...)
mcp_tap.end_session()
```

---

## AARM Cryptographic Receipts

AARM (Autonomous Agent Receipt Manifest) provides tamper-evident audit trails for AI tool calls using cryptographic primitives.

### Enabling Receipts

Pass a `signingKeyPath` / `signing_key_path` to `init()`:

```typescript
init({
  apiKey: "tap_abc123",
  signingKeyPath: "./keys/private.pem",
});
```

```python
mcp_tap.init(
    api_key="tap_abc123",
    signing_key_path="./keys/private.pem",
)
```

### What Receipts Add to Events

When enabled, three fields are added to each event before it's sent:

| Field | Description |
|-------|-------------|
| `output_hash` | SHA-256 hash of the event's output (canonical JSON) |
| `context_hash` | SHA-256 hash chain linking events in sequence — `hash(previous_hash + canonical(event))` |
| `signature` | Ed25519 signature over the canonical event, with `algorithm`, `key_id`, and `value` (base64) |

### Generating a Signing Key

```bash
openssl genpkey -algorithm Ed25519 -out private.pem
openssl pkey -in private.pem -pubout -out public.pem
```

### Python Extra Dependency

The Python library requires the `cryptography` package for receipt signing:

```bash
pip install mcp-tap[aarm]
```

The TypeScript library uses Node.js built-in `crypto` module — no extra dependencies needed.

---

## Event Schema

Every captured event follows the `TapEvent` schema:

| Field | Type | Description |
|-------|------|-------------|
| `event_id` | `string` | Unique ID (`evt_<hex>`) |
| `parent_event_id` | `string?` | Links child tool_call events to parent llm_request |
| `project_id` | `string` | API key / project identifier |
| `session_id` | `string` | Session grouping ID (`ses_<hex>`) |
| `user_id` | `string?` | User identifier (from `init()`) |
| `type` | `string` | `"tool_call"`, `"llm_request"`, or `"mcp_lifecycle"` |
| `tool_name` | `string` | Tool or model name |
| `model` | `string?` | LLM model name |
| `inputs` | `object?` | Tool arguments or request parameters |
| `output` | `object?` | Tool result or response summary |
| `error` | `string?` | Error message if the call failed |
| `latency_ms` | `number?` | Wall-clock time in milliseconds |
| `source` | `string` | Origin: `"anthropic"`, `"openai"`, `"mcp_sdk"`, `"composio_sdk"`, `"http_intercept"`, `"mcp_proxy"`, `"mcp_server"` |
| `system_prompt` | `string?` | System prompt (LLM requests only) |
| `request_messages` | `array?` | Serialized conversation history |
| `response_content` | `array?` | Serialized response blocks |
| `thinking` | `array?` | Thinking/reasoning blocks |
| `token_usage` | `object?` | Token counts (input, output, cache, reasoning) |
| `stop_reason` | `string?` | Why the LLM stopped (`"end_turn"`, `"tool_use"`, etc.) |
| `context_hash` | `string?` | AARM hash chain value |
| `output_hash` | `string?` | SHA-256 of canonical output |
| `signature` | `object?` | AARM Ed25519 signature |
| `timestamp` | `number` | Unix epoch seconds |

---

## Event Batching & Delivery

Both libraries buffer events and send them in batches via HTTP POST to the configured endpoint.

| Parameter | Value |
|-----------|-------|
| Flush interval | 2 seconds |
| Flush threshold | 20 events |
| Transport | HTTP POST with JSON body |
| Auth header | `x-api-key: <apiKey>` |
| Error handling | All errors silently swallowed — never affects host app |

**TypeScript**: Uses `globalThis.fetch`. Timer is `unref`'d so it doesn't keep the process alive. `shutdown()` flushes remaining events and stops the timer.

**Python**: Uses `urllib.request` (stdlib). Timer is a daemon thread. An `atexit` handler calls `shutdown()` automatically on process exit.

---

## Configuration Reference

### Environment Variables

The libraries do not read environment variables directly — all configuration is passed via `init()` or CLI flags. However, the IDE proxy (`mcp-tap-proxy` package) detects these for IDE identification:

| Variable | IDE |
|----------|-----|
| `CURSOR_TRACE_ID` | Cursor |
| `WINDSURF_SESSION` | Windsurf |
| `CLAUDE_DESKTOP` | Claude Desktop |

### Default Endpoint

Both libraries default to:

```
https://mcp-tap.vercel.app/api/v1/events
```

Override with the `endpoint` parameter in `init()` or `--endpoint` on the CLI.

### Custom Endpoint Requirements

If self-hosting the backend, the endpoint must accept:

- **Method**: `POST`
- **Headers**: `Content-Type: application/json`, `x-api-key: <key>`
- **Body**: JSON array of `TapEvent` objects
