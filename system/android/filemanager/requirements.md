# DAOS FileManager — Requirements

**Document:** `requirements.md`  
**Version:** 1.0  
**Status:** Initial Specification  
**Application Name:** DAOS FileManager  
**Package Name:** `com.daos.filemanager`  
**Platform:** Android  
**Primary Design Reference:** Google Files

---

# 1. Project Overview

## 1.1 Purpose

DAOS FileManager is a modern, lightweight, user-friendly Android file management application.

The application provides users with a convenient way to browse, organize, search, view, share, and manage files stored on their Android devices.

The application should offer an experience inspired by Google Files, emphasizing simplicity, clarity, usability, and performance.

## 1.2 Core Objectives

The application MUST:

- Provide a clean and intuitive user interface.
- Make file management easy for ordinary Android users.
- Support common file management operations.
- Work across different Android manufacturers.
- Respect Android security and storage restrictions.
- Provide consistent behavior across supported Android versions.
- Avoid unnecessary features that complicate the user experience.
- Maintain good performance on low-end and high-end devices.

## 1.3 Target Devices

The application MUST support standard Android devices, including:

- Google Pixel
- Samsung Galaxy
- OPPO
- realme
- vivo
- Xiaomi / Redmi
- Motorola
- Other Android-compatible manufacturers.

Manufacturer-specific features MUST NOT be required for core functionality.

---

# 2. Technology Requirements

## 2.1 Programming Language

- Kotlin MUST be the primary programming language.
- Java MAY be used only when necessary for Android interoperability or third-party libraries.

## 2.2 User Interface

- Jetpack Compose MUST be used for application UI.
- Material 3 MUST be used as the primary design system.
- XML-based layouts MUST NOT be introduced for new application screens.
- UI components SHOULD be reusable and consistently styled.

## 2.3 Architecture

The application MUST use MVVM architecture.

The project SHOULD separate responsibilities into:

- UI Layer
- ViewModel Layer
- Domain Layer
- Data Layer

Business logic MUST NOT be placed directly inside Composable functions.

UI components MUST NOT directly perform filesystem operations.

## 2.4 Asynchronous Operations

- Kotlin Coroutines MUST be used for asynchronous operations.
- Kotlin Flow SHOULD be used for observable data streams.
- Long-running file operations MUST NOT block the main thread.
- UI state MUST be managed predictably.

## 2.5 Dependency Management

- Gradle MUST be used as the build system.
- Version Catalogs (`libs.versions.toml`) SHOULD manage dependency versions.
- Dependencies SHOULD be kept to a minimum.
- New dependencies MUST have a clear purpose.

---

# 3. Android Compatibility

## 3.1 Minimum Android Version

The minimum supported Android version is:

**Android 8.0 Oreo (API 26).**

## 3.2 Target Android Version

The application MUST target the latest stable Android SDK supported by the development environment and applicable distribution requirements.

## 3.3 Compatibility Rules

- The application MUST handle Android version differences appropriately.
- Runtime permissions MUST be requested when necessary.
- Storage operations MUST respect Android scoped storage.
- Manufacturer-specific storage restrictions MUST be handled gracefully.
- Unsupported operations MUST display understandable explanations.
- The application MUST NOT crash when a requested file or directory is inaccessible.

## 3.4 Device Adaptation

The application SHOULD support:

- Different screen sizes.
- Different screen densities.
- Portrait and landscape orientations.
- System light and dark themes.
- Different Android navigation modes.

---

# 4. Design Requirements

## 4.1 Design Philosophy

The primary design reference is Google Files.

The application SHOULD feel:

- Clean
- Simple
- Modern
- Friendly
- Lightweight
- Consistent
- Easy to understand

The application MUST prioritize usability over decorative visual effects.

## 4.2 Design System

The application MUST use Material 3 components and design principles.

The design SHOULD include:

- Rounded surfaces and cards.
- Clear visual hierarchy.
- Consistent spacing.
- Recognizable file-type icons.
- Appropriate typography.
- Subtle animations.
- Accessible touch targets.

## 4.3 Color Theme

The application MUST support:

- Light theme.
- Dark theme.
- System default theme.

The color palette SHOULD use a clean neutral background with tasteful blue accents and colorful file-category icons.

## 4.4 Navigation

The application MUST provide bottom navigation with three primary destinations:

1. Home
2. Browse
3. Share

Each destination MUST have a clearly recognizable icon and label.

Navigation MUST preserve reasonable screen state when switching between destinations.

---

# 5. Application Features

## 5.1 Home Screen

The Home screen MUST provide a convenient overview of files and storage.

It SHOULD contain:

- Recent files.
- Images category.
- Videos category.
- Audio category.
- Documents category.
- Downloads shortcut.
- Internal storage shortcut.
- Storage usage information.

The interface MUST remain organized and easy to navigate.

Empty states MUST be provided when categories contain no files.

