# FPS Widget for Windows 11

**Your frame rate, right where you want it.**

FPS Widget displays the actual frame rate of a supported game in a customizable Xbox Game Bar widget. Pin the readout where you prefer, keep playing, and check FPS at a glance.

**[Get FPS Widget on the Microsoft Store](https://apps.microsoft.com/detail/9NLMCLS5XB98?cid=github_fpswidget_showcase)** · [Version history](CHANGELOG.md)

## Watch the demonstrations

[![Watch the full FPS Widget demo](https://i.ytimg.com/vi/1XaH5-YWj5I/hqdefault.jpg)](https://youtu.be/1XaH5-YWj5I)

- [Full demonstration](https://youtu.be/1XaH5-YWj5I) — real gameplay, settings and the configurable FPS readout.
- [Quick overview on YouTube Shorts](https://youtube.com/shorts/wdkPnlIXN5I) — live gameplay with the enlarged readout and a quick settings walkthrough.

The footage shows the real application in use. The magnified readout in the Short is enlarged for readability, not a different or simulated measurement.

## Features

- Live FPS measured using Windows graphics presentation events.
- Pin and reposition the widget using Xbox Game Bar.
- Customize text size, text color, font and opacity.
- Optional frame time, 1% low FPS and GPU temperature.
- The widget automatically hides after 10 seconds without valid frame data when pinned, and restores when valid data returns.
- Updated frame-data sampling and efficient display refresh in version 1.0.5.0.

## Requirements

- Windows 11, x64 PC.
- Xbox Game Bar installed and available.
- Windows performance-monitoring access for graphics presentation events.
- A supported running game that produces usable frame data. GPU temperature is shown only if the optional reading is available.

## Install and get started

1. Install [FPS Widget from the Microsoft Store](https://apps.microsoft.com/detail/9NLMCLS5XB98?cid=github_fpswidget_showcase).
2. Press **Windows + G** to open Xbox Game Bar.
3. Select **FPS Widget** from the widget menu.
4. Position and resize the widget where you want the frame-rate readout to appear.
5. Select the **pin** in the widget header so the readout stays visible while playing.
6. Start a supported game. The widget displays live FPS when frame data becomes available.

Use Xbox Game Bar's own click-through control if you want the pinned widget not to intercept pointer input. The outer Game Bar window and its controls are managed by Game Bar.

## Customize the readout

Open Xbox Game Bar and select the **settings gear** on FPS Widget. Make the widget large enough to see all the options, if needed.

| Setting | What it does |
| --- | --- |
| Text size | Adjust the size of the FPS readout. |
| Text color | Choose white, green, yellow, cyan, red, orange or purple. |
| Font | Choose Segoe UI, Arial, Bahnschrift, Consolas or Verdana. |
| Text opacity | Adjust the transparency of the text. |
| Frame time | Show an additional frame-time reading in milliseconds when available. |
| 1% low FPS | Show an additional metric for the lower-performing frames when available. |
| GPU temperature | Show GPU temperature when supported and available. |

Choose **Done** to close the settings panel. Appearance preferences are remembered by the widget.

## What the readings mean

- **FPS:** frames per second measured from the active game.
- **Frame time:** the time associated with a game frame; lower values generally indicate faster rendering.
- **1% low FPS:** a lower-frame-rate metric that helps characterize brief performance drops.
- **GPU temperature:** optional sensor reading, subject to hardware and driver support.

Version 1.0.5.0 uses a three-second rolling window of frame data with one-second display updates to smooth brief data gaps. If valid frame data stops, the pinned widget automatically hides after 10 seconds. It returns when data becomes available again. It does not generate extra frames, change V-Sync, or guarantee higher game performance.

## Troubleshooting

- **Waiting for game / no FPS:** Start a supported game and give the reader time to receive frame data. Confirm Xbox Game Bar is installed and the widget is pinned.
- **Performance-monitoring access required:** The Game Bar Performance FPS access prompt can grant access when available. Alternatively, an administrator can add your Windows user account to the **Performance Log Users** group. Sign out and back in, or restart Windows after changing group membership. FPS Widget does not change these permissions automatically.
- **Readout hides outside games:** This is expected in the current version. It returns when valid game frame data resumes.
- **GPU temperature unavailable:** Confirm the option is selected; not every configuration provides a usable temperature sensor.
- **Pointer input or border:** Game Bar controls pinning, click-through, and its own window frame.

## Version history — current release 1.0.5.0

| Version | Changes |
| --- | --- |
| **1.0.5.0** | Expanded frame sampling from 1.25 to 3 seconds for smoother readings. Retained one-second refresh and ten-second automatic hiding. |
| 1.0.4.0 | Automatic hide after 10 seconds without valid frames; restores when valid frames return. Removed the manual hide option. |
| 1.0.3.0 | Focused capture on the active game process, reduced background capture priority, improved recovery after stale or missing frame data, and corrected Store packaging dependencies. |
| 1.0.2.0 | Reduced redundant redraws, updated the display once per second, and limited GPU temperature polling to when enabled. |
| 1.0.1.0 | Store package version update; no other user-facing change verified. |
| 1.0.0.0 | Initial release: live game FPS, customizable pinned widget, and optional frame time, 1% low FPS and GPU temperature. |

[Read the complete changelog](CHANGELOG.md) for additional details on each build.

## Updates and support

- [Release history and changelog](CHANGELOG.md)
- [Robert Tucker's YouTube channel](https://www.youtube.com/@roberttucker9675)
- [Join the Discord support community](https://discord.gg/eAJXY3XXMe)
- [Report an issue](https://github.com/robertemerytucker8825/fps-widget-showcase/issues). Include your Windows version, application version, game, and steps to reproduce. Remove private account details from screenshots.

FPS Widget is independent software by Robert Tucker. It is not affiliated with, endorsed by, or sponsored by Microsoft or the game publisher. Microsoft and Xbox are trademarks of their respective owners. Gameplay footage was recorded for demonstration.

This repository is the public product showcase and documentation. Application source code, installers, signing materials and private build files are not included. The Microsoft Store is the installation source.

Copyright © 2026 Robert Tucker. All rights reserved.
