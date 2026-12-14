# daos Launcher — Background Specification

## 1. Overview

daos launcher uses its own custom animated background instead of displaying the Android system wallpaper.

The background consists of:
- A dark base background.
- Multiple colorful flowing lines.
- Continuous, smooth animation.

The background is part of the launcher desktop and provides its visual identity.

This document defines the required appearance, animation behavior, desktop integration, lifecycle, and performance expectations.

## 2. Background Appearance

### 2.1 Base Background

- Use a fixed custom base color: `#0B0F17`.
- Do not display, reveal, or depend on the Android system wallpaper.
- The base background must cover the entire screen, including areas behind the status bar and navigation bar.
- Keep the base color visually stable while the animated lines move above it.

### 2.2 Flowing Lines

The background must contain multiple colorful flowing lines.

Initial visual targets:

- Approximately 6 primary lines.
- Use different colors, including blue, cyan, purple, and pink.
- Lines should have different curves, positions, thicknesses, and movement patterns.
- Initial stroke thickness should generally be between 2 dp and 5 dp.
- Initial opacity should generally be between 0.25 and 0.55.
- Gradients, transparency, and subtle glow effects are allowed.
- Lines should have smooth, organic curves rather than sharp geometric shapes.

The lines should create a visually balanced composition across the screen.

The exact number, thickness, opacity, and colors may be visually tuned during development, provided the overall design requirements are maintained.

Avoid excessive brightness, overcrowding, and aggressive neon effects.

## 3. Animation

### 3.1 Continuous Movement

- Lines must move continuously.
- Each line should have its own movement pattern.
- Lines should move at slightly different speeds and directions where appropriate.
- Curves and shapes may gradually change over time.
- Colors may transition gradually between compatible colors.
- Movement must feel organic and natural rather than mechanically synchronized.
- Animation should not have obvious repetitive patterns or abrupt resets.

### 3.2 Animation Speed

- Movement should be slow, smooth, and relaxing.
- An approximate 20–40 second traversal is a starting point for tuning, not a strict timing requirement.
- Different lines may have different movement speeds.
- Avoid sudden acceleration, deceleration, or direction changes.

### 3.3 Animation Quality

- Animation must remain smooth and fluid.
- Avoid flickering, stuttering, and visible jumps.
- Animation should transition seamlessly between different visual states.
- Returning to the desktop must not visibly restart the animation from its initial position.
- Animation must not interfere with normal launcher interactions.

## 4. Desktop Integration

### 4.1 Background Layer

- The background must sit behind all desktop content.
- It must cover the entire desktop, including system bar areas.
- It must remain independent of application icons, folders, and desktop layout.
- It must not receive or intercept touch events.
- It must not interfere with tapping, long-pressing, dragging, or dropping desktop items.

### 4.2 System Bars

- Extend the background behind the status bar and navigation bar.
- Use light system-bar icons and appropriate contrast for the dark background.
- Avoid visible gaps, different background colors, or unwanted borders between the desktop and system bar areas.

### 4.3 Application Icons and Labels

- Application icons must remain clearly visible.
- Application labels must remain readable regardless of background animation.
- Use white application labels with subtle text shadows.
- Adjust line brightness, opacity, and positioning where necessary to preserve readability.
- Do not introduce permanent opaque panels or scrims behind application labels.
- Do not create artificial empty areas in the background specifically for application icons or labels.

### 4.4 Other Launcher Interfaces

The custom animated background applies to the desktop only.

The following interfaces retain their own solid backgrounds:
- Folder panels.
- Application picker.
- Menus and dialogs.

Opening a folder or menu must not unnecessarily restart or interrupt the background animation.

## 5. Animation Lifecycle

Animation behavior depends on whether the desktop is visible.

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

## 6. Performance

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

## 7. Implementation Independence

The background must be implemented as an independent visual component of the launcher.

- Keep background rendering separate from desktop layout and interaction logic.
- Background animation must not depend on application icon positions or folder contents.
- Desktop layout changes must not require changes to the background implementation.
- Background improvements or replacement animation styles should not require redesigning desktop interactions.
- Avoid introducing unnecessary dependencies or database changes.

The implementation technology and rendering approach are developer decisions, provided all requirements in this document are satisfied.

## 8. Initial Development Scope

The initial release includes exactly one custom animated background.

The following features are outside the initial scope:

- Multiple selectable background themes.
- User-defined background colors.
- User-defined line colors.
- User-adjustable animation speed.
- Background image importing.
- Background customization interface.
- External wallpaper services.
- Cloud-based background downloads.
- Integration with Android live wallpaper services.

These features may be considered separately in future development.

## 9. Acceptance Criteria

The background implementation is considered complete when:

1. The launcher displays its own custom background instead of the Android system wallpaper.
2. The base background uses `#0B0F17`.
3. Multiple colorful flowing lines are visible.
4. Lines move continuously with smooth, organic animation.
5. Colors and shapes transition without abrupt changes.
6. The background covers the entire screen, including system bar areas.
7. Application icons and labels remain clearly visible.
8. All desktop interactions work normally.
9. Animation continues behind folder panels and menus.
10. Animation pauses when the desktop is no longer visible or the screen is off.
11. Returning to the desktop does not cause a visible animation restart.
12. The background operates smoothly without excessive resource consumption.
13. The background works offline.

## 10. Development Principles

- Prioritize visual quality, smooth animation, and performance.
- Keep the implementation simple and maintainable.
- Keep background rendering independent from desktop functionality.
- Do not introduce features outside the agreed initial scope.
- All visual tuning must preserve the requirements defined in this document.