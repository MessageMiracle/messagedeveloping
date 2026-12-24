# ProjectAtlas Web UI — Requirements

**Project:** ProjectAtlas
**Component:** Web UI
**Status:** Initial requirements
**Runtime:** Cloudflare Pages
**Language:** TypeScript

## 1. Purpose

Build the Web UI for ProjectAtlas: the owner's browser client for browsing, searching, creating, editing, and deleting the projects that the ProjectAtlas Service stores.

The Web UI is a separate deployment from the service and a separate repository. It holds no data of its own, owns no business rules, and communicates with the service only through its DA protocol API.

ProjectAtlas is independently deployed by each owner. There is no shared instance, no multi-user access, and no account system.

The Web UI is one client. The service must remain usable by other clients, including a future Android app, without changes for the browser.

## 2. Architecture

- Runtime: Cloudflare Pages, static assets plus Pages Functions.
- Language: TypeScript.
- Data source: the ProjectAtlas Service only. No D1, no Rack, no KV, no R2, no browser database that acts as a record.
- Request path: browser → Pages Function on the same origin → service `POST /api`.
- The service credential lives in the Pages Function environment. It never reaches the browser.
- No CORS: the browser never calls the service directly, so the service sends none.

The proxy exists for two reasons. The service requires a bearer token that must not ship to a browser, and the service sends no CORS headers, so a cross-origin call from a page would be blocked. One same-origin endpoint solves both.

## 3. Service Integration

The service exposes five actions. The Web UI uses no others.

| Action | Used for |
|---|---|
| `list_projects` | The list view, search, filtering, pagination |
| `get_project` | The detail view |
| `create_project` | New project |
| `update_project` | Edit and rename |
| `delete_project` | Delete |

- `GET /meta` is public and returns service name, instance, app version, and protocol version. Use it to show the version and to report whether the service is reachable.
- Requests use the standard DA envelope with `version`, `type`, `request_id`, `service`, `action`, and `payload`. Responses are `ack` or `nack`.
- A `nack` carries a `code` and a `message`. Show the message; never parse it for logic.
- The Web UI never creates tables, never calls Rack, and never calls `exec`.
- The service validates everything. The Web UI may pre-validate for feedback but must not treat its own check as authority.

## 4. Authentication and Security

`shared/auth.md` is binding for this component. It defines the model, password
storage, sign-in, the session, public routes, and the rules that must never be
broken. This section does not restate it. It records what this deployment
chooses, and adds what is specific to the Web UI.

### 4.1 Chosen values

`shared/auth.md` section 9 leaves these to each deployment. This deployment chooses:

| Setting | Choice |
|---|---|
| Session lifetime | 7 days, absolute expiry carried in the cookie, no sliding renewal |
| Password scope | One password for this deployment only. Not shared with the service, and not shared with any other project |
| Brute-force handling | None. The password is therefore the only lock and must be at least 20 characters and randomly generated, never a word, a pattern, or a reuse |
| Password storage | A salted PBKDF2-HMAC-SHA-256 hash in the `USER_PASSWORD_HASH` secret, written `pbkdf2$sha256$<iterations>$<salt-base64>$<hash-base64>`. The iteration count travels in the string. Plaintext is never stored, configured, or logged |
| Extra verification | Present. `agents/private-verify.md`, the login marker gate, keyed by the `LOGIN_VERIFY_MARKER` secret. When the marker is unset, the password is the only check |

### 4.2 Web UI rules

- One owner per deployment. No registration, no accounts, no roles, no sharing.
- The service bearer token is a server-side secret. It must not appear in the page
  source, the bundle, `localStorage`, `sessionStorage`, a cookie, a URL, or a log.
- The site is closed to the public by a password gate in the Pages Function, which
  sets a signed, `HttpOnly`, `Secure` session cookie. The sign-in page is the only
  page served without one.
- Every page request and every API request requires a session, verified before any
  work is done. An unauthenticated page request redirects to the sign-in page and
  returns to the requested page after a successful sign-in. An unauthenticated API
  request returns 401.
- Public routes are the sign-in page, its assets, and the sign-in endpoint. Nothing
  else is public. This deployment declares no additional public routes.
- The proxy accepts only the five actions, forwards a fixed shape, and rejects
  anything else. It is not a general pass-through to the service.
- No secret is committed. No secret is baked into the build.
- HTTPS only.

### 4.3 Extra verification

`shared/auth.md` section 5 defines the optional deployment-specific check. This
deployment has one. Its rule lives in the deployment's own `private-verify.md` and is
deliberately not described here: it is deployment-specific, and its value depends on
it not being written down in a published document.

What is fixed is the shape. The check runs before the password, behind one function.
On rejection it issues no session, runs no password comparison, and answers
indistinguishably from a wrong password in status, body, and delay. It is a filter
against automated clients, not an authentication factor: the password remains the
only credential. If the deployment has no rule configured, the password is the only
check.

## 5. Core Functionality

### 5.1 List
- Rows show name, category, a short excerpt of description or purpose, and `updated_at`.
- Search box sends `q`. Matching is a case-insensitive substring over name, description, purpose, and note titles and bodies.
- Category filter sends `category`, an exact match on the whole value.
- Pagination sends `limit` and `offset` and shows `total`. Page size between 1 and 200, default 50.
- The list is ordered by name, ascending, as the service returns it.
- Empty, loading, and error states are distinct and readable.

