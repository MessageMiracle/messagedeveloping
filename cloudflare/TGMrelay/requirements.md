# TGM Relay — Requirements

## Rules for LLM

1. **Highest Priority:** This document is the primary authority for all TGM Relay project requirements. Always follow it when designing, writing, modifying, or reviewing project code.
2. **DA Protocol Reference:** The DA Ecosystem Protocol Specification is an essential reference for this project. Read and follow the specification at:

   https://raw.githubusercontent.com/MessageMiracle/messagedeveloping/main/shared/da-system-protocol.md

3. **Protocol Compliance:** Do not invent, redefine, or unnecessarily modify DA protocol conventions. Follow the specification for authentication, request formats, response formats, endpoints, and other shared protocol rules.
4. **Project-Specific Requirements:** This document defines TGM Relay's specific behavior and requirements. The DA protocol defines common communication conventions, while TGM Relay defines its own actions and payloads.
5. **No Unapproved Complexity:** Do not introduce unnecessary features, services, databases, dependencies, or architectural complexity.
6. **Clarification:** If a requirement is unclear or contradictory, ask the human before making assumptions that affect the architecture or behavior.

## 1. Project Purpose

TGM Relay (Telegram Message Relay) is a lightweight Cloudflare Worker service that relays messages between a designated Telegram chat and external applications through HTTP.

It provides two main capabilities:

- Receive messages from a configured Telegram chat and optionally send them to an external application.
- Allow external applications to send messages and files to the configured Telegram chat.

TGM Relay is a transport service. It does not implement application-specific business logic or AI functionality.

## 2. Core Principles

1. Keep the service lightweight and simple.
2. Use the Telegram Bot API for Telegram communication.
3. Follow the DA Ecosystem Protocol for communication with external applications.
4. Do not store conversation history or require a database.
5. Do not implement AI or application-specific business logic.
6. Each deployment uses exactly one Telegram bot and one configured destination chat.
7. External applications cannot choose a different bot or destination chat.

## 3. Runtime and Protocol

### 3.1 Runtime

- Runtime: Cloudflare Workers.
- Telegram integration: Telegram Bot API.
- External communication: HTTPS.

### 3.2 DA Ecosystem Protocol

TGM Relay must follow the DA Ecosystem Protocol Specification:

https://raw.githubusercontent.com/MessageMiracle/messagedeveloping/main/shared/da-system-protocol.md

The LLM must read this document when implementing DA-related functionality. Do not rely only on summaries or assumptions about the protocol.

TGM Relay configuration:

- Service name: `tgm-relay`
- Protocol version: `v1`
- Responder ID: `tgm-relay/default`

TGM Relay must implement the DA communication conventions, including:

- Bearer token authentication.
- `/api` JSON request format.
- `/raw` binary request format.
- DA ACK/NACK response format.
- Request ID handling.
- Service metadata through `/meta`.

Request ID handling means:

- TGM Relay must echo the received request ID in its response.
- TGM Relay must not store request IDs.
- TGM Relay must not perform request deduplication.

Additional service identification requirements:

- `/meta` must identify the service with the service name `tgm-relay`.
- Every ACK or NACK response from `/api` and `/raw` must include `responder_id: "tgm-relay/default"`.

TGM Relay must also use the DA request format when forwarding incoming Telegram updates to delegates, as defined in Section 5.3.

### 3.3 DA Service Field

TGM Relay does not use the DA `service` field or `X-DA-Service` header.

- TGM Relay must not require them.
- TGM Relay must not validate them.
- TGM Relay must not use them for routing or application logic.
- They may be present or absent; TGM Relay ignores them.

This does not change how external DA gateways handle their own routing.

### 3.4 Endpoint Responsibilities

TGM Relay provides these endpoints:

- `POST /api` — JSON-based requests, such as sending text messages.
- `POST /raw` — Binary data requests, such as uploading images and documents.
- `GET /meta` — Service metadata.
- `POST /webhook` — Native Telegram webhook endpoint.

The `/webhook` endpoint is separate from the DA protocol because Telegram sends updates using its own native webhook format.

Wire formats, request headers, payload fields, error codes, and size limits are defined in `api.md`.

## 4. Configuration and Authentication

### 4.1 Plain Variables

Set in the Worker configuration. These are not secret.

- `TELEGRAM_CHAT_ID` — Configured destination chat ID.

### 4.2 Worker Secrets

Set with `wrangler secret put` and available as Worker bindings.

