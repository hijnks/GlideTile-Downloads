<img src="icon.svg" width="128" alt="GlideTile icon">

# GlideTile

A free menu bar app that snaps Mac windows into place. Hold Fn, swipe with two fingers, done. For macOS 14 or later, on Apple silicon and Intel Macs.

**GlideTile 1.0 is coming soon.** It will be on the [Releases page](https://github.com/hijnks/GlideTile-Downloads/releases).

This repository holds the downloads only. More at [hijnks.xyz](https://hijnks.xyz).

## Opening it the first time

GlideTile isn’t registered with Apple, so your Mac blocks it once.

1. Open the downloaded file and drag GlideTile to Applications.
2. Open GlideTile. Your Mac says “GlideTile.app” Not Opened. Click **Done**, not the blue Move to Trash button.
3. In **System Settings > Privacy & Security**, scroll down and click **Open Anyway**. The button is there for about an hour.

## Letting it move windows

GlideTile needs one permission, in **System Settings > Privacy & Security**. Its name depends on your macOS version:

| macOS | Permission |
| --- | --- |
| 27.3 or later | System & App Protection Override. Add GlideTile, then choose **Bypass System Protections**. |
| 27 to 27.2 | Device Control and Data Access |
| 14 to 26 | Accessibility |

The permission is broad, and your Mac will say so. GlideTile uses it only to notice swipes and to read and move windows. It collects no data and doesn’t connect to the internet.
