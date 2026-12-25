# AISparrow Service — Requirements

**Project:** AI-Sparrow
**Component:** Service / Backend API
**Status:** Initial requirements
**Runtime:** Cloudflare Workers
**Language:** TypeScript

## 1. Purpose

Build a unified AI gateway that connects multiple AI providers through a standardized API, supporting text-based chat and audio transcription.

The service manages provider accounts, API credentials, and model configurations, allowing clients to access AI services without handling provider-specific integrations.

## 2. Architecture

- Runtime: Cloudflare Workers.
- Language: TypeScript.
- Database: Cloudflare D1
- API communication: DA Ecosystem Protocol.
- Main endpoint: `POST /api`.
- Metadata endpoint: `GET /meta`.
- Raw endpoint: `POST /raw` (audio transcription, DA protocol §3.2).
- Authentication: HTTP Bearer token.
- Data store: D1 tables use the shared rack schema (id, c1–c3, i1–i3, d1–d3, t1–t3, v1–v3).
  ref: rack schema: https://raw.githubusercontent.com/MessageMiracle/messagedeveloping/main/shared/rack.md
- Tables are created and seeded through the rack service, not through ORM or migration tooling.
- Scheduled maintenance: a Cron Trigger runs hourly to reset the account breaker flag (see §6.1).

## 3. DA Ecosystem Protocol

Follow the existing specification:
ref: da ecosystem protocol: https://raw.githubusercontent.com/MessageMiracle/messagedeveloping/main/shared/da-system-protocol.md

- Service protocol version: `v1`. (version is empty allowed `v1` as default)
- Service name is ignorable here, we dont care if it's exsist or what is the value;(it's for gateway service)
- Use the standard DA request envelope.
- Return standard `ack` and `nack` responses.
- Preserve `request_id` and provide the correct `responder_id`.
- Implement `/meta` with service name, instance ID, application version, and protocol version.

All application operations must be exposed through the DA protocol. Do not introduce a separate REST resource API.

## 4. API Operations

All operations use the DA Ecosystem Protocol.

### 4.1 Chat

- Endpoint: `POST /api`.
- Action: `chat`.
- Input:
  - `system_prompt`: Optional system instructions.
  - `messages`: Conversation messages, including previous conversation history.
  - `options`: Optional generation parameters.
  - `tier`: Optional model class, `low` (default) or `high`.
  - `options.model`: Optional exact model; overrides `tier`.
- Provider and model selection are handled internally by AISparrow.
- Output (`ack.payload`):
  - `provider`: provider that answered.
  - `account_id`: `accounts.id` that answered.
  - `tier`: tier that was requested.
  - `model`: model that actually answered.
  - `content`: assistant text.
  - `message`: raw upstream assistant message object.
  - `usage`: upstream token usage, passed through unchanged.
  - `attempts`: present only when a provider was skipped or failed before the winner;
    each entry is `{account_id, provider, status, error, retryable}`, `status: null`
    means the account was skipped without a network call.
  #### example
    {
      "system_prompt": "You are a helpful assistant.",
      "messages": [
        {
          "role": "user",
          "content": "Hello!"
        },
        {
          "role": "assistant",
          "content": "Hi! How can I help you?"
        },
        {
          "role": "user",
          "content": "Explain Cloudflare Workers."
        }
      ]
    }

### 4.2 Transcribe

- Endpoint: `POST /raw`.
- Action: `transcribe`, taken from `X-DA-Action`; when the header is absent the action defaults to `transcribe`.
- Request metadata: HTTP headers — `X-DA-RequestID`, `X-DA-Version`, optional `X-DA-Language`.
- Input: the audio bytes are the request body. `content-type` must be one of `audio/mpeg`, `audio/mp3`,
  `audio/mpga`, `audio/wav`, `audio/x-wav`, `audio/wave`, `audio/flac`, `audio/x-flac`, `audio/ogg`,
  `audio/opus`, `audio/mp4`, `audio/m4a`, `audio/x-m4a`, `audio/webm`.
- Limits: the body must be non-empty and at most 25 MB.
- Provider and model selection are handled internally by AISparrow.
- Output (`ack.payload`):
  - `provider`: provider that answered.
  - `account_id`: `accounts.id` that answered.
  - `model`: transcription model that answered.
  - `text`: transcript.
  - `language`: detected language, when the provider reports it.
  - `duration`: audio duration in seconds, when the provider reports it.
  - `usage`: upstream usage, passed through unchanged.
  - `attempts`: present only when a provider was skipped or failed before the winner; each entry is
    `{account_id, provider, status, error, retryable}`, same as §4.1.
  #### example
    curl -sS -X POST https://<worker-host>/raw \
      -H "Authorization: Bearer <token>" \
      -H "content-type: audio/mpeg" \
      -H "X-DA-RequestID: raw-001" \
      --data-binary @sample.mp3

