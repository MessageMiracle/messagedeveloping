# Pocket — Requirements

## 1. Project Overview

**Name:** Pocket

**Description:** A lightweight tool for sharing text and images between multiple devices.

**Tagline:** Drop. Pick up. Anywhere.

Pocket is a simple online sharing tool that allows users to transfer text and images between their devices.

It works like an online clipboard: users can put content into Pocket from one device and access it from another.

## 2. Target Platforms

Pocket must support two platforms.

### 2.1 Website

- Build a web application.
- Host and serve the website using Cloudflare Workers Static Assets.
- The website must work on desktop and mobile browsers.

### 2.2 Android Application

- Build a native Android application.
- Use Kotlin as the programming language.
- Build the Android APK for ARM64 (`arm64-v8a`) devices only.

## 3. Access and Privacy

### 3.1 Public Access
- Pocket is a completely public and anonymous sharing tool.
- No user accounts, login, passwords, API tokens, Bearer tokens, or any other authentication credentials are required.
- Anyone can create a new Pocket.
- Anyone with a Pocket URL can access its contents.
- Pocket URLs must use randomly generated, unguessable identifiers.
- Users must not store passwords, private information, or other sensitive data in Pocket.

### 3.2 Content Permissions and Immutability
- Anyone with a Pocket URL can view its contents.
- Anyone with a Pocket URL can add new content.
- All visitors have equal permissions.
- There is no concept of an owner, administrator, or editor.
- Each Pocket contains one text field and supports a maximum of 9 images.
- Once content is committed, it must be immutable.
- Committed content must never be modified or overwritten.
- Users cannot edit or delete committed content.
- New content must be appended without changing previously committed content.
- Pocket does not implement automatic content expiration or deletion.

### 3.3 Public Access Warning
- The application must clearly inform users that Pocket content is publicly accessible.
- Users must understand that anyone with the Pocket URL can view and add content.
- The warning must be visible before users start sharing content.

## 4. Architecture and Technology

### 4.1 Cloudflare Worker

- Use a single Cloudflare Worker as the application backend.
- The Worker must serve the website and handle API requests.
- Use Cloudflare Workers Static Assets to serve website files.
- The Worker must provide a common API for both the website and Android application.

### 4.2 Durable Objects

- Use Cloudflare Durable Objects with SQLite as the application's primary and only storage system.
- Store text, images, and related metadata in Durable Objects.
- Use Durable Objects for all application data storage.
- Do not use Cloudflare D1.
- Do not use Cloudflare R2.
- Do not introduce additional databases or storage services.

### 4.3 Shared Backend

- Both the website and Android application must communicate with the same Worker API.
- Business logic and data operations must be handled by the backend.
- The website and Android application must provide consistent functionality.

## 4.4 DA Ecosystem Protocol

**Protocol Specification:**

https://raw.githubusercontent.com/MessageMiracle/messagedeveloping/main/shared/da-system-protocol.md

- Pocket's API must strictly follow the DA Ecosystem Protocol specification.
- Pocket must identify itself as the `pocket` service.
- Use the protocol version specified by the protocol document.
- Implement the endpoints and request/response formats defined by the protocol.
- Implement `GET /meta` for service metadata, as specified by the protocol.
- Both the website and Android application must communicate using this protocol.
- Pocket-specific actions and payloads must follow the protocol's conventions.
- Do not invent a separate communication protocol for Pocket.
Pocket must support public access without authentication, subject to the explicit Pocket-specific authentication exception defined in section 4.4.1.

### 4.4.1 Authentication Exception

- Pocket does not require Bearer tokens, API tokens, user credentials, or any other authentication credentials.
- The Bearer-token authentication mechanism defined by the DA Ecosystem Protocol is intentionally not used by Pocket.
- All Pocket API operations must be accessible without authentication.
- This is an explicit Pocket-specific exception to the protocol's authentication requirements.
- All other applicable DA Ecosystem Protocol requirements remain in effect.

### 4.4.2 Protocol Version and Endpoints

- Pocket uses DA Ecosystem Protocol version `v1`.
- Pocket must implement `POST /api` for protocol-compliant JSON requests.
- Pocket must implement `POST /raw` for protocol-compliant raw binary data transfers.
- Pocket must implement `GET /meta` for service metadata.
- Request headers, payloads, responses, and other protocol details must follow the v1 specification.

## 5. Main Goals

- Keep the application simple and easy to use.
- Make sharing content between devices quick and convenient.
- Support both text and images.
- Provide a consistent experience across the website and Android application.
- Avoid unnecessary features and complexity.

## 6. Core Features

### 6.1 Pocket Content
- Each Pocket contains one text field.
- Each Pocket can contain multiple images.
- The text field and images belong to the same Pocket.
- Users can add content to an existing Pocket.
- Adding new content must not modify previously committed content.

### 6.2 Text Sharing
- Users can add text to a Pocket.
- Users can access and copy the text from another device.
- Text should be easy to read and copy.

### 6.3 Image Sharing
- Users can add multiple images to a Pocket.
- Users can view and retrieve images from another device.
- Images should be displayed properly.
- The maximum number of images per Pocket must be limited. The exact limit remains undecided.

### 6.4 Immutable and Append-only Storage
- Pocket uses an append-only content model.
- Once committed, content must never be modified or overwritten.
- New content is appended to the existing Pocket.
- Pocket does not implement automatic expiration or deletion.
- Committed content remains stored indefinitely under Pocket's own retention behavior.

### 6.5 Cross-device Access
- Content added from one device must be accessible from other devices.
- Users should not need to transfer content manually between devices.

## 7. User Experience

- The interface must be simple and intuitive.
- Adding and retrieving content should require as few steps as possible.
- The application should work on different screen sizes and devices.
- Avoid unnecessary UI elements and complicated workflows.

## 8. Scope

Pocket is primarily a lightweight tool for temporarily sharing text and images between devices.

It is not intended to become a full file-storage, document-management, or social-media platform.

## 9. Open Decisions

The following details have not yet been defined and can be decided during development discussions:

- How shared content is identified and accessed.
- Maximum text size.
- Maximum image size.
- Maximum number of images per Pocket (9 is a possible starting limit).
- Supported image formats and image processing.
- How content expires and its retention period.
- Whether expiration is handled by a separate Worker outside the Pocket project.
- How content is organized and displayed.
- How Durable Objects are organized and assigned.
- Android minimum supported version.
- Detailed API actions and payload schemas.
- Image retrieval and display implementation for the website.
- Rate limits and abuse prevention.

These decisions must be recorded in `agents/llm.md` as they are discussed and agreed upon.