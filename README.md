<div align="center">

<img src="docs/images/banner.png" width="760" alt="VantaShot — Screenshots and screen recording for macOS" />

Screenshots, screen recording, annotation, and on-device **Arabic and English OCR** for macOS.
Capture, annotate, pin, or copy. Your captures stay on your Mac.

[العربية](README.ar.md) · [Website](https://khaled1174.github.io/VantaShot/)

**[Download on the Mac App Store](https://apps.apple.com/app/id6829191421?mt=12)**
&nbsp;·&nbsp;
[What's new](CHANGELOG.md)

</div>

![VantaShot on macOS](docs/images/hero-desktop.png)

## Download

**[Get VantaShot on the Mac App Store](https://apps.apple.com/app/id6829191421?mt=12)**.
The current Mac App Store release is **1.4.3**, published November 26, 2026.

**Requirements:** macOS 13 Ventura or later and a Mac with Apple silicon (M1 or later).

Install from the App Store, then open VantaShot from Applications. The older
[direct-download releases](https://github.com/khaled1174/VantaShot/releases) are
kept for reference; the latest GitHub DMG is 1.3.1 and is not the current Store release.

### Permissions

macOS asks for these the first time you use each feature. You can also turn them
on from VantaShot **Settings → Permissions and About**.

| Permission | Needed for |
| --- | --- |
| Screen Recording | All screenshots and screen recordings |
| Microphone | Voiceover in video recordings (optional) |

After you turn on Screen Recording, macOS may ask you to quit and reopen VantaShot.

## Features

- **Smart Capture:** select an area, then choose area, window, full screen, scrolling,
  text, or recording from one bar.
- **Area, Window, and Full Screen** capture, plus a self-timer and "capture the
  previous area again".
- **Manual scrolling capture** for long pages: scroll, add frames, and finish the stitched image.
- **Arabic and English OCR:** extract and copy text on your Mac, with recognition languages selected by name.
- **MP4 video and GIF recording:** optional microphone, system audio, and cursor. MP4 offers Balanced or High quality and native pixel dimensions.
- **Editor** with arrows, shapes, text, highlighter, numbered steps, pixelate,
  redact, spotlight, and crop. Arabic-capable annotation fonts appear first in the font list; unsaved edits are protected before replacing an image.
- **Capture cards:** every capture stays on screen until you close it, so you can
  take several and use each one where you need it.
- **History** of recent captures with search, filters, Select All, bulk delete, and Empty Trash.
- **Pins:** keep a screenshot floating above other windows.

The app interface is in English. Arabic text recognition and Arabic annotation fonts are supported.
The Store edition uses manual scrolling and does not include the recording keystroke overlay.

## How it looks

Pick the capture mode from one bar — no need to remember a shortcut first.

![VantaShot capture bar](docs/images/capture-overlay.png)

A magnifier and a live `W × H` readout, so the crop is exactly the crop you meant.

![Precise selection](docs/images/precision-loupe.png)

Recent captures, history, editor, and a desktop-icon toggle, one click from the menu bar.

![VantaShot panel](docs/images/panel.png)

## Updates

See [CHANGELOG.md](CHANGELOG.md) for release notes. Install current updates through the
[Mac App Store](https://apps.apple.com/app/id6829191421?mt=12).
For help, visit [Support](https://khaled1174.github.io/VantaShot/support/).

## License

VantaShot is free to download and use, with no account and no subscription.

Copyright © 2026 Khaled Almkhlfi. All rights reserved.

You may download and use the official VantaShot releases. The source code is
published for reference only. You may not copy, modify, or redistribute it without
written permission. See [LICENSE](LICENSE).

---

## For developers: build from source

Building from source needs Xcode with Swift 5.9 or newer and the command line tools.

```bash
git clone https://github.com/khaled1174/VantaShot.git
cd VantaShot
swift build
swift test
bash bundle-app.sh   # writes dist/VantaShot.app
```

`bundle-app.sh` signs with a Developer ID or Apple Development identity if one is in
your Keychain, otherwise with an ad-hoc signature. Notarized releases are made with
`script/notarize_release.sh`. See [NOTARIZATION.md](NOTARIZATION.md).

Manual checks are in [Tests/ManualAcceptance.md](Tests/ManualAcceptance.md) and
[Tests/ManualShortcutsAcceptance.md](Tests/ManualShortcutsAcceptance.md).
