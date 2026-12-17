# RobinHood Android Feature-Parity Checklist

This checklist tracks Android-relevant capabilities from Metrolist against RobinHood. It is an implementation tracker, not a claim that a feature is complete. RobinHood's app identity, package name, branding, navigation personality, and existing data remain authoritative.

## Status definitions

- **Present** — matching capability is visible in RobinHood's current source tree.
- **Verify** — related code exists, but parity or end-to-end behavior has not yet been established.
- **Gap** — no matching implementation has been identified in the current source audit.
- **Blocked** — implementation depends on a prerequisite or a transport/API design decision.

## Playback and media

| Metrolist capability | RobinHood status | Work required |
|---|---|---|
| Android background playback and media session | Present | Regression-test service lifecycle, notifications, headset and Bluetooth controls. |
| Audio quality selection and stream extraction | Present | Compare extraction fallback behavior and quality selection with current InnerTubeX. |
| Progressive/direct stream playback | Present | Preserve current range handling, caching and retry behavior. |
| HLS playback | Blocked | Add and verify Media3 HLS source support before advertising HLS to the extractor. |
| SABR playback | Blocked | Implement a SABR-aware Media3 data source/streaming path; do not pass bootstrap streams to the current progressive URL resolver. |
| Playback client health and fallback | Verify | Compare client exclusions, health scoring, retry and token refresh behavior. |
| Gapless playback | Verify | Confirm transition behavior on real devices and across cached/uncached streams. |
| Music video playback | Verify | Confirm video-capable media sources, video UI and audio/video transitions. |
| YouTube live audio/video | Gap | Design live-stream handling and UI separately from ordinary song playback. |
| Podcast playback and episode search | Verify | Audit episode discovery, resume position, playback speed and episode metadata. |
| Full-song caching and resumable downloads | Present | Test interrupted downloads, restart recovery, expiration and storage cleanup. |
| Skip silence, crossfade, normalization and equalizer | Present | Preserve existing audio processors and test interactions with gapless playback. |

## Library, discovery and data portability

| Metrolist capability | RobinHood status | Work required |
|---|---|---|
| Home, search, albums, artists, playlists and recommendations | Present | Compare discovery coverage and recommendation controls. |
| YouTube account/library synchronization | Verify | Test full sync, incremental sync, duplicates and error recovery. |
| Playlist import from Spotify, Apple Music, Deezer, Tidal and Amazon Music | Verify | Audit providers and matching quality individually. |
| Compatible-app backup import (InnerTune, ViMusic, Kreate, SimpMusic, Prism) | Verify | Compare supported backup formats and migration completeness. |
| Scheduled and manual backups | Verify | Audit scheduling, backup format, restore safety and compatibility. |
| Duplicate playlist entries preserved during import | Verify | Add regression tests for repeated song occurrences and ordering. |
| Local library and playlist management | Present | Preserve database compatibility and existing user data. |

## Lyrics, language and recognition

| Metrolist capability | RobinHood status | Work required |
|---|---|---|
| Multiple lyrics providers and provider selection | Present | Compare provider coverage, search and fallback behavior. |
| Synced and word-by-word lyrics | Verify | Validate timestamp fidelity and rendering for supported formats. |
| Lyrics translation | Present | Audit provider coverage, rate limits and failure states. |
| Lyrics romanization | Verify | Compare language detection and supported scripts. |
| Shazam music recognition | Present | Regression-test recognition, history and result matching. |
| Lyrics editor and word-timing editor | Verify | Confirm complete editing workflow and persistence. |

## Integrations and connectivity

| Metrolist capability | RobinHood status | Work required |
|---|---|---|
| Discord Rich Presence | Present | Test reconnect behavior and privacy controls. |
| Last.fm scrobbling | Present | Test retries, duplicate prevention and now-playing updates. |
| ListenBrainz scrobbling | Gap | Add provider settings, authentication and scrobble queue. |
| Google Cast | Verify | Compare GMS flavor behavior and casting controls. |
| Google Cast without Play Services | Gap | Evaluate a FOSS-compatible Cast implementation. |
| FCast, DLNA and Sonos | Gap | Evaluate protocol support and a unified route picker. |
| Listen Together | Present | Test synchronization, reconnects and guest playback restrictions. |
| Device Connect / LAN remote playback | Gap | Design secure pairing, discovery and remote transport. |
| Android Auto | Verify | Compare browse tree, queue actions, search and playback controls. |

## Customization and quality of life

| Metrolist capability | RobinHood status | Work required |
|---|---|---|
| Themes, dynamic colors and dark/black modes | Present | Preserve RobinHood's own visual identity while comparing theme coverage. |
| Player, thumbnail and mini-player styles | Verify | Audit all style choices and settings persistence. |
| Custom fonts | Gap | Add safe font import, validation and reset behavior. |
| Custom app icons | Verify | Audit available icon variants and adaptive icon rendering. |
| Redesigned Android widgets | Present | Compare widget types, refresh behavior and configuration. |
| Shareable yearly listening recap | Verify | Compare data accuracy, privacy and share-card generation. |
| Content filters (AI-generated, explicit, SFW/local content) | Verify | Audit current filters and add missing controls without changing defaults silently. |
| SponsorBlock for podcast episodes | Gap | Evaluate segment metadata, skip UX and provider reliability. |

## Implementation sequence

1. **Playback foundation:** HLS and SABR transport support, client fallback, token refresh, range handling, gapless playback and recovery tests.
2. **Feature audit and data portability:** imports, backups, YouTube sync, playlist duplicate semantics and recommendations.
3. **Lyrics and media types:** word timing, provider tools, romanization, video and podcasts.
4. **Integrations:** ListenBrainz, Cast/FOSS casting, FCast, DLNA, Sonos, Device Connect and Android Auto parity.
5. **Customization and finish:** fonts, icons, widgets, recap cards, filters and final UX consistency.
6. **Verification:** run unit tests and the repository's required `./gradlew :app:assembleFossDebug` build; exercise the affected features on a device before marking them complete.

## Non-negotiable compatibility rules

- Keep the RobinHood application ID, app name, logo, visual identity and recognizable navigation.
- Do not replace RobinHood's architecture wholesale just to mirror Metrolist's multiplatform structure.
- Do not bump app version numbers as part of this work.
- Avoid Room schema changes unless a feature genuinely requires one; add migrations and migration tests if unavoidable.
- Preserve upstream license and copyright notices when adapting code. Review each upstream component's license before copying it.
- Never mark a feature **Present** as complete parity until its behavior and tests have been verified.
