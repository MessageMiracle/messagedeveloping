# daos Launcher — Background Specification

## 1. Overview

daos launcher uses its own custom animated background instead of displaying the Android system wallpaper.

The launcher supports multiple selectable background styles. Each Markdown file in `background/` defines exactly one selectable style. Flowing Lines is the default style.

This document defines the shared background system: style discovery, selection, persistence, desktop integration, lifecycle, performance, scope, and acceptance criteria. It does not define how an individual style looks or animates. Those details belong in the style files in `background/`.

If a style file conflicts with this document, this document takes precedence.

## 2. Background Styles

### 2.1 Style Directory

- Every Markdown file in `background/` is one selectable background style.
- Keep `background/` exclusively for complete style specifications.
- Do not put READMEs, templates, images, drafts, or other files in `background/`.
- Each style file is the source of truth for that style's appearance and animation.
- This document is the source of truth for shared behavior.

### 2.2 Current Styles

| Style | File | Style ID | Default |
|---|---|---|---|
| Flowing Lines | `background/flowing-lines.md` | `flowing_lines` | Yes |
| Living Night Sky | `background/nightstar.md` | `nightstar` | No |

The directory is authoritative. The table is for discoverability and should be kept in sync when a style is added or removed.

### 2.3 Style File Requirements

Each style file must declare:

- Style ID: stable, lowercase, words separated by underscores.
- Display name: the name shown in the "Switch background" interface.
- Default: yes or no.

Exactly one style must be the default.

Each style file must define:

- Visual direction.
- Appearance.
- Animation.
- Any style-specific desktop integration.
- Style-specific acceptance criteria.

Each style file must not contradict the shared selection, integration, lifecycle, performance, or scope rules in this document.

Do not rename a released style ID. Stored launcher settings depend on it.

### 2.4 Adding a Style

Adding a style is a requirements change:

1. Add a complete Markdown style file to `background/`.
2. Add a matching renderer in the launcher.
3. Add the style to the launcher's code registry.
4. Ensure the style ID is unique and stable.
5. Keep exactly one default style.
6. Update the current-styles table for discoverability.

The launcher does not parse Markdown at runtime. The style files define requirements; the code registry implements them.

## 3. Background Selection

- The launcher stores the selected background style locally.
- The default style is Flowing Lines (`flowing_lines`).
- Long-press an empty area of the desktop to open the desktop menu.
- The desktop menu contains "Add icons" and "Switch background".
- "Switch background" lists the available styles by display name.
- The current style is indicated in the switch interface.
- Selecting a style applies it immediately without restarting the launcher.
- The selected style is restored after restarting the device.
- If the stored style is unavailable, fall back to the default style.
- The switch interface must not change the desktop layout, app positions, or folder contents.

## 4. Shared Appearance

- Use `#0B0F17` as the common base background color for all styles in the initial release.
- The base background must cover the entire screen, including areas behind the status bar and navigation bar.
- Do not display, reveal, or depend on the Android system wallpaper.
- Keep the base background visually stable while the style animates above it.
- The style's visual elements are defined in its style file.
- The background must remain visually calm and must not overpower application icons or labels.

## 5. Desktop Integration

### 5.1 Background Layer

- The background sits behind all desktop content.
- It covers the entire desktop, including system bar areas.
- It is independent of application icons, folders, and desktop layout.
- It must not receive or intercept touch events.
- It must not interfere with tapping, long-pressing, dragging, or dropping.

### 5.2 System Bars

- Extend the background behind the status bar and navigation bar.
- Use light system-bar icons and appropriate contrast for the dark background.
- Avoid visible gaps, different background colors, or unwanted borders between the desktop and system bar areas.

### 5.3 Application Icons and Labels

- Application icons must remain clearly visible.
- Application labels must remain readable regardless of the selected style or animation.
- Use white application labels with subtle text shadows.
- Tune the style's brightness, opacity, and positioning where necessary to preserve readability.
- Do not introduce permanent opaque panels or scrims behind application labels.
- Do not create artificial empty areas in the background specifically for application icons or labels.

