# ProjectAtlas Service — Requirements

**Project:** ProjectAtlas  
**Component:** Service / Backend API  
**Status:** Initial requirements  
**Runtime:** Cloudflare Workers  
**Language:** TypeScript

## 1. Purpose

Build the core backend service for ProjectAtlas, a self-hosted, single-owner project information management system.

The service is responsible for managing project information, providing a standardized API, and storing application data through the existing DA Rack service.

ProjectAtlas is independently deployed by each owner. There is no centralized service, multi-user system, or shared database.

The Web UI is a separate client that communicates with this service. Future clients, including Android, must use the same API.

ProjectAtlas stores project information and metadata only. No project files or file storage are required.

## 2. Architecture

- Runtime: Cloudflare Workers.
- Language: TypeScript.
- Database: Cloudflare D1, managed exclusively through DA Rack.
- API communication: DA Ecosystem Protocol.
- Main endpoint: `POST /api`.
- Metadata endpoint: `GET /meta`.
- Authentication: HTTP Bearer token.
- No direct D1 bindings.
- No R2 or file storage.

The service owns all business logic, validation, authentication, and database operations.

The frontend must not access Rack or D1 directly.

## 3. DA Ecosystem Protocol

Follow the existing specification:

`shared/da-system-protocol.md`

- Protocol specification: v2.1.
- Service protocol version: `v1`.
- Service name: `project-atlas`.
- Support direct service connections and gateway routing.
- Use the standard DA request envelope.
- Return standard `ack` and `nack` responses.
- Preserve `request_id` and provide the correct `responder_id`.
- Implement `/meta` with service name, instance ID, application version, and protocol version.

All application operations must be exposed through the DA protocol. Do not introduce a separate REST resource API.

## 4. Rack Database Integration

Use the existing DA Rack service:

`da-cloud-cfd1-rack`

Reference: `shared/rack.md`

- Rack protocol version: `v1`.
- All database operations must go through Rack.
- Use separate read and write credentials.
- Store Rack credentials as Worker secrets.
- Do not expose Rack credentials to clients.
- Use Rack-supported actions for table management and data operations.
- Follow Rack's standard database schema and column restrictions.
- Use parameterized SQL for operations requiring `exec`.
- Avoid direct database access or assumptions about unsupported Rack features.

ProjectAtlas must provide an idempotent database initialization process that creates required tables and indexes without destroying existing data.

Database table definitions and column mappings are maintained separately in `database.md`.

## 5. Core Functionality

The service must provide the following capabilities:

### 5.1 Projects
- Create, read, list, update, and delete projects.
- Store project names, descriptions, purposes, and development information.
- Manage project status: active, paused, completed, abandoned, and archived.
- Store technologies, frameworks, and relevant metadata.
- Support search, filtering, and pagination.

### 5.2 AI Platforms and Accounts
- Manage AI platform records.
- Manage multiple accounts under each platform.
- Associate projects with multiple AI accounts.
- Store descriptive account information only; never store account passwords or API credentials.

### 5.3 Organization
- Manage project categories.
- Manage tags.
- Associate multiple tags with projects.
- Support filtering projects by category and tags.

### 5.4 Project Information
- Manage external project links, such as repositories, deployments, documentation, and AI conversations.
- Manage project notes and development history.
- Manage project milestones.
- Maintain creation and update timestamps.

### 5.5 Dashboard and Settings
- Provide project statistics and summary information.
- Provide application settings.
- Support structured JSON data export and import.

All functionality must be implemented and validated by the service, independently of any frontend client.

## 6. Authentication and Security

- Each deployment has exactly one owner.
- No user registration, multi-user accounts, teams, or role management.
- All protected API operations require a valid Bearer token.
- Owner credentials must be configured through Worker secrets.
- Rack read/write credentials must remain separate from the owner API credential.
- Reject unauthorized requests before executing protected operations.
- Validate all request payloads and referenced resources.
- Use parameterized SQL.
- Never expose credentials, SQL internals, or sensitive server information in responses or logs.
- Use HTTPS for all external communication.
- Configure CORS for authorized frontend origins where required.

## 7. Deployment

ProjectAtlas Service must be independently deployable.

Each owner provides their own:

- Cloudflare Worker.
- Rack endpoint and credentials.
- Owner API credential.
- Rack-managed D1 database.
- Service configuration.

No dependency on the original developer's Cloudflare account or infrastructure is permitted.

The service must support configuration through Worker environment bindings and secrets, without modifying application source code.

## 8. Acceptance Criteria

- The service deploys independently to Cloudflare Workers.
- DA protocol requests and responses follow the ecosystem specification.
- `/meta` returns valid service metadata.
- Authentication is enforced on protected operations.
- All persistent data operations use DA Rack.
- No direct D1 binding or R2 dependency exists.
- Database initialization is repeatable and safe.
- All core project management operations work.
- AI platforms and accounts can be managed and associated with projects.
- Categories, tags, links, notes, and milestones work correctly.
- Search, filtering, and pagination work through the service API.
- JSON import/export preserves project information and relationships.
- The API can serve both Web and future Android clients without frontend-specific business logic.

## 9. Related Specifications

- `shared/da-system-protocol.md` — Ecosystem communication protocol.
- `shared/rack.md` — Rack database management API.
- `api.md` — ProjectAtlas service actions and payload definitions.
- `database.md` — ProjectAtlas database schema and column mappings.

**Core rule:** ProjectAtlas Service is the single source of truth for application logic and data. All clients communicate through its DA protocol API, and all persistent database operations go through DA Rack.

## Implementation References

Before implementation, read and follow these specifications:

1. **DA Ecosystem Protocol**  
   https://raw.githubusercontent.com/MessageMiracle/messagedeveloping/main/shared/da-system-protocol.md

2. **DA Rack Service Specification**  
   https://raw.githubusercontent.com/MessageMiracle/messagedeveloping/main/shared/rack.md

These documents are the authoritative references for protocol communication and database operations. Do not independently redefine or assume their interfaces. If implementation details are unclear, consult the original specifications.