## 5. Data Model

### 5.1 accounts
One row per provider account. Existing shared table.

| Column | Meaning |
| --- | --- |
| c1 | Account label, e.g. `owner@example.com-groq` |
| c2 | Provider name; joins to `providers.c1` |
| c3 | Optional base URL override for this account only |
| t1 | JSON object with the credential, e.g. `{"token":"..."}` |
| i1 | Breaker flag. `1` = disabled by the gateway after a failure; `0` or empty = active. Reset hourly by §6.1. |
| v1 | Insert time |

Rows with no usable token in `t1` are ignored.
Accounts with a non-zero `i1` are excluded from rotation until the hourly reset. Because they leave the
rotation entirely, the rotation length shrinks while a breaker is open.

### 5.2 providers
One row per provider.

| Column | Meaning |
| --- | --- |
| c1 | Provider name, unique, lowercase |
| c2 | Base URL (OpenAI-compatible root, no trailing slash required) |
| c3 | Protocol: `openai` (default) or `cloudflare` (Workers AI transcription endpoint) |
| i1 | Operator switch. `1` = disabled; `0` or empty = enabled. Never written by the gateway or the hourly reset. |
| t1 | JSON object of models: `{"low":"<model>","high":"<model>","transcribe":"<model>"}` |

`high` is optional. A provider without `high` cannot serve high-tier requests.
`transcribe` is optional. A provider without `transcribe` cannot serve `/raw` requests.

### 5.3 rotation
One row per action, holding that action's rotation cursor.

| Column | Meaning |
| --- | --- |
| c1 | Fixed key: `aisparrow.chat` for chat, `aisparrow.transcribe` for transcription |
| i1 | Monotonic request counter |
| v2 | Updated on every increment |

## 6. Provider Selection, Rotation and Fallback

Selection is internal; clients never choose a provider.

- Rotation is strict and sequential: the cursor in `rotation.i1` is incremented atomically on every
  request of its action (chat or transcribe), and the request starts at account
  `(i1 - 1) mod account_count`, walking forward with wraparound. Accounts are ordered by `accounts.id`.
- An account is skipped without a call when: its token is missing, its provider has no `providers` row,
  `providers.i1 = 0`, it has no base URL, or it has no model for the requested tier.
- A failed call moves to the next account when the upstream status is 401, 402, 403, 404, 408, 409, 425,
  429, or any 5xx, or when the request times out.
- A 400 or 422 from an upstream stops the rotation and is returned as a client error, because the request
  itself was rejected.
- Tier resolution: `options.model` if present, otherwise the tier's model from `providers.t1`. A high-tier
  request must never silently fall back to a low model; skip the account instead.
- Upstream requests are non-streaming; `stream` is forced to `false`.
- Request timeout defaults to 60000 ms and is configurable per deployment.
- If every account is exhausted, return a nack listing each attempt.

### 6.1 Failure breaker

- A call that fails with `401`, `402`, `403`, or `429` sets `accounts.i1 = 1` for that account and the
  rotation moves on. The failure is also reported in `attempts`.
- `400`, `404`, `422` and any `5xx` never flag an account; they only affect the current request.
- A Cron Trigger runs hourly and clears every breaker with
  `UPDATE accounts SET i1 = 0 WHERE i1 IS NOT 0`, so flagged accounts become eligible again.
  `IS NOT` is used deliberately: it also matches `NULL`.
- `providers.i1` is never touched by the breaker or the reset. It is the only way to disable a provider
  by hand, and it survives every hourly run.
- Selection ignores flagged accounts, so a request never spends a network call on one.

## 7. Error Codes

| code | HTTP | When |
| --- | --- | --- |
| `unauthorized` | 401 | Missing or invalid bearer token |
| `invalid_json` | 400 | Body is not JSON |
| `invalid_request` | 400 | Envelope or payload invalid, including a bad `tier`, an unsupported audio content type, or an empty/oversized body |
| `unsupported_version` | 400 | `version` is not `v1` |
| `unknown_action` | 400 | Action not implemented |
| `no_accounts` | 503 | No usable account rows |
| `no_provider_configured` | 503 | No account could serve the requested tier |
| `provider_error` | 502 | Every attempted provider failed; `details` carries the attempts |
| `method_not_allowed` | 405 | Wrong HTTP method |
| `not_found` | 404 | Unknown path |

## 8. Credentials

- The service bearer token is a worker secret, never a table value.
- Provider credentials live only in `accounts.t1`. They must never appear in source, logs, responses,
  or error messages.
- Rotating a provider key is a row update; no deployment is required.