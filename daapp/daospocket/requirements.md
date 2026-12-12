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
- Everyone who opens the page sees the same posts.
- There is no "create a pocket" step and no pocket link.
- The page shows the form and the posts.
- Anyone can add a post.
- Users must not store passwords, private information, or other sensitive data in Pocket.

### 3.2 Content Permissions and Immutability

- Anyone who opens the page can view all posts.
- Anyone who opens the page can add a post.
- All visitors have equal permissions.
- There is no concept of an owner, administrator, or editor.
- A Pocket is one post. It is not a container of posts.
- Each submission contains one text field and up to 9 images.
- A submission is valid if it contains at least one character of text or at least one image.
- Text-only submissions are allowed.
- Image-only submissions are allowed.
- Submissions containing both text and images are allowed.
- Empty submissions (no text and no images) must be rejected.
- There is no minimum text length. A single character is sufficient.
- Once a submission is committed, it must be immutable.
- Committed submissions must never be modified or overwritten.
- Users cannot edit or delete committed submissions.
- New posts are added at the top of the page without changing existing posts.
- Pocket does not implement automatic content expiration or deletion.
- Committed submissions remain stored indefinitely.

### 3.3 Public Access Warning
- The application must clearly inform users that every post is public.
- Users must understand that anyone can read every post.
- The warning must also say that posts are removed after 100 days.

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
- Pocket uses DA Ecosystem Protocol version `V1`, as specified in section 4.4.2.
- Implement the endpoints and request/response formats defined by the protocol.
- Implement `GET /meta` for service metadata, as specified by the protocol.
- Both the website and Android application must communicate using this protocol.
- Pocket-specific actions and payloads must follow the protocol's conventions.
- Do not invent a separate communication protocol for Pocket.
- Pocket must support public access without authentication, subject to the explicit Pocket-specific authentication exception defined in section 4.4.1.

### 4.4.1 Authentication Exception

- Pocket does not require Bearer tokens, API tokens, user credentials, or any other authentication credentials.
- The Bearer-token authentication mechanism defined by the DA Ecosystem Protocol is intentionally not used by Pocket.
- All Pocket API operations must be accessible without authentication.
- This is an explicit Pocket-specific exception to the protocol's authentication requirements.
- All other applicable DA Ecosystem Protocol requirements remain in effect.

### 4.4.2 Protocol Version and Endpoints

- Pocket uses DA Ecosystem Protocol version `V1`.
- Pocket must implement `POST /api` for protocol-compliant JSON requests.
- Pocket must implement `POST /raw` for protocol-compliant raw binary data transfers.
- Pocket must implement `GET /meta` for service metadata.
- Request headers, payloads, responses, and other protocol details must follow the V1 specification.

## 5. Main Goals

- Keep the application simple and easy to use.
- Make sharing content between devices quick and convenient.
- Support both text and images.
- Provide a consistent experience across the website and Android application.
- Avoid unnecessary features and complexity.

## 6. Core Features

### 6.1 Posts
- A Pocket is one post.
- Each post contains one text field and up to 9 images.
- Each post is stored as a separate record.
- Each post must have its own unique identifier and creation timestamp.

### 6.2 Creating a Post
- Provide one text area for entering text.
- Allow users to paste images or select images from their device.
- Allow up to 9 images in one submission.

**Image constraints:**
- Maximum image size: 7,000,000 bytes per image, inclusive.
- Supported image formats: JPEG, PNG, WebP, and GIF.
- SVG and other image formats are not supported.
- Images must be uploaded as binary data through the `/raw` endpoint, not as Base64 data inside the JSON API envelope.

- A submission must contain at least one character of text or at least one image.
- Text-only, image-only, and text-plus-image submissions are allowed.
- Empty submissions must be rejected.
- There is no minimum text length. A single character is sufficient.
- Provide a Submit button to commit the submission.
- When submitted, upload the selected images first.
- After successful image uploads, create one submission record containing the text and references to the uploaded images.
- Do not create a completed submission record if its required image uploads fail.

### 6.3 Viewing Posts
- Users can view all posts.
- Display each submission's text and associated images together.
- Users can copy text and view or retrieve images.
- Submissions should be displayed in a clear and understandable order.

### 6.4 Immutable and Append-only Storage
- Each successful submission is permanent and immutable.
- Once committed, its text, image references, and associated content must never be modified or overwritten.
- Users cannot edit or delete existing submissions.
- New submissions must be appended as new records.
- Pocket does not implement automatic expiration or deletion.
- Committed submissions remain stored indefinitely.

### 6.5 Cross-device Access
- A post created on one device must be accessible from other devices.
- Both the website and Android application must provide consistent submission and retrieval functionality.

## 7. User Experience

- The interface must be simple and intuitive.
- Adding and retrieving content should require as few steps as possible.
- The application should work on different screen sizes and devices.
- Avoid unnecessary UI elements and complicated workflows.

## 8. Scope

Pocket is a small public feed of text and image posts, used to move content between your own devices.

It is designed for simple, permanent, append-only sharing.

It is not intended to become a full file-storage, document-management, or social-media platform.

## 9. Open Decisions

The following details have not yet been defined and can be decided during development discussions:

- Maximum text size per submission.
- Image processing, including re-encoding, resizing, and EXIF stripping.
- How content is organized and displayed.
- How Durable Objects are organized and assigned.
- How images are retrieved and displayed by the website.
- API action names and payload details.
- Rate limits and abuse prevention.
- Android minimum supported version.
- Other implementation details not specified in these requirements.

These decisions must be recorded in `agents/llm.md` as they are discussed and agreed upon.

## 10. Operations — retention job

The Pocket website has no delete feature. This section describes an operator job that runs outside
the user-facing product.

- A scheduled job runs once a day.
- It deletes posts older than 100 days, together with their images.
- It deletes images that were uploaded but never attached to a post, after 1 day.
- It is not an API action. Users cannot call it, and neither client exposes it.
- Deletion is permanent.
- Where §3.2, §6.4 and §8 say posts are stored indefinitely or permanently, this section sets the
  storage lifetime: 100 days. This is the only place where deletion is defined.

