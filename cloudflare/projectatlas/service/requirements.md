# ProjectAtlas — Requirements

**Project:** ProjectAtlas  
**Component:** Complete Application  
**Status:** Initial requirements draft  
**Deployment model:** Independently self-hosted, single-owner system  
**Repository:** `ProjectAtlas/`

## 1. Purpose

Build a lightweight, reliable, self-hosted project information management system that allows one person to record, organize, search, and rediscover all their software projects.

The owner may have developed projects using different AI platforms, accounts, development tools, and programming environments. ProjectAtlas provides one central place to maintain information about all these projects.

ProjectAtlas consists of two independently deployed components:

1. **ProjectAtlas API** — Cloudflare Workers application providing the core functionality, business logic, authentication, and DA ecosystem API.
2. **ProjectAtlas Web** — Cloudflare Pages application providing the human-facing interface.

Both components communicate through the DA ecosystem protocol.

The API is the single source of truth. The Web application does not maintain an independent project database.

Future clients, including an Android application, must be able to use the same API without requiring changes to the core business logic.

ProjectAtlas manages project information and metadata only. It does not store project source code, uploaded files, or other project files.

## 2. Core Principles

- This is a permanently single-owner system. Each deployment serves exactly one human owner.
- The software is public and independently deployable. Different people deploy their own instances and manage their own data.
- There is no centralized hosted service or shared database.
- There is no user registration, multi-user authorization, team management, or project sharing.
- The API owns all business logic, validation, authentication, and database operations.
- The Web application is a client of the API, not an independent backend.
- All application data is stored through the existing DA Rack service.
- The API must follow the existing DA ecosystem protocol.
- The system must remain usable without any AI service integration.
- Projects are registered manually in the initial release.
- Project information should remain understandable and useful even after several years without development activity.
- Keep the implementation small, maintainable, and easy to deploy.

## 3. Deployment and Technology

### 3.1 ProjectAtlas API

- Runtime: Cloudflare Workers.
- Language: TypeScript.
- Responsibility: Core application functionality and API.
- Communication: DA ecosystem protocol.
- Main endpoint: `POST /api`.
- Metadata endpoint: `GET /meta`.
- Authentication: HTTP Bearer token.
- Database access: Existing DA Rack service.
- Secrets and credentials must be configured through Worker secrets or environment bindings.

### 3.2 ProjectAtlas Web

- Hosting: Cloudflare Pages.
- Responsibility: Human-facing user interface.
- Communication: ProjectAtlas API.
- Must not access D1 directly.
- Must not implement independent business logic.
- Must not contain Rack credentials or server-side API secrets.
- Must support configuration of the ProjectAtlas API endpoint.
- Must support the configured API authentication mechanism.

The owner API credential must not be embedded in the deployed frontend source code or persisted unencrypted in browser storage. The Web application should obtain the credential from the owner and keep it in memory for its active session.

### 3.3 Database

- Database engine: Cloudflare D1.
- Database management: DA Rack service.
- ProjectAtlas must not use a direct Cloudflare D1 binding.
- All database operations must go through the Rack API.
- Rack communication uses the DA ecosystem protocol.
- Rack credentials must remain exclusively on the Worker side.

Rack service:

`da-cloud-cfd1-rack`

Rack protocol version:

`v1`

The Rack endpoint and credentials must be configurable per deployment.

### 3.4 Deployment Independence

ProjectAtlas API and ProjectAtlas Web are independently deployable.

Each installation must have its own:

- Cloudflare Worker.
- Cloudflare Pages project.
- D1 database managed through Rack.
- API authentication credential.
- Rack access credentials.
- Deployment configuration.

The application must not depend on the original developer's Cloudflare account or infrastructure.

## 4. DA Ecosystem Protocol

ProjectAtlas API must follow:

`shared/da-system-protocol.md`

Protocol version: `v2.1` specification, using service protocol version `v1`.

### 4.1 Communication

Structured application requests use:

- Method: `POST`
- Endpoint: `/api`
- Content-Type: `application/json`
- Authentication: `Authorization: Bearer <token>`

All requests must use the standard DA request envelope:

- `version`
- `type`
- `request_id`
- `service`
- `action`
- `payload`

The service identifier should be:

`project-atlas`

The API must support direct connections and DA gateway routing.

### 4.2 Responses

All normal API operations must return standard DA responses.

Successful operations use:

- `type: ack`

Failed operations use:

- `type: nack`

Responses must include:

- Original `request_id`.
- Correct `responder_id`.
- Operation result or error information in `payload`.