- `TELEGRAM_BOT_TOKEN` — Telegram bot token.
- `TELEGRAM_WEBHOOK_SECRET` — Secret used to validate Telegram webhook requests.
- `DELEGATES` — JSON array configuring external applications that receive incoming Telegram updates. Each entry contains a required `url` and an optional `token`. The `url` is a complete HTTPS endpoint, including its path. TGM Relay must reject entries with a missing or non-HTTPS `url`.

`DELEGATES` is a secret because its entries may contain delegate tokens.

`TELEGRAM_WEBHOOK_SECRET` must contain only `A-Z`, `a-z`, `0-9`, `_`, and `-`, and must be between 1 and 256 characters. Telegram enforces this restriction on the `secret_token` value.

### 4.3 Secrets Store

`DA_WRITE_TOKEN` is stored in the account Secrets Store and bound to the Worker.

- `DA_WRITE_TOKEN` — Bearer token used to authenticate incoming external write requests to `/api` and `/raw`.

Binding configuration:

```toml
[[secrets_store_secrets]]
binding = "DA_WRITE_TOKEN"
store_id = "<STORE_ID>"
secret_name = "DA_WRITE_TOKEN"
```

`DA_WRITE_TOKEN` is read asynchronously with `await env.DA_WRITE_TOKEN.get()`.

### 4.4 Security Requirements

1. Never expose secrets in responses, source code, or logs.
2. Validate Bearer authentication for external write requests using `DA_WRITE_TOKEN`.
3. Validate Telegram webhook requests using Telegram's webhook secret token.
4. Use HTTPS for external communication.
5. When a delegate has a `token`, send it as a Bearer token in the Authorization header. If no token is configured, send the request without an Authorization header.

## 5. Telegram Webhook — Incoming Messages

### 5.1 Endpoint

TGM Relay exposes:

`POST /webhook`

This endpoint receives native Telegram Bot API webhook updates.

It is not an external application API.

The webhook must be registered once per deployment. TGM Relay performs the registration itself through the `register_webhook` action on `/api`, so that the webhook URL, secret, and allowed update types always match the deployment configuration.

Registration must use:

- `url` set to the deployment's `/webhook` endpoint over HTTPS.
- `secret_token` set to `TELEGRAM_WEBHOOK_SECRET`.
- `allowed_updates` set to `["message", "channel_post"]`.

- TGM Relay must never accept a webhook URL from the request.
- Registration must be idempotent. Calling it again replaces the existing registration.
- Registration must not discard pending updates.
- The webhook must be re-registered whenever the endpoint URL or `TELEGRAM_WEBHOOK_SECRET` changes.

### 5.2 Incoming Telegram Updates

TGM Relay receives Telegram updates through the `/webhook` endpoint.

- TGM Relay must validate incoming webhook requests using `TELEGRAM_WEBHOOK_SECRET`.
- TGM Relay must reject webhook requests with a missing or invalid secret using HTTP 401.
- TGM Relay must only process updates from the configured `TELEGRAM_CHAT_ID`.
- TGM Relay must ignore messages sent by the configured Telegram bot itself to prevent message loops.
- TGM Relay must process both `message` and `channel_post` updates.
- TGM Relay must ignore all other update types.
- TGM Relay must respond with HTTP 200 for updates it ignores.
- TGM Relay must forward eligible updates to all configured delegates as described in Section 5.3.
- The original Telegram update object must be forwarded verbatim inside the DA request `payload` field.
- TGM Relay must not modify, normalize, rename, or omit any field of the original Telegram update object. It may only place the object, unchanged, inside the DA request envelope.
- TGM Relay must respond to the Telegram webhook as soon as validation and filtering are complete, without waiting for delegate requests to finish.

### 5.3 Delegation

TGM Relay forwards eligible incoming Telegram updates to every configured delegate in `DELEGATES`, using the DA Ecosystem Protocol.

- Delegation is a DA JSON request sent with `POST` to the delegate's configured `url`.
- The `url` is the complete delegate endpoint, including its path. TGM Relay must not append a path to it.
- Each delegate receives the original Telegram update object inside the DA request `payload` field.
- The Telegram update object must be forwarded verbatim. TGM Relay must not modify, normalize, rename, or omit any field.
- The DA `action` for delegated updates is `incoming_update`.
- The DA `request_id` must be the Telegram `update_id`, converted to a string.
- TGM Relay must not wrap the update in any structure other than the DA request envelope.
- Each delegate entry must contain a `url` and may contain an optional `token`.
- If a delegate has a `token`, TGM Relay sends it as a Bearer token in the Authorization header.
- If a delegate has no `token`, TGM Relay sends the request without an Authorization header.
- TGM Relay must attempt delivery to every configured delegate independently. A failure at one delegate must not prevent attempts to the others.
- TGM Relay must not retry a failed delegate request.
- TGM Relay must apply a timeout to each delegate request and must not wait indefinitely.
- TGM Relay must ignore the delegate's DA response. An ACK or NACK does not change relay behaviour.
- If `DELEGATES` cannot be parsed, TGM Relay must log an error, skip delegation, and continue serving `/api` and `/raw`.
- If `DELEGATES` is empty or not configured, no delegation occurs. Incoming messages are still received and filtered.

