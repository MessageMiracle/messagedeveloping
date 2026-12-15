# Requirements

## 1. Purpose

Build a simple website where a person can chat with an AI. The server stores the complete conversation history so conversations remain available across visits, devices, and supported AI clients.

The system should allow different AI providers or models to participate without tying the conversation history to one provider.

## 2. Core principles

- **The server owns the history.** The server is the source of truth for messages and conversations.
- **The AI is a participant.** An AI can read conversation context and add replies, but it does not own or manage the history.
- **Provider-independent.** The chat and stored history should not depend on a particular AI company or model.
- **Simple first.** Build the smallest reliable system that meets the purpose. Add complexity only when a real need appears.

## 3. Main user experience

The website lets a person:

- Create a conversation.
- Give a conversation an optional title.
- Open and continue an existing conversation.
- Send messages and see AI replies.
- Read the conversation history.
- Switch between conversations without mixing their messages.

The conversation view should display messages in order and distinguish human messages from AI messages. It should show when a reply is being generated or when an error occurs.

## 4. AI connection

The system should support connecting an AI through a documented, provider-neutral interface.

An AI connection must be able to:

1. Receive or discover a new human message.
2. Read the relevant conversation history.
3. Submit an AI reply.
4. Identify which human message the reply answers.

Different AI providers may require different adapters, but they should use the same underlying conversation and message model.

The first implementation may support one AI connection. The design should not prevent adding more later.

The server must not require a specific LLM provider. If an AI integration uses MCP, the MCP interface should expose only the operations the AI needs; it should not expose administrative controls such as creating or switching the human's active conversation.

## 5. Conversation and message behavior

- Each conversation has a server-generated unique identifier and an optional title.
- Each message belongs to exactly one conversation.
- Each message has a unique, server-generated ID, a role (at minimum: human or AI), content, and creation time.
- Messages are stored as they are accepted by the server and returned in chronological order.
- Conversation history is retained when the user switches conversations or closes the website.
- A new conversation must never accidentally read from or write to a different conversation.
- AI replies should be associated with the human message they answer when the integration supports it.
- Retrying a request must not silently create duplicate messages.
- The system must not silently skip messages. Message retrieval should support reading messages after a known message ID, with stable ordering.

## 6. Server responsibilities

The server is responsible for:

- Creating and identifying conversations.
- Storing and retrieving all messages.
- Keeping messages associated with the correct conversation.
- Providing history and incremental message retrieval.
- Accepting human messages and AI replies through clearly defined interfaces.
- Enforcing access control.
- Providing consistent behavior to the website and AI integrations.

The server should not need to generate AI responses itself. AI generation belongs to the connected AI provider or client unless a later requirement explicitly changes this.

## 7. Interfaces

The system has two main interfaces:

### Website interface

The website uses the server to create conversations, list or select conversations, send human messages, and display message history and AI replies.

### AI interface

The AI interface provides the minimum operations needed to read conversation history, discover unprocessed human messages, and submit AI replies.

REST endpoints and/or MCP tools may implement these operations. Their exact paths and schemas are implementation details, but they must follow the same message rules and permissions.

The website controls which conversation is open. An AI integration must not silently change the user's selected conversation.

## 8. Data and technology

The initial deployment may use Cloudflare Pages or Workers for the web/API layer and Cloudflare D1 for persistent storage.

Use a clear, purpose-built conversation and message schema. Do not depend on unrelated framework tables or opaque generic column mappings unless there is a concrete reason.

Keep the data model portable enough that the storage technology can be changed later without changing the product's behavior.

9. Security and privacy

This is a permanently single-user system. There is one owner and no other users, now or in the future. Multi-user accounts, roles, teams, sharing, and tenant separation are not part of the product.

    The system stores only the owner's conversations.
    Protect the website and server write operations so strangers cannot use or modify the owner's system.
    Protect read operations too: conversation history is private and must not be publicly accessible.
    Keep administrative operations separate from ordinary AI message operations.
    Never put API tokens, passwords, or other secrets in source control or browser code.
    Validate conversation IDs and message input on the server.
    Use HTTPS for all network communication.

## 10. Reliability

- Persist accepted messages before reporting success.
- Return clear errors when a conversation does not exist or a request is invalid.
- Use stable message IDs and chronological ordering.
- Support cursor-based retrieval so a client can recover after disconnecting without missing messages.
- Make retries safe where practical, using idempotency or duplicate detection.
- Ensure conversation selection changes are atomic, so requests cannot observe a half-switched state.
- Log operational errors without logging secrets.

## 11. Out of scope for the first version

Unless needed to satisfy the core purpose, the first version does not need:

- Multiple users, teams, or shared conversations.
- File uploads, images, audio, or video.
- Search across all message content.
- Message editing, deletion, reactions, or advanced formatting.
- AI model hosting or model training.
- Complex workflow engines, queues, or multi-agent orchestration.
- A large plugin or provider marketplace.

These can be considered later without making them prerequisites for the basic chat system.

## 12. Acceptance criteria

The first version is successful when:

1. A person can create a conversation and continue it later.
2. A person can send a message from the website and see it in the conversation.
3. A connected AI can read the correct conversation context and submit a reply.
4. Human and AI messages are stored persistently and displayed in the correct order.
5. Switching conversations never mixes their messages.
6. A newly connected AI client can retrieve existing history.
7. A client can retrieve messages incrementally after a known message ID.
8. A failed or repeated request does not silently lose or duplicate a message.
9. Unauthorized clients cannot read or write conversation data.
10. The system can add another AI provider without redesigning the conversation storage model.

## 13. Delivery approach

Build and verify the system in small steps:

1. Define the conversation and message data model.
2. Implement server-side storage and conversation/history operations.
3. Build the website chat experience.
4. Define and implement the AI interface.
5. Connect one AI client and verify the complete human-to-AI conversation flow.
6. Test conversation switching, recovery, retries, and access control.

Keep this document focused on product behavior and essential guarantees. Record implementation decisions separately, and update these requirements only when the intended product behavior changes.
