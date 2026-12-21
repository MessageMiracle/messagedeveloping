# TGM Relay — API Documentation

**Status:** Draft 0.1  
**Service:** TGM Relay  
**Service name:** `tgm-relay`  
**Protocol:** DA Ecosystem Protocol v1

## 1. Overview

TGM Relay allows external applications to communicate with a configured Telegram chat through HTTP.

It provides the following endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api` | Send JSON-based requests, such as text messages. |
| POST | `/raw` | Upload binary files, such as images and documents. |
| GET | `/meta` | Retrieve service metadata. |
| POST | `/webhook` | Receive incoming Telegram updates. |

The `/api`, `/raw`, and `/meta` endpoints are intended for external applications.

The `/webhook` endpoint is used by Telegram and is not an external application API.

## 2. Important Configuration

Each TGM Relay deployment is configured with:

- One Telegram bot.
- One destination Telegram chat.
- One API authentication secret.

External applications do not choose the Telegram bot or destination chat. All outgoing messages and files are sent to the destination configured by the service operator.

## 3. Authentication

External applications must authenticate requests using HTTP Bearer authentication.

Request header:

`Authorization: Bearer YOUR_API_SECRET`

The API secret is provided by the TGM Relay operator.

Requests without valid authentication are rejected.

## 4. DA Ecosystem Protocol

TGM Relay follows the DA Ecosystem Protocol:

https://raw.githubusercontent.com/MessageMiracle/messagedeveloping/main/shared/da-system-protocol.md

The protocol defines the common request and response conventions.

TGM Relay uses:

- `/api` for JSON requests.
- `/raw` for binary data requests.
- DA ACK/NACK responses for normal API operations.
- `/meta` for service metadata.

TGM Relay ignores the DA `service` field and `X-DA-Service` header. They are neither required nor used by TGM Relay.

## 5. Send Text Messages — POST /api

External applications use this endpoint to send text messages to the configured Telegram chat.

### 5.1 Request

**Method:** `POST`

**Path:** `/api`

**Content-Type:** `application/json`

**Authentication:** Bearer token.

### 5.2 Request Format

Requests follow the DA JSON request envelope.

Example:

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

The `service` field is not required. If present, TGM Relay ignores it.

### 5.3 Supported Actions

| Action | Description |
|---|---|
| `send_message` | Send a text message to the configured Telegram chat. |

### 5.4 Response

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

## 6. Upload Files — POST /raw

External applications use this endpoint to upload binary files to TGM Relay.

TGM Relay sends the uploaded files to the configured Telegram chat.

### 6.1 Request

**Method:** `POST`

**Path:** `/raw`

**Body:** Raw binary file data.

**Authentication:** Bearer token.

### 6.2 Request Metadata

The request uses DA raw request headers to describe the requested operation.

The relevant headers include:

| Header | Purpose |
|---|---|
| `Authorization` | Bearer authentication. |
| `X-DA-Version` | DA protocol version. |
| `X-DA-Action` | Requested file action. |
| `X-DA-RequestID` | Request identifier. |
| `X-DA-File-Key` | File name or file identifier, according to the finalized file contract. |
| `Content-Type` | MIME type of the uploaded file. |

`X-DA-Service` is ignored and is not required.

### 6.3 Supported Actions

| Action | Description |
|---|---|
| `send_photo` | Send an image to the configured Telegram chat. |
| `send_document` | Send a document, including PDF files, to the configured Telegram chat. |

### 6.4 File Upload

The request body contains the actual binary file data, not JSON or Base64-encoded content.

The exact filename, caption, MIME type, and file-size requirements will be specified in the finalized API contract.

### 6.5 Response

TGM Relay returns a DA ACK or NACK response according to the DA Ecosystem Protocol.

The response includes the original `request_id`.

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

Each eligible update is forwarded to every configured delegate as a DA JSON request.

**Method:** `POST`
**URL:** the delegate's configured `url`, used as-is
**Content-Type:** `application/json`
**Authorization:** `Bearer <delegate token>`, omitted when the delegate has no `token`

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

## 9. Error Handling

Normal `/api` and `/raw` operations use DA ACK/NACK responses.

- ACK indicates that the requested operation succeeded.
- NACK indicates that the requested operation failed.

The exact error codes, error payload fields, and HTTP status mapping will be specified in the finalized API contract.

## 10. Implementation Compatibility

External applications should:

1. Use the configured TGM Relay URL.
2. Authenticate using the API secret provided by the operator.
3. Use `/api` for JSON-based requests.
4. Use `/raw` for binary file uploads.
5. Follow the DA Ecosystem Protocol request and response conventions.
6. Use the returned `request_id` to match responses with their original requests.

TGM Relay always sends outgoing messages and files to its configured Telegram destination.