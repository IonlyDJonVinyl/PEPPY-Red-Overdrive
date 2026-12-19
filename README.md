# PEPPY Red Overdrive

A VST3 and standalone overdrive effect for Windows and macOS, modelled after the classic FL Studio Fruity Blood Overdrive sound and control layout. Part of the PEPPY plugin family. Until version 1.3.0 it was called PEPPY Blood Overdrive.

![PEPPY Red Overdrive](https://peppymakesmusic.com/projects/peppy-red-overdrive.png)

## Download

Get the latest Windows x64 or macOS Universal build from the [Releases](https://github.com/IonlyDJonVinyl/PEPPY-Red-Overdrive/releases/latest) page. Each ZIP contains the VST3 bundle and a standalone application.

## Installation

**Windows**

1. Extract the Windows ZIP.
2. Copy the complete `PEPPY Red Overdrive.vst3` folder to `C:\Program Files\Common Files\VST3\` (or your user VST3 folder) and rescan plugins in your DAW.
3. Or run `PEPPY Red Overdrive.exe` to use it standalone.

**macOS** (Apple silicon and Intel)

1. Extract the macOS ZIP.
2. Copy `PEPPY Red Overdrive.vst3` to `~/Library/Audio/Plug-Ins/VST3/` and rescan plugins in your DAW.
3. Or open `PEPPY Red Overdrive.app` to use it standalone.

The macOS build is ad-hoc signed and not notarized. The first time, right-click the app and choose Open.

## Controls

- **PRE BAND** sets the low-cut amount before the drive stage.
- **COLOR** shapes the tone of the driven signal.
- **PRE AMP** sets the drive amount; the **x100** switch adds the high-gain range.
- **POST FILTER** smooths the output.
- **POST GAIN** sets the output level.

Drag a knob vertically to change it. Double-click keeps the value; right-click a knob for Reset. Right-click the background for themes, the background picture (PEPPY logo or the original lightning bolt) and **Check for updates**.

The plug-in checks this repository for a newer release once per session, when its window first opens.

## Compatibility

- Windows x64 and macOS Universal, VST3 and standalone (44.1–192 kHz).
- Plug-in ID is the same as PEPPY Blood Overdrive, so existing projects keep loading. Remove `PEPPY Blood Overdrive.vst3` when you install this version.
- This independent project is not affiliated with or endorsed by Image-Line.