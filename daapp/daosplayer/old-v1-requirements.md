# daos video player

## Project description

A video play, will have multiple source, but now, it's from youtube only;
All configuration, state, and history
are stored in a cloud database (Rack); see
`https://raw.githubusercontent.com/MessageMiracle/messagedeveloping/main/shared/rack.md`
(or local `reference/rack.md`, if it exists);

## Document rules

This document is written by a human. The LLM may read it but must never modify
it. `agents/llm.md` is for the LLM; all feature notes belong there.

## data
  we will read/write data via our rack api.
  for this project the remote rack service url is: https://rack.sske.workers.dev

## Platforms

1. Linux x64 (desktop)
2. Android APK, `arm64-v8a` only
  language: kotlin
  package name: com.daos.videoplayer
  App Name: daos video player

## Libraries

### Linux app (Rust, current)

| Crate | Version | Purpose |
|---|---|---|
| `anyhow` | 1 | Error context and propagation |
| `serde_json` | 1 | Rack JSON, yt-dlp JSON, `ytInitialData` parsing |
| `ureq` | 2 (`tls`) | HTTPS client for Rack, YouTube pages, thumbnails |
| `libmpv2` | 7.0.1 | libmpv bindings; playback + OpenGL render API |
| `winit` | 0.30.13 | Wayland window, event loop, input |
| `glutin` | 0.32.3 | EGL/OpenGL context creation |
| `glutin-winit` | 0.5.0 | winit/glutin glue |
| `glow` | 0.17.0 | OpenGL function loader |
| `egui` | 0.34.3 | Immediate-mode GUI |
| `egui_glow` | 0.34.3 | egui OpenGL backend |
| `image` | 0.25 (`jpeg`) | Thumbnail decoding |

External programs: `yt-dlp` (search, stream extraction, download), `libmpv` (playback),
`ffmpeg` (via yt-dlp, audio/video muxing), `wpctl` (audio devices), `fc-match` (fonts).

### Android app (Kotlin, current)

| Library | Purpose |
|---|---|
| Jetpack Compose (BOM) + Material 3 | UI |
| `activity-compose` | Activity/Compose integration |
| `lifecycle-viewmodel-compose`, `lifecycle-runtime-compose` | ViewModels and lifecycle |
| `navigation-compose` | Screen navigation |
| Media3 ExoPlayer (`media3-exoplayer`, `media3-ui`, `media3-session`) | Playback, background audio, media session |
| OkHttp | HTTP for Rack and YouTube pages; also backs NewPipeExtractor |
| kotlinx.serialization JSON | JSON parsing |
| kotlinx.coroutines | Background work and threading |
| Coil | Thumbnail loading and caching |
| NewPipeExtractor (`com.github.teamnewpipe:NewPipeExtractor`, GPLv3) | YouTube search, stream extraction, related videos |
| DataStore or SharedPreferences | Store the Rack URL and token in app-private storage |
| JUnit, Robolectric, Compose UI Test, MockWebServer | Tests |

### Removed / replaced

| Linux | Android |
|---|---|
| `winit` + `glutin` + `glow` | Android Activity + Compose (no EGL/OpenGL code) |
| `egui` + `egui_glow` | Jetpack Compose |
| `libmpv2` / libmpv | Media3 ExoPlayer |
| `image` | Coil |
| `yt-dlp` binary | NewPipeExtractor |
| `ffmpeg` | Not used on Android (streaming only) |
| `wpctl` | Android `AudioManager` / Media3 |
| `fc-match` | Android system fonts / Compose typography |
| `std::thread` + `mpsc` | Kotlin coroutines + Flow |
| Cargo | Gradle + Android Gradle Plugin (no NDK needed) |

### Build notes

- `arm64-v8a` is the release ABI.
- NewPipeExtractor is GPLv3; the app is GPLv3 if distributed. Private use has no obligation.
- Pin a NewPipeExtractor tag (e.g. `v0.27.1`); it is distributed via JitPack.
- `minSdk` below 33 needs `desugar_jdk_libs_nio`.
- If minifying, keep the Rhino/JavaScript classes required by NewPipeExtractor.
- No NDK, no FFmpeg, no libmpv on Android.