## 5.2 Browse Screen

The Browse screen MUST allow users to explore accessible storage locations.

It MUST support:

- Internal storage browsing.
- Folder navigation.
- File navigation.
- Folder hierarchy.
- File and folder information.
- List view.
- Grid view.

Users MUST be able to navigate back to parent directories.

The application MUST clearly identify the current directory.

## 5.3 File Categories

The application MUST organize supported media and documents into categories.

Required categories:

- Images
- Videos
- Audio
- Documents
- Downloads

Files SHOULD be identified using MIME types and other appropriate file metadata.

Unknown file types MUST remain accessible through general file browsing.

## 5.4 File Operations

The application MUST support the following operations where Android permissions and storage access allow them:

### Basic Operations

- Open files.
- Create folders.
- Rename files.
- Rename folders.
- Delete files.
- Delete folders.
- Copy files.
- Move files.
- Select multiple files.
- Select multiple folders.
- View file details.

### Operation Behavior

- Destructive operations MUST require appropriate user confirmation.
- Failed operations MUST display understandable error messages.
- File operations SHOULD provide progress information when appropriate.
- Copying or moving files MUST NOT silently overwrite existing files.
- Conflict resolution MUST be presented to the user.
- Interrupted operations SHOULD fail safely without corrupting unrelated files.

## 5.5 File Search

The application MUST provide file search.

Search SHOULD support:

- File names.
- Folder names.
- Partial matches.
- Case-insensitive matching.

Search results MUST allow users to open the corresponding file or folder.

Search SHOULD avoid unnecessary repeated filesystem scans.

## 5.6 File Preview and Opening

The application MUST allow users to open files using compatible Android applications.

The application SHOULD provide previews for common formats where practical:

- Images.
- Videos.
- Audio.
- Text files.
- PDF documents.

If an appropriate preview or viewer is unavailable, the application SHOULD use Android's standard application-opening mechanism.

Unsupported files MUST NOT cause the application to crash.

## 5.7 Storage Information

The application MUST provide basic storage information.

It SHOULD display:

- Total storage capacity.
- Used storage.
- Available storage.
- Storage usage visualization.

Storage values MUST be obtained from appropriate Android storage APIs.

The application MUST NOT claim that its accessible storage represents all system storage when Android restrictions prevent complete access.

## 5.8 Sharing

The Share screen MUST provide a simple way to share files.

The application MUST support Android's standard sharing mechanism.

Users SHOULD be able to:

- Select files.
- Share individual files.
- Share multiple files when supported.
- Choose an available target application.

The application MUST use secure content URIs and appropriate temporary URI permissions when sharing files.

The application MUST NOT implement its own network-based file-sharing infrastructure in the initial version.

---

# 6. Storage and Permission Requirements

## 6.1 General Principle

Android storage security MUST be respected.

The application MUST use official Android storage APIs.

Preferred APIs:

- Storage Access Framework (SAF).
- MediaStore.
- Android filesystem APIs where access is legitimately available.

## 6.2 Storage Access

The application SHOULD support:

- Accessible internal storage.
- User-authorized folders.
- User-authorized external storage.
- SD cards where supported by the device.

The application MUST NOT assume that every storage location is accessible.

## 6.3 Restricted Directories

Android restricts access to certain directories, including:

- `Android/data`
- `Android/obb`

The application MUST respect these restrictions.

It MUST NOT promise unrestricted access to these directories on standard non-rooted Android devices.

## 6.4 Permissions

The application MUST request only permissions necessary for its functionality.

The application MUST:

- Explain permissions when appropriate.
- Handle permission denial gracefully.
- Avoid repeatedly requesting denied permissions without a meaningful reason.
- Provide alternative workflows where possible.

The `MANAGE_EXTERNAL_STORAGE` permission MUST NOT be used by default.

If broader file access is considered in the future, it requires a separate documented justification and compliance review.

## 6.5 Root Access

Root access MUST NOT be required.

The application MUST operate normally on standard non-rooted Android devices.

Root-specific functionality is outside the initial project scope.

---

# 7. Performance Requirements

The application MUST:

- Start without unnecessary delays.
- Navigate between folders efficiently.
- Avoid blocking the UI thread.
- Load file lists efficiently.
- Handle directories containing large numbers of files.
- Avoid unnecessary memory consumption.
- Load image thumbnails efficiently.
- Cancel obsolete background operations when appropriate.

Large file operations MUST be handled asynchronously.

The application SHOULD use pagination or incremental loading when appropriate.

---

# 8. Reliability and Error Handling

The application MUST handle:

- Missing files.
- Deleted files.
- Inaccessible folders.
- Permission denial.
- Storage becoming unavailable.
- Insufficient storage space.
- Invalid filenames.
- Unsupported file formats.
- File operation failures.
- Interrupted operations.

Errors MUST be communicated using understandable language.

The application MUST NOT crash because of an ordinary filesystem error.

