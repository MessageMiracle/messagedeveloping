# daos music player — requirements

## 0. Meta rules
- This file is the human-owned source of truth. The human approves all changes; AI may
  draft edits when asked.
- The AI must also write all requirements into `agents/llm.md` in this repository.
  `requirements.md` + `agents/llm.md` can then be handed to another LLM to implement.
- When this file changes, `agents/llm.md` must be updated to match.
- Never commit secrets (tokens, keystores, passwords).

## 1. Name rules
- Language: Kotlin
- Package name: `com.daos.musicplayer`
- App name: `daos music player`

## 2. Goal
An Android music player that behaves like the Linux TUI `cloudmusicplayer`: stream random
tracks from a cloud list/download API as an endless shuffle radio.

## 3. Core behavior
- On start, fetch the track list once.
- Pick a random track, never the immediately previous one. Repeat only when the list has a
  single track.
- Download the chosen track, then play it.
- When it ends (or the user taps Next), pick and play another. Repeat forever.
- One track at a time: no pre-downloaded queue and no offline library in v1.

## 4. Cloud API
- Base URL is hard-coded in the app. Reference: `https://b2s.muss.workers.dev`.
- List request: `POST {baseUrl}{listPath}` (default `/raw`) with headers:
  - `X-DA-Service: bb1`
  - `X-DA-Action: list`
  - `X-DA-Prefix: musics`
  - `Authorization: Bearer <token>` when a token is set
  - empty body
- Download request: `GET {baseUrl}/{prefix}/{name}` with the same auth header.
- Parse the list tolerantly:
  - JSON array of strings or objects, wrapper objects, a single JSON string, or plain-text
    lines.
  - Accept name keys `name`, `path`, `file`, `filename`, `title`, `key`, `url`.
  - Dedupe by name, preserving first-seen order.
  - Skip folder entries and names ending in `/`.
- Skip unsupported or undecodable audio. Retry downloads (default 3 attempts).

## 5. Playback
- Use Media3 ExoPlayer.
- Play downloaded files from the app's private cache.
- Background playback with a media notification and lockscreen/notification controls.
- Respect audio focus and pause when headphones are unplugged.
- Controls: play/pause, next, volume.

## 6. UI
- Single-activity Jetpack Compose app, Material 3.
- First run (no saved token): show a token input screen. Save the token, then show the
  player. Do not fetch the list or start playback before a token exists.
- Player screen: current track, playback state (idle/buffering/playing/paused), progress,
  buffering indicator, recently played list, play/pause, next, volume, and error messages
  with retry/dismiss.
- Settings screen: base URL, token, service, prefix, list path, and retries. Saving reloads
  the list.

## 7. Configuration
- Non-secret defaults are hard-coded in code (`AppDefaults`): base URL, service, prefix,
  list path, retries.
- The token is entered on first run and stored in DataStore.
- No token in source, `BuildConfig`, or `local.properties`.
- The token can be changed in Settings. Clearing it returns the app to the token screen.

## 8. Robustness
- Never crash on malformed responses, failed downloads, undecodable files, or network loss.
- Surface errors in the UI and keep the radio advancing.
- Retry list loading with a delay and allow a manual retry.
- Never log the token; log only whether one is present.

## 9. Build and release
- Gradle Kotlin DSL, AGP 8.x, Kotlin 2.x, compile/target SDK 35, minSdk 26.
- `assembleDebug` for development.
- `assembleRelease` for a signed release APK. Release signing reads `keystore.properties`
  when present; the keystore and passwords are gitignored and never committed.
- JVM unit tests cover the list parser, random picker, URL building, audio rules, playback
  state transitions, and duration formatting.

## 10. Acceptance criteria
1. `assembleDebug` and `assembleRelease` build successfully; `test` passes.
2. With a valid token, the app fetches the list once and then plays random tracks forever.
3. Playback continues in the background with a media notification, and the notification /
   lockscreen controls can pause/resume and skip.
4. First launch shows the token input screen; no token is stored in source.
5. The UI shows the current track, playback state, progress, recently played, and errors.
6. No crashes on bad data or network loss; errors are shown and playback continues.

## 11. Out of scope for v1
Search, playlists, favorites, seeking, gapless/crossfade, prefetching, offline library,
equalizer, multiple API providers, and non-Android platforms.
