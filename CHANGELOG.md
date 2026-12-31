# FPS Widget changelog

The current Store build is **1.0.5.0**. This history was reconstructed from the preserved version-specific release source folders and the original 1.0.5 changelog. Versions below refer to build snapshots; only the current Store release is confirmed here as published.

## 1.0.5.0 — December 30, 2026

- Expanded the rolling frame-data sample window from 1.25 seconds to 3 seconds to smooth brief gaps in the frame readings.
- Retained one-second display updates and ten-second inactivity hiding.
- Verified the genuine Store-signed build in Need for Speed Most Wanted: gameplay remained smooth during the reported test, with a stable 60 FPS segment and no observed flicker, frame-rate dropout or tearing. Results will vary with the game and system.

## 1.0.4.0

- Made the inactivity behavior automatic: a pinned widget minimizes after 10 seconds without valid frame data and restores when valid data returns.
- Removed the older “Hide numbers outside games” checkbox.
- Updated visibility handling when frame data becomes unavailable so the widget follows the inactivity rule.

## 1.0.3.0

- Changed frame capture to follow the active game process rather than capture every process.
- Reduced the priority of the background reader and capture process to reduce overhead.
- Improved capture recovery when frame data is missing or stale.
- Updated Store packaging to include the desktop frame-capture helper and native dependencies correctly.

## 1.0.2.0

- Changed the widget refresh interval from half a second to one second.
- Skipped redraws when the displayed readings and settings did not change.
- Avoided repeatedly applying unchanged Game Bar window display settings.
- Changed GPU-temperature polling so it is performed only when enabled.
- Updated the desktop reader and package version.

## 1.0.1.0

- Revised the Store package version. The preserved widget source shows no additional verified user-facing changes from 1.0.0.0.

## 1.0.0.0

- Initial FPS Widget for Xbox Game Bar on Windows: real game FPS, customizable text size, color, font and opacity, optional frame time, 1% low FPS and GPU temperature.
- Pinned readout with configurable appearance. Later builds improved performance, packaging, and automatic inactivity handling.

Click-through is controlled by Xbox Game Bar. FPS Widget does not provide a V-Sync control.

Copyright © 2026 Robert Tucker. All rights reserved.
