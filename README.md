# Norde — Apple Music for Android Automotive OS

> **⚠️ Development Paused** — Proof of concept reached. Full playback blocked by Apple's FairPlay DRM. See [Why development stopped](#why-development-stopped).

An Apple Music client built natively for Android Automotive OS, targeting the Volvo EC40/C40. The goal was to fill a real gap: Apple Music has no official AAOS app, leaving Volvo, Polestar, and other Android Automotive-based vehicles without it — while Spotify and Tidal ship natively.

---

## Target Platform

| Spec | Value |
|---|---|
| Vehicle | Volvo EC40 / C40 2023+ |
| Infotainment | Volvo Software 5.0.5 |
| OS | Android Automotive OS 13 (API 33) |
| Min SDK | API 31 (Android 12) |
| Chipset | Intel headunit platform |

---

## What Was Built

**Browse tree (MediaBrowserServiceCompat)**
- Library songs, playlists with track drill-down, recently played
- Surfaced natively in the AAOS car media UI — no phone projection needed

**Apple Music API integration**
- JWT developer token generation (ES256, raw R||S — not DER-encoded)
- MusicKit JS v3 flow for Music User Token via browser sign-in
- Retrofit client covering catalog search, library songs, playlists, recently played, and playlist tracks
- Typed Kotlin data models for all API responses

**Token pipeline**
- `norde_auth_server.py` — runs on Mac, generates the developer JWT, opens a browser for Apple ID sign-in, pushes both tokens to the emulator via ADB subprocess (handles base64 special chars that break shell quoting)
- On-device storage via `EncryptedSharedPreferences`
- `BroadcastReceiver` for explicit ADB token injection during development

**Playback**
- ExoPlayer (Media3) with `MediaSessionCompat` transport controls
- Foreground service with notification
- 30-second preview clips confirmed working end-to-end in emulator

**Debug tooling**
- `DebugActivity` (debug builds only) for API testing without car UI
- Debug manifest overlay removes the automotive hardware requirement for emulator installs

---

## Architecture

```
Volvo Car UX (System UI)
    ↓  MediaBrowser connection
MusicService (MediaBrowserServiceCompat)
    ↓  browse tree: Library / Playlists / Recently Played
AppleMusicApi (Retrofit → api.music.apple.com)
    ↓  preview URLs
ExoPlayer (Media3) → Audio output
```

---

## Stack

| Layer | Technology |
|---|---|
| Language | Kotlin |
| Media | AndroidX Media3 / ExoPlayer |
| AAOS protocol | MediaBrowserServiceCompat |
| HTTP | Retrofit 2 + Gson |
| Token storage | EncryptedSharedPreferences |
| Auth | MusicKit JS v3 + Python JWT server |
| Build | Gradle (Kotlin DSL) |

---

## Why Development Stopped

Apple Music uses **FairPlay Streaming (FPS) DRM**. FairPlay is Apple-only — it runs on iOS, macOS, and Safari/WebKit. Android has no FairPlay support, and the Apple Music REST API delivers FPS-encrypted audio streams for full tracks.

The 30-second preview clips are plain AAC and play fine. Full tracks are not accessible through the REST API on Android without Apple providing a native SDK.

As of mid-2026, Apple has not announced a MusicKit SDK for Android or a native AAOS app. Community requests date back several years with no official response. The only existing Apple Music + automotive integration is a direct OEM deal with GM (select 2025+ Cadillac and Chevrolet models) — not a generalized AAOS solution.

If Apple ships a native Android/AAOS SDK, the foundation here is ready to build on.

---

## Running the PoC

You'll need an Apple Developer account with a MusicKit key.

```bash
# 1. Place your .p8 key
mkdir -p ~/.norde
cp /path/to/AuthKey_YOURKEYID.p8 ~/.norde/

# 2. Update credentials in norde_auth_server.py
TEAM_ID = "YOUR_TEAM_ID"
KEY_ID  = "YOUR_KEY_ID"

# 3. Start the auth server
python3 norde_auth_server.py
# Opens http://localhost:8888 — sign in with Apple ID, click "Push to Android Emulator"

# 4. Build and install
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

The app appears in the AAOS media sources list. Browse (library, playlists, recently played) is fully functional. Playback works with 30-second previews.

---

## License

MIT
