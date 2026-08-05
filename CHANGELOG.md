# Changelog

All notable changes to the Stormcloud Android SDK are documented here.

## [1.2.0] — 2026-08-05

Parity with stormcloud-vp web player **0.8.53** (`dev_pal_player`) live/ad hardening.

### Added

- VAST Wrapper → `VASTAdTagURI` follow (depth limit 5) with tracking merge
- Skip audio-only and degenerate-dimension MediaFiles (avoid black-screen ads)
- Ad stall watchdog (~4s) and black-frame skip (no video size while advancing)
- Post-ad live resume recovery ladder (seek live → restart load → hard reload)
- Adaptive LL-HLS: aggressive live config only when playlist exposes LL signals
- PAL nonce (`givn`) via `play-services-pal` + CTV/device macros (`ctvAdRequest`)
- `onScte35Detected` listener callback for cue diagnostics
- `onAdBreakFailed(reason)` when a break cannot play ads

### Changed

- `lowLatencyMode` starts with stability live settings; upgrades only for LL manifests
- Prefetch retries use a fresh correlator per request (avoids GAM empty-response caching)
- Break start waits for in-flight prefetch instead of hard-cancelling mid-request

### Fixed

- VAST `correlator=[placeholder]` was appended-to instead of replaced (GAM no-fills / instant ad-break end)
- Empty / failed breaks surface as `onAdBreakFailed(reason)` instead of a fake complete
- Prefetch no-fills no longer trip the circuit breaker for the actual break-time fallback
- VAST tags now match web PAL player macros: `msid`/`an`/`rdid`/`idtype`/`is_lat`/`sid`/`dth`,
  pod params (`pod`/`pmad`/`pmnd`/`pmxd`), CTV param stripping, and PAL `givn` nonce
  (`ctvAdRequest=true`). Stable view/stream correlators (no invented `cachebuster`).

## [1.1.0] — 2026-06-23

### Added

- `isLiveStream`, `isVmap`, and `vmapUrl` config options
- VMAP 1.0 declarative ad scheduling (`VmapParser`, `VmapOrchestrator`)
- Global VAST rate limiter and no-fill circuit breaker
- TS fragment binary SCTE-35 scan path (supplementary duration refinement)
- `onAdProgress` listener callback and `getAdRemainingMs()` public API
- Per-request VAST fetch watchdog (8 s timeout)

### Changed

- Ad badge shows `Ad 1`, `Ad 2`, … (no total pod count)

### Fixed

- Audio focus handoff between content and ad players on physical devices
- ProGuard rules for Kotlin `DefaultImpls` on listener interfaces

## [1.0.0] — 2026-05-19

### Added

- HLS live/VOD playback (Media3 / ExoPlayer)
- SCTE-35 ad cue detection and scheduling
- AdStorm VAST integration (pre-fetch, pre-buffer, quartile tracking)
- Built-in controls (live: mute + fullscreen; VOD: full bar)
- Fullscreen and landscape layout helpers
- Analytics session + heartbeat
- Maven publish configuration (`com.showfer:stormcloud-android`)
- `sample-minimal` integration app
- Integration guide ([INTEGRATION.md](INTEGRATION.md))

### Fixed

- Mute on physical devices after ad breaks (`continueLiveStreamDuringAds`)
- Audio track disable for OEM-safe muting

### Tests & CI

- Robolectric unit tests for `VastParser`
- GitHub Actions workflow (`.github/workflows/android-ci.yml`)

### Known limitations
- No captions, DRM, PiP, Cast, or Google IMA
- Web VPAID creatives are not supported on native
