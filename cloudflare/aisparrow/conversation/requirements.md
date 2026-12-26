# Conversation Service — Requirements

**Project:** AI-Sparrow
**Component:** Conversation Service
**Status:** Initial requirements
**Runtime:** Cloudflare Workers
**Language:** TypeScript

## 1. Purpose

Provide one persistent conversation authority for the single owner across all Sparrow clients.

The Conversation Service stores conversations and messages, assembles bounded context, calls
AISparrow for chat and transcription, and makes the same history available to the Android APK and
the web client.

AISparrow remains stateless. It routes requests to AI providers and does not store conversations.

## 2. Architecture

```
Android APK ─────────────────┐
                             ├──> Conversation Service ──> AISparrow
Web browser ──> Pages ───────┘              │
             Functions                      └──> D1 (rack schema)
```

- The APK connects to the Conversation Service with a device bearer token.
- The web client connects through same-origin Pages Functions. The browser does not call the
  Conversation Service or AISparrow directly.
- The Conversation Service is the only service that reads or writes conversation tables.
- The Conversation Service calls AISparrow using its own server-side credentials.
- AISparrow provider and model selection remain internal to AISparrow.
- The owner is single. All clients and devices share one conversation history.
- The Conversation Service uses the DA Ecosystem Protocol.
- Tables are created through the rack service. The service does not run migrations or DDL at
  runtime.

References:

- AISparrow requirements:
  https://raw.githubusercontent.com/MessageMiracle/messagedeveloping/main/cloudflare/aisparrow/requirements.md
- Rack schema:
  https://raw.githubusercontent.com/MessageMiracle/messagedeveloping/main/shared/rack.md
- DA protocol:
  https://raw.githubusercontent.com/MessageMiracle/messagedeveloping/main/shared/da-system-protocol.md

## 3. DA Ecosystem Protocol

- Runtime: Cloudflare Workers.
- Language: TypeScript.
- Service name: `sparrow-conversation`.
- Instance ID: `default`.
- Protocol version: `v1`.
- `POST /api` — JSON requests.
- `POST /raw` — audio transcription requests.
- `GET /meta` — service metadata.
- Authentication: HTTP Bearer token.

All application operations must be exposed through the DA Protocol. Do not introduce a separate
REST resource API.

The service must:

- Use the standard DA request envelope.
- Return standard `ack` and `nack` responses.
- Preserve `request_id`.
- Provide `responder_id` as `sparrow-conversation/default`.
- Return service metadata from `/meta`:

```json
{
  "service_name": "sparrow-conversation",
  "instance_id": "default",
  "app_version": "1.0.0",
  "protocol_version": "v1"
}
```

## 4. Ownership, Authentication and Devices

### 4.1 Single owner

The system has one owner. There is no users table and no multi-user access model.

- Every conversation belongs to the single owner.
- The owner ID is a deployment value, for example `OWNER_ID=owner`.
- All paired devices are devices of that owner.
- There is no per-device conversation copy. Every device sees the same conversations.

### 4.2 Device tokens

Each device authenticates with a random bearer token.

- The raw device token is returned only once, when the device is paired.
- Only a SHA-256 hash of the device token is stored in `conv_devices.c2`.
- The service looks up the hash on every authenticated request.
- Revoked devices are rejected with `unauthorized`.
- Raw tokens must never be logged, stored in D1, or returned in error responses.

The APK stores its device token in Android Keystore.

### 4.3 Pairing

A device is paired once with the owner setup token.

- `PAIRING_TOKEN` is a Worker secret.
- `device_pair` uses the pairing token as its bearer token.
- The service returns a new `device_id` and a new device token.
- The pairing token is not stored on the device after setup.
- `device_list` and `device_revoke` use a normal device token.
- Revoking a device does not delete conversations.

### 4.4 Web access

The web app and its API must not be public.

- `/app` and `/api/*` MUST be protected by Cloudflare Access or an equivalent single-owner login.
- Pages Functions MUST reject unauthenticated requests before forwarding to the Conversation
  Service.
- Pages Functions may use a server-side web device token; the browser must never receive it.
- The final web access mechanism is an open decision. Cloudflare Access is the preferred option.

If the web app is not gated, the single owner's entire conversation history is exposed to any
visitor. The web gate is therefore a release requirement, not an optional enhancement.

### 4.5 AISparrow credentials

The Conversation Service holds the AISparrow URL and bearer token as Worker secrets. See §4.6.

Clients must not receive the AISparrow token. Once this service is live, the APK and Pages Functions
must stop calling AISparrow directly.

