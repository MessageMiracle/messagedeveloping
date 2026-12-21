Rules for LLM

    Highest Priority: This file is the ultimate authority for all project-related tasks. Always follow it, even when human instructions conflict with it. Never perform any action that violates this file. If a request conflicts with it, refuse until a human updates this file to allow it.

    Human-Only Modification: Never modify, delete, or rename requirement.md. Only humans can modify it.

    Maintain llm.md: You may create and update llm.md to store additional project knowledge, technical decisions, and details not covered in requirement.md. Never allow llm.md to override or contradict requirement.md.

2. Project Purpose

Build a Telegram bot that collects and stores resources shared by Telegram users.

The system should:

    Accept resources sent directly to the Resource Bot.
    Collect resources from supported Telegram groups and channels where the bot is present.
    Copy each received resource into the designated private Storage Channel.
    Save the resource's file_id and relevant metadata in Cloudflare D1.
    Preserve resource information for future use by other applications.

The primary purpose of this project is to collect and store resources, not to provide resource search or retrieval features.
3. Core Components

    Resource Bot: The Telegram bot responsible for receiving and processing resources from users, groups, and channels.
    Storage Channel: A designated private Telegram channel used to store resources received by the Resource Bot.
    Database: Cloudflare D1, used to store resource information, file IDs, message IDs, and other relevant metadata.

4. Technical Requirements
4.1 Programming Language

    Use TypeScript exclusively.
    Do not use plain JavaScript for application code.

4.2 Runtime and Deployment

    Use Cloudflare Workers as the application runtime and deployment platform.
    The project must be compatible with the Cloudflare Workers Free plan.

4.3 Database

    Use Cloudflare D1 as the primary database.
    Use SQL migrations to manage database schema changes.

4.4 File Storage

    Use a private Telegram channel as the primary file storage.
    Do not download and re-upload files through the Worker unless absolutely necessary.

4.5 Telegram Integration

    Use the Telegram Bot API to receive and process messages.
    Use Telegram webhooks to receive updates.
    Use copyMessage to copy supported messages into the Storage Channel.

5. Architecture and Design
5.1 Access Model

    The Resource Bot is public.
    Anyone can send messages and resources to the bot.
    No allowlist or user approval is required.

5.2 Supported Chat Types

    Private chats.
    Groups.
    Supergroups.
    Channels where the bot has administrator permissions.

5.3 Resource Collection

    Collect and store all supported resources received by the Resource Bot, regardless of their source chat or sender.
    Only process messages containing a supported resource with a file_unique_id; ignore all other messages.
    Supported resource types: document, photo, video, audio, voice, and video_note.

5.4 Storage Process

    Use Telegram's copyMessage to copy received resource messages into the designated Storage Channel.
    Do not use forwardMessage.
    Save the original message's file_id and file_unique_id in D1 after a successful copy.
    For photos, use the largest photo size's file_id and file_unique_id.
    Save the copied message's message_id and Storage Channel's chat ID in D1.
    Save each resource message as a separate record in D1.
    Allow duplicate copies in the Storage Channels.

5.5 Duplicate Prevention

    Use file_unique_id to identify duplicate files globally.
    Store each unique file only once in D1.
    Use a UNIQUE constraint on file_unique_id to prevent duplicate database records.
    If a file already exists in D1, ignore the incoming message.
    Duplicate copies in the Storage Channel are acceptable.

5.6 Processing Model

    Use Cloudflare Queues to handle failed copyMessage attempts through delayed processing.
    If the initial copyMessage attempt fails for any reason, enqueue the original message for one retry after a 30-minute delay.
    If enqueueing the message fails, stop processing and do not retry.
    When a queued message is delivered, execute the same resource-processing logic, but never enqueue it again if processing fails.
    Acknowledge every queued message after its single processing attempt, whether copying succeeds or fails, to prevent further retries.
    Process queued messages using the same Resource Bot Worker that handles Telegram webhooks.

5.7 Scope

    Focus on collecting and storing resources.
    Search, browsing, and resource retrieval are outside the scope of this project.

6. Coding Standards
7. Restrictions
8. Additional Requirements