The responder identifier follows the standard format:

`project-atlas/<instance_id>`

HTTP status codes must correctly represent success and failure.

### 4.3 Metadata

Implement `GET /meta`.

The response must include:

- `service_name`
- `instance_id`
- `app_version`
- `protocol_version`

Application version and protocol version must remain independent.

### 4.4 Raw Endpoint

ProjectAtlas does not require `/raw` in the initial release because it does not transfer binary files or support file uploads.

## 5. Authentication and Security

ProjectAtlas is a single-owner application, not a multi-user service.

### 5.1 Owner API Authentication

- All protected ProjectAtlas API operations require a valid Bearer token.
- Each deployment has its own owner API credential.
- The credential is configured securely on the Worker.
- Missing or invalid credentials must be rejected before protected operations execute.
- The credential must never appear in public responses, logs, frontend source code, or source control.

The owner must be able to configure or replace their API credential without changing application source code.

### 5.2 Rack Authentication

ProjectAtlas API communicates with Rack using separate credentials:

- `RACK_READ_TOKEN`
- `RACK_WRITE_TOKEN`

Read operations must use the read token.

Database modifications must use the write token.

Both credentials must be stored as Worker secrets.

Rack credentials must never be exposed to ProjectAtlas Web or future client applications.

### 5.3 General Security

- All external communication must use HTTPS.
- Validate all incoming request envelopes and payloads.
- Validate resource identifiers and input lengths.
- Use parameterized SQL through Rack.
- Do not expose database internals, SQL statements, credentials, or stack traces in client-facing errors.
- Apply reasonable request-size limits.
- Configure CORS to allow only the intended frontend origins.
- CORS must not be treated as an authentication mechanism.
- The Android application must use secure platform storage for persistent credentials.

There must be no user table or multi-user permission system.

## 6. Core Application Features

### 6.1 Project Management

Projects are the central entity of ProjectAtlas.

The API must support:

- Create a project.
- Read a project.
- List projects.
- Update a project.
- Delete a project.
- Search projects.
- Filter projects.
- Paginate project results.

Each project should support the following information.

**Basic information**

- Unique project identifier.
- Project name.
- Short description.
- Full description.
- Status.
- Category.
- Tags.

**Development information**

- Programming languages.
- Frameworks and technologies.
- AI platforms used.
- AI accounts used.
- Development start date.
- Last development activity.
- Completion date, when applicable.

**Project background**

- Original purpose.
- Problem the project solves.
- Reason for creating the project.
- Important characteristics.
- Current development state.
- Next steps.

**Metadata**

- Creation timestamp.
- Last update timestamp.

Project status must initially support:

- `active`
- `paused`
- `completed`
- `abandoned`
- `archived`

The status model must be validated by the API, not trusted from clients.

Projects must have stable identifiers independent of their names.

### 6.2 AI Platform Management

ProjectAtlas must maintain a registry of AI platforms.

Examples:

- ChatGPT
- Claude
- Gemini
- Other AI platforms

The API must support creating, listing, updating, and deleting platform records.

A platform represents the AI service provider, not an individual account.

### 6.3 AI Account Management

The owner may use multiple accounts on the same AI platform.

Each account should contain:

- Unique identifier.
- Account display name.
- Associated AI platform.
- Optional description.
- Optional notes.
- Creation timestamp.
- Last update timestamp.

Examples:

- ChatGPT Personal.
- ChatGPT Development.
- Claude Personal.
- Gemini Experimental.

Projects must be able to associate with multiple AI accounts.

AI account records are descriptive metadata only.

ProjectAtlas must not store passwords, session cookies, API keys, or other AI account credentials.

### 6.4 Categories

Categories provide a primary classification for projects.

Examples:

- Web Application.
- Desktop Application.
- Android Application.
- CLI Tool.
- API / Backend.
- Automation.
- Experimental.

The owner must be able to create, rename, list, and delete categories.

A category may be associated with multiple projects.

The API must prevent deleting categories that are still referenced, unless the operation explicitly handles their reassignment or removal.

### 6.5 Tags

Tags provide flexible project organization.

Examples:

- Python
- TypeScript
- Cloudflare
- AI
- Personal
- Open Source
- Linux

The API must support:

- Creating tags.
- Renaming tags.
- Deleting tags.
- Assigning tags to projects.
- Removing tags from projects.
- Listing projects associated with a tag.

A project may have multiple tags.

Duplicate tag names must be prevented according to the application's defined uniqueness rules.

