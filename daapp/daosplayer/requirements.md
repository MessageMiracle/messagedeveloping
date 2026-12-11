# daos video player — Requirements

**Document status:** Consolidated requirements  
**Base:** Original project requirements + Feed v2  
**Last updated:** 2026-12-11

---

## 1. Project description

daos video player is a video player with support for multiple video sources. YouTube is the only source in the current implementation.

The application uses Rack as its cloud database. Configuration, shared playback state, and history are stored in Rack. The Linux desktop and Android applications share the same Rack tables and merge rules where their implementations support the same features.

Rack service URL:

`https://rack.sske.workers.dev`

Rack API reference:

`https://raw.githubusercontent.com/MessageMiracle/messagedeveloping/main/shared/rack.md`

Use the local `reference/rack.md` instead when it exists.

### 1.1 Document ownership

This document is human-owned. The LLM may read it but must never modify it.

Implementation notes, discovered behavior, and feature-status notes belong in `agents/llm.md`.

---

## 2. Platforms and application identity

### 2.1 Linux desktop

- Platform: Linux x64 desktop.
- Language: Rust.
- The current Linux version is `0.19.4`.
- Linux continues to use the legacy `lyp_feed` table during the Android Feed v2 transition.
- Feed v2 Linux migration is a follow-up; it is not part of the Android-first Feed v2 implementation phase.

### 2.2 Android

- Platform: Android APK.
- Release ABI: `arm64-v8a` only.
- Language: Kotlin.
- Package name: `com.daos.videoplayer`.
- App name: `daos video player`.
- Android is streaming-only; downloads are not supported.

### 2.3 Android SDK levels

- `minSdk`: 26 (Android 8.0).
- `targetSdk`: 36 (Android 16).
- `compileSdk`: 36.

---

## 3. Libraries and external programs

### 3.1 Linux app (Rust, current)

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

External programs:

- `yt-dlp` — search, stream extraction, download.
- `libmpv` — playback.
- `ffmpeg` — used via yt-dlp for audio/video muxing.
- `wpctl` — audio devices.
- `fc-match` — fonts.

### 3.2 Android app (Kotlin, current)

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

### 3.3 Android replacements for Linux components

| Linux component | Android replacement |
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

### 3.4 Android build notes

- `arm64-v8a` is the release ABI.
- NewPipeExtractor is GPLv3; the app is GPLv3 if distributed. Private use has no obligation.
- Pin a NewPipeExtractor tag (e.g. `v0.27.1`); it is distributed via JitPack.
- `minSdk` below 33 needs `desugar_jdk_libs_nio`.
- If minifying, keep the Rhino/JavaScript classes required by NewPipeExtractor.
- No NDK, no FFmpeg, no libmpv on Android.

---

## 4. Rack configuration, credentials, and data

### 4.1 Rack connection setup

- On first launch, pre-fill the Rack URL as `https://rack.sske.workers.dev/api` and ask for a write token.
- The URL remains editable.
- Use HTTPS only.
- Accept a URL with or without `/api`; append `/api` when missing.
- Validate write access before saving (for example, `create_table` on `lyp_log`).
- A read-only token must fail setup.
- If validation fails, show the error and keep the setup screen open.
- Save the URL and token in app-private storage.
- The token must not be readable by other apps.
- Provide a settings screen to change or clear the credentials.

### 4.2 Cloud and local storage rules

- Rack is required at startup. The app does not work offline.
- If Rack is unreachable, show an error and allow retry or exit.
- Configuration, shared playback state, and history live in Rack.
- Local storage holds only:
  - Rack credentials.
  - The device-local sleep timer.
  - The content-region override.
  - Temporary caches.
- PC and phone share the same Rack tables and merge rules for shared data. Changes appear on the next full sync.

### 4.3 Android Rack writes

Android writes the following fields to `lyp_config`:

- `quality`
- `audio_only`
- `resume_on_launch`
- `autoplay_next`
- `resume_state` (written by the playback service)

