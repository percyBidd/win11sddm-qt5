# win11sddm-qt5

A **Qt5 port** of [abhinand128's win11sddm](https://github.com/abhinand128/win11sddm) SDDM theme - a modern Windows 11-inspired login screen with glassmorphism, dynamic accent-color extraction, and smooth transitions.

The upstream theme targets **Qt6** (it uses `QtQuick.Effects` / `MultiEffect`). This fork ports it to **Qt5** for systems running SDDM built against Qt5, where `MultiEffect` is unavailable.

![Lock Screen](screenshot.png)

## What changed in this Qt5 port
- `Qt6.MultiEffect` -> **`FastBlur`** (`QtGraphicalEffects`) for the glass blur.
- Default `fontFamily` set to **Inter**.
- Power/session controls drawn with **Unicode glyphs** (no icon-font asset required).
- Otherwise faithful to upstream's layout, config keys, and behavior.

All credit for the original design goes to **abhinand128**. Released under the same **MIT License** (see `LICENSE`); port modifications Copyright (c) 2026 percy.

## Requirements
- SDDM
- **Qt5** with QtQuick, QtQuick.Controls, QtQuick.Layouts, QtGraphicalEffects

## Install
```bash
sudo cp -r . /usr/share/sddm/themes/win11sddm-qt5
```
Then enable it:
```ini
# /etc/sddm.conf  (or a file in /etc/sddm.conf.d/)
[Theme]
Current=win11sddm-qt5
```
(Or run `sudo ./install.sh`.)

## Configure (`theme.conf`)
- `accentColor` - manual accent (used when `autoColor=false`)
- `autoColor` - extract accent from the wallpaper
- `use24HourClock` - 12h/24h toggle
- `fontFamily` / `fontSize`

## Acknowledgements
Upstream: [abhinand128/win11sddm](https://github.com/abhinand128/win11sddm) - thank you.
