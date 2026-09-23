# Running the project

[[Using-the-app|Using the app]] · [[Home|Wiki home]] · Next: [[How-scanning-works|How scanning works]]

For engineers opening the repo for the first time.

## Prerequisites

- macOS with **Xcode 15+**  
- **Apple Developer** account for device signing  
- Physical **iPhone** on **iOS 16+**  
- **Mentra Live** for end-to-end testing  
- Optional: **Homebrew** and **XcodeGen** if you edit `project.yml`

The **iOS Simulator cannot** run the glasses video path (GStreamer WHIP + device link flags). Always test on hardware.

## Open and run

```bash
cd MentraQR
open MentraQR.xcodeproj
```

1. Select the **MentraQR** scheme and your connected iPhone.  
2. Set your **Development Team** in Xcode (or `developmentTeam` in `MentraQR/project.yml` and run `xcodegen generate`).  
3. **Product → Run** (⌘R).

The committed `MentraQR.xcodeproj` is enough for most people; regenerate from `project.yml` only when you change project settings.

## First build: GStreamer

The **Install GStreamer iOS SDK** build phase runs:

`MentraQR/scripts/setup-gstreamer-ios.sh`

On first build this downloads the **GStreamer iOS SDK** into `~/Library/Developer/GStreamer/iPhone.sdk`. The app links GStreamer **statically** via `OTHER_LDFLAGS` in `MentraQR/project.yml`.

**Do not** embed `GStreamer.framework` in the app bundle — that breaks install. Static link only.

## Mentra SDK pin

Swift Package Manager pulls **MentraBluetoothSDK** from:

`https://github.com/Mentra-Community/mentra-bluetooth-sdk-ios.git`

Pinned **from 3.1.1** in `MentraQR/project.yml`. Keep glasses firmware in the same generation when you upgrade the pin.

## Useful paths

| Item | Location |
|------|----------|
| App sources | `MentraQR/MentraQR/` |
| XcodeGen spec | `MentraQR/project.yml` |
| GStreamer script | `MentraQR/scripts/setup-gstreamer-ios.sh` |
| Entitlements (Wi‑Fi SSID) | `MentraQR/MentraQR/MentraQR.entitlements` |

## After it runs

Read [[How-scanning-works]] for behavior, then [[Build-your-own-app]] if you are splitting this into your own product.

Deep dive: [DEVELOPER.md](https://github.com/mrdulasolutions/Mentra-Scanner/blob/main/DEVELOPER.md) (architecture diagram, debugging, data on disk).
