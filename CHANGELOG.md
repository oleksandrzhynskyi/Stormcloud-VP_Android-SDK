# Changelog

All notable changes to the Stormcloud Android SDK are documented here.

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
