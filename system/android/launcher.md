# Android Launcher — Requirements

**Document:** requirements.md  
**Version:** 1.0  
**Status:** Initial requirements  
**Platform:** Android ARM64

---

## 1. Project Overview

Android Launcher is a lightweight, personal Android launcher with cloud-based configuration.

The project is publicly available, allowing anyone to deploy their own instance and install the launcher on multiple Android devices.

Each deployment belongs to one owner and supports multiple devices.

The primary goal is to provide a simple, customizable Android desktop that shares its configuration across devices through the cloud.

### Core Principles

- Keep the launcher simple and lightweight.
- Cloud configuration is the primary source of shared settings.
- Support multiple Android devices.
- Share desktop layouts across all devices.
- Support device-specific configuration overrides.
- Keep a local configuration cache for offline operation.
- Avoid unnecessary features and complicated synchronization.

## 2. Deployment Model

The project must be publicly deployable.

Each deployment has:

- One owner.
- One cloud configuration.
- Multiple registered Android devices.
- One global configuration.
- Device-specific configuration overrides.

Different owners must have independent deployments and isolated data.

The project must not require a centralized multi-user SaaS service.

## 3. Technology Stack

### Android Application

- Kotlin
- Jetpack Compose
- Room for local storage
- WorkManager for scheduled synchronization

### Cloud Backend

- Cloudflare Workers for the API.
- Cloudflare D1 for configuration storage.

### Repository

- Public GitHub repository.
- Deployment documentation.
- Database initialization scripts.
- Environment configuration.
- Android build instructions.

## 4. Android Launcher Requirements

### 4.1 Desktop

The desktop is the primary interface of the launcher.

Requirements:

- Provide exactly one home screen.
- Start with an empty desktop.
- Display application icons.
- Allow users to add applications from the installed application list.
- Allow users to remove applications.
- Allow users to organize applications into folders.
- Support unlimited desktop icons without an artificial application limit.
- Store the desktop layout in the cloud.
- Share the same desktop layout across all devices.

No multiple desktop pages are required.

### 4.2 Application Management

Users must be able to:

- View installed applications.
- Select applications to add to the desktop.
- Remove applications from the desktop.
- Open applications from their desktop icons.

The application picker is required.

A dedicated application drawer remains undecided for the initial release.

### 4.3 Folder Management

Users must be able to:

- Create folders.
- Name folders.
- Rename folders.
- Open folders.
- Add applications to folders.
- Remove applications from folders.
- Delete folders.

Deleting a folder must not uninstall its applications.

Folder names and contents are part of the shared desktop configuration.

### 4.4 Missing Applications

Different devices may have different installed applications.

The cloud configuration must retain the complete desktop layout, even when an application is unavailable on a particular device.

For the initial implementation:

- Hide unavailable application icons locally.
- Never automatically remove missing applications from cloud configuration.
- Display the icon again when the application becomes available.

### 4.5 Features Not Required Initially

The following features are outside the initial scope:

- Multiple home screen pages.
- Widgets.
- Application search.
- Gesture customization.
- Complex animations.
- Advanced launcher functionality.

## 5. Configuration Architecture

The configuration system has two scopes.

### 5.1 Global Configuration

Global configuration applies to every registered device unless a device-specific setting overrides it.

Examples:

- Desktop layout.
- Application icons.
- Folder structure.
- Launcher preferences.
- Theme preferences.

### 5.2 Device-Specific Configuration

Users can assign a custom configuration name to each device.

Examples:

- phone
- tablet
- office
- secondary

There is no fixed list of configuration names.

Devices with the same configuration name share the same device-specific settings.

A device-specific setting overrides the corresponding global setting.

### 5.3 Configuration Priority

When resolving a setting:

1. Device-specific configuration.
2. Global configuration.
3. Built-in Android default.

If a device-specific setting does not exist, use the global value.

If neither exists, use the built-in default.

### 5.4 Device Identity

Each installation must have a unique generated device UUID.

The device UUID identifies the installation.

The user-defined device name identifies its configuration.

These two values must remain separate.

Changing the device name must not change its physical installation identity.

## 6. Desktop Configuration

The desktop layout is shared globally.

All devices receive the same:

