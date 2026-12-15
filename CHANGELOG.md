# Changelog

## v0.7.1 · 2026-12-15

- Fixed AppImage startup on Ubuntu 22.04. The package includes a matching glibc loader and C++ runtime for older Linux systems, and CI checks that the main window opens on Ubuntu 22.04.

## v0.7 · 2026-12-15

- Expanded realme / OPPO Link support for **realme Buds Air6, Air6 Pro, Air7, and Air7 Pro**. Kalm can switch noise modes and read battery and firmware information. The Air7 series also has ANC intensity controls. EQ presets, Game Mode, Wearing Detection, and Earbud Finder are available when the device reports the corresponding capability.
- Added Nothing and CMF earbuds support, including CMF Buds 2 and Buds 2 Plus.
- Added **3-band Custom EQ for compatible Nothing / CMF models**. Bass, Mid, and Treble can each be adjusted from −6 to +6 dB. Compatible models also gain Ultra Bass and Spatial Audio controls.
- Fixed per-earbud ringing on Nothing and CMF devices by correcting the left and right IDs and spacing the commands.
- Added a Ukrainian interface translation.