### 6.6 Project Links

A project may contain multiple external resource links.

Examples:

- GitHub repository.
- GitLab repository.
- Live deployment.
- Documentation.
- AI conversation.
- Related website.
- Other resources.

Each link should contain:

- Unique identifier.
- Associated project.
- Link title.
- URL.
- Link type.
- Optional description.

ProjectAtlas stores URLs as text only. It does not download or store linked content.

The API should validate URL format and supported schemes.

### 6.7 Project Notes and Development History

Each project should support multiple notes.

Notes help the owner remember project decisions, development progress, and important information.

Each note should contain:

- Unique identifier.
- Associated project.
- Note title.
- Note content.
- Note type.
- Creation timestamp.
- Last update timestamp.

Suggested note types:

- General
- Development
- Technical decision
- Problem
- Idea
- Todo

Notes must preserve their content without silently modifying it.

The API must support creating, reading, updating, listing, and deleting notes.

### 6.8 Project Milestones

Milestones record important events in a project's development.

Examples:

- Initial project creation.
- First working version.
- Major feature completed.
- Architecture redesigned.
- Development paused.
- Project completed.

Each milestone should contain:

- Unique identifier.
- Associated project.
- Title.
- Description.
- Milestone date.
- Creation timestamp.

Milestones provide a historical overview of the project.

### 6.9 Search and Filtering

Search is a core feature, not an optional enhancement.

The owner must be able to find projects even when the exact project name is forgotten.

Initial search should support:

- Project name.
- Short and full descriptions.
- Project purpose.
- Technologies.
- Frameworks.
- AI platforms.
- AI account names.
- Categories.
- Tags.
- Notes.

Filtering should support:

- Project status.
- Category.
- Tags.
- Programming languages.
- AI platforms.
- AI accounts.
- Creation date.
- Last update date.

Search and filtering must be implemented by the API.

The Web application must not download the entire project database and perform the main search locally.

Initial search uses database text matching. Semantic search and AI-powered discovery are future enhancements.

### 6.10 Dashboard

The Web application must provide an overview of the owner's project collection.

The initial dashboard should display:

- Total projects.
- Active projects.
- Paused projects.
- Completed projects.
- Abandoned projects.
- Recently updated projects.
- Recently created projects.
- Projects grouped by category.
- Projects grouped by AI platform.

Statistics must be calculated or returned by the API.

The dashboard must not independently calculate authoritative application statistics from incomplete client-side data.

### 6.11 Settings

The application should support basic settings, including:

- Application display preferences.
- Default project list sorting.
- Default page size.
- Timezone preference.
- Date and time display preferences.

Application settings must be stored through the API, not solely in browser storage.

## 7. API Design

All application operations must follow the DA ecosystem protocol.

There must not be a separate REST resource API for project management.

The API uses one structured endpoint:

`POST /api`

The DA envelope identifies the operation through `action`.

### 7.1 Initial Action Groups

**Projects**

- `project_create`
- `project_get`
- `project_list`
- `project_update`
- `project_delete`

**AI platforms**

- `platform_create`
- `platform_get`
- `platform_list`
- `platform_update`
- `platform_delete`

**AI accounts**

- `account_create`
- `account_get`
- `account_list`
- `account_update`
- `account_delete`

**Categories**

- `category_create`
- `category_get`
- `category_list`
- `category_update`
- `category_delete`

**Tags**

- `tag_create`
- `tag_get`
- `tag_list`
- `tag_update`
- `tag_delete`
- `project_tag_assign`
- `project_tag_remove`

**Project links**

- `link_create`
- `link_get`
- `link_list`
- `link_update`
- `link_delete`

**Project notes**

- `note_create`
- `note_get`
- `note_list`
- `note_update`
- `note_delete`

**Milestones**

- `milestone_create`
- `milestone_get`
- `milestone_list`
- `milestone_update`
- `milestone_delete`

**Dashboard and search**

- `dashboard_get`
- `project_search`

**Settings**

- `settings_get`
- `settings_update`

Exact request payloads, response structures, validation rules, and error codes must be defined in `api.md`.

Adding or removing public actions requires updating the API documentation.

### 7.2 API Responsibilities

The API must:

- Validate all incoming requests.
- Authenticate clients.
- Enforce project relationships.
- Validate referenced categories, tags, platforms, and accounts.
- Handle database communication through Rack.
- Return consistent ACK/NACK responses.
- Implement pagination and filtering.
- Prevent clients from accessing database internals.
- Provide predictable error handling.

### 7.3 Future Android Compatibility

