# WaybarWin

![Stars](https://img.shields.io/github/stars/NiriXD/WaybarWin?style=flat-square&color=FF8DA1&labelColor=1E1F28) ![Commit](https://img.shields.io/github/last-commit/NiriXD/WaybarWin?style=flat-square&color=FF8DA1&labelColor=1E1F28) ![OS](https://img.shields.io/badge/OS-Win10%2F11-1E1F28?style=flat-square) ![UI](https://img.shields.io/badge/UI-WPF%20%2B%20AppBar-1E1F28?style=flat-square)

A minimal, **Waybar**-inspired floating top status bar for Windows 10/11 compiled as a standalone native C# executable. Uses three clean, borderless floating islands (workspaces, active window title, and inline system telemetry) and registers as a native Win32 desktop AppBar (SHAppBarMessage) so **HyprlandWin** and maximized windows tile cleanly underneath without overlapping.

## Features
- **3-Island Wayland Layout:** Minimal #1E1F28 floating islands with Cascadia Mono / JetBrains Mono / Consolas typography and zero heavy inner box borders.
- **Native Desktop WorkArea Reservation (SHAppBarMessage):** Reserves top screen space cleanly (ABM_SETPOS) so **HyprlandWin** and standard Windows applications automatically tile below the bar.
- **Clickable Virtual Workspaces (1–5):** Switches native Windows 10/11 Virtual Desktops (Win + Ctrl + Left/Right) in one click.
- **Live Inline Telemetry:** Real-time active process/window title, CPU load, physical RAM usage, network status, and clickable 12h/24h clock.
- **Standalone & Self-Installing:** Includes an embedded high-DPI icon and automatically creates Desktop, Start Menu, and Startup shortcuts on first run.

## Installation

### Option 1: Download Standalone Executable
1. Download WaybarWin.exe from **Releases**.
2. Run WaybarWin.exe, it pins to the top of your screen, creates shortcuts, and runs silently in your system tray.

### Option 2: Build from Source
Compile WaybarWin.exe on any Windows 10/11 machine using the built-in .NET Framework C# compiler:

powershell
.\BuildWaybarWin.ps1


## Controls & Interactions

| Module | Action |
| :--- | :--- |
| **Workspace Numbers ([1]–5)** | Left-click to switch Windows Virtual Desktop |
| **CPU / MEM Stats** | Left-click to open Task Manager |
| **NET Status** | Left-click to open Windows Network Settings |
| **Clock** | Left-click to toggle 24h / 12h format |
| **Tray Icon** | Right-click to quit WaybarWin cleanly |

## Requirements
- Windows 10 (build 1803+) or Windows 11
- .NET Framework 4.x (pre-installed on Windows 10/11)
