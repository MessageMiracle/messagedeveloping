# MCP Server — Requirements

**Project:** AI Conversation  
**Component:** MCP Server  
**Path:** `ai-conversation/mcpserver/`  
**Status:** Initial requirements draft

## 1. Purpose

Build a small, reliable conversation server that stores all threads and messages and provides two separately authenticated interfaces:

1. **AI API** — allows an AI client to read conversation messages and save AI replies. It is exposed through the Model Context Protocol (MCP).
2. **Human API** — allows the Dashboard to create and manage threads, send human messages, and read conversation history.

The MCP Server is the single source of truth for conversation data. The Dashboard and AI clients are clients of this server; neither owns a separate copy of the conversation database.

The server does not call an AI model. It only receives, stores, and returns messages.

## 2. Core principles

- This is a permanently single-owner system. There is one human owner, not a multi-user product.
- All threads and messages are stored centrally by the MCP Server.
- The AI API and Human API use different credentials and have separate permissions.
- Each interface may perform only the operations assigned to its role.
- The server, not the client, decides message roles and validates all input.
- The server must preserve message order and must not silently lose or duplicate messages.
- The implementation should remain small and understandable. Do not add multi-user accounts, teams, sharing, or unnecessary infrastructure.

## 3. Deployment and technology

- Runtime: Cloudflare Workers.
- Database: Cloudflare D1 (SQLite).
- MCP transport: stateless Streamable HTTP.
- The server exposes one MCP endpoint for AI clients and HTTP REST endpoints for the Dashboard.
- Both interfaces use the same Worker code, database, and conversation records.
- Secrets and credentials are configured as Worker secrets/environment bindings, never committed to source control.
- All external communication uses HTTPS.

The MCP Server is a standalone component. The Dashboard is specified separately in `ai-conversation/dashboard/requirements.md`.

## 4. Authentication and permissions

The server has two independent API credentials:

### 4.1 AI API token

- Used only by authorized AI clients connecting through MCP.
- Supplied as a Bearer token in the MCP HTTP Authorization header.
- Stored as a server-side secret (for example, `AI_API_TOKEN`).
- Grants access only to the AI operations listed in Section 5.
- Must not grant access to Human API operations such as creating threads, switching the active thread, or posting as the human.

### 4.2 Human API token

- Used by the Dashboard backend when calling the REST API.
- Supplied as a Bearer token in the HTTP Authorization header.
- Stored as a server-side secret (for example, `HUMAN_API_TOKEN`).
- Grants access only to the Human API operations listed in Section 6.
- Must not grant permission to post messages as the AI or invoke AI-only MCP operations.

### 4.3 General security rules

- Both tokens are independent, private secrets. They must never appear in browser JavaScript, public responses, logs, or source control.
- Missing or invalid credentials are rejected before any protected operation runs.
- Use HTTPS for all requests.
- Validate request bodies, thread identifiers, pagination values, and message content on the server.
- Do not expose database internals or secret values in error responses.
- Apply reasonable request-size limits and basic abuse protection.
- CORS, if needed, must allow only the intended Dashboard origin; CORS is not a substitute for authentication.
- Do not add a user table or multi-user authorization model.

## 5. AI API — MCP interface

The AI API is the interface used by ChatGPT and other compatible AI clients.

**Endpoint:** `POST /mcp`

**Authentication:** AI API token only.

The MCP server exposes exactly these three tools in the initial version:

### 5.1 `get_latest_message`

Reads the newest message in the active thread.

- No thread key is required or exposed to the AI client.
- The role is either `human` or `ai`.
- The AI uses the role to determine whether a human message needs a response.
- Return the result as an object with a single `message` field:

  ```json
  {"message": {"id": 42, "role": "human", "content": "...", "created_at": "..."}}
  ```
- If the active thread has no messages, return `{"message": null}`.
- Never place `content` at the top level of the result. The MCP envelope already has a `content` array, and a top-level `content` in the tool result is overwritten by clients, so the model receives nothing.


### 5.2 `get_message_history`

Reads earlier messages from the active thread.

