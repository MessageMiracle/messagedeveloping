# DA Ecosystem Protocol Specification v2.1

## 1. Overview

DA is an ecosystem of independent services, such as storage, configuration, logging, and notification.

Clients can connect directly to a service or through one or more optional gateways.

- **Direct connection:** Gateways are not required.
- **Gateway routing:** Gateways identify services using `version/service`.
- **Gateway chaining:** Requests can pass through multiple gateways.

Example:

`Client → Gateway 1 → Gateway 2 → Service`

Each service has its own name and protocol version. Multiple versions of the same service can exist simultaneously.

## 2. Authentication

Requests use HTTP Bearer token authentication:

```http
Authorization: Bearer <token>
```

Services can share the same token or use different tokens. Gateway and service credentials may also differ depending on configuration.

Clients should avoid storing authentication tokens on disk without encryption.

## 3. Communication

DA currently supports two HTTP endpoints.

### 3.1 `/api` — JSON Requests

Used for normal service operations and structured data.

- Method: `POST`
- Content-Type: `application/json`
- Body: JSON request envelope.

Example:

```json
{
  "version": "v1",
  "type": "request",
  "request_id": "req-001",
  "service": "example-service",
  "action": "example_action",
  "payload": {}
}
```

| Field | Description |
|---|---|
| `version` | Target service protocol version. Defaults to `v1` if omitted. |
| `type` | Request type. Currently `request`. |
| `request_id` | Client-generated ID for matching the response. |
| `service` | Target service name. Used by gateways for routing. |
| `action` | Operation to perform. |
| `payload` | Service-specific parameters. |

The gateway uses `version` and `service` to find the destination. The service normally uses `action` and `payload`; it does not need to process the `service` field.

The request format is the same for direct and gateway connections.

### 3.2 `/raw` — Raw Data Requests

Used mainly for binary data transfer, such as file uploads and downloads.

- Method: `POST`
- Request metadata: HTTP headers.
- Body: Raw binary data when required by the action.

Common headers:

| Header | Description |
|---|---|
| `X-DA-Service` | Target service name. |
| `X-DA-Version` | Protocol version. Defaults to `v1`. |
| `X-DA-Action` | Operation to perform. |
| `X-DA-RequestID` | Request ID for matching the response. |
| `X-DA-File-Key` | File path or key, when required. |
| `X-DA-Prefix` | File prefix, when required. |

Additional headers may be defined by individual services.

The request body carries raw data when needed. Actions that do not require data may use an empty body.

`/raw` responses depend on the action: they may contain JSON ACK/NACK responses or raw binary data, such as a downloaded file.

## 4. Responses

Normal JSON responses use two types:

- `ack`: Operation succeeded.
- `nack`: Operation failed.

Both contain the original `request_id`, a `responder_id`, and a `payload`.

Example ACK:

```json
{
  "type": "ack",
  "request_id": "req-001",
  "responder_id": "example-service/default",
  "payload": {}
}
```

A NACK uses `"type": "nack"` and its payload contains error information.

The HTTP status code also indicates success or failure.

### Responder Identity

`responder_id` identifies the component that generated the response, whether it is a service or a gateway.

The standard format is:

`<service_name>/<instance_id>`

### Gateway Response Rule

When forwarding a response, a gateway must preserve it completely unchanged.

This includes `request_id`, `responder_id`, `payload`, and all other response fields.

If a gateway generates its own error response, it uses its own `responder_id`.

## 5. Service Metadata

A service may provide a `GET /meta` endpoint to describe itself.

A typical response contains:

```json
{
  "service_name": "example-service",
  "instance_id": "default",
  "app_version": "1.0.0",
  "protocol_version": "v1"
}
```

- `service_name`: Service name.
- `instance_id`: Service instance identifier.
- `app_version`: Version of the service software.
- `protocol_version`: Protocol version supported by the service.

The application version and protocol version are separate values.

## 6. Current Scope

- `/api` and `/raw` are the current communication endpoints.
- HTTP is currently supported.
- WebSocket support may be added in the future but is not currently implemented.
- Each service defines its own actions and payload structure.

**Core principle:** DA defines the common communication format, authentication approach, versioning, and routing rules. Individual services define their own operations.