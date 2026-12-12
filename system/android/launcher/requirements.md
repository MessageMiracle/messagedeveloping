# Android Launcher — Requirements

## 1. Overview

A simple, lightweight Android launcher with a customizable desktop.

The project is public and anyone can build and install their own version.

Initial development focuses entirely on local Android functionality. Cloud synchronization will be introduced in a later phase.

## 2. Desktop

- One home screen.
- Empty desktop on first launch.
- Display application icons.
- Add applications from the installed application list.
- Remove applications.
- No artificial limit on desktop icons.

## 3. Folders

- Create folders.
- Name and rename folders.
- Add and remove applications.
- Open and delete folders.
- Deleting folders must not uninstall applications.

## 4. Local Storage

- Save desktop layout locally.
- Save folder information locally.
- Save launcher settings locally.
- Restore configuration after restarting the device.
- Keep the launcher functional offline.

## 5. Application

- App name: daos launcher.
- Application ID: com.daos.launcher.
- Android ARM64 (`arm64-v8a` only).
- Minimum Android version: 8.0 (API 26).
- Kotlin.
- Jetpack Compose.
- Room database.
- Support setting the application as the default Android launcher.

## 6. Future Development

Cloud functionality will be added later:

- Cloudflare Workers.
- Cloudflare D1.
- Global configuration.
- Device-specific configuration.
- Daily and manual synchronization.

## 7. Development Principles

Keep the launcher simple, lightweight, reliable, and easy to maintain.

Do not implement features outside the agreed scope.