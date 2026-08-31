# Link to Pane

**Link to Windows is for Windows. On Mac, that's a pain.**

Link to Pane is a native macOS app that connects your Android phone to your Mac over the same encrypted cloud relay Microsoft built for Phone Link.

[Website](https://link-to-pane.com) · [Changelog](https://link-to-pane.com/changelog) · [Buy a license](https://link-to-pane.com/account) · [Support](https://t.me/ltp_support)

[![Latest release](https://img.shields.io/github/v/release/ZonD80/link-to-pane)](https://github.com/ZonD80/link-to-pane/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ZonD80/link-to-pane/total)](https://github.com/ZonD80/link-to-pane/releases/latest)

This repository hosts **release binaries** (macOS DMG and optional Android companion APK). It is not the source tree.

## Download

| Platform | Get it |
| --- | --- |
| **macOS** (Apple Silicon and Intel) | [Latest DMG](https://github.com/ZonD80/link-to-pane/releases/latest) |
| **Android companion** (file transfers) | [Google Play](https://play.google.com/store/apps/details?id=com.aengix.ltp.android) or [APK from Releases](https://github.com/ZonD80/link-to-pane/releases/latest) |

You also need [Link to Windows](https://play.google.com/store/apps/details?id=com.microsoft.appmanager) on the phone (often preinstalled).

15 days free · full features · no credit card required.

## Features

- **Telemetry** — live battery, signal, and connection health in the app and menu bar
- **Universal clipboard** — text and images both ways, automatically
- **Media controls** — play, pause, and skip from the keyboard, menu bar, and Media Remote
- **Notifications** — Android alerts on your Mac, with history, per-app mute, and copy-code for OTPs
- **Photo library** — browse Camera and Screenshots; drag to Finder for an optimized image
- **File transfers** — send originals over Wi‑Fi with the companion app (Mac ↔ phone)
- **Contacts sync** — access your phone contacts on Mac, integrated with other Mac apps like Mail or iCloud

Clipboard, notifications, media, telemetry, and photos use Microsoft's encrypted relay — not our servers. File transfers run on your local Wi‑Fi once the devices are paired.

## Setup

1. Install [Link to Windows](https://play.google.com/store/apps/details?id=com.microsoft.appmanager) on Android, or open it if it is already on the phone.
2. Open Link to Pane on the Mac and sign in with your Microsoft account. Tokens stay in macOS Keychain.
3. Scan the QR code in Link to Pane with Link to Windows, and sign in on the phone with the **same** Microsoft account.

Clipboard, notifications, media controls, telemetry, photo library, and file transfers become available as soon as the phone connects.

For Wi‑Fi file transfers, also install the [Android companion](https://play.google.com/store/apps/details?id=com.aengix.ltp.android). Files land in `Download/LTP` on Android and `Downloads/LTP` on Mac.

## Requirements

- **Mac:** macOS 13 or later (universal build: Apple Silicon and Intel)
- **Phone:** Android with Link to Windows (Phone Link)
- Pairing works the same way as Phone Link on Windows

Clipboard sync depends on Microsoft's Link to Windows app **and** OEM clipboard support on the phone. Brands that ship a Link to Windows copy-and-paste integration are the most likely to work:

- **Samsung** — best-supported path
- Honor
- OnePlus, Oppo, Realme
- Vivo

Stock Android phones such as **Google Pixel** can usually pair and stay connected, but clipboard sync typically does not work. Support also varies by model and Link to Windows version.

Notifications and media controls need **notification access** for Link to Windows on Android (Settings → Special app access → Notification access).

## Pricing

Honest shareware. €9.99 excl. VAT, one-time purchase, lifetime updates.

- 15-day trial with every feature unlocked; no credit card
- After the trial the app **keeps working in full**; it only reminds you to buy (on launch, and weekly if it stays open)
- License is tied to your Google account — reinstall or new Mac, sign in and you are licensed

Buy at [link-to-pane.com/account](https://link-to-pane.com/account).

## Privacy

- Clipboard content never passes through AENGIX servers; it uses Microsoft's encrypted cloud relay
- Microsoft account tokens live in macOS Keychain with device-only access
- For website licenses we only keep your Google account and payment status

Details: [Privacy](https://link-to-pane.com/privacy) · [Terms](https://link-to-pane.com/terms)

## Links

- [link-to-pane.com](https://link-to-pane.com)
- [Changelog](https://link-to-pane.com/changelog)
- [How it was built](https://link-to-pane.com/from-pain-to-pane)
- [Protocol documentation](https://github.com/ZonD80/msft-phone-link-docs)
- [Telegram support](https://t.me/ltp_support)

## Disclaimer

Link to Pane is developed independently by [AENGIX S.L.](https://aengix.com). It interoperates with Microsoft's Link to Windows / Phone Link infrastructure but is **not affiliated with, endorsed by, or sponsored by Microsoft Corporation**.

Windows, Link to Windows, and Phone Link are trademarks of Microsoft Corporation.

This product is provided “as is” without warranty. Microsoft may change the undocumented services this app relies on without notice.