Android never writes:

- `ao`
- `audio_device`
- `font`
- `mode`

### 4.4 Rack schema conventions used by Feed v2

| Column | Type | Notes |
|---|---|---|
| `c1`–`c3` | VARCHAR(255) | String keys and display values |
| `i1`–`i3` | INT | Integer values |
| `d1`–`d3` | DOUBLE | Numeric values |
| `t1`–`t3` | TEXT | JSON or plain text |
| `v1` | TIMESTAMP | Set on insert, server-managed |
| `v2` | TIMESTAMP | Refreshed on update, server-managed |
| `v3` | TIMESTAMP | Client-controlled |

- `v1` means when the row was inserted. Leave it server-managed.
- Do not use `v1` for video publish time.
- Rack `get` supports one `orderby` column.
- Ordering by `i1 desc` can be requested server-side with `orderby: "i1", order: "desc"`.
- Any tie-break must be done client-side.

---

## 5. Existing player features

The application supports the existing playback, search, history, recommendations, hidden-video, quality, and audio settings features. The as-built feature list and implementation notes belong in `agents/llm.md`.

### 5.1 Resume on launch

- `resume_on_launch` is a shared Settings switch stored in `lyp_config`.
- While a video is current, save its ID, position, and duration to `resume_state` in `lyp_config` every 30 seconds and on pause/seek.
- When the switch is on and a valid state exists, the next launch opens that video, seeks to the saved position, and plays.
- Hidden, done, unavailable, or near-end states stay on Home.
- Clear the state:
  - When the video ends.
  - When the player is left while paused.
  - When the app is closed while paused.
- Leaving the player while it is still playing keeps the state for the mini-player.

### 5.2 Autoplay next

- `autoplay_next` is a shared Settings switch stored in `lyp_config`.
- Default: `no`.
- When enabled and the current video reaches its natural end, including in the background, resolve and play the next video in the current list (feed, search, history, or other applicable source list).
- When disabled, stop at the end.
- Manual stop, playback errors, and the sleep timer must not start the next video.
- If there is no next video, or it cannot be resolved, stop on the finished video.
- Do not loop or retry endlessly.
- Skip hidden videos when choosing the next item.
- The next video uses the current quality and audio-only settings.
- The resume state follows the next video.
- If a video was opened without a source list, the current behavior falls back to the first related video. The Feed v2 open question in Section 10.3 must be resolved before changing this behavior.

### 5.3 History behavior

- A history row is created or updated when playback starts.
- The row has `done = false`.
- Finishing the video sets `done = true` (`t1 = "1"`).
- This history behavior is unchanged in Feed v2.

---

## 6. Feed v2 — per-video feed

### 6.1 Summary and decisions

Feed v2 replaces query-keyed `lyp_feed` lists with a per-video `dvp_videos` feed.

- There is one row per video in `dvp_videos`, keyed by video ID.
- Related videos are a discovery/scraping input. The player displays the extracted related list, but no video-to-video relationship is stored in Rack.
- The player shows a Related videos section after the comments section. The section is hidden when the extracted list is empty.
- The Home feed is ordered by `i1` (views), highest first.
- There is no publish-time sort column.
- `v1` remains the server-managed insert time.
- Feed rows older than one month by `v1` are pruned.
- Channel blocking uses the channel ID when available, with a normalized channel-name
  fallback for legacy rows that have no channel ID.
- Blocking affects future inserts only; existing data is left untouched.
- Channel favorites are deferred.
- The context menu is long-press plus an overflow button.
- History keeps its current behavior.

### 6.2 `dvp_videos` table

One row per video:

| Column | Value |
|---|---|
| `c1` | `videoId` (unique) |
| `c2` | title |
| `c3` | `channelId` |
| `i1` | views |
| `t1` | JSON: `{channelName, duration, live, date}` |
| `v3` | last seen by the client |
| `v1` | inserted at, server-managed |
| `v2` | updated at, server-managed |

Notes:

