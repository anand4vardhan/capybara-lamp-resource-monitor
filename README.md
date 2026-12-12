# Capybara Lamp — Desktop Clock, System Monitor & Interactive Pet

A lightweight, standalone Windows desktop widget modeled after a glowing capybara nightlight clock. Built with C# and WPF (.NET Framework), it sits on your desktop showing the time, monitoring CPU and RAM usage, and reacting when you interact with it.

## Features

- **Digital Clock & Capybara Song Alarm**
  - Displays local time (`12h` / `24h` toggle) on the capybara's belly screen.
  - Built-in synthesized **Capybara Song** alarm tone (`assets/capybara_alarm.wav`) with Snooze (`5m`), Dismiss, daily repeat, and custom `.wav` support.
- **Live CPU & RAM Analyzer with Red Glow Alert**
  - Monitors total CPU %, physical RAM usage, and per-process CPU/memory usage.
  - Smoothly turns the capybara lamp **glowing red** when a process exceeds the configurable CPU threshold (default `30%`) or total CPU exceeds `80%`.
  - Clicking **CPU** or **RAM** opens a scrollable list of all running processes sorted in **descending order**, with one-click **Kill** confirmation.
- **Interactive Capybara Pet**
  - Smiling open-eyed face with natural idle blinks.
  - Dragging the capybara across the desktop makes it **blink**, **wave its paws**, and **giggle** with synthesized audio.
- **Desktop Widget & Background Mode**
  - Compact, scalable widget with a bottom control dock (`CPU`, `RAM`, `Alarm`, `Settings`, `Dim`, `Guide`, `Kill`).
  - Launches with a Feature Guide menu and continues running quietly on the desktop and in the System Tray when closed.
  - Global hotkey **`Ctrl + Alt + K`** immediately terminates the app from anywhere.

## Project Structure

- `CapybaraLamp.exe` — Standalone compiled Windows desktop application
- `build.ps1` — PowerShell build script using Windows `csc.exe` (generates and embeds `assets/capybara.ico` and `assets/app.manifest`)
- `src/` — C# source files (`Program.cs`, `CapybaraLampWindow.cs`, `SevenSegmentClock.cs`, `DrawerPanels.cs`, `GuideMenuWindow.cs`, `SystemMonitor.cs`, `AlarmManager.cs`, `CapybaraAudio.cs`, `IconGenerator.cs`)
- `assets/` — App icon (`capybara.ico`), DPI manifest (`app.manifest`), and generated audio (`capybara_alarm.wav`)

## Build & Run

Requires Windows with .NET Framework 4.x (`csc.exe` included with Windows; no external SDKs or packages required).

```powershell
# Compile CapybaraLamp.exe with embedded icon and DPI manifest
powershell -ExecutionPolicy Bypass -File .\build.ps1

# Launch the desktop widget
.\CapybaraLamp.exe
```