### 4.6 Service configuration

Worker secrets and bindings:

- `CONVERSATIONS_DB`: D1 binding for conversation storage.
- `OWNER_ID`: fixed owner ID used in `conv_conversations.c2`.
- `PAIRING_TOKEN`: one-time device pairing credential.
- `AISPARROW_URL`: AISparrow base URL.
- `AISPARROW_TOKEN`: AISparrow bearer token.
- `APP_VERSION`: value returned by `/meta`.
- `CONTEXT_MAX_MESSAGES`: optional context cap, default 30.
- `CONTEXT_MAX_CHARS`: optional context cap, default 48000.

## 5. API Operations

All JSON operations use `POST /api`.

### 5.1 conversation_create

Creates an empty conversation.

Input:

- `title`: optional string, maximum 120 characters.
- `tier`: optional `low` (default) or `high`.
- `system_prompt`: optional string, maximum 4,000 characters.

Output (`ack.payload`):

- `conversation`: conversation object.

A conversation object contains:

- `id`
- `title`
- `tier`
- `system_prompt`
- `message_count`
- `created_at`
- `updated_at`

If `title` is empty, the default is `New conversation`.

Clients may create conversations eagerly or lazily. Empty conversations are allowed.

### 5.2 conversation_list

Lists active conversations for the owner.

Input:

- `limit`: optional, default 30, maximum 100.
- `cursor`: optional opaque pagination cursor.

Order:

- Most recently updated conversation first.
- Deleted conversations are excluded.

Output:

- `conversations`: array of conversation summaries.
- `next_cursor`: present when more results exist.

Each summary contains:

- `id`
- `title`
- `preview`
- `message_count`
- `tier`
- `created_at`
- `updated_at`

### 5.3 conversation_get

Loads one conversation and a page of its messages.

Input:

- `conversation_id`: required.
- `limit`: optional, default 100, maximum 500.
- `cursor`: optional opaque cursor for older messages.

Behavior:

- Without `cursor`, return the newest `limit` messages in chronological order.
- `next_cursor`, when present, points to the oldest returned message.
- Passing `next_cursor` returns the previous page of older messages.
- `has_more` indicates whether older messages exist.
- Deleted or unknown conversations return `conversation_not_found`.

Output:

- `conversation`: conversation object.
- `messages`: array of message objects.
- `has_more`: boolean.
- `next_cursor`: optional opaque cursor.

A message object contains:

- `id`
- `turn_id`
- `role`: `user` or `assistant`
- `content`
- `status`: `pending`, `complete`, or `failed`
- `provider`: optional
- `model`: optional
- `tier`: optional
- `error`: optional error text
- `created_at`

Failed turns are included in history with `status: "failed"`. Clients may render them as failed
messages; they are never sent to AISparrow as context.

### 5.4 conversation_update

Updates conversation metadata or future-turn settings.

Input:

- `conversation_id`: required.
- `title`: optional, maximum 120 characters.
- `tier`: optional `low` or `high`.
- `system_prompt`: optional, maximum 4,000 characters.

Output:

- Updated conversation object.

Settings affect future turns only. Existing messages keep the provider, model and tier recorded
with them.

### 5.5 conversation_delete

Deletes a conversation for the owner.

Input:

- `conversation_id`: required.

Behavior:

- Mark the conversation deleted immediately.
- Remove it from list and get results.
- Best-effort delete its messages.
- Return success even if the conversation was already deleted.

Output:

- `deleted: true`

Deleted content is not recoverable through the API.

### 5.6 chat

Sends one user message to AISparrow and stores the complete turn.

Input:

- `conversation_id`: required.
- `turn_id`: required, client-generated UUID.
- `message`: required, 1–8,000 characters.

The client MUST NOT send conversation history. The Conversation Service owns the history and builds
the context.

Behavior:

1. Validate ownership and conversation state.
2. Check whether `turn_id` already exists.
3. Store the user message with status `pending`.
4. Load the last completed messages from D1.
5. Add the conversation system prompt and bounded context.
6. Call AISparrow `POST /api` with action `chat`.
7. On success, store the assistant message with status `complete`.
8. Mark the user message `complete`.
9. Update the conversation message count, preview and updated time.
10. Return the assistant response.

Output (`ack.payload`):

- `conversation_id`
- `turn_id`
- `user_message_id`
- `assistant_message_id`
- `content`
- `provider`
- `model`
- `tier`
- `usage`: upstream usage, passed through unchanged.
- `attempts`: optional upstream attempts, passed through unchanged.
- `created_at`

Message IDs are deterministic:

- User message ID: `<turn_id>`
- Assistant message ID: `<turn_id>:assistant`

This makes retries idempotent.

Retry behavior:

- If the assistant is already complete, return the stored assistant response without calling
  AISparrow again.
- If the user message is failed, a retry with the same `turn_id` may reset it to `pending` and try
  again.
- If the user message is still pending, return `turn_in_progress`. A pending turn older than ten
  minutes may be treated as stale and retried.
- A `turn_id` must not be reused for different message content. If the stored user content differs,
  return `invalid_request`.

On AISparrow failure:

- Mark the user message `failed`.
- Store the error text in message metadata.
- Return a `nack` with the upstream error code and details.
- Do not create an assistant message.

### 5.7 transcribe

Transcribes audio without storing it.

Endpoint: `POST /raw`

Headers:

- `Authorization: Bearer <device-token>`
- `X-DA-Action: transcribe`
- `X-DA-RequestID`
- `X-DA-Version: v1`
- `X-DA-Language`: optional
- `content-type`: one of the supported audio types

Supported audio types are the same as AISparrow:

`audio/mpeg`, `audio/mp3`, `audio/mpga`, `audio/wav`, `audio/x-wav`, `audio/wave`, `audio/flac`,
`audio/x-flac`, `audio/ogg`, `audio/opus`, `audio/mp4`, `audio/m4a`, `audio/x-m4a`, `audio/webm`.

Limits:

- Body must be non-empty.
- Body must be at most 25 MB.

Behavior:

- Validate the request.
- Forward the audio to AISparrow `/raw` with action `transcribe`.
- Return the transcript to the client.
- Do not persist the audio.
- Do not create a message. The client sends the edited transcript back through `chat`.

Output (`ack.payload`):

- `text`
- `language`: optional
- `duration`: optional
- `provider`
- `model`
- `usage`: optional, passed through unchanged.
- `attempts`: optional, passed through unchanged.

Example:

```bash
curl -sS -X POST "https://<conversation-worker-host>/raw" \
  -H "Authorization: Bearer <device-token>" \
  -H "content-type: audio/mpeg" \
  -H "X-DA-Action: transcribe" \
  -H "X-DA-RequestID: raw-001" \
  --data-binary @sample.mp3
```

### 5.8 device_pair

Pairs a new device.

Authentication:

- Bearer token must be `PAIRING_TOKEN`.

Input:

- `label`: optional device label, maximum 80 characters.

Output:

- `device_id`
- `token`: raw device token, returned once.
- `created_at`

The service stores only the token hash. The caller must store the raw token securely.

### 5.9 device_list

Lists paired devices.

Authentication:

- Normal device token.

Output:

- Array of devices with `id`, `label`, `created_at`, `last_seen_at`, `revoked`.

### 5.10 device_revoke

Revokes a device.

Authentication:

- Normal device token.

Input:

- `device_id`: required.

Behavior:

- Mark `conv_devices.i1 = 1`.
- The revoked token immediately fails authentication.
- Revocation does not delete conversations.
- Revoking an already revoked device is idempotent.
- Revoking an unknown device returns `device_not_found`.

### 5.11 meta

`GET /meta` returns service metadata and requires no authentication.

## 6. Context and Persistence

### 6.1 What is stored

The service stores:

- Conversations.
- User messages.
- Assistant messages.
- Message status and metadata.
- Conversation settings.
- Device sessions.

The service does not store:

- Audio files.
- Provider credentials.
- AISparrow tokens.
- Raw device tokens.

### 6.2 Context construction

For each `chat` request:

- Use the conversation's stored `system_prompt`.
- Use the current user message.
- Include the last completed messages only.
- Use a default cap of 30 messages or 48,000 characters, whichever is reached first.
- Do not include failed or pending messages from earlier turns.
- Never split a user/assistant pair when trimming.
- Store the full history regardless of the context cap.

The cap is configurable.

### 6.3 Titles

- The default title is `New conversation`.
- After the first successful user turn, if the title is still the default, derive a title from the
  first user message.
- Collapse whitespace and limit the title to 120 characters.
- A user rename always wins.

### 6.4 Previews

- Store a short preview of the latest completed message in the conversation metadata.
- Collapse whitespace and limit the preview to 160 characters.
- The preview is for the conversation list only. It is not used as model context.

### 6.5 Message ordering

- Messages within a conversation are ordered by their D1 row ID ascending.
- Conversation lists are ordered by the conversation `updated_at` timestamp descending.
- Message pages are ordered chronologically; `next_cursor` loads older messages.

