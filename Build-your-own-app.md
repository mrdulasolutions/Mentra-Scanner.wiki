# Build your own app

[[How-scanning-works|How scanning works]] · [[Home|Wiki home]] · [[License]]

This is the “part it out” guide. Mentra Scanner is a reference iOS app: **Mentra’s Bluetooth SDK** plus **our bolt-ons** for WHIP receive, frame decode, local storage, and operator UI. You can copy the pattern without forking Mentra’s SDK.

Repo companion: [SDK.md](https://github.com/mrdulasolutions/Mentra-Scanner/blob/main/SDK.md).

## The boundary

| Layer | Who owns it | What it does |
|-------|-------------|--------------|
| Glasses OS + radio | Mentra | Camera, encode, WHIP publish, Wi‑Fi, BLE protocol |
| **MentraBluetoothSDK** | Mentra Community ([SPM](https://github.com/Mentra-Community/mentra-bluetooth-sdk-ios), **Apache 2.0**) | Connect, Wi‑Fi provision/scan, `startStream` / `stopStream`, display, LEDs, photos API |
| **Bolt-ons (this repo)** | M.R. Dula Enterprise, LLC (**Apache 2.0**) | WHIP **receive** on iPhone, GStreamer pipeline, Vision scan/capture, JPEG + SQLite, SwiftUI shell |

We do **not** fork the SDK. Pin it in your `project.yml` (or Xcode SPM) and keep SDK calls behind a thin session type — here that is `MentraSession.swift`.

Official API reference: [Mentra Bluetooth SDK overview](https://docs.mentraglass.com/bluetooth-sdk/overview).

```mermaid
flowchart TB
    subgraph MentraSDK["Mentra Bluetooth SDK (Mentra)"]
        SDK["BLE connect · Wi-Fi · startStream / stopStream"]
    end
    subgraph BoltOns["Bolt-ons (this repo)"]
        WHIP["WHIP receive"]
        Vision["Vision decode"]
        Store["JPEG + SQLite"]
        UI["SwiftUI UI"]
    end
    Glasses["Glasses OS"] --> SDK
    SDK --> WHIP
    WHIP --> Vision
    Vision --> Store
    Store --> UI
```

## What to copy vs what to depend on

**Depend on SPM (theirs):**

- Package URL: `https://github.com/Mentra-Community/mentra-bluetooth-sdk-ios.git`  
- Pin: **3.1.1+** (see `MentraQR/project.yml`)  
- Types used in our hub: `MentraBluetoothSDK`, `MentraBluetoothSDKDelegate`, `connect`, `disconnect`, Wi‑Fi helpers, `startStream(whipUrl:streamId:)`, `stopStream()`, gallery mode, display, RGB LED

**Copy or extract (ours)** — all under `MentraQR/MentraQR/` unless noted:

| Job | Files to study |
|-----|----------------|
| SDK orchestration, WHIP lifecycle, Wi‑Fi match, fill light | `MentraSession.swift` |
| GStreamer WHIP ingest, frame callback | `GStreamerWhipReceiver.m`, `GStreamerWhipReceiver.h`, `gst_ios_init.m`, `gst_ios_init.h`, bridging header `MentraQR-Bridging-Header.h` |
| WHIP header proxy (local port in front of backend) | `WhipHeaderProxy.swift` |
| LAN IP / network helpers | `LocalNetwork.swift`, `PhoneNetworkInfo.swift`, `WiFiSSIDReader.swift` |
| Live barcode + optional OCR on stream | `FrameScanDecoder.swift`, `LabelTextRecognizer.swift`, `LabelScanROI.swift`, `LabelGuideOverlay.swift` |
| Frozen-frame analyze + save path | `LabelSnapshotProcessor.swift`, `CaptureImageProcessor.swift`, `CGImage+JPEG.swift` |
| Persistence | `LabelCaptureLibrary.swift`, `LabelCaptureStore.swift`, `CaptureRecord.swift`, paths in store/library |
| Shipping / payload helpers | `ShippingBarcodeParser.swift`, `BarcodePayloadNormalizer.swift`, `PayloadClassifier.swift`, `CascadePayloadClassifier.swift` |
| Preview UI hook | `StreamPreviewView.swift` |
| GStreamer bootstrap (not in app target) | `MentraQR/scripts/setup-gstreamer-ios.sh` |

**Build wiring you must mirror:**

- `MentraQR/project.yml` — `GSTREAMER_ROOT_IOS`, `FRAMEWORK_SEARCH_PATHS`, `HEADER_SEARCH_PATHS`, `OTHER_LDFLAGS` (static `-framework GStreamer`, **no** embed in bundle), pre-build script for `setup-gstreamer-ios.sh`  
- `MentraQR/MentraQR.entitlements` — `com.apple.developer.networking.wifi-info` if you compare SSIDs like we do  
- `Info.plist` usage strings for Bluetooth, local network, location (SSID)

## Minimal integration recipe

1. **New iOS app target**, iOS 16+, device-only for video.  
2. **Add MentraBluetoothSDK** via SPM; implement `MentraBluetoothSDKDelegate` in one `@MainActor` session object (copy patterns from `MentraSession.swift`, not every feature).  
3. **Install GStreamer** with the setup script; link statically as in `project.yml`.  
4. **On “start live”:**  
   - Resolve phone LAN IP (`bestLocalIPv4Address()` in `MentraSession`).  
   - `startPhoneReceiver` → `GStreamerWhipReceiver` + `WhipHeaderProxy` (ports **8190→8191** with fallbacks in session code).  
   - `publicWhipURL` → pass to `sdk.startStream(whipUrl:streamId:)`.  
5. **On each frame:** `onFrameImage` → flip → your decoder (`FrameScanDecoder.process` or slimmer).  
6. **On capture:** freeze frame → `LabelSnapshotProcessor.analyze` → write JPEG + SQLite (`LabelCaptureStore`).  
7. **On stop:** `sdk.stopStream()`, stop proxy/receiver, reset decoder.

Keep **frame work off the main actor** (`FrameScanDecoder` serial queue); publish UI state on main.

## Rules we learned (don’t break these)

1. Add **new SDK calls in the session layer** (`MentraSession` or a small adapter), not scattered in views.  
2. **Do not block main** on `startStream` or network; use existing `Task` patterns in session.  
3. **Prefer stream snapshots** that leave WHIP running; the hi-res glasses photo + webhook path is legacy (`LocalPhotoWebhookReceiver.swift`, not used on Scan).  
4. Respect **cooldowns** (`snapshotCooldown`, `autoCaptureStableDuration` in `FrameScanDecoder`) for high-volume scanning.  
5. Bump **SDK pin** in `project.yml` only with firmware retest on real glasses.

## UI is optional

`ConnectView`, `ScannerView`, `CapturesView`, `SettingsView` are product chrome. Your app might be headless logging, a different layout, or Android on the receive side later ([ROADMAP](https://github.com/mrdulasolutions/Mentra-Scanner/blob/main/ROADMAP.md)). The reusable core is **session + GStreamer + decoder + store**.

`LegacyStreamingView.swift` is WHIP dev controls — copy only if you need them.

## Optional extras (not required for a minimal client)

| Feature | File | Note |
|---------|------|------|
| Laya-shaped ML classification | `LayaCoreMLPayloadClassifier.swift` | Model not bundled by default |
| Glasses photo webhook | `LocalPhotoWebhookReceiver.swift` | Not main Scan path |
| Payload URL shaping | `PayloadURLShaping.swift` | Post-decode UX |

## Shipping your binary

- Our code: **Apache 2.0** — [LICENSE](https://github.com/mrdulasolutions/Mentra-Scanner/blob/main/LICENSE)  
- Mentra SDK: **Apache 2.0** (separate copyright)  
- GStreamer: **LGPL** when you distribute a linked binary — obtain SDK via `setup-gstreamer-ios.sh`, record version, satisfy LGPL static-linking obligations (legal review). See [NOTICE](https://github.com/mrdulasolutions/Mentra-Scanner/blob/main/NOTICE).

Do not imply Mentra endorsement in your app name or marketing.

## Where to read next

- [DEVELOPER.md](https://github.com/mrdulasolutions/Mentra-Scanner/blob/main/DEVELOPER.md) — debugging, disk paths, conventions  
- [SDK.md](https://github.com/mrdulasolutions/Mentra-Scanner/blob/main/SDK.md) — sequence diagram and SDK surface list  
- [[License]] — short legal summary for wiki readers