- Application list.
- Application ordering.
- Folder names.
- Folder contents.
- Desktop arrangement.

Adding, removing, or organizing applications on any device modifies the global desktop configuration.

Changes must be uploaded to the cloud and distributed to other devices during their next synchronization.

Device-specific missing applications must not modify the global desktop.

## 7. Local Storage

The Android application must maintain a local configuration cache.

Requirements:

- Load the last synchronized configuration on startup.
- Keep the launcher usable without internet access.
- Save setting changes locally immediately.
- Apply configuration changes without waiting for cloud synchronization.
- Keep local device information separately from shared cloud configuration.

The local cache must not require a network connection to operate.

## 8. Cloud Synchronization

### 8.1 Automatic Synchronization

The application must synchronize with the cloud approximately once per day.

Android WorkManager should be used for scheduled background synchronization.

Synchronization depends on Android background execution and network availability.

### 8.2 Manual Synchronization

Provide a manual Sync button.

Users can request synchronization whenever they want.

### 8.3 Configuration Updates

When a user changes a setting:

1. Save the change locally immediately.
2. Apply the change locally.
3. Attempt to upload the change to the cloud.
4. If the upload succeeds, the cloud configuration is updated.
5. If the upload fails, stop the operation.

Failed uploads do not require a retry queue.

Users are responsible for making the change again if it was not successfully uploaded.

### 8.4 Download Synchronization

When downloading configuration:

1. Request the latest cloud configuration.
2. Retrieve the global configuration.
3. Retrieve the applicable device-specific configuration.
4. Resolve the effective configuration.
5. Update the local cache.
6. Apply the configuration.

### 8.5 Conflict Resolution

Use Last Write Wins (LWW).

Requirements:

- The latest update wins.
- Older configurations are overwritten.
- No manual conflict-resolution interface.
- No complicated merge system.
- Use server-authoritative update timestamps to avoid relying solely on device clocks.

## 9. Configuration Management Interface

Configuration management will initially be available inside the Android application only.

A separate management website is not required for the initial release.

Users should be able to:

- Change launcher settings.
- Manage desktop applications.
- Manage folders.
- Set the device configuration name.
- Trigger manual synchronization.
- View synchronization status.

## 10. Cloud Backend Requirements

Cloudflare Workers must provide the configuration API.

Cloudflare D1 must store:

- Global configuration.
- Device-specific configuration.
- Device registration information.
- Device identity and configuration names.
- Configuration update timestamps.

The API must support:

- Registering a device.
- Updating device information.
- Downloading configuration.
- Updating global configuration.
- Updating device-specific configuration.
- Manual synchronization.
- Daily synchronization.

All cloud endpoints must be protected by owner-controlled authentication.

Each deployment must have isolated configuration data.

## 11. Security and Privacy

Requirements:

- HTTPS for API communication.
- Secure authentication.
- No public access to private configuration.
- Secure local credential storage.
- No secrets committed to the public repository.
- Users must be able to revoke device access.

## 12. Initial Development Phases

### Phase 1 — Android Launcher

- Android project setup.
- Default launcher integration.
- Empty desktop.
- Installed application list.
- Add and remove applications.
- Folder creation and management.

### Phase 2 — Local Configuration

- Local database.
- Desktop layout persistence.
- Launcher preferences.
- Local configuration loading.

### Phase 3 — Cloud Backend

- Cloudflare Workers.
- Cloudflare D1.
- Configuration API.
- Device registration.
- Global and device-specific settings.

### Phase 4 — Synchronization

- Initial configuration download.
- Local cache synchronization.
- Daily background synchronization.
- Manual synchronization.
- Last Write Wins conflict handling.

### Phase 5 — Public Release

- GitHub repository.
- Deployment instructions.
- Database initialization.
- Environment configuration.
- Android APK release.
- Documentation.

## 13. Development Philosophy

Keep the implementation simple.

Do not introduce additional configuration hierarchies, unnecessary services, complicated synchronization mechanisms, or features outside the agreed requirements.

Prioritize:

1. Reliability.
2. Simplicity.
3. Lightweight operation.
4. Offline availability.
5. Easy deployment.
6. Maintainability.

**The initial release should focus on delivering a working Android desktop with shared cloud configuration across multiple devices.**