## 7. Data Model

All tables use the shared rack schema:

- `id`
- `c1`–`c3`
- `i1`–`i3`
- `d1`–`d3`
- `t1`–`t3`
- `v1`–`v3`

Rack rules:

- Tables are created through the rack service.
- No ORM, migrations, or runtime DDL.
- `c1`–`c3` are limited to 255 characters.
- `t1`–`t3` hold text or JSON.
- `v1` is set on insert and `v2` is refreshed on update.
- Tables do not enforce foreign keys; the service validates ownership and references.
- The service uses a server-side D1 binding for runtime reads and writes. Clients never access D1.

Use a dedicated conversation D1 database when available. If the existing AISparrow database is
shared, keep the `conv_` prefix to avoid collisions.

### 7.1 conv_conversations

| Column | Meaning |
| --- | --- |
| `id` | Internal rack row ID; never exposed |
| `c1` | Conversation UUID; unique, public ID |
| `c2` | Owner ID; `OWNER_ID` |
| `c3` | Title; maximum 120 characters |
| `i1` | State: `0` active, `2` deleted; `1` reserved |
| `i2` | Completed message count |
| `t1` | JSON settings: `{tier, system_prompt, last_preview}` |
| `t2` | Reserved |
| `t3` | Reserved |
| `v1` | Created at |
| `v2` | Updated at |
| `v3` | Reserved |

### 7.2 conv_messages

| Column | Meaning |
| --- | --- |
| `id` | Internal rack row ID; used for ordering and cursors |
| `c1` | Message ID: `<turn_id>` for user, `<turn_id>:assistant` for assistant; unique |
| `c2` | Conversation UUID |
| `c3` | Role: `user` or `assistant` |
| `i1` | Status: `0` pending, `1` complete, `2` failed |
| `i2` | Reserved |
| `i3` | Reserved |
| `t1` | Message content |
| `t2` | JSON metadata: `{turn_id, provider, model, tier, usage, upstream_request_id, error}` |
| `t3` | Reserved |
| `v1` | Created at |
| `v2` | Updated at |
| `v3` | Reserved |

User messages are limited to 8,000 characters. Assistant messages are stored as returned by
AISparrow; the service applies no additional truncation in v1.

### 7.3 conv_devices

| Column | Meaning |
| --- | --- |
| `id` | Internal rack row ID; never exposed |
| `c1` | Device UUID; unique, public ID |
| `c2` | SHA-256 hash of the raw device token; unique |
| `c3` | Device label; maximum 80 characters |
| `i1` | Revoked: `0` active, `1` revoked |
| `t1` | JSON metadata: `{paired_at, last_seen_at, user_agent}` |
| `t2` | Reserved |
| `t3` | Reserved |
| `v1` | Created at |
| `v2` | Updated at |
| `v3` | Reserved |

### 7.4 Indices

Create through the rack service:

- `create_table` for `conv_conversations`, `conv_messages`, and `conv_devices` with
  `c1_unique: true`.
- `conv_conversations`: index `c2`.
- `conv_messages`: index `c2`.
- `conv_devices`: unique index `c2`.

Rack automatically creates an index on `v2` for every table.

## 8. Multi-Device Behaviour

All devices share one owner and one conversation history.

- A conversation started on the APK appears in the web conversation list.
- A conversation continued on the web appears on the APK.
- The list and conversation view refresh on open, on focus, and after a send.
- Real-time push is not part of v1.
- A device may see a `pending` turn from another device; it becomes `complete` or `failed` after
  refresh.
- Two devices may send turns concurrently. Each turn uses its own `turn_id`; messages are ordered by
  D1 row ID. The latest conversation update wins.
- Device revocation only removes access. It does not delete history.

## 9. AISparrow Integration

### 9.1 Chat

The Conversation Service sends a standard DA chat request to AISparrow:

- Endpoint: `POST <AISPARROW_URL>/api`
- Action: `chat`
- Authentication: `Authorization: Bearer <AISPARROW_TOKEN>`

Payload:

- `system_prompt`: conversation system prompt.
- `messages`: bounded, completed context plus the current user message.
- `tier`: conversation tier.

The service does not choose a provider or model. AISparrow returns `provider`, `account_id`,
`tier`, `model`, `content`, `usage`, and optional `attempts`.

### 9.2 Transcription

- Endpoint: `POST <AISPARROW_URL>/raw`
- Action: `transcribe`
- The audio body and content type are passed through.
- Supported types and the 25 MB limit are enforced before forwarding.
- `X-DA-Language` is forwarded when supplied.