- `channelId` is the stable key used for blocking and future favorites.
- The channel display name lives in `t1.channelName`.
- There is no publish-time column. The feed is ordered by `i1` only.
- Unknown view counts are stored as `0`.
- Views can exceed 2.1 billion. Verify whether Rack's `INT` is 64-bit; otherwise use `d1` for views.

### 6.3 `dvp_blocked_channels` table

| Column | Value |
|---|---|
| `c1` | `channelId` (unique) |
| `c2` | channel display name |
| `c3` | avatar URL, optional |
| `t1` | JSON: `{url, handle}` optional |
| `v3` | blocked at |

### 6.4 `dvp_favorite_channels` (future)

- Use the same shape as `dvp_blocked_channels`.
- It may be created for schema symmetry.
- Do not wire a Favorite action until the special favorites tab exists.
- Favorites are deferred in this phase.

### 6.5 Legacy tables

| Table | Use |
|---|---|
| `lyp_feed` | Old query-keyed lists; keep for old clients during transition |
| `lyp_hidden` | Per-video hidden list |
| `lyp_history` | Video history |
| `lyp_config` | Configuration and resume state |
| `lyp_log` | Existing log table |
| `lyp_dates` | Existing table |

The `lyp_*` prefix remains for legacy tables. New Feed v2 tables use the `dvp_*` prefix.

---

## 7. Feed discovery, insertion, reading, and pruning

### 7.1 Insert discovered videos

For every video discovered from search or related results:

```text
if videoId in lyp_hidden        -> skip
if videoId in lyp_history       -> skip (subject to the open decision in Section 10.1)
if channelId in blocked set     -> skip
else                            -> upsert into dvp_videos by c1
```

Upsert updates:

- `c2`: title
- `c3`: channel ID
- `i1`: views
- `t1`: channel name, duration, live, date
- `v3`: last seen

`v1` remains the original insert time.

If `channelId` is missing, prefer resolving it. If the extractor only provides a handle URL, store a normalized fallback key and document that it may not match every URL form. The exact fallback key remains an open question in Section 10.5.

### 7.2 Read the Home feed

```text
fetch dvp_videos
filter out lyp_hidden
filter out lyp_history
sort by i1 desc
cap at 200 or 500
```

- Rack's `get` supports one `orderby` column, so request `i1 desc` server-side.
- An optional client-side tie-break by `v3 desc` may be used for stability.
- Blocked channels are not filtered on read in this phase.
- Filtering must not delete rows.
- Hidden or history videos can reappear if the corresponding condition is removed.
- The feed read cap is 200 or 500; the selected value should be documented by the implementation.

### 7.3 Prune old feed rows

Delete `dvp_videos` rows where:

```text
v1 < now - 30 days
```

Rules:

- Delete only `dvp_videos` rows.
- Never delete `lyp_history`, `lyp_hidden`, `lyp_config`, `lyp_log`, or channel tables.
- Never call Rack `delete` without a `c1` or `id` filter.
- Pruning by `v1` means the row was first inserted more than one month ago.
- If the intended meaning changes to “not seen for one month,” prune by `v3` instead; the current decision is to prune by `v1`.

### 7.4 Legacy migration and transition

1. Create `dvp_videos`.
2. Read old `lyp_feed` rows.
3. Parse each `t1` JSON array.
4. Upsert each video into `dvp_videos`, deduplicated by video ID.
5. Skip hidden, history, and blocked-channel videos, subject to the history insertion decision in Section 10.1.
6. Discard the old `related:<seed>` grouping.
7. New Android clients read `dvp_videos`.
8. Old clients continue using `lyp_feed`.

During transition:

- Optionally read new `lyp_feed` rows from old clients and merge them into `dvp_videos`.
- Optionally dual-write one legacy `lyp_feed` row with a deduplicated list so old clients see the new feed.

After all clients are updated:

- Stop reading and writing `lyp_feed`.
- Delete `lyp_feed` only after old clients are no longer in use.
- For a public release, do not use a hard one-month retirement deadline.