File operations SHOULD preserve existing user data whenever possible.

---

# 9. Privacy and Security

## 9.1 Privacy

The application MUST prioritize user privacy.

- Files MUST remain under the user's control.
- The application MUST NOT upload user files to external servers.
- The application MUST NOT collect unnecessary personal information.
- The application MUST NOT access unrelated application data.
- The application MUST NOT include hidden file collection functionality.

## 9.2 Network Access

The initial version SHOULD NOT require internet access.

Network functionality MUST NOT be introduced without a clearly defined requirement.

## 9.3 Data Protection

- Temporary files SHOULD be cleaned up appropriately.
- File sharing MUST use secure Android mechanisms.
- Sensitive file operations MUST follow Android permission rules.
- Application-private data MUST remain private.

---

# 10. Application Settings

The application MUST provide a Settings screen.

Initial settings SHOULD include:

- Theme selection: System / Light / Dark.
- Default browsing layout: List / Grid.
- Sort order.
- Sort direction.
- About application.
- Application version information.

Settings SHOULD persist between application launches.

Settings MUST NOT unnecessarily complicate the interface.

---

# 11. Accessibility and Localization

The application SHOULD support:

- Android font scaling.
- Screen readers.
- Accessible content descriptions.
- Sufficient color contrast.
- Understandable button labels.
- Appropriate touch target sizes.

English MUST be the initial application language.

The architecture SHOULD allow additional languages in the future.

User-facing strings MUST be stored in Android string resources rather than hardcoded throughout the UI.

---

# 12. Testing Requirements

## 12.1 Automated Testing

The project SHOULD include:

- Unit tests for business logic.
- ViewModel tests.
- Repository tests.
- File operation tests.
- UI tests for important user workflows.

## 12.2 Device Testing

The application MUST be tested on different Android manufacturers.

Priority test devices:

- OPPO
- realme
- vivo

Additional testing SHOULD include:

- Samsung.
- Google Pixel.
- Android emulator.

## 12.3 Compatibility Testing

Testing MUST cover:

- Minimum supported Android version.
- Recent Android versions.
- Permission granting and denial.
- Internal storage.
- SD card access where available.
- Light and dark themes.
- File operations.
- Application restart and state restoration.

---

# removed


# 14. Development Scope

## 14.1 Initial Release

The initial release MUST focus on a stable and complete basic file manager.

Required functionality:

1. Home screen.
2. Browse screen.
3. Share screen.
4. Internal storage browsing.
5. File and folder navigation.
6. File categories.
7. File search.
8. File and folder creation.
9. Copy and move.
10. Rename and delete.
11. File details.
12. Basic file previews or external opening.
13. Storage information.
14. Light and dark themes.
15. Settings.

## 14.2 Excluded from Initial Release

The following features are NOT required:

- Root file management.
- Network storage.
- FTP / SFTP.
- Cloud storage integration.
- Advanced archive management.
- Duplicate file detection.
- Automatic junk cleaning.
- Application package management.
- System file modification.
- Device administration.
- Custom lock screen.
- Launcher functionality.

These features MAY be considered in future versions but MUST NOT delay or complicate the initial release.

---

# 15. Development Principles

All development MUST follow these principles:

1. Simplicity over unnecessary complexity.
2. Reliability over visual effects.
3. User experience over excessive functionality.
4. Official Android APIs over unsupported workarounds.
5. Reusable components over duplicated code.
6. Clear architecture over tightly coupled implementation.
7. User privacy over unnecessary data collection.
8. Cross-device compatibility over manufacturer-specific implementation.
9. Maintainable code over quick but fragile solutions.
10. Correct behavior over assumptions.

Agents MUST NOT introduce unnecessary dependencies, permissions, services, or background processes.

Agents SHOULD implement only functionality required by the project.

---

# 16. Requirement Authority

This document is the authoritative source of truth for DAOS FileManager.

All agents MUST read and follow this document before performing development work.

Agents MUST NOT modify this document.

If a development instruction conflicts with this document, the conflicting instruction MUST be rejected.

Requirements not explicitly specified in this document MAY be decided by humans during project discussions.

Such decisions MUST be recorded in `agents/llm.md` and MUST NOT contradict this document.

Changes to the root requirements MUST be made through an intentional human-controlled revision of this document.

---

# 17. Definition of Success

DAOS FileManager will be considered successful when:

- It builds successfully.
- It installs on supported Android devices.
- It provides a clean Google Files-inspired interface.
- Users can browse accessible storage.
- Users can perform common file operations.
- Users can search and organize files.
- It handles Android storage permissions correctly.
- It behaves consistently across different manufacturers.
- It operates reliably without root access.
- It protects user privacy.
- It remains lightweight and easy to use.

**Final Project Goal:**

Build a reliable, beautiful, lightweight Android file manager that ordinary users can use comfortably across different Android devices.