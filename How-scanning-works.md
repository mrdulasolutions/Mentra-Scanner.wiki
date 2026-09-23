# How scanning works

[[Running-the-project|Running the project]] · [[Home|Wiki home]] · Next: [[Build-your-own-app|Build your own app]]

## Plain language

1. You tap **Start** on the Scan screen.  
2. The phone opens a **receiver** on your Wi‑Fi and asks the glasses (through the Mentra SDK) to **send live video** to that address.  
3. You see the stream in the app. Each incoming frame is checked for barcodes in the **guide region**.  
4. When the same code stays **stable** for a short moment, the app **freezes that frame**, reads the barcode (and label text only if you enabled OCR in Settings), and saves a **JPEG** plus a **database record** on the phone.  
5. The **stream keeps going** — capture does not pause WHIP for a separate glasses photo.

```mermaid
flowchart LR
    Glasses --> PhoneWiFi["Phone Wi-Fi"]
    PhoneWiFi --> LiveFrame["Live frame"]
    LiveFrame --> ReadCode["Read code"]
    ReadCode --> SaveJPEG["Save JPEG"]
```

Manual **Save** uses the same idea: snapshot the current frame while live view runs.

Nothing is uploaded by default. Deletes happen when you remove the app or clear data at the OS level.

## Technical version (short)

| Step | What happens |
|------|----------------|
| WHIP setup | `MentraSession` picks a LAN IP, starts `GStreamerWhipReceiver` + `WhipHeaderProxy`, builds `publicWhipURL`, calls `sdk.startStream(whipUrl:streamId:)`. |
| Frames | GStreamer appsink → `onFrameImage` → vertical flip (`GSCreateVerticallyFlippedCopy`) for upright UI/JPEG. |
| Live decode | `FrameScanDecoder.process` on a serial queue; Vision barcodes in ROI; optional throttled OCR if enabled. |
| Auto capture | Stable detection → `LabelSnapshotProcessor` on frozen `CGImage` → `LabelCaptureLibrary` / `LabelCaptureStore` (JPEG + SQLite). |
| Stop | `sdk.stopStream()`, tear down proxy/receiver, `frameScanDecoder.reset()`. |

Gallery mode is turned off for scanning (`setGalleryModeEnabled(false)`). Fill light and glasses display updates are optional UX around the same session.

**Not on the main path:** glasses JPEG webhook (`LocalPhotoWebhookReceiver.swift`), WHIP pause for hi-res photo, countdown capture — see [ROADMAP.md](https://github.com/mrdulasolutions/Mentra-Scanner/blob/main/ROADMAP.md).

## Sequence (Scan tab)

```
You → Start live → phone starts WHIP receiver → SDK tells glasses to publish
     → frames in → barcode/OCR logic → stable code → save JPEG + SQLite → toast/haptic
     (stream continues)
```

Full diagram and type list: [SDK.md](https://github.com/mrdulasolutions/Mentra-Scanner/blob/main/SDK.md) and [DEVELOPER.md](https://github.com/mrdulasolutions/Mentra-Scanner/blob/main/DEVELOPER.md).

Next: [[Build-your-own-app]] — how to reuse the bolt-ons in your app.
