# Capybara Lamp — Desktop Clock, CPU/RAM Monitor & Interactive Pet

A lightweight, standalone Windows desktop widget modeled after a glowing capybara nightlight lamp. Built with C# and WPF (.NET Framework), it sits on your desktop showing the time, monitoring CPU and RAM usage, and reacting playfully when you interact with it.

## Features

- **Digital Clock & Capybara Song Alarm**
  - Displays local time (`12h` / `24h` toggle) in clean plain text on the capybara's belly screen.
  - Dedicated **Set Alarm** button with hour/minute/AM-PM pickers, quick presets (`Now+1m`, `Now+5m`), Snooze (`5m`), Dismiss, daily repeat, and custom `.wav` support.
  - Built-in synthesized **Capybara Song** alarm tone (`assets/capybara_alarm.wav`).

- **Live CPU & RAM Analyzer with Red Glow Alert**
  - Continuously monitors total CPU %, physical RAM usage, and per-process resource consumption.
  - Smoothly turns the capybara lamp **glowing red** when a single process exceeds the configurable CPU threshold (default `30%`) or total CPU exceeds `80%`.
  - Clicking **CPU** or **RAM** displays every running accessible process sorted in **descending order**, with a **Kill** button on each row.

- **Interactive Capybara Pet**
  - Clean, smiling, open-eyed face with natural idle blinks.
  - **Drag** the capybara anywhere on your desktop (silently) and it looks and waves its paw in the direction you move it.
  - **Double-tap its face** for a happy giggling face animation, waving paws, and a gentle childish giggle sound.

- **Smart Desktop Widget & Background Mode**
  - Auto-positions its companion panel to the **left** or **right** of the widget based on available desktop space.
  - Compact bottom control dock (`CPU`, `RAM`, `Set Alarm`, `Settings`, `Zz` Dim, `?` Guide, `✕` Kill).
  - Opens with a Feature Guide menu and runs quietly on the desktop and in the System Tray when closed.
  - Global hotkey **`Ctrl + Alt + K`** terminates the app from anywhere.

## Quick Start

1. Download or run **`CapybaraLamp.exe`** directly on Windows (`.NET Framework 4.x` built into Windows — no extra runtime installation needed).
2. Close the startup Feature Guide menu to keep Capybara running on your desktop and System Tray.
3. Press **`Ctrl + Alt + K`** anytime (or click `✕`) to exit.

## Building from Source

```powershell
# Compile CapybaraLamp.exe with embedded icon and Per-Monitor DPI manifest
powershell -ExecutionPolicy Bypass -File .\build.ps1

# Run self-test verification
.\CapybaraLamp.exe --self-test
```
