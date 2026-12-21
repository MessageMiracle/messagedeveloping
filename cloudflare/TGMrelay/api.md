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

TGM Relay returns a DA ACK or NACK response according to the DA Ecosystem Protocol.

The response includes the original `request_id`.

Exact success and error payload fields will be documented after the action and response specifications are finalized.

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

External applications can use this endpoint to retrieve TGM Relay service metadata.

**Method:** `GET`

**Path:** `/meta`

The endpoint follows the metadata response format defined by the DA Ecosystem Protocol.

The exact metadata fields and authentication requirement will be finalized before implementation.

## 8. Incoming Telegram Messages

TGM Relay receives incoming Telegram updates through its native webhook endpoint:

`POST /webhook`

This endpoint is configured with Telegram and is not intended for external applications to call directly.

If the operator configures a delegate application, TGM Relay can forward eligible incoming messages to that application using the DA Ecosystem Protocol.

The exact delegated action, request payload, media handling, and delegate authentication will be documented in a later revision.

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