The API must remain independent of the Web frontend.

Android must be able to use the same DA protocol, authentication mechanism, action names, and payload structures.

No Android-specific business logic should be required in the backend.

## 8. Database Requirements

ProjectAtlas uses the existing Rack-managed D1 database.

Reference:

`shared/rack.md`

### 8.1 Rack Integration

Rack service name:

`da-cloud-cfd1-rack`

Protocol version:

`v1`

Endpoint:

`POST https://<rack-worker>.<subdomain>.workers.dev/api`

Metadata:

`GET https://<rack-worker>.<subdomain>.workers.dev/meta`

ProjectAtlas API must communicate with Rack using the DA request envelope and Bearer authentication.

Rack actions used by ProjectAtlas may include:

- `create_table`
- `list_tables`
- `drop_table`
- `post`
- `batch_post`
- `put`
- `update_c1`
- `get`
- `delete`
- `create_index`
- `list_indices`
- `drop_index`
- `exec`

Use the Rack read token for permitted read operations and the Rack write token for modifications.

### 8.2 Rack Standard Schema

All application tables must follow the Rack standard column layout.

| Column | Purpose |
|---|---|
| `id` | Internal numeric primary key |
| `c1`–`c3` | Short strings |
| `i1`–`i3` | Integer values |
| `d1`–`d3` | Numeric values |
| `t1`–`t3` | Text and JSON values |
| `v1` | Server-managed creation timestamp |
| `v2` | Server-managed update timestamp |
| `v3` | Client-managed timestamp |

The semantic meaning of each generic column must be documented in `database.md`.

The application must not assume that arbitrary SQL table structures are supported by Rack's standard table creation operation.

### 8.3 Initial Tables

The initial logical data model includes:

- `pa_projects`
- `pa_platforms`
- `pa_accounts`
- `pa_project_accounts`
- `pa_categories`
- `pa_tags`
- `pa_project_tags`
- `pa_links`
- `pa_notes`
- `pa_milestones`
- `pa_settings`

Table names must follow Rack naming restrictions.

The `pa_` prefix identifies ProjectAtlas-owned tables.

### 8.4 Database Design Rules

- Every entity must have an internal numeric ID.
- Externally exposed identifiers must be stable and must not rely on sequential IDs alone.
- Uniqueness constraints must be used where supported.
- Create indexes for frequently used lookup and filtering fields.
- Project references must be validated before writes.
- Deletion must not leave unintended orphan records.
- Use parameterized SQL.
- Use `exec` only when the required query cannot be expressed through a more specific Rack action.
- Rack `exec` supports one statement per request; implementation must not assume multi-statement transactions.
- The API must handle partial failures in operations involving multiple Rack requests.
- The API must not assume foreign-key enforcement unless the Rack implementation explicitly supports it.
- Do not expose generic Rack column names to the frontend.

The complete semantic column mapping, index definitions, relationship rules, and initialization procedure must be documented in `database.md`.

### 8.5 Database Initialization

ProjectAtlas must provide an initialization process.

On first deployment:

1. Verify Rack connectivity.
2. Verify Rack authentication.
3. Check whether ProjectAtlas tables exist.
4. Create missing tables.
5. Create required indexes.
6. Initialize default settings.
7. Verify the database structure.

Initialization must be safe to run more than once.

It must not delete or overwrite existing user data.

Database schema changes must be explicitly versioned and documented.

## 9. Reliability and Data Integrity

- The API is the authoritative source of project information.
- Database operations must not report success when they fail.
- All referenced resources must be validated.
- Update operations must not accidentally overwrite unrelated fields.
- Delete operations must handle dependent records explicitly.
- Repeated initialization must not duplicate default records.
- List and search results must have stable ordering.
- Pagination must not silently skip records.
- API responses must use consistent error structures.
- Concurrent modifications must not silently corrupt project relationships.
- Database operations involving multiple records must handle partial failure explicitly.
- The application must not silently discard project descriptions, notes, or other user-provided text.

## 10. Web Application Requirements

ProjectAtlas Web is a presentation and interaction layer.

It must provide:

- Dashboard.
- Project list.
- Project details.
- Create/edit project forms.
- AI platform management.
- AI account management.
- Category management.
- Tag management.
- Project links.
- Notes and development history.
- Milestone management.
- Search and filters.
- Settings.

The frontend must:

- Communicate only through the ProjectAtlas API.
- Handle ACK/NACK responses correctly.
- Display meaningful validation errors.
- Support loading and empty states.
- Handle expired or invalid credentials.
- Avoid exposing internal database implementation details.
- Avoid duplicating backend validation or business rules.

