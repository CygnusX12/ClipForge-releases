# ClipForge

A fast clip editor for game recordings: cut a timeline, add subtitles, zooms, text and blur, and export a file that
fits Discord's 20 MB limit at the best quality that fits. Includes a Claude assistant that edits on command (bring
your own Claude API key).

## Install

1. Download **Install-ClipForge.cmd** from the [latest release](https://github.com/CygnusX12/ClipForge-releases/releases/latest).
2. Double-click it. If Windows asks whether to run it, choose *More info* / *Run anyway*.

It installs ClipForge for your Windows user (no admin rights), plus what it needs through winget if missing
(.NET 10 desktop runtime, ffmpeg), and puts ClipForge on your desktop. On first launch it asks where your clips are
and where to save projects.

ClipForge updates itself: when a new version is out, it installs it the next time you open the app.

Requirements: Windows 10 or 11 (64-bit). Subtitles use the Whisper speech model (1.6 GB, downloaded on first use).
The Claude tab needs your own key from console.anthropic.com and costs money per request (there is a monthly limit
in the tab).
