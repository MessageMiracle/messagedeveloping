# TGM Relay — Requirements

**Project:** TGM Relay (Telegram Message Relay)  
**Component:** TGM Relay  
**Path:** `tgm-relay/`  
**Status:** Initial requirements draft

## 1. Purpose

Build a small, reliable Telegram message relay service that connects one Telegram bot and one designated Telegram destination with external applications through HTTP.

The system provides two communication directions:

1. **Telegram Webhook** — receives messages from Telegram when Telegram sends updates to the Cloudflare Worker. The Worker filters incoming messages and can forward eligible messages to a configured external URL (Delegate URL).
2. **Send API** — allows authorized external applications to send messages to the configured Telegram destination through the Telegram bot.

The TGM Relay is responsible only for receiving, filtering, forwarding, and sending Telegram messages.

The system does not implement AI, conversation management, or any business logic belonging to external applications. External applications are responsible for processing delegated messages and deciding whether and how to respond.

## 2. Core principles

- Each deployment connects exactly one Telegram bot to one configured Telegram destination.
- The destination is identified by a Telegram `chat_id`.
- The destination can be a private chat, group, supergroup, or channel supported by the Telegram Bot API.
- The system only sends outgoing messages to the configured destination.
- Incoming messages are accepted for delegation only when they belong to the configured destination.
- Telegram is responsible for delivering incoming updates through its Webhook mechanism.
- The Worker handles incoming Telegram updates and optionally delegates eligible messages to an external URL.
- External applications use the Send API to send messages back to the configured Telegram destination.
- The Telegram bot token and destination Chat ID are configured on the server, not supplied by API callers.
- The system does not store conversation history or maintain a conversation database.
- The system must not delegate messages sent by the bot itself, preventing message loops.
- The implementation should remain small and understandable. Do not add unnecessary infrastructure or functionality.

## 3. Deployment and technology

- Runtime: Cloudflare Workers.
- Platform: Telegram Bot API.
- Incoming communication: Telegram Webhook.
- Outgoing communication: Telegram Bot API.
- External application communication: HTTP POST.
- No database is required for the initial implementation.
- Secrets and configuration are stored as Worker secrets/environment bindings, never committed to source control.
- All external communication uses HTTPS.

The Worker exposes:

- One Telegram Webhook endpoint for incoming Telegram updates.
- One Send API endpoint for external applications.

The Telegram Webhook is called by Telegram. It is not an API that external applications need to call.

## 4. Configuration and authentication

The Worker requires the following configuration:

### 4.1 Telegram configuration

- `TELEGRAM_BOT_TOKEN`: Token of the Telegram bot.
- `TELEGRAM_CHAT_ID`: Chat ID of the designated Telegram destination.

These settings identify the only Telegram bot and destination managed by this deployment.

The configured destination may be a private chat, group, supergroup, or channel, provided the bot has the necessary permission to send messages there.

### 4.2 Delegate configuration

- `DELEGATE_URL`: Optional external HTTP endpoint that receives eligible incoming Telegram messages.

When configured, the Worker forwards eligible incoming messages from the configured destination to this URL.

When not configured, the Worker still receives and processes Telegram Webhook updates but does not forward messages externally.

The Delegate URL is independent of the Send API. The external application can use the Send API to send messages back to the configured Telegram destination.

### 4.3 API authentication

- `API_SECRET`: Secret used to authenticate external applications calling the Send API.
- The Send API requires a valid Bearer token in the HTTP Authorization header.
- The Telegram bot token must never be exposed to external applications.
- The Telegram Webhook must validate Telegram's configured webhook secret token.
- Secrets must never appear in public responses, logs, or source control.

### 4.4 General security rules

- Use HTTPS for all external communication.
- Validate incoming request bodies and required fields.
- Apply reasonable request-size limits.
- Do not expose internal errors or secret values in responses.
- Do not allow API callers to select another bot or Telegram destination.
- The configured Telegram Chat ID is the only permitted destination for outgoing messages.

## 5. Telegram Webhook — Incoming messages

The Telegram Webhook receives updates directly from Telegram.

- **Endpoint:** `POST /webhook`
- **Caller:** Telegram servers.
- **Authentication:** Telegram Webhook secret token.

### 5.1 Destination filtering

The Worker processes only messages belonging to the configured `TELEGRAM_CHAT_ID`.

- Messages from other chats must be ignored.
- Messages from private chats, groups, supergroups, or channels other than the configured destination must be ignored.
- Updates that do not contain an eligible message must be ignored.
- The Worker must not delegate messages sent by the bot itself.

The Worker must correctly identify the chat associated with each incoming update and compare its Chat ID with the configured destination.

### 5.2 Message delegation

When an eligible incoming message is received:

1. Validate the Telegram Webhook request.
2. Check that the message belongs to the configured Telegram destination.
3. Check that the message was not sent by the bot itself.
4. If `DELEGATE_URL` is configured, forward the incoming message to that URL using HTTP POST.
5. If `DELEGATE_URL` is not configured, do not forward the message.

The Worker should provide the external application with the relevant Telegram message information, including:

- Original message content.
- Telegram Chat ID.
- Telegram Message ID.
- Sender information, when available.
- Other available message metadata.

The Worker must not interpret the message or implement any AI-specific processing.

The Delegate URL is an optional integration. Its absence must not prevent the Telegram Webhook from operating.

## 6. Send API — Outgoing messages

The Send API allows external applications to send messages to the configured Telegram destination.

- **Endpoint:** `POST /api`
- **Caller:** Authorized external applications.
- **Authentication:** API Secret Bearer token.
- **Destination:** Always the configured `TELEGRAM_CHAT_ID`.

### 6.1 Sending messages

- The API accepts a message request from an external application.
- The Worker validates the request.
- The Worker uses the configured Telegram bot token to send the message through the Telegram Bot API.
- Messages must always be sent to the configured Telegram destination.
- The caller cannot specify another destination Chat ID or bot.
- The API returns the result of the Telegram sending operation, including the Telegram Message ID when available.

### 6.2 Permission boundary

The Send API only allows external applications to send messages to the configured Telegram destination.

It does not allow callers to:

- Change the configured bot token.
- Change the configured destination Chat ID.
- Send messages to other Telegram chats.
- Change the Delegate URL.
- Access Telegram bot administration functions.

Request formats, response structures, validation rules, and error codes are defined in `api.md`, which is part of these requirements.

## 7. Message flow and delegation

The intended communication flow is:

### 7.1 Telegram-to-external-application flow

1. A human or another eligible sender sends a message in the configured Telegram destination.
2. Telegram delivers the update to the Worker Webhook.
3. The Worker validates and filters the update.
4. The Worker forwards the eligible message to `DELEGATE_URL`, if configured.
5. The external application processes the message independently.

### 7.2 External-application-to-Telegram flow

1. The external application decides to send a message.
2. It calls the Worker's Send API with an authenticated request.
3. The Worker sends the message using the Telegram Bot API.
4. The message appears in the configured Telegram destination.

The Worker does not automatically generate replies or require the Delegate URL to call the Send API.

The two communication directions remain independent.

## 8. Scope limitations

The initial implementation does not include:

- AI model integration.
- Conversation or message history storage.
- User accounts or multi-user authorization.
- Multiple Telegram bots per deployment.
- Multiple Telegram destinations per deployment.
- A dashboard or web interface.
- Message editing or deletion.
- Telegram chat administration.
- Message processing or business logic belonging to external applications.

Additional functionality requires updating this requirements document before implementation.