# AISparrow Service — Requirements

**Project:** AI-Sparrow  
**Component:** Service / Backend API  
**Status:** Initial requirements  
**Runtime:** Cloudflare Workers  
**Language:** TypeScript

## 1. Purpose

Build a unified AI gateway that connects multiple AI providers through a standardized API, supporting text-based chat and audio transcription.

The service manages provider accounts, API credentials, and model configurations, allowing clients to access AI services without handling provider-specific integrations.

## 2. Architecture

- Runtime: Cloudflare Workers.
- Language: TypeScript.
- Database: Cloudflare D1
- API communication: DA Ecosystem Protocol.
- Main endpoint: `POST /api`.
- Metadata endpoint: `GET /meta`.
- Authentication: HTTP Bearer token.

## 3. DA Ecosystem Protocol

Follow the existing specification:
ref: da ecosystem protocol: https://raw.githubusercontent.com/MessageMiracle/messagedeveloping/main/shared/da-system-protocol.md

- Service protocol version: `v1`. (version is empty allowed `v1` as default)
- Service name is ignorable here, we dont care if it's exsist or what is the value;(it's for gateway service)
- Use the standard DA request envelope.
- Return standard `ack` and `nack` responses.
- Preserve `request_id` and provide the correct `responder_id`.
- Implement `/meta` with service name, instance ID, application version, and protocol version.

All application operations must be exposed through the DA protocol. Do not introduce a separate REST resource API.

## 4. API Operations

All operations use the DA Ecosystem Protocol.

### 4.1 Chat

- Endpoint: `POST /api`.
- Action: `chat`.
- Input:
  - `system_prompt`: Optional system instructions.
  - `messages`: Conversation messages, including previous conversation history.
  - `options`: Optional generation parameters.
- Provider and model selection are handled internally by AISparrow.
- Output: AI-generated response in the standard DA `ack` payload.
  #### example
    {
      "system_prompt": "You are a helpful assistant.",
      "messages": [
        {
          "role": "user",
          "content": "Hello!"
        },
        {
          "role": "assistant",
          "content": "Hi! How can I help you?"
        },
        {
          "role": "user",
          "content": "Explain Cloudflare Workers."
        }
      ]
    }





