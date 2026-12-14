# Android Launcher — Requirements

## 1. Overview

A simple, lightweight Android launcher with a customizable desktop.

The project is public and anyone can build and install their own version.

Initial development focuses entirely on local Android functionality. Cloud synchronization will be introduced in a later phase.

## 2. Desktop

- One home screen.
- Empty desktop on first launch.
- Display the custom launcher background. Follow the specifications in [background.md](background.md).
- Folder, picker, and menu screens use solid backgrounds.
- Display application icons with readable labels.
- Add applications from the installed application list.
- Remove applications from the desktop without uninstalling them.
- The desktop has a fixed capacity based on the screen size.
- Icons are placed on a 4-column grid with only the rows that fit on the screen. Empty cells are allowed.
- Each app appears only once, either on the desktop or inside one folder.
- The desktop does not scroll. All icons must fit on one screen.
- Long-press then move to drag an icon. Releasing without moving opens the long-press menu.
- Drag an app to an empty cell to move it.
- Drag an app onto another app to create a folder containing both apps. The new folder takes the target app's cell.
- Drag an app onto a folder to move the app into that folder.
- Drag a folder only to an empty cell. Dropping a folder on another icon or folder is invalid and returns it to its previous cell.
- Valid drop targets are highlighted during a drag.
- Drag targets are limited to the visible cells.
- There are no bottom action buttons.
- Long-press an empty area of the desktop to open an "Add icons" menu, then choose an app from the installed application list.
- Long-press an app icon to open a menu with "Remove from desktop".
- Long-press a folder icon to open a menu with "Rename" and "Delete folder".
- The app picker lists only applications that are not already placed, and adds one application at a time.
- When the desktop is full, adding another icon or moving an app out of a folder is declined with a message.

## 3. Folders

- Create folders by dragging one app onto another app.
- New folders are named "Folder" by default.
- Folder icons show a small preview of the apps inside.
- Open a folder in a compact panel over the desktop, not a full-screen page.
- The folder panel grid may scroll when the folder has many apps.
- The folder panel has no Add, Rename, or Delete buttons.
- Name and rename folders. Tap the folder title inside the folder panel to rename it, or use the desktop long-press menu.
- Add applications by dragging them onto a folder.
- Remove applications from a folder by moving them back to the desktop.
- Long-press an app inside a folder to move it back to the desktop.
- Long-press then drag an app onto another app inside the folder to reorder it.
- Long-press then drag an app outside the folder panel to move it back to the desktop.
- Open and delete folders. Delete a folder from its desktop long-press menu.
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
