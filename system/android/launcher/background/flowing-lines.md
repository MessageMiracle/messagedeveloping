# daos Launcher — Flowing Lines Background Style

## 1. Purpose and Relationship

This document defines the visual and animation requirements for the Flowing Lines background style.

Flowing Lines is one of the selectable background styles declared in `background.md`. The shared background rules in `background.md` apply in addition to this document.

If this document and `background.md` conflict, `background.md` takes precedence.

## 2. Style Identity

- Style ID: `flowing_lines`
- Display name: Flowing Lines
- Default style: yes

The style ID is used by the launcher to store the selected background. The display name is shown in the "Switch background" interface.

## 3. Base Background

- Use `#0B0F17` as the base color.
- The base must cover the entire screen, including areas behind the status bar and navigation bar.
- Keep the base color visually stable while the lines move above it.
- Do not display, reveal, or depend on the Android system wallpaper.

## 4. Flowing Lines

The style must contain multiple colorful flowing lines.

Initial visual targets:

- Approximately 6 primary lines.
- Use a balanced palette that includes blue, cyan, purple, and pink. Indigo and teal are acceptable additions.
- Vary curves, vertical positions, thicknesses, and movement patterns.
- Initial stroke thickness should generally be between 2 dp and 5 dp.
- Initial opacity should generally be between 0.25 and 0.55.
- Gradients, transparency, and subtle glow effects are allowed.
- Solid colors with a subtle glow are also acceptable.
- Curves must be smooth and organic, not sharp or geometric.
- Lines should form a visually balanced composition across the screen.
- Avoid parallel, evenly spaced, or mechanically repeated lines.
- Avoid excessive brightness, overcrowding, and aggressive neon effects.

The exact number, thickness, opacity, and colors may be tuned during development, provided the overall design remains calm, fluid, and readable.

## 5. Animation

### 5.1 Movement

- Lines must move continuously.
- Each line must have its own movement pattern.
- Lines should move at different speeds and in different directions where appropriate.
- Curves and shapes may change gradually over time.
- Colors may transition gradually between compatible colors.
- Movement must feel organic and natural, not mechanically synchronized.
- Animation must not show obvious repetitive patterns or abrupt resets.

### 5.2 Speed

- Movement must be slow, smooth, and relaxing.
- An approximate 20–40 second traversal is a starting point for tuning, not a strict timing requirement.
- Different lines may use different movement speeds.
- Avoid sudden acceleration, deceleration, or direction changes.

### 5.3 Quality

- Animation must remain smooth and fluid.
- Avoid flicker, stutter, and visible jumps.
- Transitions between visual states must be seamless.
- Returning to the desktop must not visibly restart the animation.
- Activity recreation and configuration changes must not cause visible animation resets.
- Animation must not interfere with tapping, long-pressing, dragging, or dropping.

## 6. Desktop Integration

- The style must sit behind all desktop content.
- It must cover the entire desktop, including system bar areas.
- It must not receive or intercept touch events.
- It must remain independent of app icon positions, folders, and desktop layout.
- Folder panels, the app picker, menus, and dialogs keep their own solid backgrounds.
- Opening a folder or menu must not unnecessarily restart or interrupt the animation.
- App icons must remain clearly visible.
- App labels must remain readable. Use white labels with subtle text shadows.
- Tune line brightness, opacity, and position where necessary to preserve label readability.
- Do not introduce permanent opaque panels or scrims behind labels.
- Do not create artificial empty areas in the background specifically for icons or labels.
- Use light system-bar icons and maintain appropriate contrast.
- Avoid visible gaps, different background colors, or borders between the desktop and system bar areas.

## 7. Animation Lifecycle

The shared lifecycle rules in `background.md` apply. For this style:

- Animate continuously on the normal desktop.
- Continue animating behind folder panels, long-press menus, dialogs, and drag interactions.
- Pause for the full-screen application picker.
- Pause when another application is in the foreground.
- Pause when the screen is turned off.
- Resume smoothly when the desktop becomes visible again.
- Do not restart from the initial state when resuming.
- Do not continue unnecessary rendering while the screen is off.

## 8. Performance

The shared performance rules in `background.md` apply. For this style:

- Keep CPU, GPU, and battery use low.
- Avoid unnecessary memory allocations during animation.
- Precompute line parameters, strokes, and reusable drawing objects.
- Reuse paths and drawing resources instead of rebuilding them every frame.
- Adapt rendering to the display refresh rate where appropriate.
- Do not block the main thread.
- Keep desktop interactions smooth while the animation runs.
- Do not render when the background is not visible.
- Work completely offline.

## 9. Out of Scope

The following are outside this style's initial scope:

- User-defined background colors.
- User-defined line colors.
- User-adjustable animation speed.
- Background image importing.
- External wallpaper services.
- Cloud-based background downloads.
- Integration with Android live wallpaper services.

## 10. Acceptance Criteria

The style is complete when:

1. The base background uses `#0B0F17`.
2. Approximately 6 colorful flowing lines are visible.
3. The palette includes blue, cyan, purple, and pink.
4. Strokes are generally 2–5 dp and opacity is generally 0.25–0.55.
5. Lines have smooth, organic curves.
6. Lines move continuously at slow, varied speeds and directions.
7. The animation has no obvious repetitive pattern, abrupt reset, flicker, stutter, or visible jump.
8. The background covers the entire screen, including system bar areas.
9. App icons and labels remain clearly visible and readable.
10. The background does not receive or intercept touch events.
11. Animation continues behind folders, menus, dialogs, and drags.
12. Animation pauses for the app picker, another app, and screen off.
13. Returning to the desktop and activity recreation do not visibly restart the animation.
14. The style operates smoothly without excessive resource consumption.
15. The style works offline.

## 11. Implementation Guidance (Non-Normative)

The implementation technology is a developer decision. The current implementation uses a Compose `Canvas` with a time-based phase derived from frame time, a reused `Path`, precomputed strokes, and a wider translucent stroke for a subtle glow. It avoids per-frame shader and path allocations.

These choices are not required by this specification, but they satisfy its performance and lifecycle requirements.