Arguments:
- `limit`: optional page size; default 20, maximum 100.
- `before_id`: optional message ID used to retrieve an earlier page.

Behavior:
- Return messages in chronological order (oldest first within the returned page).
- Return a `has_more` indicator.
- Do not silently truncate a page without indicating that more history exists.
- The AI client uses this tool when it needs previous context.

### 5.3 `post_ai_message`

Stores a message written by the AI.

Arguments:
- `text`: required message text.

Behavior:
- The server assigns the role `ai`; the client cannot choose or override it.
- The message is saved to the active thread.
- Return confirmation and the newly created message ID.
- Reject empty or invalid message content.
- This tool cannot create threads, change the active thread, or post as the human.

### 5.4 MCP behavior

- The MCP endpoint is stateless; it does not depend on an MCP session or Durable Object.
- The server must implement the agreed MCP protocol version and return valid MCP responses.
- Unknown tool names return a clear tool error.
- Tool results must use a consistent response structure. In particular, application data must not collide with or replace the MCP protocol's own response envelope.
- The AI API must not expose the Human API token or Human API-only operations.

## 6. Human API — REST interface

The Human API is used by the Dashboard backend. It is not called directly from browser JavaScript.

**Authentication:** Human API token only.

The Human API provides these capabilities:

### 6.1 Thread management

- Create a new thread with an optional topic.
- Generate the thread's public identifier on the server using a cryptographically secure random generator.
- List threads, including their topic, identifier, active status, message count, and last activity time.
- Support searching threads by topic or identifier.
- Support pagination for thread lists.
- Switch the active thread after validating that the requested thread exists.
- Read the currently active thread.

Creating a thread makes it the active thread.

### 6.2 Human messages

- Accept a human message for the active thread.
- The server assigns the role `human`; the caller cannot select another role.
- Store the message and return its ID and confirmation.
- Reject empty or invalid message content.

### 6.3 Conversation reading

- Read the messages in a specified thread for Dashboard history display.
- Support pagination so long conversations can be loaded incrementally.
- Return messages in chronological order.
- Include message ID, role, content, and creation time.
- Provide the active thread information needed by the Dashboard.

### 6.4 API permission boundary

The Human API can create and switch threads, read thread lists and histories, and post human messages. It cannot post AI messages.

The AI API can read the active conversation and post AI messages. It cannot create or switch threads, list all threads, or post human messages.

The server must enforce these boundaries even if a client manually calls an endpoint or submits a forged role value.

## 7. Active thread behavior

- There is one active thread for this single-owner deployment.
- The active thread is selected and changed by the human through the Dashboard.
- Creating a thread automatically makes it active.
- Switching threads validates the target before changing the active selection.
- AI MCP tools always operate on the active thread; the AI client does not supply or need a thread key.
- The active-thread state is stored in D1, not in browser local storage or in an MCP client session.
- If no thread is active, AI message operations return a clear error or empty state as appropriate; they must not write a message into an unintended thread.
- Active-thread changes must be handled consistently so a request cannot accidentally be written to an unrelated thread.

## 8. Data model

Conversation data is stored in D1 in two tables: `mcp_threads` and `mcp_messages`. A third table, `mcp_logs`, holds diagnostic request logs and is not part of the conversation record.

The tables use the Rack standard column layout defined in `shared/rack.md`. The mapping of semantic fields to those slots, the indexes, and the way each rule is enforced are defined in `database.md`. That document is part of these requirements and must be kept in step with the implementation.

At minimum, store:

### Threads

- Internal numeric primary key.
- Random public thread identifier (unique).
- Topic (may be empty).
- Active status.
- Creation time.
- Last activity time, or an equivalent reliable way to determine it.

### Messages

- Internal numeric primary key.
- Reference to the owning thread.
- Role: `human` or `ai`.
- Message content.
- Creation time.

