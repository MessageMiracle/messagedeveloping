# API Contract

**Project:** AI Conversation
**Component:** MCP Server
**Path:** `ai-conversation/mcpserver/api.md`
**Status:** AI API agreed. Human API agreed as DA protocol actions. No implementation yet.
**Related:** `requirements.md` (§5, §6, §7, §10), `database.md`

## 1. Authority

The requirements document states what the system must do. This document states what goes on the wire. If the two disagree, the requirements win and this document is wrong.

The database layout and the enforcement of each rule are defined in `database.md` and are not repeated here.

## 2. Common conventions

- All requests and responses are JSON over HTTPS. `Content-Type: application/json; charset=utf-8`.
- Two independent credentials, never interchangeable:
  - `AI_API_TOKEN` — MCP endpoint only.
  - `HUMAN_API_TOKEN` — Human API only.
- Both are sent as `Authorization: Bearer <token>`. Missing or invalid credentials are rejected before any other processing, with `401`.
- Timestamps are ISO 8601 UTC with a `Z` suffix, for example `2026-12-15T05:20:00Z`. The Worker converts the stored value at the response boundary.
- Message text is stored verbatim. Whitespace-only text is rejected; text is never trimmed, normalized, or truncated on the way in.
- Length limits count Unicode code points, as JSON Schema does. A JavaScript `text.length` check counts UTF-16 code units and disagrees for emoji.
- No CORS headers. Both surfaces are called server-to-server; browsers never hold either token.
- Errors never contain SQL, stack traces, environment values, or tokens.

## 3. AI API — MCP

### 3.1 Transport

- Endpoint: `POST /mcp`
- Transport: Streamable HTTP, stateless. No session identifier, no Durable Object, no resumability.
- Responses are `application/json`. Server-sent events are not implemented.
- `GET /mcp` and `DELETE /mcp` return `405` with `Allow: POST`.
- Protocol version: `2025-06-18`, negotiated during `initialize`.
- Supported JSON-RPC methods: `initialize`, `notifications/initialized`, `tools/list`, `tools/call`. Anything else returns `-32601`.

### 3.2 Tools

Exactly three, all operating on the active thread. No tool takes, returns, or accepts a thread key.

#### `get_latest_message`

`inputSchema`:

```json
{ "type": "object", "properties": {}, "additionalProperties": false }
```

`outputSchema`:

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["message"],
  "properties": {
    "message": {
      "oneOf": [
        { "type": "null" },
        {
          "type": "object",
          "additionalProperties": false,
          "required": ["id", "role", "content", "created_at"],
          "properties": {
            "id": { "type": "integer", "minimum": 1 },
            "role": { "enum": ["human", "ai"] },
            "content": { "type": "string" },
            "created_at": {
              "type": "string",
              "format": "date-time",
              "pattern": "^\\d{4}-\\d{2}-\\d{2}T\\d{2}:\\d{2}:\\d{2}Z$"
            }
          }
        }
      ]
    }
  }
}
```

Result when a message exists:

```json
{"message": {"id": 42, "role": "human", "content": "...", "created_at": "2026-12-15T05:20:00Z"}}
```

Result when there is none, or when no thread is active:

```json
{"message": null}
```

#### `get_message_history`

`inputSchema`:

```json
{
  "type": "object",
  "properties": {
    "limit": { "type": "integer", "minimum": 1, "maximum": 100, "default": 20 },
    "before_id": { "type": "integer", "minimum": 1 },
    "after_id": { "type": "integer", "minimum": 0 }
  },
  "additionalProperties": false,
  "not": { "required": ["before_id", "after_id"] }
}
```

`outputSchema`:

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["messages", "has_more"],
  "properties": {
    "messages": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["id", "role", "content", "created_at"],
        "properties": {
          "id": { "type": "integer", "minimum": 1 },
          "role": { "enum": ["human", "ai"] },
          "content": { "type": "string" },
          "created_at": {
            "type": "string",
            "format": "date-time",
            "pattern": "^\\d{4}-\\d{2}-\\d{2}T\\d{2}:\\d{2}:\\d{2}Z$"
          }
        }
      }
    },
    "has_more": { "type": "boolean" }
  }
}
```

