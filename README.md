# Prefetch View ++
**Windows Prefetch analyzer for Minecraft screenshares. Made by Senior.**

## Features
- Lists all `.pf` files with icon, path, run count and last run time
- Status for each program: **Signed**, **Fake Signature**, **Suspend** (unsigned), **Not Found**
- **Cheat** flag based on known cheat, injector and bypass tool file names
- **Check** flag for tools that need a closer look (IDEs, Regedit, System Informer, etc.)
- Left-click: loaded files, file details and execution history
- Right-click: **Copy Full Path**, **Scan String**, **Auto Scan Strings**
- String scan supports ASCII and UTF-16. Auto Scan also checks Base64, reversed and single-byte XOR strings
- Shows **System Boot Time** and the latest deleted Prefetch file (from the USN Journal)
- Search, filters and time sorting

## Built with
C++17, with an HTML/CSS/JavaScript interface running on Microsoft WebView2.

## Requirements
- Windows 10 / 11 (64-bit)
- Run as Administrator
- WebView2 Runtime (preinstalled on most systems)
- No .NET or Visual C++ Redistributable needed

## How to use
1. Download and extract the ZIP.
2. Run `Prefetch View ++.exe` and accept the Administrator prompt.
3. Wait for the scan, then click or right-click any entry.

## Important
- Results are **hints, not proof**. Do not ban anyone based on this tool alone.
- Renamed or obfuscated cheats may not be detected, and false positives are possible.
- Prefetch mostly records files loaded in the first seconds of a program's launch, so later DLL injections may not appear.
- The exe is not code-signed, so Windows SmartScreen may show a warning.

## Community
Discord: https://discord.gg/sRC7tphhMH
Developer: **Senior** (Discord ID: `srsser`)
