# Dynamic Live Wallpaper – MVP

## Objective
Create a native Android live wallpaper using Kotlin.

## Visual Design
- Solid black background.
- Multiple lines with different colors.
- Lines move continuously and smoothly.
- Simple, visually appealing animation.
- Line colors are predefined and randomly varied.

## Behavior
- Animation runs while the live wallpaper is active.
- Animation pauses when the wallpaper is no longer visible.
- Animation resumes when the wallpaper becomes visible again.
- No unnecessary background processing.

## Technical Requirements
- Kotlin.
- Android WallpaperService.
- Android Canvas.
- Efficient animation loop.
- Handle wallpaper visibility and surface lifecycle correctly.

## Out of Scope
- Internet access.
- External APIs.
- User configuration.
- Settings interface.
- Database.
- User accounts.
- Static wallpaper generation.

## Acceptance Criteria
1. The application can be selected as an Android live wallpaper.
2. The wallpaper displays a black background with multiple colored lines.
3. Lines animate smoothly and continuously.
4. Animation stops when the wallpaper is not visible.
5. Animation resumes when the wallpaper becomes visible.
6. No configuration is required from the user.