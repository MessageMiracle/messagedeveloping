# Rack API (v0.0.2)

Remote API for a Cloudflare D1 database: tables, rows, indices, and raw SQL.

## Connection

- API: `POST https://<worker>.<subdomain>.workers.dev/api`
- Meta: `GET https://<worker>.<subdomain>.workers.dev/meta` → `{"service":"da-cloud-cfd1-rack","version":"0.0.2","instance":"default"}`
- Headers: `Content-Type: application/json`, `Authorization: Bearer <token>`

| Token | Allows |
|---|---|
| `DA_READ_TOKEN` | `get`, `list_tables`, `list_indices` |
| `DA_WRITE_TOKEN` | every action |

## Request

```json
{"type":"request","request_id":"req-001","action":"get","payload":{"table_name":"homeprofile","c1":"program"}}
```

Only `action` and `payload` matter. `request_id` comes back unchanged; `version`, `type`, and `service` are ignored. `payload` is required except for `init_system`.

## Response

```json
{"type":"ack","request_id":"req-001","responder_id":"da-cloud-cfd1-rack/default","payload":{}}
```
```json
{"type":"nack","request_id":"req-001","responder_id":"da-cloud-cfd1-rack/default","payload":{"status":"error","code":"DUPLICATE_KEY","message":"UNIQUE constraint failed: homeprofile.c1"}}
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
| `UNKNOWN_ACTION` | 400 | Action does not exist |
| `REQUEST_FAILED` | 400 | Other database error |
| `UNAUTHORIZED` | 401 | Missing or bad token |
| `FORBIDDEN` | 403 | Write action without the write token |
| `INVALID_JSON` | 400 | Body is not JSON |
| `INTERNAL_ERROR` | 500 | Server-side failure |
| `CONFIGURATION_ERROR` | 500 | No token configured on the server |

## Tables

Every table has this schema:

| Column | Type | Notes |
|---|---|---|
| `id` | INTEGER | Primary key, auto-increment |
| `c1`–`c3` | VARCHAR(255) | max 255 characters |
| `i1`–`i3` | INT | integers only |
| `d1`–`d3` | DOUBLE | numbers only |
| `t1`–`t3` | TEXT | strings; objects are stored as JSON |
| `v1` | TIMESTAMP | set on insert, server-managed |
| `v2` | TIMESTAMP | refreshed on update, server-managed |
| `v3` | TIMESTAMP | free for the client |

Table names: letters, digits, underscore; start with a letter or underscore; max 64 characters. `__DA_` is reserved and rejected.

- `create_table` — `{"table_name":"homeprofile","c1_unique":true}`. `c1_unique` defaults to `false`. Every table gets an index on `v2`, and on `c1` when `c1` is not unique.
- `list_tables` — `{}`. Returns `{"count":2,"tables":["homeprofile","logs"]}`. User tables only: `__DA_*`, `sqlite_*`, `_cf_*`, and FTS5 shadow tables are excluded.
- `drop_table` — `{"table_name":"logs"}`. Also removes the table's FTS5 index and triggers.
- `init_system` — no payload. Creates the internal system table.

## Rows

- `post` — `{"table_name":"homeprofile","c1":"program","t1":"# Hi"}`. Returns `{"id":7}`. A duplicate `c1` is `DUPLICATE_KEY` (409).
- `batch_post` — `{"table_name":"homeprofile","data":[{"c1":"a"},{"c1":"b"}]}`. Returns `{"inserted":2,"ids":[8,9]}`. One bad record rejects the whole batch.
- `put` — `{"table_name":"homeprofile","c1":"program","t1":"# New"}`. Finds the row by `id` or `c1` (`id` wins) and changes only the columns you send. `c1` cannot be changed here; use `update_c1`. Returns `{"updated":1}`; no match is `NOT_FOUND` (404).
- `update_c1` — `{"table_name":"homeprofile","id":7,"new_c1":"main"}`. Returns `{"renamed":true}`.
- `get` — `{"table_name":"homeprofile","c1":"program","limit":10}`. Returns `{"rows":[...]}`. Any column acts as an equality filter, so `{"t1":{"a":1}}` matches the stored JSON.
- `delete` — `{"table_name":"homeprofile","c1":"old"}`. Any column acts as a filter; no filters deletes every row. Returns `{"deleted":1}`.

`get` options:

| Option | Default | Notes |
|---|---|---|
| `orderby` | `id` | column to sort by |
| `order` | `asc` | `asc` or `desc` |
| `limit` | `100` | maximum 500 |
| `cursor` | — | rows after this `orderby` value |

Cursor paging: request `limit` rows, then send the last row's `orderby` value as `cursor`.

```json
{"table_name":"homeprofile","orderby":"id","limit":10,"cursor":10}
```

## Indices

- `create_index` — `{"table_name":"homeprofile","column":"c1","unique":true}`
- `list_indices` — `{"table_name":"homeprofile"}`
- `drop_index` — `{"table_name":"homeprofile","column":"c1"}`

Index names follow `idx_<table>_<column>`.

Full-text: `createdefaultfts5` — `{"table_name":"homeprofile"}` — builds an external-content FTS5 index over `c1` and `t1`, kept in sync by three triggers, indexing existing rows. `removedefaultfts5` — `{"table_name":"homeprofile"}` — removes it. Objects live in the reserved namespace: `__DA_FTS5_<table>` with triggers `__DA_FTS5_<table>_ai`, `_ad`, `_au`. `drop_table` removes them for you.

## Raw SQL

`exec` — `{"query":"SELECT * FROM homeprofile WHERE i1 > ?","params":[50]}`. Write token only, one statement per request. Returns `{"success":true,"results":[],"meta":{}}`.

Blocked: `sqlite_`, `_cf_`, `__DA_SYSTEM_CONFIG`, `PRAGMA`, `ATTACH`, `DETACH`. The filter is best-effort; the write token is the real boundary.

## Limits

- `get`: at most 500 rows per call.
- `c1`–`c3`: 255 characters.
- Table names: 64 characters.
- `batch_post`: keep batches small; D1 limits statements per batch.
