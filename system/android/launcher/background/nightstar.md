# daos Launcher — Living Night Sky Background Style

## 1. Purpose and Relationship

This document defines the visual and animation requirements for the Living Night Sky background style.

Living Night Sky is one of the selectable background styles declared in `background.md`. The shared background rules in `background.md` apply in addition to this document.

If this document and `background.md` conflict, `background.md` takes precedence.

## 2. Style Identity

- Style ID: `nightstar`
- Display name: Living Night Sky
- Default style: no

The style ID is used by the launcher to store the selected background. The display name is shown in the "Switch background" interface.

## 3. Base Background

- Use `#0B0F17` as the base color.
- The base must cover the entire screen, including areas behind the status bar and navigation bar.
- Keep the base color visually stable.
- Do not display, reveal, or depend on the Android system wallpaper.
- Do not brighten the whole background just to make the stars visible. Preserve the feeling of a mostly dark sky.

## 4. Living Night Sky

### 4.1 Visual Direction

The desktop should feel like looking into a deep, quiet night sky.

The visual hierarchy must always be:

1. Deep darkness covering most of the screen.
2. A subtle Milky Way as the main visual feature.
3. A few scattered stars.
4. Very occasional, barely noticeable star twinkling.
5. Rare shooting stars as brief surprises.

The sky must feel calm, spacious, deep, and beautiful. It must never look flashy, busy, or overly animated.

### 4.2 Stars

Initial visual targets:

- 60–100 tiny stars.
- Star radius approximately 0.5–1.5 dp.
- Star opacity approximately 0.15–0.7, with most stars dim.
- Scatter stars naturally across the screen.
- Avoid crowded or decorative patterns.
- Use a deterministic layout so the sky looks stable across launches.
- Do not place dense bright clusters directly behind app labels.

### 4.3 Milky Way

Initial visual targets:

- A soft diagonal band through the middle of the screen.
- Band width approximately 35–45% of the screen height.
- Angle approximately 20–35 degrees from horizontal.
- Composed of a very soft gradient plus approximately 150–250 tiny stars clustered along the band.
- Colors: faint white, blue, and subtle violet.
- Opacity approximately 0.03–0.12.
- The Milky Way should be the most noticeable feature, but still subtle.
- It must stand out gently against the darkness, not overpower it.

#### Rotation

- The Milky Way must rotate continuously and extremely slowly.
- Target speed: one complete 360-degree rotation every 60 minutes.
- Rotate around the center of the Milky Way composition.
- Rotation must be smooth and continuous while the desktop is visible.
- The movement should be difficult to notice at a glance.
- Do not introduce sudden jumps, speed changes, or direction changes.
- Prevent unwanted empty edges or gaps from appearing during rotation.
- If rotation introduces significant performance or battery costs, prioritize performance.

### 4.4 Twinkling

- Only a subset of stars should twinkle. Initial target: 10–20% of stars.
- Twinkling must be slow, random, and independent.
- Twinkle period approximately 6–14 seconds.
- Brightness variation approximately ±0.12–0.15 opacity.
- The effect should be extremely gentle, sometimes almost impossible to notice.
- Most stars should remain steady.

### 4.5 Shooting Stars

- Shooting stars are rare surprises.
- At most one shooting star every 20–45 seconds.
- Duration approximately 0.6–1.2 seconds.
- Use a thin white streak with a short fading tail.
- Direction may vary.
- Do not use bright flashes, loud visual effects, or frequent shooting stars.
- Shooting stars must not distract from icons or labels.

The exact star count, Milky Way width, twinkling percentage, and shooting-star frequency may be tuned during development, provided the overall design remains calm, dark, spacious, and readable.

## 5. Animation

### 5.1 Movement

- The sky must animate continuously but extremely subtly.
- Twinkling stars must change brightness independently.
- The Milky Way and the overall sky must remain visually stable.
- Shooting stars may appear occasionally.
- Animation must not show obvious loops or abrupt changes.

### 5.2 Speed

- Twinkling must be slow and gentle.
- Shooting stars must be brief.
- Avoid sudden brightness changes, flashes, or rapid movement.
- The overall effect must remain calm and quiet.

### 5.3 Quality

- Animation must remain smooth and fluid.
- Avoid flicker, stutter, and visible jumps.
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
- Keep the Milky Way and the brightest stars from forming dense bright areas directly behind label clusters where possible.
- Tune star brightness, Milky Way opacity, and positioning where necessary to preserve label readability.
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
- Precompute the star field, Milky Way, and reusable drawing resources.
- Update only the twinkling stars each frame.
- Keep the Milky Way and steady stars static.
- Allocate no new objects during normal animation.
- Adapt rendering to the display refresh rate where appropriate.
- Do not block the main thread.
- Keep desktop interactions smooth while the animation runs.
- Do not render when the background is not visible.
- Work completely offline.

## 9. Out of Scope

The following are outside this style's initial scope:

- User-defined star colors.
- User-defined star counts.
- User-adjustable twinkling speed.
- User-adjustable shooting-star frequency.
- Background image importing.
- External wallpaper services.
- Cloud-based background downloads.
- Integration with Android live wallpaper services.

## 10. Acceptance Criteria

The style is complete when:

1. The base background uses `#0B0F17`.
2. The screen remains mostly dark; the whole background is not brightened to show the stars.
3. A small number of tiny stars are scattered naturally across the screen.
4. A subtle Milky Way band is visible through the middle of the screen with faint white, blue, and violet tones.
5. Only some stars twinkle, slowly and gently.
6. Shooting stars are rare and brief.
7. The visual hierarchy is preserved: darkness, Milky Way, stars, twinkling, shooting stars.
8. App icons and labels remain clearly visible and readable.
9. The background does not receive or intercept touch events.
10. The background covers the entire screen, including system bar areas.
11. Animation continues behind folders, menus, dialogs, and drags.
12. Animation pauses for the app picker, another app, and screen off.
13. Returning to the desktop and activity recreation do not visibly restart the animation.
14. The style operates smoothly without excessive resource consumption.
15. The style works offline.

## 11. Implementation Guidance (Non-Normative)

The implementation technology is a developer decision. A suitable approach is a Compose `Canvas` with:

- A deterministic seed for star and Milky Way placement.
- Precomputed star positions, radii, and base opacities.
- A precomputed Milky Way gradient and star cluster.
- A time-based phase for twinkling.
- At most one active shooting star.
- No per-frame allocations.

These choices are not required by this specification, but they satisfy its performance and lifecycle requirements.