Requirements:
- A message must always belong to an existing thread.
- Role values must be constrained to the two supported roles.
- At most one thread may be active, and the database must enforce it.
- Use indexes for thread lookup and chronological message retrieval.
- Message IDs must be globally unique and monotonically increasing for normal inserts. Messages are never deleted, so the sequence cannot be reset by deleting or switching threads.
- Store message text without silently changing its content.
- Use parameterized SQL queries, and database constraints where the schema supports them.
- The database is the authoritative history; clients must not be treated as the source of truth.
- The diagnostic log must never contain credentials or tokens, and must not be used as a source of conversation state.

No migration files are used. The schema is created and changed through the Rack service as described in `database.md`.

## 9. Message ordering and reliability

- Messages in a thread must be returned in a stable chronological order.
- The server must not assume that the newest message is the only unprocessed message.
- Provide cursor-based retrieval for incremental processing when needed, so an AI client can retrieve all messages after a known message ID without skipping intervening messages.
- Support linking an AI reply to the human message it answers (for example, a `reply_to` message ID) if needed to make reply tracking reliable.
- Retried requests should not create duplicate messages when the same operation is submitted more than once; use an idempotency mechanism where appropriate.
- Database writes should be atomic.
- Errors must be explicit and must not report success when a write did not happen.
- Concurrent requests must not corrupt message order, active-thread state, or thread metadata.

The initial MCP tool set remains the three tools in Section 5 unless a change is agreed before implementation. Additional reliability behavior should not silently expand the AI tool permissions.

## 10. HTTP API conventions

- Use appropriate HTTP methods: GET for reads and POST for creation or state changes.
- Use JSON for structured API requests and responses.
- Message submission endpoints may accept a documented raw-text body or a JSON body, but the format must be consistent and explicitly documented. The Dashboard API should favor a structured format with a named `text` field.
- Return appropriate status codes, including 400 for invalid input, 401 for missing/invalid credentials, 404 for unknown resources, and 500 for unexpected server errors.
- Use a consistent JSON error shape.
- Do not reveal stack traces, SQL details, secrets, or internal environment values to clients.

The exact REST paths and JSON schemas will be finalized as part of the implementation API contract.

## 11. Out of scope

The MCP Server does not:

- Provide a chat user interface.
- Handle Dashboard login, password verification, or browser sessions.
- Call an LLM or choose an AI provider/model.
- Manage AI provider API keys.
- Implement user registration, multiple users, roles, teams, or conversation sharing.
- Store a second copy of conversation history for the Dashboard.
- Decide how the Dashboard displays messages or organizes its screens.

Those Dashboard responsibilities belong in `ai-conversation/dashboard/requirements.md`.

## 12. Acceptance criteria

The MCP Server is ready for its first release when:

1. It is deployed as a Cloudflare Worker and connected to its D1 database.
2. It stores threads and messages persistently in D1.
3. The AI API and Human API require different valid tokens.
4. An AI token cannot perform Human API operations, and a Human token cannot perform AI operations.
5. An authorized Dashboard backend can create, list, search, and switch threads.
6. An authorized Dashboard backend can post human messages and read conversation history.
7. An authorized MCP client can retrieve the latest message and paginated history from the active thread.
8. An authorized MCP client can post an AI reply to the active thread.
9. The server assigns message roles and clients cannot impersonate the other side.
10. Creating or switching the active thread changes which conversation the AI API addresses.
11. Invalid credentials, unknown threads, malformed requests, and empty messages are handled safely and consistently.
12. Message ordering and pagination work correctly across multiple threads.
13. Restarting or redeploying the Worker does not lose stored conversation data.
14. No API token or other secret is exposed to browser code or public responses.

## 13. Implementation approach

1. Confirm this requirements document and the API permission boundaries.
2. Define the D1 schema and migrations.
3. Implement shared database and validation logic.
4. Implement the Human REST API.
5. Implement the authenticated MCP endpoint and its three tools.
6. Test authentication separation, thread behavior, message ordering, pagination, and error cases.
7. Deploy to Cloudflare Workers and verify both interfaces against the same D1 data.
8. Document the final API contract for the Dashboard requirements.

---

**Architecture rule:** The MCP Server owns the data and messaging operations. The Dashboard owns the human-facing experience and login. AI clients connect through the AI API. All conversation data lives in one D1 database managed by the MCP Server.
