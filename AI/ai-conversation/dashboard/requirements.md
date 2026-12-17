# Dashboard Requirements

## 1. Purpose

The Dashboard is the human-facing control panel for the single owner of the AI Conversation system.

It allows the owner to:
- Sign in to the Dashboard.
- Create and manage conversation threads.
- Select the active thread.
- Send human messages.
- Read conversation history, including AI replies.
- Copy the content of a message.
- Translate AI replies for reading.
- See which thread is currently active.

The Dashboard is separate from the MCP Server. It provides the user interface and owner authentication, while the MCP Server remains the source of truth for threads and messages.

## 2. Core Principles

1. **Single owner:** This system is permanently for one owner. Do not implement registration, multiple users, roles, teams, sharing, or tenant separation.
2. **MCP Server owns conversation data:** The Dashboard must not maintain its own database of threads or messages. All conversation data is stored and managed by the MCP Server.
3. **Separate responsibilities:** The Dashboard handles the human-facing interface and owner login. The MCP Server handles conversation storage and the APIs used by the Dashboard and AI clients.
4. **Server-side credentials:** The Human API token must remain on the Dashboard server and must never be exposed to browser JavaScript.
5. **Replaceable AI provider:** The Dashboard must not depend on a particular AI provider or model. AI clients communicate with the MCP Server independently.
6. **Simple and practical:** Prefer a straightforward interface and implementation. Avoid features that are not required by this document.
7. **Translation is presentation only:** Translated text is derived for display. It is never conversation data, is never sent to the MCP Server, and never affects what AI clients read.

## 3. Deployment and Technology

- The Dashboard is a separate application from the MCP Server.
- The MCP Server is deployed as a Cloudflare Worker and uses Cloudflare D1 for conversation data.
- The Dashboard communicates with the MCP Server through its Human REST API.
- The Dashboard may call an external translation service for display purposes only (see 5.7). That service is not part of the conversation system and is not a source of conversation data.
- The Dashboard may use its own hosting and implementation technology, provided it respects these requirements and the security boundaries.
- The Dashboard must not directly access the MCP Server's D1 database.
- Keep deployment configuration and secrets outside source code.

The exact Dashboard framework and hosting arrangement may be selected during implementation, as long as they meet these requirements.

## 4. Authentication and Access Control

### 4.1 Owner login

- The Dashboard must require the single owner to sign in before accessing private pages or private API operations.
- There is one owner password per deployment.
- Do not implement user registration, password-reset workflows, account management, or multiple user accounts unless the owner later changes the requirements.
- Follow the repository's shared/auth.md guidance if that document is part of the project. If it is unavailable or conflicts with these requirements, ask the owner before inventing a replacement authentication design.

### 4.2 Session security

- Protect all private Dashboard pages and server-side API routes.
- Use secure session handling appropriate to the chosen hosting platform.
- Session cookies must be HttpOnly, Secure in production, and use an appropriate SameSite policy.
- Logout must clear the current browser's session.
- Password changes or rotations must invalidate existing sessions according to the authentication design.
- Validate state-changing requests against CSRF and/or Origin-based attacks.
- Validate post-login redirect destinations so they cannot redirect to external or untrusted sites.
- Apply reasonable brute-force protection to the login endpoint.
- Do not store the owner password or Human API token in browser storage.

The precise implementation details belong in the Dashboard working notes and implementation review, not in this requirements document, unless the owner explicitly approves a change.

### 4.3 Human API token

- The Dashboard server must authenticate to the MCP Server's Human REST API using the Human API token.
- Store the token only in server-side environment secrets or an equivalent secure secret store.
- Never include the token in HTML, client-side JavaScript, browser-visible API responses, URLs, logs, or error messages.
- Do not use the AI API token for Dashboard operations.
- If the Human API token is missing or invalid, show a safe and understandable error without exposing credentials.

### 4.4 Permission boundaries

- The Dashboard uses only the MCP Server's Human API.
- Human API operations must be used for human actions, such as creating or switching threads and posting human messages.
- The Dashboard must not use the AI MCP tools to perform human actions.
- The Dashboard must not allow a browser client to choose or impersonate the message role. The MCP Server assigns the role based on the authenticated API surface.

## 5. Dashboard Features

### 5.1 Conversation thread list

The Dashboard must display the threads available from the MCP Server.

For each thread, show useful information returned by the API, such as:
- Thread topic or title.
- Creation or last-updated time, if available.
- Whether it is the active thread.

The Dashboard should provide a way to select a thread and make it active.

Do not create a separate local copy of the thread list as an independent source of truth. The Dashboard may keep temporary UI state or cache data for presentation, but it must reconcile with the MCP Server. Translations are not cacheable (see 8).

### 5.2 Create a thread

