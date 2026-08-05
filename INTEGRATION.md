# Stormcloud Android SDK — Integration Guide (AAR)

This guide is for **partner apps** integrating the SDK via the **AAR file** from Showfer (Bitbucket download, zip, or secure share).

You receive:

- `stormcloud-android-1.2.0.aar` — compiled SDK (no source code)
- A **license key** from Showfer

You do **not** need the Showfer Bitbucket repo or Maven.

---

## 1. Add the AAR to your project

### Step 1 — Copy the file

1. Unzip the package from Showfer (e.g. `stormcloud-android-1.2.0.zip`).
2. Copy the AAR into your app module:

```text
your-app/
└── app/
    └── libs/
        └── stormcloud-android-1.2.0.aar
```

Create `app/libs/` if it does not exist.

### Step 2 — Enable local libs in Gradle

**`settings.gradle.kts`** (Groovy: `settings.gradle`) — ensure dependency resolution includes the app’s `libs` folder. For most Android Studio projects, only the app module change below is required.

**`app/build.gradle.kts`:**

```kotlin
android {
    // ...
}

dependencies {
    // Stormcloud SDK (local AAR)
    implementation(files("libs/stormcloud-android-1.2.0.aar"))

    // Required — Media3 is used by the SDK (not bundled inside the AAR)
    implementation("androidx.media3:media3-exoplayer:1.4.1")
    implementation("androidx.media3:media3-exoplayer-hls:1.4.1")
    implementation("androidx.media3:media3-ui:1.4.1")
    implementation("androidx.media3:media3-common:1.4.1")

    // Required — used internally by the SDK
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1")
    implementation("com.squareup.okhttp3:okhttp:4.12.0")

    // Recommended — SDK UI builds on AppCompat
    implementation("androidx.appcompat:appcompat:1.7.0")
    implementation("androidx.core:core-ktx:1.13.1")
}
```

**Groovy (`app/build.gradle`):**

```groovy
dependencies {
    implementation files('libs/stormcloud-android-1.2.0.aar')
    implementation 'androidx.media3:media3-exoplayer:1.4.1'
    implementation 'androidx.media3:media3-exoplayer-hls:1.4.1'
    implementation 'androidx.media3:media3-ui:1.4.1'
    implementation 'androidx.media3:media3-common:1.4.1'
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1'
    implementation 'com.squareup.okhttp3:okhttp:4.12.0'
    implementation 'androidx.appcompat:appcompat:1.7.0'
    implementation 'androidx.core:core-ktx:1.13.1'
}
```

### Step 3 — Sync Gradle

Android Studio → **Sync Project with Gradle Files**. Resolve any version conflicts with your existing Media3/AppCompat versions (use **1.4.1** or newer compatible Media3 if possible).

### Step 4 — Updating the SDK

When Showfer sends `stormcloud-android-1.0.1.aar`:

1. Replace the file in `app/libs/`.
2. Update the `files("libs/...")` name in `build.gradle.kts`.
3. Sync Gradle and test.

---

## 2. Layout

```xml
<com.showfer.stormcloud.StormcloudPlayerView
    android:id="@+id/playerView"
    android:layout_width="match_parent"
    android:layout_height="0dp"
    app:layout_constraintDimensionRatio="16:9" />
```

Use your root layout namespace for `app:` if you use ConstraintLayout.

---

## 3. Minimal Activity

```kotlin
import com.showfer.stormcloud.StormcloudError
import com.showfer.stormcloud.StormcloudPlayerConfig
import com.showfer.stormcloud.StormcloudPlayerListener
import com.showfer.stormcloud.StormcloudPlayerView
import com.showfer.stormcloud.ui.StormcloudFullscreenHelper

class MainActivity : AppCompatActivity() {

    private lateinit var playerView: StormcloudPlayerView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        playerView = findViewById(R.id.playerView)

        StormcloudFullscreenHelper.attach(activity = this, playerView = playerView)

        playerView.configure(
            StormcloudPlayerConfig(
                src = "https://example.com/live.m3u8",
                licenseKey = "YOUR_LICENSE_KEY_FROM_SHOWFER",
                autoplay = true,
                showCustomControls = true
            )
        )
        playerView.load()

        playerView.setListener(object : StormcloudPlayerListener {
            override fun onReady() { /* ready */ }
            override fun onError(error: StormcloudError) { /* handle error */ }
        })
    }

    override fun onResume() {
        super.onResume()
        playerView.onResume()
    }

    override fun onStop() {
        super.onStop()
        playerView.onStop()
    }

    override fun onDestroy() {
        super.onDestroy()
        playerView.destroy()
    }
}
```

---

## 4. Manifest

```xml
<uses-permission android:name="android.permission.INTERNET" />

<application
    ... >
    <activity
        android:name=".MainActivity"
        android:configChanges="orientation|screenSize|screenLayout|keyboard|keyboardHidden"
        android:screenOrientation="fullUser" />
</application>
```

- **INTERNET** — required for HLS and ads.
- **configChanges** — recommended when using fullscreen / rotation helpers.

---

## 5. Live streams with ads (Showfer)

```kotlin
StormcloudPlayerConfig(
    src = "https://hls.showfer.com/live/.../stream.m3u8",
    licenseKey = "YOUR_LICENSE_KEY_FROM_SHOWFER",
    autoplay = true,
    continueLiveStreamDuringAds = true,
    vastMode = "default",
    lowLatencyMode = true
)
```

| `vastMode` | Behavior |
|------------|----------|
| `"default"` | Resolve VAST tag via Showfer ads API |
| `"adstorm"` | Direct AdStorm VAST endpoint |

### Live/VOD override (optional)