---

## 8. Channel blocking

- Block by `channelId`, not display name.
- Blocking a channel ID prevents that uploader's videos from being inserted in the future.
- A different channel ID from the same author is a separate key and must be blocked separately.
- Existing `dvp_videos` rows are kept and remain visible until pruned.
- Blocking does not delete or hide existing feed rows in this phase.
- Unblocking only affects future inserts.
- Block wins if a channel is also in the future favorites table.
- Blocking adds the channel ID to `dvp_blocked_channels`.
- Blocking requires confirmation in the context menu.
- Old History rows without a channel ID must either resolve the channel or disable channel actions for that row.

---

## 9. Android UI and playback behavior

## 9.1 Player information block

The player page contains a video/channel information block, a collapsed comments
section, and a Related videos section at the bottom:

```text
[ player ]

Title
[avatar] Channel name · subscribers
views · upload date · duration [LIVE]

Description (collapsed)
Show more

Comments (24)                 Show all
[avatar] First comment preview (3 lines max)
likes · date

Related videos
[video row]
[video row]
...
```

The Related videos section is hidden when the extractor returns no related videos.

The information block uses NewPipe's `StreamInfo`:

- `viewCount`
- `uploaderName`
- `uploaderUrl`
- `uploaderAvatars`
- `uploaderSubscriberCount`
- `description`
- `uploadDate`
- `duration`

Comments use `CommentsInfo`. Related rows use `StreamInfo.relatedItems`, capped at
20. The description and related rows need no additional network request; the first
comment page uses one additional request after playback starts.

Add a `VideoDetails` / `ChannelInfo` object to the player state rather than putting
description and channel metadata into every feed item.

Keep the compact overlay title/channel for fullscreen.

## 9.2 Video-row context menu

Every video row on Home, Search, and Related videos gets:

- Long-press.
- An overflow `⋮` button for discoverability.

The menu is a `ModalBottomSheet`:

```text
[thumbnail] Video title
            Channel name

⊘ Block channel
✕ Hide this video
Cancel
```

Behavior:

- Block channel asks for confirmation.
- Blocking stores a channel key in `dvp_blocked_channels`.
- When the channel ID is present, the key is the channel ID.
- When the channel ID is blank, the key is the normalized channel name. This covers
  old feed/history rows that never stored an ID.
- If both the channel ID and channel name are blank, disable the block action.
- Blocking affects future inserts only; existing rows remain until pruned.
- The same channel key filters feed, search, and related results.
- Hide this video uses the existing `lyp_hidden` path.
- Favorite channel is not shown until the future favorites tab exists.
- Related videos rows use the same menu.

### 9.3 Background playback

Android-only:

- When the app goes to the background or the screen turns off, audio continues and video pauses.
- Playback can be controlled from the notification, lock screen, headset, and Bluetooth controls.
- No Picture-in-Picture in v1.

### 9.4 Sleep timer (“On Time”)

Android-only:

- The user can set a playback duration, for example 30 minutes.
- The player shows the remaining time.
- Playback stops when the countdown reaches zero.
- The timer can be cancelled or extended.
- It continues while the app is in the background or the screen is off.
- The timer is stored locally on the device, not written to Rack.

### 9.5 Upload-date labels

Show upload-date labels as follows:

- Uploads less than one hour old: `Xm ago`.
- Uploads less than 24 hours old: `Xh ago`.
- Uploads 24 hours old or more: `YYYY-MM-DD`.
- Values that contain only a date remain `YYYY-MM-DD`.

This applies to the feed, search results, and the Related videos list in the player.

The Related videos rows use the same long-press and overflow menu as feed rows.

### 9.6 Player description, comments, and related videos

#### 9.6.1 Description

- The player shows the video description below the title/channel/views block.
- The description comes from NewPipe `StreamInfo.description`.
- No additional network request is needed for the description.
- The description is collapsed to a few lines by default and has Show more / Show less.
- Description text is rendered as plain text in v1.
- The description is not stored in Rack and is not added to `dvp_videos`.