- Returns the page in chronological order, oldest first.
- `before_id` returns messages with an ID strictly smaller than the value: the newest page ending before that ID.
- `after_id` returns messages with an ID strictly greater than the value, starting from the oldest. This is the catch-up direction: an AI that has already read up to a known ID fetches only what is new. `after_id: 0` starts at the beginning of the thread.
- Passing both `before_id` and `after_id` is a schema violation and therefore a protocol error.
- With neither, the result is the newest page.
- `has_more` is true only when a further message exists beyond the page in the direction requested — older for `before_id` or the default, newer for `after_id`. It is computed by fetching `limit + 1` rows, never by testing whether the page is exactly `limit` long.
- Empty result: `{"messages": [], "has_more": false}`.

#### `post_ai_message`

`inputSchema`:

```json
{
  "type": "object",
  "properties": {
    "text": { "type": "string", "minLength": 1, "maxLength": 20000 }
  },
  "required": ["text"],
  "additionalProperties": false
}
```

`outputSchema`:

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["ok", "message_id"],
  "properties": {
    "ok": { "const": true },
    "message_id": { "type": "integer", "minimum": 1 }
  }
}
```

Result:

```json
{"ok": true, "message_id": 43}
```

- The server assigns the role `ai`. The client cannot supply a role.
- Whitespace-only `text` is rejected as a tool execution error.
- This tool cannot create threads, change the active thread, or post as the human.

### 3.3 Tool results

- Success: `structuredContent` holding the object above, plus a `content` array containing the same JSON serialized into one text block. Clients that ignore `structuredContent` still receive the data.
- Application data never appears at the top level of a result and never replaces protocol fields such as `content`.

### 3.4 Errors

Protocol errors, returned as JSON-RPC `error`:

| Code | Cause |
|---|---|
| `-32700` | Body is not valid JSON |
| `-32600` | Not a valid JSON-RPC request |
| `-32601` | Unknown method |
| `-32602` | Unknown tool, or arguments that do not match the tool's `inputSchema` |
| `-32603` | Unexpected server failure |

Tool execution errors, returned as a result with `isError: true` and a text message in `content`:

- No active thread on `post_ai_message`.
- Database failure.
- `text` that is whitespace-only after the emptiness check.

The split matters: a schema violation never reaches execution, and an execution failure never becomes a JSON-RPC error. `maxLength` lives in the schema, so an over-long `text` is `-32602`, not `isError`.

### 3.5 Active thread

- Every tool resolves the active thread when that call executes. The server does not lock the thread across calls.
- A human may switch threads between two tool calls, in which case the second call addresses the new thread. This is accepted behavior, not a bug.
- No active thread: reads return empty results, writes return `isError: true`.

## 4. Human API — DA protocol

The Human API follows the DA ecosystem protocol (`shared/da-system-protocol.md`, v2.1). It is used by the Dashboard backend only, never by browser JavaScript.

### 4.1 Transport

- Endpoint: `POST /api`
- Authentication: `Authorization: Bearer <HUMAN_API_TOKEN>`, required on `/api` and `/meta`.
- Content type: `application/json; charset=utf-8`.
- Service name: `ai-conversation`
- `responder_id`: `ai-conversation/default`

Request:

```json
{
  "version": "v1",
  "type": "request",
  "request_id": "req-001",
  "service": "ai-conversation",
  "action": "get_active_thread",
  "payload": {}
}
```

- `version` defaults to `v1`; only `v1` is supported.
- `request_id` is echoed unchanged.
- `service` is accepted and ignored; one service answers on this endpoint.

Success:

```json
{
  "type": "ack",
  "request_id": "req-001",
  "responder_id": "ai-conversation/default",
  "payload": { "thread": null }
}
```

Failure:

```json
{
  "type": "nack",
  "request_id": "req-001",
  "responder_id": "ai-conversation/default",
  "payload": { "status": "error", "code": "NOT_FOUND", "message": "thread not found" }
}
```

The HTTP status matches the outcome: `200` for `ack`, `4xx` or `5xx` for `nack`.

`GET /meta` returns the service descriptor and requires the token:

```json
{ "service_name": "ai-conversation", "instance_id": "default", "app_version": "1.0.0", "protocol_version": "v1" }
```

### 4.2 Actions

| Action | Payload | Result |
|---|---|---|
| `create_thread` | `{topic?}` | `{thread}` |
| `list_threads` | `{limit?, offset?}` | `{total, threads[]}` |
| `get_thread` | `{key}` | `{thread}` |
| `get_active_thread` | `{}` | `{thread}` or `{thread: null}` |
| `switch_active_thread` | `{key}` | `{thread}` |
| `get_messages` | `{key, limit?, before_id?, after_id?}` | `{messages[], has_more}` |
| `post_human_message` | `{text}` | `{message}` |

### 4.3 Objects

Thread:

```json
{
  "key": "z4nzdmt5zpynzzgg",
  "topic": "",
  "active": true,
  "created_at": "2026-12-15T05:10:00Z",
  "last_activity_at": "2026-12-15T05:20:00Z",
  "message_count": 12
}
```

`last_activity_at` is `null` when the thread has no messages. `message_count` is derived on read.

Message:

```json
{ "id": 42, "role": "human", "content": "...", "created_at": "2026-12-15T05:20:00Z" }
```

The same shape the AI API returns. `role` is never accepted in a payload.

### 4.4 Action details

**`create_thread`** — `topic` optional, maximum 255 code points, defaults to `""`. Returns the thread with `active: true`. Creating and activating happen in one atomic write.

**`list_threads`** — `limit` 1–100, default 20; `offset` ≥ 0, default 0. Returns `total` (all threads) and the page, ordered by `last_activity_at` descending, then by ID descending. There is no search action.

**`get_thread`** — `key` required. `NOT_FOUND` when unknown.

**`get_active_thread`** — no payload fields. Returns `{"thread": null}` when no thread is active.

**`switch_active_thread`** — `key` required. Returns the now-active thread. `NOT_FOUND` when unknown, and the active thread is left unchanged.

**`get_messages`** — `key` required; `limit` 1–100, default 20; `before_id` optional positive integer; `after_id` optional integer, minimum 0. `before_id` pages backwards from that ID, `after_id` pages forwards from it, oldest first, with `after_id: 0` starting at the beginning. Passing both is `INVALID_REQUEST`. With neither, the newest page is returned. `has_more` means a further message exists beyond the page in the direction requested, computed by fetching `limit + 1` rows.

**`post_human_message`** — `text` required, non-empty after trimming, maximum 20,000 code points. Stored verbatim; trimming is used only for the emptiness check. Returns the stored message with role `human`. The target is always the active thread; the payload never names one.

### 4.5 Errors

Error payloads use the same shape as `rack.md`:

```json
{ "status": "error", "code": "NOT_FOUND", "message": "thread not found" }
```

| HTTP | `code` | Cause |
|---|---|---|
| `400` | `INVALID_JSON` | Body is not valid JSON |
| `400` | `INVALID_REQUEST` | Envelope or payload fields missing, malformed, out of range, or undeclared |
| `400` | `UNKNOWN_ACTION` | `action` is not one of the seven |
| `401` | `UNAUTHORIZED` | Missing or invalid token |
| `404` | `NOT_FOUND` | Unknown thread key |
| `409` | `NO_ACTIVE_THREAD` | `post_human_message` with no active thread |
| `413` | `PAYLOAD_TOO_LARGE` | Request body above 64 KB |
| `500` | `INTERNAL_ERROR` | Unexpected failure |

### 4.6 Constraints

- No payload accepts a `role`; the server assigns it.
- No payload supplies a thread key on creation; keys are generated server-side, 16 characters, unique.
- Undeclared payload fields are rejected with `INVALID_REQUEST`.
- Switching the active thread is one atomic write; no request can observe zero or two active threads.
- Timestamps are ISO 8601 UTC with a `Z` suffix.

## 5. Permission matrix

| Operation | AI API (`AI_API_TOKEN`) | Human API (`HUMAN_API_TOKEN`) |
|---|---|---|
| Read the active thread's newest message | yes | yes |
| Read a thread's history | active thread only | any thread |
| Post as `ai` | yes | no |
| Post as `human` | no | yes |
| Create a thread | no | yes |
| Switch the active thread | no | yes |
| List and read threads | no | yes |

## 6. Open items

- Confirm the service name (`ai-conversation`) used in the envelope and in `/meta`.
- `message_count` and `last_activity_at` are derived on read. If thread listing becomes slow, they move to stored columns and this document changes.
- Thread list pagination is `limit`/`offset`. Cursor pagination is only needed if the list grows large.
- No idempotency keys. A retried `POST` creates a second message.
- The active-thread race on the AI side is documented and accepted in §3.5. An optional `reply_to` guard remains available if it ever bites.