### 5.4 Other Launcher Interfaces

The custom background applies to the desktop only.

The following interfaces retain their own solid backgrounds:

- Folder panels.
- Application picker.
- Menus and dialogs.

Opening a folder or menu must not unnecessarily restart or interrupt the background animation.

## 6. Animation Lifecycle

Animation behavior depends on whether the desktop is visible. The same lifecycle rules apply to every style.

| Launcher state | Background behavior |
|---|---|
| Normal desktop | Animate continuously |
| Folder opened | Continue animating |
| Long-press menu opened | Continue animating |
| Desktop interaction or dragging | Continue animating |
| Full-screen application picker | Pause |
| Another application in foreground | Pause |
| Screen turned off | Pause |
| Returning to desktop | Resume smoothly |

Additional requirements:

- Pause animation when the desktop is no longer visible.
- Resume animation when the desktop becomes visible again.
- Do not restart the animation from its initial state when resuming.
- Activity recreation and configuration changes must not cause visible animation resets or glitches.
- Release unnecessary rendering resources when the background is no longer active.
- Do not continue unnecessary rendering while the device screen is off.

## 7. Performance

The background must be lightweight and suitable for continuous use as an Android launcher.

Requirements:

- Minimize CPU and GPU usage.
- Minimize battery consumption.
- Avoid unnecessary memory allocations during animation.
- Adapt rendering to the device's display refresh rate where appropriate.
- Avoid blocking the main thread.
- Maintain smooth desktop interactions while animation is running.
- Avoid unnecessary rendering when the background is not visible.
- Work completely offline without external network requests.

Visual quality and smoothness should be balanced against resource consumption.

## 8. Implementation Independence

The background must be implemented as an independent visual component of the launcher.

- Keep background rendering separate from desktop layout and interaction logic.
- Background animation must not depend on application icon positions or folder contents.
- Desktop layout changes must not require changes to the background implementation.
- Adding or changing a background style must not require redesigning desktop interactions.
- Avoid introducing unnecessary dependencies or database changes.

The implementation technology and rendering approach are developer decisions, provided all requirements in this document and the selected style file are satisfied.

## 9. Initial Development Scope

The initial release includes two selectable custom animated backgrounds:

- Flowing Lines (default).
- Living Night Sky.

The following features are outside the initial scope:

- User-defined background colors.
- User-defined line colors.
- User-adjustable animation speed.
- Background image importing.
- External wallpaper services.
- Cloud-based background downloads.
- Integration with Android live wallpaper services.

These features may be considered separately in future development.

## 10. Acceptance Criteria

The background system is complete when:

1. The launcher displays its own custom background instead of the Android system wallpaper.
2. The selected style is visible on the desktop.
3. The base background uses `#0B0F17` and covers the entire screen, including system bar areas.
4. The selected style satisfies its style file's acceptance criteria.
5. Application icons and labels remain clearly visible and readable.
6. All desktop interactions work normally.
7. Animation continues behind folder panels, menus, dialogs, and drags.
8. Animation pauses when the desktop is no longer visible or the screen is off.
9. Returning to the desktop does not cause a visible animation restart.
10. Activity recreation and configuration changes do not cause visible animation resets.
11. "Switch background" changes the style without restarting the launcher.
12. The selected style is restored after restarting the device.
13. An unavailable stored style falls back to the default style.
14. The background operates smoothly without excessive resource consumption.
15. The background works offline.

## 11. Development Principles

- Prioritize visual quality, smooth animation, and performance.
- Keep the implementation simple and maintainable.
- Keep background rendering independent from desktop functionality.
- Keep shared behavior in this document and style-specific details in `background/`.
- Do not introduce features outside the agreed initial scope.
- All visual tuning must preserve the requirements defined in this document and the selected style file.