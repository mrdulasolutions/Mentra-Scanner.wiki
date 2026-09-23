# New to Mentra

[[Home|Wiki home]] · Next: [[Using-the-app|Using the app]]

## What Mentra Live is

**Mentra Live** is smart glasses with a camera, Bluetooth, and Wi‑Fi. Your iPhone talks to the glasses over Bluetooth for pairing, settings, and control. For live video, the glasses publish a stream over your local network (WHIP/WebRTC) while the phone receives and shows it.

Official Mentra documentation for developers: [Bluetooth SDK overview](https://docs.mentraglass.com/bluetooth-sdk/overview).

## What Mentra Scanner is

**Mentra Scanner** is an iPhone app (iOS 16+) that:

- Pairs with Mentra Live over Bluetooth  
- Helps you put glasses and phone on the **same Wi‑Fi**  
- Shows **live video** from the glasses  
- Watches the video for **QR codes and shipping barcodes** inside an on-screen guide  
- When a code stays **steady**, saves a **frame from the stream** plus parsed fields locally (**JPEG + SQLite**)  
- Keeps a **Captures** history on the phone only  

You need a **real iPhone** (not the Simulator), **Xcode 15+**, glasses firmware aligned with **Mentra Bluetooth SDK 3.1.1+**, and a Wi‑Fi network where phone and glasses can reach each other.

## What it is not

- **Not** an official Mentra app or endorsed by Mentra  
- **Not** a cloud scanning service — nothing leaves your phone unless you add that  
- **Not** a “take a high-res photo from the glasses” product on the main Scan path; capture is from the **live stream**, and WHIP keeps running  
- **Not** Simulator-friendly for video — GStreamer WHIP receive needs a device  
- **Not** reading every word on a label by default — **label text (OCR)** is **off** until you turn it on in **Settings**  

## Where to go next

Operators: [[Using-the-app]].  
Developers: [[Running-the-project]], then [[How-scanning-works]] and [[Build-your-own-app]].

More in the repo [README](https://github.com/mrdulasolutions/Mentra-Scanner/blob/main/README.md).