The Web application must be independently deployable and configurable with the API endpoint.

## 11. Export and Portability

ProjectAtlas must not become dependent on one deployment's infrastructure.

The application should support structured data export and import.

Initial format:

- JSON.

Export should include project records and their related metadata.

Import must validate the incoming data and avoid silently overwriting existing records.

Import/export does not imply file storage within ProjectAtlas. Files are generated or processed as client downloads/uploads and are not retained as project attachments.

The complete import/export behavior should be documented in `api.md`.

## 12. Out of Scope

The initial release does not include:

- Multi-user support.
- User registration.
- Teams or organizations.
- Project sharing between deployments.
- Project source-code storage.
- File uploads or attachments.
- Cloudflare R2.
- Direct Cloudflare D1 access.
- Automatic GitHub repository discovery.
- Automatic local directory scanning.
- AI conversation history import.
- Automatic AI project analysis.
- AI-powered semantic search.
- Calling LLM APIs.
- Managing AI provider API keys.
- Project task management or complex issue tracking.
- Real-time collaboration.
- Mandatory third-party services.

These features may be considered independently in future versions.

## 13. Acceptance Criteria

The initial release is ready when:

1. ProjectAtlas API is deployed as an independent Cloudflare Worker.
2. ProjectAtlas Web is deployed as an independent Cloudflare Pages application.
3. Both applications communicate successfully.
4. The API follows the DA ecosystem protocol.
5. `POST /api` accepts the standard DA request envelope.
6. The API returns correctly structured ACK/NACK responses.
7. `GET /meta` provides valid service metadata.
8. The API requires valid Bearer authentication for protected operations.
9. The API communicates with Rack using the correct service name and protocol.
10. Rack credentials are never exposed to the frontend.
11. All application database operations use Rack.
12. No direct D1 binding is used by ProjectAtlas.
13. The database follows the Rack standard schema.
14. Database initialization is repeatable and does not destroy existing data.
15. The owner can create, read, update, list, search, and delete projects.
16. The owner can manage AI platforms and AI accounts.
17. Projects can be associated with multiple AI accounts.
18. The owner can manage categories and tags.
19. The owner can manage external project links.
20. The owner can create and manage project notes.
21. The owner can create and manage project milestones.
22. Project search and filtering work through the API.
23. Dashboard statistics are returned by the API.
24. Invalid references and invalid input are rejected safely.
25. Pagination returns stable results.
26. Export and import preserve project relationships.
27. The frontend contains no business-critical backend logic.
28. The API is usable independently of the Web frontend.
29. The architecture supports a future Android client without changing the core API.
30. Different people can independently deploy and operate their own instances.
31. No R2 or project file storage is required.
32. Restarting or redeploying the Worker does not lose persisted project data.

## 14. Documentation Requirements

The repository must include:

- `README.md` — Project overview and deployment guide.
- `requirements.md` — Product and system requirements.
- `ARCHITECTURE.md` — Component architecture and responsibilities.
- `api.md` — DA protocol actions, payloads, responses, and error codes.
- `database.md` — Rack table definitions, semantic column mapping, indexes, and initialization.
- `CHANGELOG.md` — Version history.

Documentation must remain consistent with the implementation.

Changes to the public API or database schema require corresponding documentation updates.

## 15. Implementation Approach

Recommended implementation sequence:

1. Confirm and approve this requirements document.
2. Establish the repository structure.
3. Implement the ProjectAtlas API foundation.
4. Implement DA protocol request and response handling.
5. Implement authentication and Rack integration.
6. Design and document the Rack database schema.
7. Implement database initialization.
8. Implement project CRUD operations.
9. Implement AI platforms and AI accounts.
10. Implement categories and tags.
11. Implement project links, notes, and milestones.
12. Implement search, filtering, and pagination.
13. Implement dashboard statistics.
14. Implement ProjectAtlas Web.
15. Implement JSON import/export.
16. Test API behavior, database integrity, authentication, and deployment independence.
17. Prepare deployment documentation.
18. Release the initial version.

Implementation must follow the approved requirements and companion API/database specifications.

---

**Architecture rule:** ProjectAtlas API is the single owner of application logic and data operations. ProjectAtlas Web and future Android applications are independent clients. All structured application communication follows the DA ecosystem protocol. All persistent application data is managed through the existing DA Rack service and its Cloudflare D1 database. Each deployment belongs to exactly one owner.
