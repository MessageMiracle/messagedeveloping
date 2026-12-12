# Android Launcher — Requirements

## 1. Overview

A simple, lightweight Android launcher with a customizable desktop.

The project is public and anyone can build and install their own version.

Initial development focuses entirely on local Android functionality. Cloud synchronization will be introduced in a later phase.

## 2. Desktop

- One home screen.
- Empty desktop on first launch.
- Transparent home screen that shows the system wallpaper. Folder, picker, and menu screens use solid backgrounds.
- Display application icons with labels that stay readable over the wallpaper.
- Add applications from the installed application list.
- Remove applications from the desktop without uninstalling them.
- No artificial limit on desktop icons.
- Icons are placed on a 4-column grid with unlimited rows. Empty cells are allowed.
- Each app appears only once, either on the desktop or inside one folder.
- Normal swipes scroll the desktop.
- Long-press then move to drag an icon. Releasing without moving opens the long-press menu.
- Drag an app to an empty cell to move it.
- Drag an app onto another app to create a folder containing both apps. The new folder takes the target app's cell.
- Drag an app onto a folder to move the app into that folder.
- Drag a folder only to an empty cell. Dropping a folder on another icon or folder is invalid and returns it to its previous cell.
- Valid drop targets are highlighted during a drag.
- The desktop scrolls automatically when dragging near the top or bottom edge.
- There are no bottom action buttons.
- Long-press an empty area of the desktop to open an "Add icons" menu, then choose an app from the installed application list.
- Long-press an app icon to open a menu with "Remove from desktop".
- Long-press a folder icon to open a menu with "Rename" and "Delete folder".
- The app picker lists only applications that are not already placed, and adds one application at a time.

## 3. Folders

- Create folders by dragging one app onto another app.
- New folders are named "Folder" by default.
- Name and rename folders.
- Add applications by dragging them onto a folder or from inside the folder.
- Remove applications from a folder by moving them back to the desktop.
- Long-press an app inside a folder to move it back to the desktop.
- Open and delete folders.
- Deleting folders must not uninstall applications. Their apps return to the desktop.
- Deleting a non-empty folder asks for confirmation.
- Folders contain applications only. Folders cannot contain other folders.
- Folder contents use a simple ordered grid. Free placement is desktop-only.
- A folder is deleted immediately when its last application is removed.

## 4. Local Storage

- Save desktop layout locally, including icon and folder positions.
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