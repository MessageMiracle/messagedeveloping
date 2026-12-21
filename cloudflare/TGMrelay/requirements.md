# TGM Relay — Requirements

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
7. Do not allow external applications to choose a different bot or destination chat.

## 3. Runtime and Protocol

### 3.1 Runtime

- Cloudflare Workers.
- Telegram Bot API.
- HTTPS for external communication.

### 3.2 DA Ecosystem Protocol

TGM Relay must follow the DA Ecosystem Protocol for its external service API.

- Service name: `tgm-relay`
- Protocol version: `v1`
- Responder ID: `tgm-relay/default`

TGM Relay provides these endpoints:

- `POST /api` — JSON requests.
- `POST /raw` — binary data requests.
- `GET /meta` — service metadata.

The `/api` and `/raw` endpoints follow the DA protocol conventions.

TGM Relay must completely ignore the DA `service` field and `X-DA-Service` header. They are not required, validated, or used by TGM Relay. They may be present or absent.

### 3.3 Endpoint Responsibilities

- `/api` handles JSON-based requests, such as sending text messages.
- `/raw` handles binary data, such as uploading images and documents.
- `/meta` provides service metadata.

Telegram's `/webhook` endpoint is separate from the DA protocol because Telegram sends updates using its own native webhook format.

## 4. Configuration and Authentication

Each deployment must be configured with:

- `TELEGRAM_BOT_TOKEN` — Telegram bot token.
- `TELEGRAM_CHAT_ID` — The configured destination chat ID.
- `API_SECRET` — Bearer authentication secret for external API requests.
- `TELEGRAM_WEBHOOK_SECRET` — Secret used to validate Telegram webhook requests.
- `DELEGATE_URL` — Optional external application endpoint for incoming messages.
- Delegate authentication configuration, if required.

Security requirements:

1. Secrets must never be exposed in responses, source code, or logs.
2. External API requests must use Bearer authentication.
3. Telegram webhook requests must be validated using Telegram's webhook secret token.
4. External communication must use HTTPS.

## 5. Telegram Webhook — Incoming Messages

### 5.1 Endpoint

TGM Relay exposes:

`POST /webhook`

This endpoint receives native Telegram Bot API webhook updates.

It is not an external application API.

### 5.2 Message Filtering

TGM Relay must:

1. Accept messages belonging to the configured `TELEGRAM_CHAT_ID`.
2. Ignore messages from other chats.
3. Ignore messages sent by the configured bot itself to prevent message loops.
4. Allow messages from other users and other bots in the configured chat.
5. Process eligible messages without storing conversation history.

The configured destination chat can be a private chat, group, supergroup, or channel, provided the bot has the necessary permissions.

### 5.3 Delegation

If `DELEGATE_URL` is configured, TGM Relay forwards eligible incoming messages to the external application.

- Delegation uses the DA Ecosystem Protocol.
- TGM Relay acts as a DA client when sending delegated requests.
- If `DELEGATE_URL` is not configured, incoming messages are still received and filtered, but no delegation occurs.

The exact delegated request action and payload format are defined in `api.md`.

## 6. Send API — Outgoing Messages

### 6.1 JSON Endpoint

External applications send JSON requests to:

`POST /api`

This endpoint follows the DA request envelope and Bearer authentication conventions.

Initially, it supports:

- `send_message` — Send a text message to the configured Telegram chat.

The external application cannot select another Telegram bot or destination chat.

### 6.2 Binary Endpoint

External applications upload binary data to:

`POST /raw`

This endpoint follows the DA raw data request conventions.

Initially, it supports:

- `send_photo` — Send an image to the configured Telegram chat.
- `send_document` — Send a document, including PDF files, to the configured Telegram chat.

The request body contains the raw binary file data. Request headers provide the DA request metadata and any additional file metadata required by the action.

TGM Relay uses the configured Telegram bot to send the uploaded file to the configured destination chat.

### 6.3 Destination

All outgoing messages and files must be sent to the configured `TELEGRAM_CHAT_ID`.

External applications cannot override this destination.

## 7. Message Flow

### 7.1 Incoming Messages

1. A message is sent to the configured Telegram chat.
2. Telegram delivers the update to `POST /webhook`.
3. TGM Relay validates the webhook request.
4. TGM Relay checks the chat ID and excludes messages sent by its own bot.
5. If `DELEGATE_URL` is configured, TGM Relay forwards the eligible message to the external application.

### 7.2 Outgoing Text Messages

1. An external application sends a DA JSON request to `POST /api`.
2. TGM Relay validates authentication and the request.
3. TGM Relay uses the configured Telegram bot to send the text message to the configured chat.
4. TGM Relay returns a DA response.

### 7.3 Outgoing Files

1. An external application uploads binary data to `POST /raw`.
2. TGM Relay validates authentication and the request metadata.
3. TGM Relay processes the requested file action.
4. TGM Relay uses the configured Telegram bot to send the file to the configured chat.
5. TGM Relay returns a DA response.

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