## Configuration

- On first launch, pre-fill the Rack URL (`https://rack.sske.workers.dev/api`) and ask
  for a write token. The URL remains editable.
- Use HTTPS only. Accept a URL with or without `/api`; append `/api` when missing.
- Validate write access before saving (for example, `create_table` on `lyp_log`).
  A read-only token must fail setup. If validation fails, show the error and keep
  the setup screen open.
- Save them in app-private storage. The token must not be readable by other apps.
- Provide a settings screen to change or clear the credentials.
- Android writes `quality`, `audio_only`, `resume_on_launch`, and `autoplay_next` from
  Settings, and `resume_state` from the playback service, in `lyp_config`; it never
  writes `ao`, `audio_device`, `font`, or `mode`.
- PC and phone share the same Rack tables and merge rules; changes appear on the
  next full sync.
- Rack is required at startup. The app does not work offline. If Rack is
  unreachable, show an error and retry or exit.
- Configuration, state, and history live in Rack. 
- Local storage holds only the credentials, the device-local sleep timer, the
  content-region override, and temporary caches.

## Features

Feature parity with the current Rust version, except downloads. Android is
streaming-only. The as-built feature list is in `agents/llm.md` (playback,
search, history, recommendations, hidden videos, quality and audio settings).

- Resume on launch: a shared Settings switch, `resume_on_launch` in `lyp_config`.
  While a video is current, save its id, position, and duration to `resume_state` in
  `lyp_config` every 30 seconds and on pause/seek. When the switch is on and a valid
  state exists, the next launch opens that video, seeks to the saved position, and
  plays. Clear the state when the video ends, when the player is left while paused, or
  when the app is closed while paused; leaving while it still plays keeps it for the
  mini-player. Hidden, done, unavailable, or near-end states stay on Home.

- Autoplay next: a shared Settings switch, `autoplay_next` in `lyp_config`
  (`yes`/`no`, default `no`).
- When on and the current video reaches its natural end, including in the background,
  resolve and play the next video in the current list (feed, search, history, or
  related videos). If the video was opened without a source list, use the first
  related video.
- When off, stop at the end. Manual stop, playback errors, and the sleep timer do not
  start the next video.
- If there is no next video, or it cannot be resolved, stop on the finished video.
  Do not loop or retry endlessly.
- Skip hidden videos when choosing the next item.
- The next video uses the current quality and audio-only settings. The resume state
  follows the next video.

  

Android-only features:

- Background playback: when the app goes to the background or the screen turns
  off, audio continues and video pauses. Playback can be controlled from the
  notification, lock screen, headset, and Bluetooth controls. No
  Picture-in-Picture in v1.
- Sleep timer (“On Time”): set a playback duration, for example 30 minutes. The player shows the remaining time and stops playback when the countdown reaches zero. The timer can be cancelled or extended, continues while the app is in the background or the screen is off, and is stored locally on the device rather than written to Rack.


## Android permissions

- `INTERNET` — Rack and YouTube access.
- `POST_NOTIFICATIONS` — playback notification on Android 13+.
- `FOREGROUND_SERVICE` — keep playback alive in the background.
- `FOREGROUND_SERVICE_MEDIA_PLAYBACK` — required foreground service type on Android 14+.
- `WAKE_LOCK` — keep the CPU awake during playback.

## Android SDK levels

- `minSdk`: 26 (Android 8.0)
- `targetSdk`: 36 (Android 16)
- `compileSdk`: 36

## UI
- Upload-date labels: show `Xm ago` for uploads less than one hour old,
  `Xh ago` for uploads less than 24 hours old, and `YYYY-MM-DD` from
  24 hours onward. Values that contain only a date remain `YYYY-MM-DD`.
  This applies to the feed, search results, and related-video lists.
