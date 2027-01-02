# Document Suite Changelog

All notable release notes for **Document Suite** (Android, Windows, and Linux).

## v1.2.1

_Released: 2027-01-02_

# Document Suite v1.2.1

**Release Date:** January 2, 2027  
**Downloads & Checksums:** [https://document-suite.github.io/document-suite-releases/](https://document-suite.github.io/document-suite-releases/)

Document Suite **v1.2.1** is a mobile usability and layout polish release improving one-handed navigation and compact screen readability on Android.

---

### Mobile UI & Navigation Improvements
- **Floating Circular Workspace Launcher:** Replaces the crowded bottom navigation bar on mobile viewports (< 640dp) with a bottom-center circular orb that opens a frosted-glass workspace pod with Android back-button dismissal, keyboard auto-hide, and haptic feedback — reclaiming vertical screen height across every tool.
- **Offline Calendar Compact Layout:** Fixes the Today button right-edge clipping on narrow phone screens by moving it into the action bar alongside New Event, and switches mobile day cells to compact tiles with clean festival/event indicator dots so the full month grid stays legible without truncation.
- **Mobile Header Polish:** Tightens top-bar action spacing so the offline hardware tier indicator displays without clipping.

---

## Verification
Verify downloaded binaries against SHA256SUMS.txt:
```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

## v1.2.0

_Released: 2027-01-01_

# Document Suite v1.2.0

**Release Date:** January 2, 2027  
**Downloads & Checksums:** [https://document-suite.github.io/document-suite-releases/](https://document-suite.github.io/document-suite-releases/)

Document Suite **v1.2.0** introduces **Quick Writer Studio**, **Direct Print Terminal**, **26-format Image Converter with bidirectional SVG & Exam Photo Prep**, **PDF Compare / Sign / KYC Watermark / Batch Unlock**, **Offline Calendar**, **Precision Stopwatch & Focus Timer**, and **10 seasonal & festival themes with procedural lo-fi ambience**.

---

## Highlights

### Quick Writer Studio (`Ctrl+6`) & Direct Print Terminal
- **Word-Style Rich Authoring:** Offline Markdown & TXT studio with live paper preview, 12 document designs, custom font sizes/colors/highlights, and auto-collapsing sidebar.
- **Tables, Images & Hyperlinks:** Visual table builder, Word-style image insertion with click-to-select, handle resizing, and pixel-accurate X/Y positioning, clickable hyperlinks, and nested `Tab`/`Shift+Tab` indentation.
- **Microsoft Word Shortcuts & Helpers:** `Ctrl+L/E/R/J` alignment, `Ctrl+K` hyperlink insert, `Ctrl+H` Find & Replace, case cycling, stats dialog, compact grammar/mistake helper, and SQLite-backed draft pinning/renaming.
- **Pure-Dart Export & Direct Print:** Export styled `.docx` and `.pdf` offline, or print straight to physical printers via the **Direct Print Terminal** (`Ctrl+P`) with live preview.

### Image Converter Studio — 26 Offline Formats & Exam Photo Prep (`Ctrl+2`)
- **26 Supported Formats:** Native HEIC/AVIF/JXL/JP2 bridge plus QOI, JPEG 4:4:4, PNG Max, Multi-Size ICO/CUR, PVR, HDR, Farbfeld, PPM, PGM, PAM, PBM, and WBMP inside a responsive **Format Picker Overlay**.
- **Bidirectional SVG:** High-DPI SVG rasterization and pure-Dart Color & Line Art vector tracing.
- **Exam Photo & Signature Prep:** Portal presets, paper background whitener, Name/Date strip generator, and an exact-KB size solver.

### PDF Utility Suite Upgrades (`Ctrl+3`)
- **Offline PDF Compare:** Visual side-by-side comparison with downloadable compare report.
- **Sign PDF:** Side-by-side live preview, transparent ink extraction, saved signature reuse, placement presets, and permanent flatten.
- **Batch Unlock & KYC Watermark:** Multi-password batch unlocking and KYC watermark presets with live preview and permanent flatten.
- **Updated Free Tier:** Free unlimited core PDF tools paired with per-tool daily quotas on advanced utilities.

### Offline Calendar (`Ctrl+7`) & Precision Stopwatch / Focus Timer (`Ctrl+8`)
- **Offline Calendar:** Tamil & English festivals, 6 Tamil seasons, Lunar New Year, and Cherry Blossom viewing markers with origin filters, plus live Overview quick-tile and upcoming festival preview.
- **Stopwatch & Focus Timer:** High-precision lap tracking with fastest/slowest tags and CSV export, plus low-overhead Countdown and Pomodoro focus modes.

### QR Code Studio & Mobile Camera Scanner (`Ctrl+4`)
- Redesigned studio UI with animated pill toggles, payload chips, bulk CSV/XLSX sheet workflows, and live mobile camera QR scanning.

### 10 Seasonal & Festival Themes + Procedural Lo-Fi Ambience
- **Calendar-Synced Animated Backdrops:** Winter, Summer, Monsoon, Autumn, Christmas, New Year, Pongal, Diwali, Lunar New Year, and Cherry Blossom (Sakura) with clock-shift tamper protection.
- **Empty Theme View:** Distraction-free single-backdrop canvas with hideable festival wishes and auto-pause.
- **Gapless Procedural Lo-Fi Audio:** Built-in seasonal soundscapes with live volume slider and Android `MediaPlayer` bridge.

### Licensing & Distribution
- Multi-currency regional pricing resolved transiently at checkout with direct Razorpay international card support.
- Signed builds published for **Linux (x64 tar.gz & Snap)**, **Windows (x64 portable ZIP & MSIX)**, and **Android (arm64/universal APK & Play AAB)** with `SHA256SUMS.txt`.

---

## Verification
Verify downloaded binaries against `SHA256SUMS.txt`:
```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

## v1.1.2

_Released: 2026-12-09_

Release v1.1.2.

## v1.1.1

_Released: 2026-12-05_

100% offline PDF & image utility for Android, Windows, and Linux. Verify downloads with SHA256SUMS.txt.