## 6. Send API — Outgoing Messages

### 6.1 JSON Endpoint

External applications send JSON requests to:

`POST /api`

This endpoint follows the DA JSON request format and Bearer authentication conventions.

Initially, it supports:

- `send_message` — Send a text message to the configured Telegram chat.

The external application cannot select another Telegram bot or destination chat.

### 6.2 Binary Endpoint

External applications upload binary data to:

`POST /raw`

This endpoint follows the DA raw data request conventions and Bearer authentication.

Initially, it supports:

- `send_photo` — Send an image to the configured Telegram chat.
- `send_document` — Send a document, including PDF files, to the configured Telegram chat.

The request body contains the raw binary file data. Request headers provide the DA request metadata and any additional file metadata required by the action.

TGM Relay uses the configured Telegram bot to send the uploaded file to the configured destination chat.

- TGM Relay must reject a request whose body exceeds the action's limit without buffering the entire body in memory.
- An oversized request must produce an error response. TGM Relay must never accept it silently, because a silent acceptance reports success for a file that was not sent.

### 6.3 Destination

All outgoing messages and files must be sent to the configured `TELEGRAM_CHAT_ID`.

External applications cannot override this destination.

### 6.4 Deployment Action

`/api` also supports one deployment action:

- `register_webhook` — Register the Telegram webhook for this deployment.

- The action takes no parameters. The webhook URL, secret, and allowed update types come from the deployment configuration only.
- The action must be authenticated like every other `/api` request.
- The action must be idempotent.

## 7. Message Flow

### 7.1 Incoming Telegram Updates

1. Telegram sends an update to `POST /webhook`.
2. TGM Relay validates the webhook request using `TELEGRAM_WEBHOOK_SECRET`.
3. TGM Relay checks that the update belongs to the configured `TELEGRAM_CHAT_ID`.
4. TGM Relay excludes messages sent by its own bot to prevent message loops.
5. TGM Relay responds to Telegram with HTTP 200 before delegating, so that Telegram does not redeliver the update.
6. TGM Relay sends the original Telegram update object, unmodified, inside a DA request payload to every configured delegate in `DELEGATES`.
7. If a delegate request fails, TGM Relay ignores the failure, continues with the remaining delegates, and never retries.

### 7.2 Outgoing Text Messages

1. An external application sends a DA JSON request to `POST /api`.
2. TGM Relay validates authentication and the request.
3. TGM Relay uses the configured Telegram bot to send the text message to the configured chat.
4. TGM Relay returns a DA response.

### 7.3 Outgoing Files

1. An external application uploads binary data to `POST /raw`.
2. TGM Relay validates authentication and request metadata.
3. TGM Relay processes the requested file action.
4. TGM Relay uses the configured Telegram bot to send the file to the configured chat.
5. TGM Relay returns a DA response.

### 7.4 Group Migration

When a group is upgraded to a supergroup, its chat ID changes and the configured `TELEGRAM_CHAT_ID` becomes invalid.

- TGM Relay must not store or follow the new chat ID.
- When Telegram reports the migration in an error response, TGM Relay must include the new chat ID in the NACK `message`.
- The operator must update `TELEGRAM_CHAT_ID` and redeploy.

While the configured chat ID is stale, incoming updates are ignored and outgoing requests fail.

## 8. Scope Limitations

The initial implementation focuses on:

- Receiving Telegram messages through webhooks.
- Optionally delegating incoming messages to an external application.
- Sending text messages through `/api`.
- Sending images and documents through `/raw`.
- DA protocol compatibility.

The initial implementation does not require:

- A database.
- Conversation history storage.
- Multiple Telegram bots per deployment.
- Multiple configured destination chats per deployment.
- AI integration.
- Application-specific business logic.
- Additional media types beyond the initial supported scope.

Further capabilities can be considered later without unnecessarily complicating the initial implementation.
