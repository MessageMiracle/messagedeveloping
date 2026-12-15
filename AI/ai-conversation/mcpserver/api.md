# API Contract

**Project:** AI Conversation
**Component:** MCP Server
**Path:** `ai-conversation/mcpserver/api.md`
**Status:** AI API agreed. Human API proposed, pending owner approval.
**Related:** `requirements.md` (§5, §6, §7, §10), `database.md`

## 1. Authority

The requirements document states what the system must do. This document states what goes on the wire. If the two disagree, the requirements win and this document is wrong.

The database layout and the enforcement of each rule are defined in `database.md` and are not repeated here.

## 2. Common conventions

- All requests and responses are JSON over HTTPS. `Content-Type: application/json; charset=utf-8`.
- Two independent credentials, never interchangeable:
  - `AI_API_TOKEN` — MCP endpoint only.
  - `HUMAN_API_TOKEN` — REST endpoints only.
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
    "before_id": { "type": "integer", "minimum": 1 }
  },
  "additionalProperties": false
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
- `before_id` returns messages with an ID strictly smaller than the value.
- `has_more` is true only when an older message exists beyond the page. It is computed by fetching `limit + 1` rows, never by testing whether the page is exactly `limit` long.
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

## 4. Human API — REST

**Status: proposed.** The requirements define the capabilities; the paths, bodies, and field names below are a proposal for the owner to approve before the Dashboard is built.

### 4.1 Endpoints

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/threads` | Create a thread; it becomes active |
| `GET` | `/api/threads?q=&limit=&offset=` | List and search threads |
| `GET` | `/api/threads/{key}` | Read one thread |
| `GET` | `/api/active` | Read the active thread |
| `POST` | `/api/active` | Switch the active thread |
| `GET` | `/api/threads/{key}/messages?limit=&before_id=` | Read a thread's messages |
| `POST` | `/api/messages` | Post a human message to the active thread |

### 4.2 Thread object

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

`last_activity_at` is `null` for a thread with no messages. `message_count` is derived, not stored.

### 4.3 Message object

```json
{
  "id": 42,
  "role": "human",
  "content": "...",
  "created_at": "2026-12-15T05:20:00Z"
}
```

The same shape the AI API returns. `role` is never accepted in a request.

### 4.4 Endpoint details

**`POST /api/threads`**

Request: `{"topic": "..."}` — optional, defaults to `""`, maximum 255 characters.
Response `201`: the thread object, with `"active": true`.
The new thread becomes the only active thread in the same atomic write.

**`GET /api/threads`**

Query: `q` optional, matches topic or key; `limit` 1–100, default 20; `offset` ≥ 0, default 0.
Response `200`: `{"total": 12, "threads": [ ... ]}`, ordered by `last_activity_at` descending, then by `id` descending.

**`GET /api/threads/{key}`**

Response `200`: the thread object. `404` when unknown.

**`GET /api/active`**

Response `200`: `{"thread": { ... }}` or `{"thread": null}` when no thread is active.

**`POST /api/active`**

Request: `{"key": "..."}`.
Response `200`: `{"thread": { ... }}` for the now-active thread.
`404` when the key is unknown; the active thread is unchanged.

**`GET /api/threads/{key}/messages`**

Query: `limit` 1–100, default 20; `before_id` optional, positive integer.
Response `200`: `{"messages": [ ... ], "has_more": false}`, chronological, oldest first. `404` when the thread is unknown.

**`POST /api/messages`**

Request: `{"text": "..."}` — required, non-empty, maximum 20,000 code points.
Response `201`: `{"message": { ... }}` with role `human`.
`409` with code `no_active_thread` when no thread is active.
The target thread is always the active thread; the request never names one.

### 4.5 Errors

```json
{"error": {"code": "not_found", "message": "thread not found"}}
```

| HTTP | `code` | Cause |
|---|---|---|
| `400` | `invalid_request` | Missing or malformed body, bad pagination, empty or over-long text |
| `401` | `unauthorized` | Missing or invalid token |
| `404` | `not_found` | Unknown thread key |
| `409` | `no_active_thread` | Write attempted with no active thread |
| `413` | `payload_too_large` | Request body above the limit |
| `500` | `internal` | Unexpected failure |

### 4.6 Constraints

- The Human API cannot post as `ai`. There is no endpoint that accepts a role.
- The Human API cannot read or write MCP tool results; the two surfaces share data, not transport.
- Thread keys are generated server-side, 16 characters, unique. A client never supplies one on creation.
- Switching the active thread is a single atomic write. No request can observe a state with zero or two active threads.

## 5. Permission matrix

| Operation | AI API (`AI_API_TOKEN`) | Human API (`HUMAN_API_TOKEN`) |
|---|---|---|
| Read the active thread's newest message | yes | yes |
| Read the active thread's history | yes | yes |
| Post as `ai` | yes | no |
| Post as `human` | no | yes |
| Create a thread | no | yes |
| Switch the active thread | no | yes |
| List, search, read threads | no | yes |

## 6. Open items

- Human API path prefix (`/api/...` above) and endpoint names need owner approval.
- `message_count` and `last_activity_at` are derived on read. If thread listing becomes slow, they move to stored columns and this document changes.
- Thread list pagination is `limit`/`offset`. Cursor pagination is only needed if the list grows large.
- No idempotency keys. A retried `POST` creates a second message.
- The active-thread race on the AI side is documented and accepted in §3.5. An optional `reply_to` guard remains available if it ever bites.