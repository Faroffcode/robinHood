# Playback Transport Migration

This document records the concrete adapter boundary for bringing Metrolist's HLS and SABR playback paths into RobinHood. It intentionally separates the two transports: they are not interchangeable URL formats.

## Current RobinHood boundary

- `InnerTubeXPlayer.playerResponseForPlayback` is the app's extraction entry point.
- The adapter currently sets `allowHls = false` and `allowSabr = false`.
- It rejects any returned `sabrBootstrap` and converts direct `audioUrl` results into `PlaybackData`.
- `MusicService.createDataSourceFactory` uses a `ResolvingDataSource` around the app's cache/upstream data source. The resolver expects a media ID in `DataSpec.key`, resolves the signed URL, and applies the extracted request headers.
- `DefaultMediaSourceFactory` currently has the regular extractor path; the app does not declare the Media3 HLS module.
- Offline downloads use a separate resolving data source and should not silently start downloading a live or segmented manifest as if it were one progressive file.

## InnerTubeX v0.5.2 transport contracts

The dependency pinned in RobinHood is `v0.5.2`.

### Direct/progressive

A normal `ExtractedStream` contains a playable `audioUrl`, request headers, content length and bounded-range metadata. This matches RobinHood's existing `CachedStreamUrl` / `StreamUrlCache` path and must remain the preferred fast path when valid.

### HLS

When HLS is selected, InnerTubeX returns an HLS manifest URL in `audioUrl`, sets `mimeType = application/x-mpegURL`, provides request headers, and has no single-file content length. HLS selection is a fallback or a special-client path, not a reason to change every stream to HLS.

Required integration work:

1. Add the matching Media3 HLS artifact at exactly the same version as the existing Media3 modules.
2. Make media-source selection recognize the HLS MIME type (or the manifest URI) and create an HLS media source.
3. Resolve only the root song/manifest request. Child playlist and segment requests must pass through the resolver rather than failing because they do not carry the song's custom cache key.
4. Preserve the correct request headers for the manifest and every child playlist/segment request. Do not use one mutable global header map: RobinHood can have a primary and crossfade player active at the same time.
5. Keep segmented HLS caching distinct from the existing progressive song-ID cache. Do not mark a song fully downloaded from a manifest response.
6. Verify HLS playback and error recovery on FOSS and GMS builds, including live streams and signed playlist/segment URLs.

### SABR

When SABR is selected, InnerTubeX returns a synthetic `sabr://<videoId>` audio URL plus a non-null `sabrBootstrap`. That URL is not an HTTP resource and must never reach OkHttp or the existing progressive range resolver.

Required integration work:

1. Extend the extraction result model to retain the SABR bootstrap and its token/attestation context without logging or persisting secrets.
2. Build a Media3 `DataSource` adapter around a seekable SABR byte source. It must translate Media3 open/read/close/seek behavior to SABR chunk flow, report the correct length when known, and propagate cancellation and protocol failures.
3. Use the existing app's active extraction transport HTTP client and token provider; do not create a second unauthenticated network stack.
4. Implement playback-position updates and seek restart/preroll behavior. A simple pipe or one-shot full-track download is not equivalent to streaming SABR.
5. Keep the stream alive through pause/resume and crossfade; release producers and temporary backing files on cancellation, item replacement, player release and service shutdown.
6. Cache SABR audio only after a complete, validated capture. Never write incomplete chunks into the ordinary progressive cache.
7. Add deterministic tests for out-of-order/repeated ranges, missing initialization chunks, seek restarts, cancellation, stalled streams, attestation-required failures, content-length mismatch and premature end-of-track.

## Safe implementation order

1. Add transport-specific models and unit tests without enabling either transport in production.
2. Implement and test HLS independently, including per-request headers and child-request routing.
3. Implement the seekable SABR source and its lifecycle tests.
4. Integrate both transports into the primary player and crossfade player.
5. Keep offline downloads on a separately validated path; only add HLS/SABR download support when resume, size validation and completion semantics are implemented.
6. Enable each InnerTubeX capability only after its corresponding Media3 adapter and tests are merged.

## Non-regression requirements

- Preserve direct/progressive playback, bounded-range chunking, cache behavior and signed URL expiry recovery.
- Preserve loudness normalization, equalizer, silence skipping, crossfade, media-session metadata and scrobbling.
- Keep RobinHood's app identity and existing database schema.
- Never log signed stream URLs, cookies, PO tokens, SABR bootstrap payloads or user session data.
- Do not enable SABR or HLS by changing `ContentHints` flags alone.