### 9.3 Errors

- AISparrow `nack` codes and details are preserved where safe.
- Tokens and provider credentials must never appear in service responses or logs.
- Upstream timeouts produce `upstream_timeout`.
- Repeated provider failures produce `provider_error`.
- Store the upstream request ID in assistant message metadata for diagnosis.

## 10. Error Codes

Every `nack.payload` uses:

```json
{
  "status": "error",
  "code": "<code>",
  "message": "<human-readable message>",
  "details": {}
}
```

| Code | HTTP | When |
| --- | --- | --- |
| `unauthorized` | 401 | Missing, invalid, or revoked device token |
| `pairing_forbidden` | 403 | Missing or invalid pairing token |
| `invalid_json` | 400 | Body is not JSON |
| `unsupported_version` | 400 | Version is not `v1` |
| `unknown_action` | 400 | Action is not implemented |
| `invalid_request` | 400 | Payload, content type, or audio request is invalid |
| `message_too_large` | 400 | User message, title, prompt, or request exceeds a limit |
| `conversation_not_found` | 404 | Conversation is missing or deleted |
| `device_not_found` | 404 | Device is unknown |
| `turn_in_progress` | 409 | The same `turn_id` is already pending |
| `rate_limited` | 429 | Per-device or per-IP limit exceeded |
| `provider_error` | 502 | AISparrow failed or returned a provider nack |
| `upstream_timeout` | 504 | AISparrow timed out |
| `database_error` | 500 | D1 operation failed |
| `method_not_allowed` | 405 | Wrong HTTP method |
| `not_found` | 404 | Unknown path |

## 11. Limits and Retention

Limits:

- User message: 1–8,000 characters.
- Conversation title: 120 characters.
- System prompt: 4,000 characters.
- Device label: 80 characters.
- Audio: 25 MB and an AISparrow-supported content type.
- Chat JSON body: 64 KB.
- `conversation_list`: maximum 100 conversations per page.
- `conversation_get`: maximum 500 messages per page.
- Context: 30 messages or 48,000 characters by default.
- Rate limits are best-effort, per device or IP, and configurable. Initial defaults:
  - chat: 30 requests per minute per device
  - transcribe: 20 requests per minute per device
  - reads: 120 requests per minute per device
  - pairing: 5 requests per minute per IP

Retention:

- Conversation history is retained until the owner deletes it.
- No automatic expiry in v1.
- Deleting a conversation removes it from the API and purges its messages on a best-effort basis.
- Audio is never retained.
- Raw device tokens are never retained; only hashes are stored.

## 12. Security

- The AISparrow token is stored only as a Conversation Service Worker secret.
- Raw device tokens are returned once and stored only as SHA-256 hashes.
- The pairing token is a Worker secret and is never logged.
- The web app and web API must be protected by Cloudflare Access or an equivalent owner login.
- Pages Functions must not expose a service token to the browser.
- The service validates owner ownership on every conversation and device operation.
- Request content and credentials must not be written to logs.
- Error messages must not include bearer tokens, provider credentials, or raw audio.
- D1 is not exposed to clients.
- The service validates action, payload shape, content lengths, audio type, and audio size before
  calling AISparrow.

## 13. Out of Scope

- Multiple users, teams, or public sharing.
- Public conversation links.
- Real-time conversation push or collaboration.
- Audio file storage.
- Full-text search, export, archive, or summaries.
- AI-generated titles.
- Provider and model selection; AISparrow owns this.
- Table creation and migration tooling; the rack owns this.
- Web and APK UI implementation details.

## 14. Acceptance Criteria

- A device can pair and receive a token that is not stored in plaintext.
- A device can create, list, open, rename, and delete conversations.
- A conversation survives page/app restart.
- A conversation started on one device is visible on another device after refresh.
- A user can continue an old conversation and the service sends the correct bounded context.
- A completed turn stores both the user and assistant messages with provider and model metadata.
- Retrying the same `turn_id` does not duplicate messages or call AISparrow again after success.
- Audio is transcribed through AISparrow and is not stored.
- Revoking a device blocks its token without deleting history.
- The web app cannot reach conversation data anonymously.
- AISparrow credentials never appear in client responses or browser assets.

## 15. Open Decisions

- Cloudflare Access versus a custom single-owner login for the web app.
- Dedicated conversation D1 database versus shared database with `conv_` tables.
- Whether failed turns should be visible in the main chat timeline or shown as retry notices.
- Retention policy beyond “retain until deleted.”
- Search, export, archive, and summaries in a later version.
- Streaming responses in a later version.