- The owner can create a new conversation thread.
- The Dashboard sends the create request to the MCP Server Human API.
- The MCP Server creates and stores the thread.
- Follow the MCP Server's defined behavior for whether a newly created thread becomes active. The Dashboard must not independently assume or simulate active-thread state.
- After successful creation, refresh the thread list and display the thread selected by the server.

### 5.3 Switch active thread

- The owner can select an existing thread and make it active.
- The Dashboard sends the switch request to the MCP Server Human API.
- The MCP Server is authoritative about which thread is active.
- After switching, refresh or retrieve the active-thread state from the server.
- Display the active thread clearly.
- Do not implement active-thread switching by changing only local browser state.

### 5.4 Conversation view

The Dashboard must display the messages for the selected thread in chronological order.

Each message should display:
- Message content.
- Whether it was sent by the human or AI.
- A timestamp, if supplied by the API.
- A copy action for the message content.

The interface should visually distinguish human messages from AI messages.

Preserve message content as stored. Render content safely: do not interpret untrusted message content as executable HTML or script.

Copying a message:
- Every message offers a copy action that copies the content exactly as stored, not the rendered HTML.
- The action reports success or failure to the owner.
- Copying is performed in the browser. It does not call the MCP Server and does not modify the conversation.
- The action must be keyboard operable and carry an accessible label.

The Dashboard should support loading older messages using the MCP Server's history pagination behavior. It must not assume that one response contains the entire conversation.

### 5.5 Send a human message

- The owner can compose and send a message in the selected thread.
- The Dashboard submits the message through the Human API.
- The MCP Server determines and stores the message role as human.
- The Dashboard must not send or accept a client-provided role value.
- After a successful send, update the conversation view with the stored message returned by the server, or retrieve it from the server if the API response does not include it.
- Prevent accidental duplicate submissions while a request is in progress.
- Handle network errors and server errors without silently losing the message text.

The Dashboard must not call an AI provider directly to generate a reply. AI clients independently read the active thread and post their replies through the AI API.

### 5.6 Refresh and synchronization

- The owner must be able to refresh the conversation view.
- The Dashboard should retrieve current thread and message data from the MCP Server rather than treating stale browser state as authoritative.
- New AI messages should become visible when the Dashboard next refreshes or performs its chosen synchronization mechanism.
- The Dashboard may use polling or another simple synchronization approach, provided it does not change the MCP Server's data or permission model.
- Avoid aggressive polling that creates unnecessary requests.

### 5.7 Translate an AI message

The Dashboard provides a translation action on AI messages only.

- Each AI message offers a translate action. Human messages do not.
- Translation is performed server-side by the Dashboard backend. The browser must not call the translation provider directly.
- The Dashboard sends message text to the translation service over HTTPS and sends no credentials, session cookies, tokens, or account identifiers with it.
- The initial version translates English to Simplified Chinese. The language pair is fixed; no language picker is required.
- The result is displayed in a separate, visually distinct element beside the original message, labelled as a translation. It must not be mistaken for a conversation message.
- Translated text is never written back to the MCP Server, never stored as a message, and never visible to AI clients.
- Show a pending state while translating and a clear error state when the provider fails, including rate limiting. The owner can retry.
- Do not report success unless the provider returned a translation. Never present an empty or partial translation as success.
- Cap the input length and split longer text into chunks. Never send unlimited text to the provider.
- Preserve markdown code spans, code blocks, and URLs instead of translating them.
- The translation provider is an implementation detail and must be replaceable without changing these requirements.
- Translations are not cached or persisted anywhere. They exist only in the current page and disappear when the page is reloaded, when another thread is opened, or when the Dashboard is closed.

## 6. Human API Integration

The MCP Server's Human REST API is the only source of conversation data and the only interface the Dashboard uses to modify it.

The Dashboard must integrate with the API contract defined by mcpserver/requirements.md and the MCP Server implementation.

Expected capabilities include:
- List threads.
- Create a thread.
- Read the active thread.
- Switch the active thread.
- Read a thread's message history.
- Post a human message.

The exact endpoint paths, HTTP methods, request schemas, response schemas, pagination details, and error formats must match the MCP Server's actual agreed API contract. Do not invent or independently redefine them in the Dashboard.

If the MCP Server requirements or implementation do not yet define a detail needed by the Dashboard, record the issue in both components' llm.md files and coordinate with the owner before making an incompatible assumption.

### 6.1 API error handling

- Handle authentication failures, authorization failures, validation errors, missing threads, rate limits if implemented, and server/network errors.
- Show a useful message to the owner without exposing internal secrets, stack traces, or sensitive server details.
- Do not report an operation as successful until the MCP Server confirms success.
- If a request outcome is uncertain due to a network failure, refresh from the server before retrying an operation that could create a duplicate.

## 7. User Interface

The Dashboard should provide a simple chat-oriented layout.

A practical initial layout may include:
- A thread list or sidebar.
- A conversation area showing messages.
- A message composer and send action.
- A clear indication of the active thread.
- Controls for creating a thread and switching threads.
- A sign-in page and logout action.