#### 9.6.2 Comments

- The player shows the first page of YouTube comments below the description.
- Comments come from NewPipe `CommentsInfo` / `CommentsExtractor`.
- Loading the first comment page uses one additional request after playback starts.
- Comment loading must not block video playback or the player UI.
- While loading, show a comments loading indicator.
- If extraction fails, show “Comments unavailable” and keep playback unaffected.
- If comments are disabled, show “Comments are disabled”.
- If the video uses live chat, show “Live chat is not supported in the player”.
- Only the first page is shown. Pagination, replies, posting comments, liking comments, and comment sorting are out of scope for v1.
- Comments are collapsed by default.
- The collapsed state shows the comment count and only the first comment preview.
- The first comment preview is limited to three lines.
- Tapping the Comments header or Show all expands the first page.
- When expanded, Show less collapses the section again.
- Tapping the first comment itself expands only its text, not the whole list.
- If there are no comments, show “No comments yet”.
- Each comment shows:
  - author
  - comment text
  - like count when available
  - upload date when available
  - pinned / creator-hearted state when available
- Comments are not stored in Rack and do not change the Rack schema.
- Comments load once per video open; no automatic refresh.

#### 9.6.3 Related videos

- After the comments section, show Related videos from the extracted `StreamInfo.relatedItems` list.
- The list is capped at 20 rows.
- Hidden videos, history videos, and blocked channels are filtered out using the same rules as the feed.
- The Related videos section is hidden entirely when the filtered list is empty.
- Tapping a related row opens that video and makes the related list the playback queue.
- Related rows use the same video-row context menu for Hide this video and Block channel.
- Related videos are not stored as relationships in Rack; they only continue to feed `dvp_videos` as discovery results.
---

## 10. Open decisions

The following items are not settled by the source requirements and must not be silently treated as decided.

### 10.1 History exclusion during feed insertion

Two alternatives:

1. Skip any video already in history.
2. Skip only videos with `done = true`.

The Feed v2 proposal is to skip any history entry, keeping the feed as a discovery surface and History as the place for started and finished videos. This remains an open decision.

The current read behavior filters out history videos.

### 10.2 Blocked-channel read filtering

Current decision: insert-only.

Existing feed rows from a newly blocked channel remain visible until pruned. Immediate hiding of existing rows may be considered in a future phase.

### 10.3 Autoplay fallback when a source list ends

Current behavior for a video opened without a source list is to fall back to the first related video.

Decide whether to keep this in-memory fallback or change it to use the feed or stop playback.

### 10.4 Channel ID fallback

If NewPipe only provides a handle URL, decide what normalized fallback channel key to use. Any fallback may fail to match every URL form.

### 10.5 Favorites behavior

Favorites are deferred. When implemented, decide whether they should:

- Star channels.
- Filter to favorite channels.
- Boost favorite-channel videos in the feed.

Do not add a Favorite action in this phase.

### 10.6 Linux migration and legacy transition

Decide when Linux will be updated to read `dvp_videos`, apply the same filters, and use the same channel IDs. Also decide whether Linux needs dual-write during migration.

Until that follow-up is implemented, Linux `0.19.4` continues using `lyp_feed`; blocked channels do not affect Linux.

### 10.7 Feed read cap

The proposed cap is 200 or 500 rows. The implementation must choose and document one.

### 10.8 Rack integer width for view counts

Verify whether Rack's `INT` is 64-bit. If it is not, use `d1` for view counts because views can exceed 2.1 billion.

---

## 11. Android permissions

- `INTERNET` — Rack and YouTube access.
- `POST_NOTIFICATIONS` — playback notification on Android 13+.
- `FOREGROUND_SERVICE` — keep playback alive in the background.
- `FOREGROUND_SERVICE_MEDIA_PLAYBACK` — required foreground service type on Android 14+.
- `WAKE_LOCK` — keep the CPU awake during playback.

