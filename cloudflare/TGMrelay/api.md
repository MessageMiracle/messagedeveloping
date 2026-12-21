# TGM Relay — API Documentation

**Status:** Draft 0.2
**Service:** TGM Relay
**Service name:** `tgm-relay`
**Protocol:** DA Ecosystem Protocol v1

`requirements.md` is authoritative for service behavior. This document is
authoritative for wire format: endpoints, headers, payload fields, error codes,
and limits.

## 1. Overview

TGM Relay allows external applications to communicate with a configured Telegram
chat through HTTP.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api` | Send JSON-based requests, such as text messages. |
| POST | `/raw` | Upload binary files, such as images and documents. |
| GET | `/meta` | Retrieve service metadata. |
| POST | `/webhook` | Receive incoming Telegram updates. |

The `/api`, `/raw`, and `/meta` endpoints are intended for external applications.

The `/webhook` endpoint is used by Telegram and is not an external application
API.

## 2. Deployment Configuration

Each deployment runs exactly one Telegram bot and one destination chat. The
operator configures these values as described in `requirements.md` Section 4.

External applications do not choose the Telegram bot or the destination chat.
Every outgoing message and file goes to the chat the operator configured.

## 3. Authentication

External applications authenticate every `/api` and `/raw` request with a Bearer
token:

```http
Authorization: Bearer <DA_WRITE_TOKEN>
```

The token is issued by the operator. Requests with a missing or invalid token are
rejected with the error code `unauthorized` and HTTP `401`.

`/meta` and `/webhook` do not use this token.

## 4. DA Ecosystem Protocol

TGM Relay follows the DA Ecosystem Protocol:

https://raw.githubusercontent.com/MessageMiracle/messagedeveloping/main/shared/da-system-protocol.md

TGM Relay uses:

- `/api` for JSON requests.
- `/raw` for binary data requests.
- DA ACK/NACK responses for normal API operations.
- `/meta` for service metadata.

TGM Relay ignores the DA `service` field and `X-DA-Service` header. They are
neither required nor used by TGM Relay.

TGM Relay supports protocol version `v1`. A request that omits `version`, or
sends `"v1"`, is accepted. Any other value is rejected with the error code
`unsupported_version`.

## 5. Send Text Messages — POST /api

External applications use this endpoint to send text messages to the configured
Telegram chat.

### 5.1 Request

**Method:** `POST`

**Path:** `/api`

**Content-Type:** `application/json`

**Authentication:** Bearer token.

### 5.2 Request Format

Requests follow the DA JSON request envelope.

```json
{
  "version": "v1",
  "type": "request",
  "request_id": "example-request-001",
  "action": "send_message",
  "payload": {
    "text": "Hello from TGM Relay!"
  }
}
```

| Field | Required | Description |
|---|---|---|
| `version` | no | Protocol version. Defaults to `v1`. |
| `type` | yes | Must be `"request"`. |
| `request_id` | yes | Client-generated identifier, echoed in the response. |
| `action` | yes | Operation to perform. |
| `payload` | yes | Action-specific parameters. |
| `service` | no | Ignored if present. |

### 5.3 Supported Actions

| Action | Description |
|---|---|
| `send_message` | Send a text message to the configured Telegram chat. |
| `register_webhook` | Register the Telegram webhook for this deployment. |

### 5.4 Payload — send_message

| Field | Type | Required | Description |
|---|---|---|---|
| `text` | string | yes | Message text, from 1 to 4096 characters. |

- Text is sent as plain text. Markdown and HTML are not interpreted.
- A missing or empty `text` is rejected with `invalid_payload`.
- Text longer than 4096 characters is rejected with `invalid_payload`.
- Unknown payload fields are ignored.

### 5.5 Response

TGM Relay returns a DA ACK on success and a DA NACK on failure, as defined in
Section 9.

ACK payload:

| Field | Type | Description |
|---|---|---|
| `message_id` | integer | Telegram message ID of the sent message |

```json
{
  "type": "ack",
  "request_id": "example-request-001",
  "responder_id": "tgm-relay/default",
  "payload": { "message_id": 42 }
}
```

### 5.6 Deployment Action — register_webhook

Registers the Telegram webhook for this deployment. Call it once after deploying
the Worker, and again whenever the endpoint URL or `TELEGRAM_WEBHOOK_SECRET`
changes.

```json
{
  "version": "v1",
  "type": "request",
  "request_id": "register-001",
  "action": "register_webhook",
  "payload": {}
}
```

- The payload must be empty. A payload containing a `url` field is rejected with `invalid_payload`.
- The webhook URL, secret, and allowed update types come from the deployment configuration only.
- The action is idempotent. Calling it again replaces the existing registration.
- Pending updates are not discarded.
- The action is authenticated with the same Bearer token as every other `/api` request.

ACK payload:

```json
{
  "type": "ack",
  "request_id": "register-001",
  "responder_id": "tgm-relay/default",
  "payload": {
    "webhook_url": "https://tgm-relay.example.workers.dev/webhook",
    "allowed_updates": ["message", "channel_post"]
  }
}
```

If `TELEGRAM_WEBHOOK_SECRET` does not satisfy Telegram's character rules,
registration fails with `internal_error` and a message naming the variable.

## 6. Upload Files — POST /raw

External applications use this endpoint to upload binary files to TGM Relay.
TGM Relay sends the uploaded file to the configured Telegram chat.

### 6.1 Request

**Method:** `POST`

**Path:** `/raw`

**Body:** Raw binary file data. Exactly one file per request.

**Authentication:** Bearer token.

### 6.2 Request Headers

| Header | Required | Purpose |
|---|---|---|
| `Authorization` | yes | `Bearer <DA_WRITE_TOKEN>` |
| `X-DA-Action` | yes | `send_photo` or `send_document` |
| `X-DA-RequestID` | yes | Request identifier, echoed in the response |
| `X-DA-File-Key` | yes | Filename, including its extension |
| `X-DA-Version` | no | Protocol version. Must be `v1` when present |
| `Content-Type` | no | MIME type of the body. Advisory only |
| `X-TGM-Caption` | no | Caption for the file. Maximum 1024 characters |

`X-DA-Service` and `X-DA-Prefix` are ignored and not required.

### 6.3 Filename Rules

`X-DA-File-Key` provides the filename sent to Telegram.

- Only the final path component is used. `reports/2026/q1.pdf` becomes `q1.pdf`.
- The filename must contain an extension of 1 to 5 alphanumeric characters.
- The extension determines the file type Telegram sees. `Content-Type` does not.
- `send_photo` requires a `.jpg`, `.jpeg`, or `.png` extension. Any other extension is rejected with `invalid_payload`.

### 6.4 Supported Actions and Limits

| Action | Telegram method | Allowed extensions | Maximum size |
|---|---|---|---|
| `send_photo` | `sendPhoto` | `.jpg`, `.jpeg`, `.png` | 10 MB |
| `send_document` | `sendDocument` | any extension | 50 MB |

- The size limit is checked against `Content-Length` before the body is read.
- A request exceeding the limit is rejected with `payload_too_large` and HTTP `413`. The body is not read, processed, or forwarded.
- An oversized upload is never silently accepted. A NACK is always returned.
- Telegram's own rejection is the backstop for requests without `Content-Length`.
- An empty body is rejected with `invalid_payload`.
- File content is not inspected. TGM Relay relies on the filename extension and on Telegram's own validation.
- A caption longer than 1024 characters is rejected with `invalid_payload`.

### 6.5 Response

TGM Relay returns a DA ACK on success and a DA NACK on failure, as defined in
Section 9.

ACK payload:

| Field | Type | Description |
|---|---|---|
| `message_id` | integer | Telegram message ID of the sent file |

## 7. Service Metadata — GET /meta

TGM Relay reports its identity through this endpoint.

**Method:** `GET`

**Path:** `/meta`

**Authentication:** none

`/meta` is read-only and does not require a Bearer token.

### 7.1 Response

The response is a plain JSON object as defined by the DA Ecosystem Protocol. It
is not a DA ACK or NACK response.

```json
{
  "service_name": "tgm-relay",
  "instance_id": "default",
  "app_version": "1.0.0",
  "protocol_version": "v1"
}
```

| Field | Value |
|---|---|
| `service_name` | `"tgm-relay"` |
| `instance_id` | `"default"` |
| `app_version` | Version of the deployed TGM Relay software |
| `protocol_version` | `"v1"` |

`app_version` and `protocol_version` are independent. `app_version` changes when
the relay software is updated. `protocol_version` changes only if the DA
interface changes.

### 7.2 Restrictions

- `service_name` and `instance_id` combine into the `responder_id`
  `tgm-relay/default` used by every ACK and NACK.
- `/meta` must not expose bot tokens, chat IDs, delegate URLs, or any other
  configuration value.
- A non-`GET` request returns HTTP `405`.

## 8. Incoming Telegram Messages — POST /webhook

TGM Relay receives incoming Telegram updates through its native webhook endpoint:

`POST /webhook`

This endpoint is configured with Telegram and is not intended for external
applications to call directly. It is not a DA endpoint.

### 8.1 Webhook Authentication

Telegram sends the configured secret in the `X-Telegram-Bot-Api-Secret-Token`
header. TGM Relay rejects requests whose header does not match
`TELEGRAM_WEBHOOK_SECRET`.

| Condition | Response |
|---|---|
| Missing or invalid secret header | `401` |
| Update belongs to another chat | `200`, ignored |
| Update sent by the relay's own bot | `200`, ignored |
| Unsupported update type | `200`, ignored |
| Eligible update | `200`, then delegation runs |

TGM Relay responds `200` before delegate requests complete, so Telegram does not
redeliver the update. Ignored updates should be logged for diagnosis.

### 8.2 Eligible Updates

TGM Relay processes `message` and `channel_post` updates. All other update types
are ignored.

### 8.3 Delegation Request

Each eligible update is forwarded to every configured delegate as a DA JSON
request.

**Method:** `POST`

**URL:** the delegate's configured `url`, used as-is

**Content-Type:** `application/json`

**Authorization:** `Bearer <delegate token>`, omitted when the delegate has no
`token`

```json
{
  "version": "v1",
  "type": "request",
  "request_id": "812345678",
  "action": "incoming_update",
  "payload": {
    "update_id": 812345678,
    "message": {
      "message_id": 42,
      "date": 1766000000,
      "chat": { "id": -1001234567890, "type": "supergroup", "title": "..." },
      "from": { "id": 1234567, "is_bot": false, "first_name": "..." },
      "text": "Hello"
    }
  }
}
```

The example above is abbreviated. Real payloads contain every field Telegram
sent, unchanged.

| Field | Value |
|---|---|
| `version` | `"v1"` |
| `type` | `"request"` |
| `request_id` | Telegram `update_id`, as a string |
| `action` | `"incoming_update"` |
| `payload` | The Telegram update object, verbatim and unmodified |

`payload` is the update exactly as Telegram sent it. TGM Relay does not rename,
reorder, omit, or add fields inside it. The `service` field is not sent and is
ignored if present.

### 8.4 Delegate Response

The delegate replies with a DA ACK or NACK. TGM Relay ignores the response and
does not retry.

```json
{
  "type": "ack",
  "request_id": "812345678",
  "responder_id": "delegate/default",
  "payload": {}
}
```

### 8.5 Delivery Rules

- Every delegate is attempted independently.
- A failed, slow, or unreachable delegate does not affect the others.
- Each delegate request has a timeout of 10 seconds.
- No retries are performed.

### 8.6 Media

`payload` carries the Telegram update verbatim, including media descriptors such
as `photo`, `document`, and `voice`. These contain Telegram `file_id` values only.

TGM Relay does not download or forward file bytes, and a `file_id` cannot be
resolved without the bot token. Media content forwarding is out of scope for v1.

### 8.7 No Delegates

If `DELEGATES` is empty or unset, no delegation occurs. Incoming updates are
still validated and filtered.

### 8.8 Webhook Registration

Registration is performed by TGM Relay itself. After deploying, call `/api` once
with `action: "register_webhook"` (see Section 5.6).

The manual `setWebhook` call below is a fallback for when the relay cannot reach
the Telegram API or the deployment secrets are not configured yet.

```bash
curl -sS "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/setWebhook" \
  -H "Content-Type: application/json" \
  -d @- <<EOF
{
  "url": "https://tgm-relay.example.workers.dev/webhook",
  "secret_token": "$TELEGRAM_WEBHOOK_SECRET",
  "allowed_updates": ["message", "channel_post"]
}
EOF
```

A successful call returns `{"ok":true,"result":true,"description":"Webhook was set"}`.

Verify the registration:

```bash
curl -sS "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/getWebhookInfo"
```

Check that:

- `url` matches the deployment endpoint.
- `allowed_updates` contains both `message` and `channel_post`.
- `last_error_message` is absent.

`getWebhookInfo` does not return `secret_token`. If the secret is wrong, every
webhook request is rejected with HTTP `401` and the relay appears unreachable.

`drop_pending_updates` is never sent. Pending updates are not discarded, so that
a re-registration cannot silently drop messages that arrived while the webhook
was unreachable.

## 9. Responses and Errors

### 9.1 ACK

Every successful `/api` and `/raw` request returns a DA ACK with HTTP `200`.

```json
{
  "type": "ack",
  "request_id": "example-request-001",
  "responder_id": "tgm-relay/default",
  "payload": { "message_id": 42 }
}
```

| Field | Value |
|---|---|
| `type` | `"ack"` |
| `request_id` | The `request_id` from the request, unchanged |
| `responder_id` | `"tgm-relay/default"` |
| `payload` | Action result. `send_message`, `send_photo`, and `send_document` return `{"message_id": <integer>}`. `register_webhook` returns `{"webhook_url": <string>, "allowed_updates": [<string>]}` |

### 9.2 NACK

Every failed request returns a DA NACK.

```json
{
  "type": "nack",
  "request_id": "example-request-001",
  "responder_id": "tgm-relay/default",
  "payload": {
    "code": "invalid_payload",
    "message": "payload.text is required"
  }
}
```

| Field | Value |
|---|---|
| `type` | `"nack"` |
| `request_id` | The `request_id` from the request, or `null` if it could not be read |
| `responder_id` | `"tgm-relay/default"` |
| `payload.code` | Machine-readable code from 9.3 |
| `payload.message` | Short human-readable explanation. Must not contain secrets |

### 9.3 Error Codes

| `code` | HTTP | Cause |
|---|---|---|
| `unauthorized` | 401 | Missing or invalid Bearer token |
| `bad_request` | 400 | Malformed JSON, missing envelope fields, or wrong method |
| `unsupported_version` | 400 | `version` is present and not `"v1"` |
| `unsupported_action` | 400 | `action` is not supported by the endpoint |
| `invalid_payload` | 400 | Action payload is missing or invalid |
| `payload_too_large` | 413 | Request body exceeds the action's size limit |
| `telegram_error` | 502 | Telegram Bot API returned an error |
| `internal_error` | 500 | Unexpected relay failure |

A Telegram rate limit (`error_code: 429`) is reported as `telegram_error` with
HTTP `429`.

### 9.4 Validation Order

Checks run in this order, and the first failure wins:

1. Method — a non-`POST` request returns `bad_request` with HTTP `405`.
2. Bearer token — invalid returns `unauthorized`.
3. Request format — unparseable returns `bad_request`.
4. `version` — returns `unsupported_version`.
5. `action` — returns `unsupported_action`.
6. Action payload — returns `invalid_payload`.
7. Telegram call — returns `telegram_error` or an ACK.

### 9.5 Error Message Hygiene

`payload.message` must never contain the bot token, the API token, or any other
secret. Telegram error text must be sanitized before it is returned in a
response or written to a log.

When Telegram reports a group migration, the NACK `message` includes the new chat
ID so the operator can update `TELEGRAM_CHAT_ID`.

### 9.6 Other Paths

- `GET /meta` returns plain JSON with HTTP `200`. It is not a DA response.
- A non-`GET` request to `/meta` returns HTTP `405`.
- An unknown path returns HTTP `404`.

## 10. Implementation Compatibility

External applications should:

1. Use the configured TGM Relay URL.
2. Authenticate using the operator-issued Bearer token.
3. Use `/api` for JSON-based requests.
4. Use `/raw` for binary file uploads.
5. Follow the DA Ecosystem Protocol request and response conventions.
6. Match responses to requests using `request_id`.
7. Handle `nack` responses using `payload.code`.

TGM Relay always sends outgoing messages and files to its configured Telegram
destination.

TGM Relay does not send CORS headers. It is intended for server-to-server use,
and browser-based clients are not supported.