By default the SDK auto-detects whether the stream is live or VOD. Use `isLiveStream` to force the behaviour for edge cases:

```kotlin
StormcloudPlayerConfig(
    src = url,
    licenseKey = key,
    isLiveStream = true   // force live; false = force VOD; null = auto-detect (default)
)
```

### VMAP 1.0 (VOD declarative ad scheduling)

For VOD streams with pre-roll / mid-roll / post-roll positions declared in a VMAP document:

```kotlin
StormcloudPlayerConfig(
    src = "https://example.com/vod.m3u8",
    licenseKey = key,
    autoplay = true,
    isVmap = true,
    vmapUrl = "https://ads.example.com/vmap.xml"
)
```

SCTE-35 detection is disabled while VMAP mode is active. The SDK fetches the VMAP document when the player becomes ready and schedules each declared break automatically.

### Ad progress and remaining time

```kotlin
playerView.setListener(object : StormcloudPlayerListener {
    override fun onAdProgress(
        adIndex: Int,
        adDurationMs: Long,
        adPlayedMs: Long,
        adRemainingMs: Long,
        breakRemainingMs: Long
    ) {
        // fires every ~250ms while an ad is playing
    }
})

// Poll anytime
val remainingMs: Long = playerView.getAdRemainingMs()
```

---

## 6. Fullscreen and landscape

```kotlin
StormcloudFullscreenHelper.attach(
    activity = this,
    playerView = playerView
)

val landscapeHelper = StormcloudLandscapeLayoutHelper.attach(playerView = playerView)

override fun onConfigurationChanged(newConfig: Configuration) {
    super.onConfigurationChanged(newConfig)
    landscapeHelper.onConfigurationChanged(newConfig)
    playerView.onConfigurationChanged()
}
```

---

## 7. Custom controls (your own UI)

```kotlin
StormcloudPlayerConfig(
    src = url,
    licenseKey = key,
    showCustomControls = false
)
```

```kotlin
playerView.play()
playerView.pause()
playerView.toggleMute()
playerView.seekTo(seconds)
```

---

## 8. Fragment

```kotlin
override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    playerView = view.findViewById(R.id.playerView)
    playerView.configure(config)
    playerView.load()
}

override fun onResume() {
    super.onResume()
    playerView.onResume()
}

override fun onStop() {
    super.onStop()
    playerView.onStop()
}

override fun onDestroyView() {
    playerView.destroy()
    super.onDestroyView()
}
```

---

## 9. ProGuard / R8

The AAR includes **consumer ProGuard rules** for the public API. For release builds with minification enabled, you usually need no extra rules.

If Media3 classes are stripped, add:

```proguard
-keep class androidx.media3.** { *; }
```

---

## 10. Permissions and network

| Requirement | Notes |
|-------------|--------|
| `INTERNET` | Required |
| HTTPS streams | Recommended for production |
| Cleartext HTTP | Set `android:usesCleartextTraffic="true"` only if needed |

---

## 11. Public API reference

### `StormcloudPlayerView`

| Method | Description |
|--------|-------------|
| `configure(config)` | Apply config before `load()` |
| `load()` | Start loading media |
| `play()` / `pause()` | Playback control |
| `seekTo(seconds)` | Seek (VOD) |
| `setVolume` / `toggleMute` / `setMuted` | Audio |
| `setPlaybackRate(rate)` | 0.25–2.0 |
| `enterFullscreen()` / `exitFullscreen()` | Fullscreen |
| `destroy()` | Release resources |
| `onResume()` / `onStop()` | Lifecycle |
| `onConfigurationChanged()` | After rotation |

### `StormcloudPlayerListener` (main callbacks)

`onReady`, `onPlay`, `onPause`, `onBuffer`, `onBufferEnd`, `onEnded`, `onError`, `onProgress`, `onAdBreakStart`, `onAdStart`, `onAdComplete`, `onAdBreakComplete`, `onVolumeChanged`, `onFullscreenChanged`

### `StormcloudPlayerConfig` (main fields)

| Field | Default | Description |
|-------|---------|-------------|
| `src` | — | HLS `.m3u8` URL |
| `licenseKey` | `""` | From Showfer |
| `autoplay` | `false` | Auto-start |
| `muted` | `false` | Start muted |
| `controlsLayout` | `"auto"` | `"auto"` / `"live"` / `"vod"` |
| `continueLiveStreamDuringAds` | `false` | Live under ads |
| `vastMode` | `"adstorm"` | `"adstorm"` / `"default"` |
| `ctvAdRequest` | `false` | PAL/CTV macros: `msid`,`an`,`rdid`,`sid`,`dth`,`pod`/`pmad`/`pmxd`, `givn` |
| `lowLatencyMode` | `false` | Low-latency live |

Also declare when using the local AAR (Maven transitives are not included):

```kotlin
implementation("com.google.android.gms:play-services-pal:22.1.0")
```

---

## 12. Troubleshooting

| Problem | What to check |
|---------|----------------|
| `ClassNotFoundException` for Media3 | Add all four `media3-*` dependencies (Section 1). |
| Player view not found in XML | AAR synced; clean/rebuild project. |
| No ads | Valid `licenseKey`; stream has SCTE-35; `vastMode` correct. |
| VAST URL missing `givn` / `rdid` | Set `ctvAdRequest = true`; add `play-services-pal` + ads-identifier. |
| License warning on screen | Set non-empty `licenseKey` in config. |
| Duplicate class / version conflict | Align Media3 and OkHttp versions with Section 1. |

---

## 13. Other integration methods (optional)

| Method | When |
|--------|------|
| **AAR (this doc)** | Standard Showfer / Bitbucket distribution |
| **Maven** | If Showfer provides a private Maven URL |
| **Local module** | Showfer internal development only |

---
