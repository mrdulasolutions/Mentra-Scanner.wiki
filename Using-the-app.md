# Using the app

[[New-to-Mentra|New to Mentra]] · [[Home|Wiki home]] · Next: [[Running-the-project|Running the project]]

This page is for day-to-day use. No code names required.

## Before you start

- Install **Mentra Scanner** on your iPhone (Xcode, TestFlight, or your MDM flow).  
- Charge the glasses and have **Mentra Live** firmware that matches the app’s Mentra SDK expectations (3.1.1+).  
- Plan to use the **same Wi‑Fi** as the phone, on a network that lets the two devices talk (some guest or isolated networks block this).

## Connect

1. Open the app and go to **Connect**.  
2. Pair your glasses when prompted. Bluetooth permission is required.  
3. The app can remember your last device for the next session.

If pairing fails, check Bluetooth, proximity, and that no other app is holding the glasses connection.

## Wi‑Fi

1. Open **Settings → Wi‑Fi**.  
2. Scan or enter the network the phone should share with the glasses.  
3. Wait until you see the **green match banner** — that means the phone’s current SSID matches what the glasses are using.

The app may ask for **location** permission so it can read the phone’s Wi‑Fi name (Apple requirement for SSID). Local network access is used for the video path.

## Scan

1. Open **Scan** and tap **Start** for live view. Give it a few seconds for video to appear.  
2. Aim a QR code or barcode inside the **on-screen guide**.  
3. Hold steady. When the code is stable long enough, the app **captures automatically** — you’ll get a toast and a haptic.  
4. **Save** grabs the current frame by hand without stopping live view.  
5. **Clear** only clears the on-screen preview; saved items stay in **Captures**.  
6. The toolbar **fill-light** toggle drives the glasses RGB LED when supported.

**Stop** ends live view and tears down the stream.

## Captures

Open **Captures** to browse saved shots. Each entry has the image and parsed barcode (and label fields if you enabled OCR). Data lives on the phone under the app’s storage; deleting the app removes it.

## Settings worth knowing

- **Label text (OCR)** — off by default. Turn on if you need printed text on the label, not just the barcode.  
- **Advanced** — developer-oriented WHIP controls; most operators can ignore this.

## Troubleshooting (quick)

| Symptom | Things to try |
|--------|----------------|
| No video after Start | Same Wi‑Fi banner green? Wait ~5s. Move closer to router. |
| Never auto-captures | Code fully inside guide? Hold still longer. |
| Wi‑Fi won’t match | Re-provision SSID/password; confirm phone isn’t on VPN-only path. |

Developers: [[Running-the-project]] and [DEVELOPER.md](https://github.com/mrdulasolutions/Mentra-Scanner/blob/main/DEVELOPER.md) (device logs, Vision probes).