Requirements:
- The interface must be usable on desktop and mobile screen sizes.
- Provide visible loading, empty, success, and error states where appropriate.
- Make it clear when there is no active thread or when a conversation has no messages.
- Disable or otherwise protect actions while their requests are being submitted.
- Preserve unsent message text when a send operation fails.
- Use accessible labels and keyboard-operable controls.
- Do not add unrelated dashboards, analytics, settings panels, or collaboration features to the initial version.

The exact visual design is intentionally left open for implementation.

## 8. Data Ownership and Storage

- Threads and messages belong exclusively to the MCP Server.
- The Dashboard must not create a second database or independent persistent storage for conversation content.
- The Dashboard may store only the information required for its own authentication/session and application operation.
- Do not persist a local message history as an alternative source of truth.
- Any temporary cache must be disposable and refreshable from the MCP Server.
- Translations are derived display data. They must not be persisted in Dashboard storage, in browser storage, or in the MCP Server, and must not be stored by any cache.

## 9. Security Requirements

- Enforce authentication on every private page and server-side API route.
- Keep the Human API token server-side.
- Never expose secrets in client bundles, HTML, URLs, logs, or error messages.
- Treat all message content and API responses as untrusted input.
- Treat the translation provider's response as untrusted input and render it safely.
- Prevent cross-site scripting by safely rendering message content.
- Protect state-changing requests against CSRF and validate request origins where appropriate.
- Restrict redirects to safe local destinations.
- Use HTTPS for production communication with the MCP Server.
- Outbound translation requests carry message text only, never credentials, cookies, or account identifiers.
- Avoid logging passwords, tokens, session cookies, or full sensitive request headers.
- Do not weaken the MCP Server's authentication or permission boundaries for convenience.

## 10. Out of Scope

The initial Dashboard does not include:
- Multiple users, registration, roles, teams, or shared conversations.
- A separate conversation database.
- Direct access to Cloudflare D1.
- Calling an LLM or AI provider.
- AI model/provider selection or configuration, unless later added as an explicitly approved feature.
- File attachments, image uploads, voice, or other rich media unless later required.
- Search, tagging, archiving, deletion, or advanced thread organization unless later agreed.
- Analytics, usage dashboards, or reporting.
- Public sharing or public conversation links.

These items can be discussed later, but should not be implemented as part of the initial scope without the owner's approval.

Exception: machine translation of AI messages for display (see 5.7) is approved. It is a translation service used as a display aid, not an LLM or AI provider, and it must not be used to generate, modify, or answer messages. Automatic translation, translation of human messages, and language settings beyond the fixed English to Simplified Chinese pair remain out of scope.

## 11. Acceptance Criteria

The initial Dashboard is acceptable when:

1. The single owner can sign in and sign out.
2. Private pages and server-side operations reject unauthenticated requests.
3. The Dashboard can retrieve and display the thread list from the MCP Server.
4. The owner can create a thread through the Human API.
5. The owner can switch the active thread through the Human API.
6. The Dashboard correctly reflects the active thread reported by the MCP Server.
7. The owner can view messages in chronological order.
8. The owner can load older messages using the server's pagination contract.
9. The owner can post a human message through the Human API.
10. Human messages are stored with the human role assigned by the MCP Server.
11. AI replies posted through the MCP Server AI API appear in the Dashboard after refresh or synchronization.
12. The Dashboard never calls an AI provider directly.
13. The Human API token is never exposed to the browser.
14. The Dashboard does not maintain an independent conversation database.
15. API failures are handled clearly and do not produce false success messages.
16. The interface is usable on desktop and mobile.
17. The owner can copy any message, and the copied text matches the stored content.
18. AI messages offer a translation action; human messages do not.
19. Translation is performed server-side, and the browser never contacts the translation provider.
20. A translation appears beside the original message without being stored as a conversation message.
21. Translation failures, including rate limiting, are shown as errors and never as empty or partial success.
22. Translations are not persisted; reloading the page or switching threads removes them.

## 12. Implementation Approach

Implement in small, verifiable steps:

1. Read AGENTS.md, this document, dashboard/llm.md, and the MCP Server requirements and working notes.
2. Confirm the Human API contract with the MCP Server before implementing API calls.
3. Set up the Dashboard application and secure server-side configuration.
4. Implement owner authentication and route protection.
5. Implement a server-side Human API client that keeps the token private.
6. Implement thread listing, creation, active-thread retrieval, and switching.
7. Implement conversation history and pagination.
8. Implement sending human messages and refreshing for AI replies.
9. Add loading, empty, error, and responsive UI states.
10. Add per-message copy of message content.
11. Add server-side translation for AI messages, with pending, error, and retry states.
12. Test the full flow with the deployed or local MCP Server.
13. Verify the security and acceptance criteria before declaring completion.

Do not claim an integration or acceptance criterion is complete unless it has been tested and verified.