---

## 12. Platform rollout and compatibility

### 12.1 Android first

Feed v2 is implemented on Android first.

Android Feed v2:

- Reads and writes `dvp_videos`.
- Uses `dvp_blocked_channels`.
- Keeps legacy tables required by existing behavior.
- Shows the video/channel information block, collapsed first-page comments, and a Related videos section when the extractor returns any.
- Shows the video/channel information block.
- Provides the video-row context menu.

### 12.2 Linux follow-up

Linux Feed v2 is explicitly out of scope for the Android-first phase.

The planned Linux follow-up is to:

- Read `dvp_videos`.
- Apply the same hidden/history filters.
- Use the same channel IDs and blocked-channel rules.
- Determine whether a dual-write transition is needed.

Old Linux clients do not know `dvp_videos`, `dvp_blocked_channels`, or `dvp_favorite_channels`.

---

## 13. Acceptance criteria

### 13.1 Existing application and Rack requirements

- Rack URL defaults to `https://rack.sske.workers.dev/api`.
- Setup requires a write token and validates write access before saving.
- Rack credentials are stored in app-private storage.
- Rack is required at startup; the app does not operate offline.
- Android writes only the specified Android-supported configuration fields.
- Resume-on-launch saves and restores state according to Section 5.1.
- Autoplay-next follows the configured behavior and does not trigger after manual stop, errors, or sleep-timer stop.
- History rows are created/updated when playback starts and marked done when playback finishes.

### 13.2 Feed v2

- A video discovered from search or related results is inserted into `dvp_videos` once, keyed by video ID.
- Hidden videos, history videos (subject to the open decision), and blocked-channel videos are skipped on insert.
- The Home feed filters hidden and history videos on read.
- The feed is ordered by `i1 desc`.
- Feed rows are capped at the selected implementation limit.
- Blocking a channel prevents new videos from that channel from being inserted.
- Existing feed rows from a newly blocked channel remain until pruned.
- Unblocking only affects future inserts.
- Rows older than one month by `v1` are pruned from `dvp_videos`.
- Pruning never deletes unrelated tables and every Rack delete is filtered by `c1` or `id`.
- The player shows video/channel information, collapsed comments, and Related videos when the filtered list is non-empty.
- The Related videos section is hidden when no related videos remain.
- Long-press and overflow open the context menu with Block channel and Hide this video.
- Block channel requires confirmation.
- Old clients continue to work with `lyp_feed` until it is retired.
- Android implements Feed v2 first; Linux migration remains a follow-up.
- 
### 13.3 Player description, comments, and related videos

- The player shows a collapsible description without an extra network request.
- The first page of comments loads after playback starts without blocking playback.
- Comments are collapsed by default with the count and a first-comment preview.
- Show all expands the first page; Show less collapses it.
- Comment loading, failure, disabled, live-chat, and empty states are visible.
- The Related videos section appears after comments and is hidden when empty.
- Tapping a related row makes the related list the playback queue.
- Comments are not persisted in Rack.
- No pagination, replies, posting, likes, or sorting controls are shown in v1.

### 13.4 Quality switching

- Changing the quality during playback does not re-extract the video.
- Playback continues on the same video, 2 seconds before the previous position.
- Play/pause state is preserved; a switch while paused stays paused.
- Height selection follows the nearest-at-or-below rule, and `best` uses the highest available height.
- Audio-only, muxed, and live videos keep playing when the quality changes, and the new value applies to the next video.
- The selected quality is written to `lyp_config` and is used by the next video.

---

## 14. Change-control note

This consolidated document combines the original project requirements with the Feed v2 draft. Where Feed v2 explicitly changes the earlier design, the Feed v2 decision takes precedence for the Android-first phase. Unresolved items remain listed in Section 10 rather than being guessed.

The human owner must update this document when requirements change. The LLM must not edit this document; implementation notes and feature status belong in `agents/llm.md`.
