# Rack API (v0.0.1)

Remote API for managing Cloudflare D1 databases: tables, rows, indices, and raw SQL.

## 1. Connection

- Endpoint: `POST https://<worker>.<subdomain>.workers.dev/api`
- Meta: `GET https://<worker>.<subdomain>.workers.dev/meta`
- Service name: `da-cloud-cfd1-rack`
- Protocol version: `v1`
- Content-Type: `application/json`
- Authentication: `Authorization: Bearer <token>`

| Token | Allows |
|---|---|
| `DA_READ_TOKEN` | `get`, `list_tables`, `list_indices` |
| `DA_WRITE_TOKEN` | Every action |

## 2. Request

```json
{
  "version": "v1",
  "type": "request",
  "request_id": "req-001",
  "service": "da-cloud-cfd1-rack",
  "action": "get",
  "payload": { "table_name": "homeprofile", "c1": "program" }
}
```

| Field | Notes |
|---|---|
| `version` | Optional. Ignored by the service. |
| `type` | `request` |
| `request_id` | Your ID. Returned unchanged. |
| `service` | Used by gateways for routing. |
| `action` | See the action tables. |
| `payload` | Action parameters. Required. |

## 3. Responses

Success:

```json
{
  "type": "ack",
  "request_id": "req-001",
  "responder_id": "da-cloud-cfd1-rack/default",
  "payload": {}
}
```

Failure:

```json
{
  "type": "nack",
  "request_id": "req-001",
  "responder_id": "da-cloud-cfd1-rack/default",
  "payload": {
    "status": "error",
    "code": "DUPLICATE_KEY",
    "message": "UNIQUE constraint failed: homeprofile.c1"
  }
}
```

| Code | HTTP | Meaning |
|---|---|---|
| `INVALID_TABLE` | 400 | Bad or missing `table_name` |
| `INVALID_FIELD` | 400 | Missing or invalid parameter |
| `INVALID_COLUMN` | 400 | Column does not exist |
| `INVALID_VALUE` | 400 | Wrong type or too long |
| `NOT_FOUND` | 404 | No row updated |
| `DUPLICATE_KEY` | 409 | `c1` already exists |
| `FORBIDDEN_SQL` | 400 | `exec` query blocked |
| `EXEC_FAILED` | 400 | SQL error in `exec` |
| `INTERNAL_ERROR` | 500 | Server-side failure |
| `UNKNOWN_ACTION` | 400 | Action does not exist |
| `REQUEST_FAILED` | 400 | Other database error |
| `UNAUTHORIZED` | 401 | Missing or bad token |
| `FORBIDDEN` | 403 | Write action without write token |
| `INVALID_JSON` | 400 | Body is not JSON |
| `CONFIGURATION_ERROR` | 500 | No token configured on the server |

## 4. Tables

Standard schema:

| Column | Type | Notes |
|---|---|---|
| `id` | INTEGER | Primary key, auto-increment |
| `c1`–`c3` | VARCHAR(255) | Max 255 characters |
| `i1`–`i3` | INT | Integers only |
| `d1`–`d3` | DOUBLE | Numbers only |
| `t1`–`t3` | TEXT | Strings; objects are stored as JSON |
| `v1` | TIMESTAMP | Set on insert, server-managed |
| `v2` | TIMESTAMP | Refreshed on update, server-managed |
| `v3` | TIMESTAMP | Free for the client |

Table names: letters, digits, underscore; must start with a letter or underscore; max 64 characters.

### create_table

```json
{"action":"create_table","payload":{"table_name":"homeprofile","c1_unique":true}}
```
```json
{"type":"ack","payload":{"message":"Table homeprofile ready."}}
```

`c1_unique` defaults to `false`. A table always gets an index on `v2`, plus an index on `c1` when `c1` is not unique.

### list_tables / drop_table

```json
{"action":"list_tables","payload":{}}
```
```json
{"type":"ack","payload":{"count":2,"tables":["homeprofile","logs"]}}
```

```json
{"action":"drop_table","payload":{"table_name":"logs"}}
```

### init_system

Creates the internal system table. No payload.

## 5. Rows

### post

Payload: `table_name` plus the column values.

```json
{"action":"post","payload":{"table_name":"homeprofile","c1":"program","t1":"# Hi"}}
```
```json
{"type":"ack","payload":{"id":7}}
```

A duplicate `c1` returns `DUPLICATE_KEY` (409).

### batch_post

Records go in `data`.

```json
{"action":"batch_post","payload":{"table_name":"homeprofile","data":[{"c1":"a"},{"c1":"b"}]}}
```
```json
{"type":"ack","payload":{"inserted":2,"ids":[8,9]}}
```

One bad record rejects the whole request.

### put

Identify the row with `id` or `c1` (`id` wins). Send only the columns you want to change.

```json
{"action":"put","payload":{"table_name":"homeprofile","c1":"program","t1":"# New"}}
```
```json
{"type":"ack","payload":{"updated":1}}
```

`c1` cannot be changed here; use `update_c1`. No match returns `NOT_FOUND` (404).

### update_c1

```json
{"action":"update_c1","payload":{"table_name":"homeprofile","id":7,"new_c1":"main"}}
```
```json
{"type":"ack","payload":{"renamed":true}}
```

### get

```json
{"action":"get","payload":{"table_name":"homeprofile","c1":"program","limit":10}}
```
```json
{"type":"ack","payload":{"rows":[{"id":7,"c1":"program","t1":"# Hi"}]}}
```

- Any column in the payload acts as an equality filter.
- `orderby`: column to sort by. Default `id`.
- `order`: `asc` or `desc`. Default `asc`.
- `limit`: default 100, maximum 500.
- `cursor`: return rows after this value of the `orderby` column.

Cursor paging: request `limit` rows, then send the last row's `orderby` value as `cursor`.

```json
{"table_name":"homeprofile","orderby":"id","order":"asc","limit":10}
{"table_name":"homeprofile","orderby":"id","order":"asc","limit":10,"cursor":10}
```

### delete

Any column in the payload is an equality filter.

```json
{"action":"delete","payload":{"table_name":"homeprofile","c1":"old"}}
```
```json
{"type":"ack","payload":{"deleted":1}}
```

No filters deletes every row.

## 6. Indices

```json
{"action":"create_index","payload":{"table_name":"homeprofile","column":"c1","unique":true}}
{"action":"list_indices","payload":{"table_name":"homeprofile"}}
{"action":"drop_index","payload":{"table_name":"homeprofile","column":"c1"}}
```

Index names follow `idx_<table>_<column>`.

## 7. Raw SQL

Requires the write token. One statement per request.

```json
{"action":"exec","payload":{"query":"SELECT * FROM homeprofile WHERE i1 > ?","params":[50]}}
```
```json
{"type":"ack","payload":{"success":true,"results":[],"meta":{}}}
```

Blocked: `sqlite_`, `_cf_`, `__DA_SYSTEM_CONFIG`, `PRAGMA`, `ATTACH`, `DETACH`.

The filter is best-effort. The write token is the real boundary.

## 8. Metadata

```json
{"service":"da-cloud-cfd1-rack","version":"0.0.1","instance":"default"}
```

## 9. Limits

- `limit`: maximum 500 rows per `get`.
- `c1`–`c3`: 255 characters.
- Table names: 64 characters.
- `batch_post`: keep batches small; D1 limits statements per batch.