### 5.2 Detail
- Shows every field the service returns: name, category, description, purpose, links, notes, `created_at`, `updated_at`.
- Links open in a new tab with `rel="noopener noreferrer"` and show their label and kind.
- Notes and history are shown in stored order, each with its kind, title, body, and, for history, `occurred_at`.
- Timestamps are stored in UTC and displayed in the browser's local time, with the full value available.

### 5.3 Create and edit
- One form for both. Name is required; every other field is optional.
- `update_project` replaces the whole project. The form must send every field, not only the changed ones, and must preserve fields the form does not show.
- Field limits follow `api.md` §7. The form should stop the user at the limit rather than letting the service reject it.
- A duplicate name comes back as `DUPLICATE_NAME`. Attach it to the name field.
- On success, show the project as returned by the service rather than the submitted values.

### 5.4 Delete
- Requires an explicit confirmation that names the project.
- Deletion is permanent. There is no archive, no undo, and no recycle bin.

### 5.5 Categories
- A free-text field with suggestions drawn from categories already in use.
- There is no category resource: no rename, no delete, no colour, no ordering. Changing a category means editing each project.

### 5.6 Links and notes

- Links are bare URLs. The form asks for a URL and nothing else: no kind, no label, no
  title. It sends `kind: "other"` and a `label` of the URL's hostname, because the
  service requires both and rejects an empty label.
- Links are an ordered list: add, remove, and reorder within the form.
- A project has one note: a single block of text, edited in one field, at most 20,000
  characters. There is no note history in this client.
- Notes of kind `history` are preserved, never created or edited here. If a project
  already carries them, the form sends them back unchanged.

## 6. Behaviour Rules

- Writes are never optimistic. Wait for the `ack` before showing the result.
- Never show a raw service or upstream error. Map the service's codes to sentences the owner can act on.
- If the service answers `502 UPSTREAM_ERROR` naming `create_table`, say that the database is not set up and repeat the message. Do not offer a button that cannot work.
- A service `401 UNAUTHORIZED` means the deployment's credential is wrong, not that the visitor is logged out. The proxy never passes it on as a 401, because a 401 from the proxy itself means the visitor's session is missing or expired.
- `404 NOT_FOUND` on a detail view means the project is gone; return to the list and say so.
- Two editors on one project overwrite each other; the last write wins. Show `updated_at` so the owner can see it changed. Do not build a merge or conflict UI the service cannot support.
- The browser holds no state that matters. A reload must reconstruct the view from the service.

## 7. Deployment

Each owner deploys their own Pages project:

- Pages project with its own domain or `*.pages.dev` hostname.
- `SERVICE_URL` — base URL of their ProjectAtlas Service.
- `OWNER_TOKEN` — the service bearer token, stored as a Pages secret.
- `USER_PASSWORD_HASH` — the hash of the site password, stored as a Pages secret, produced by the project's hashing tool from a password of at least 20 characters. The password itself is never configured.
- `LOGIN_VERIFY_MARKER` — optional Pages secret for extra verification. Unset means no extra check.

The Web UI must not depend on the developer's Cloudflare account, domain, or service instance.

## 8. Out of Scope

- File uploads or attachments. ProjectAtlas stores project information and metadata only.
- Multiple users, invitations, roles, or sharing.
- Offline mode or a local database of record.
- Direct access to D1 or Rack, in any form.
- Any business rule the service does not enforce.
- Analytics that transmit project content.

## 9. Acceptance Criteria

- The site deploys independently to Cloudflare Pages.
- The service token is absent from the built assets, storage, cookies, and network requests made by the browser.
- The browser calls only the same-origin proxy; no request goes to the service host from the page.
- A public visitor without access cannot read or change anything.
- A wrong password, a missing marker, and any other sign-in failure are indistinguishable: same status, same body, same delay, no session.
- An expired or tampered session cookie is rejected, and an unauthenticated page request returns to the requested page after a successful sign-in.
- No plaintext password exists in the repository, the build output, the configuration, the deployment, or the logs.
- The list supports search, category filtering, and pagination against the real service.
- Create, read, update, and delete all work through the five actions and nothing else.
- Validation errors from the service appear next to the field at fault.
- A duplicate name is reported on the name field.
- Timestamps display in local time and round-trip without shifting.
- The UI renders a usable state when the service is unreachable, unauthorized, or missing its table.
- The same service works for a future Android client with no change on the server side.

## 10. Related Specifications

- `service/requirements.md` — the service this UI talks to.
- `api.md` — the five actions, payloads, errors, and limits.
- `database.md` — what is stored, for understanding only.
- `shared/auth.md` — the authentication rules this component must follow.
- `shared/da-system-protocol.md` — the DA envelope and `ack`/`nack`.
- `shared/rack.md` — read-only context; the Web UI never calls Rack.

**Core rule:** the ProjectAtlas Service is the single source of truth for application logic and data. The Web UI is a client: it displays what the service returns, sends what the owner enters, and adds no rules of its own.
