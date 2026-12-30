# Hey, I'm placson07 👋

I build small, free, open-source Windows tools that stay out of your way.

## [SnipDog](https://github.com/placson07/snipdog) · A Windows screenshot tool in ~236 KB

Capture screenshots, record & trim video clips, annotate images, stitch scrolling pages, and extract text offline. All in a single executable.

**No installer. No admin rights. No telemetry. No cloud uploads.**

[![Latest Release](https://img.shields.io/github/v/release/placson07/snipdog?label=Latest&color=1d4ed8&style=flat-square)](https://github.com/placson07/snipdog/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-15803d?style=flat-square)](https://github.com/placson07/snipdog/blob/main/LICENSE)

**[Download SnipDog →](https://github.com/placson07/snipdog/releases/latest)** · [View repository](https://github.com/placson07/snipdog)

### From 51 MB to ~236 KB

I rewrote SnipDog from Python and PySide6 to C# and .NET Framework 4.8. Here's what changed.

| | Original | Rewrite |
|---|---|---|
| Stack | Python + PySide6 | C# + WinForms |
| App size | 51 MB | **~236 KB** |
| Files | 30 | **1 executable** |
| Idle RAM (working set) | 63.4 MB | **2.4 MB** |

### What it does

- **Capture and paste** · Snips automatically copy to your clipboard as bitmap and lossless PNG. Press `Ctrl+V` without losing focus.
- **Scrolling capture** · `Alt+Shift+W` stitches long pages while keeping sticky headers and footers just once.
- **Video recording & trim** · `Alt+Shift+R` records silent H.264 MP4 clips with a built-in preview & trim window.
- **Offline OCR** · `Ctrl+Shift+O` extracts text locally using Windows OCR.
- **Annotations** · Arrows, boxes, ovals, numbered steps, highlighter (with opacity), text, crop, eyedropper, and undo/redo.
- **Themes** · System, Light and Dark.

### Built for transparency

- 82 automated tests
- SHA-256 checksums for download verification
- Free and open source under the [MIT License](https://github.com/placson07/snipdog/blob/main/LICENSE)

---

### Tools & Stack

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![.NET Framework](https://img.shields.io/badge/.NET_Framework_4.8-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Windows](https://img.shields.io/badge/Windows_10%2F11-0078D4?style=flat-square&logo=windows&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

---

Everything I publish here stays free and open source.

If my tools save you time, you can [buy me a coffee on Ko-fi](https://ko-fi.com/placson07). ☕