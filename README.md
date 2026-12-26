# The Linux Pop Suite

Lightweight, privacy-first, open-source Linux productivity apps inspired by the best everyday features of macOS and Windows.

**Native Python + GTK 3 / Rofi · Zero Electron · Zero telemetry · MIT licensed · Ready-to-install `.deb`s**

🌐 **Showcase & Downloads:** [srvdevil.github.io](https://srvdevil.github.io)

| App | Inspired By | What It Does | Verified Idle Footprint | Latest Release |
| :--- | :--- | :--- | :---: | :--- |
| **[SharePop](https://github.com/srvdevil/sharepop)** | macOS AirDrop / Quick Share | Bidirectional Android **Quick Share** ↔ Linux over Wi-Fi & Bluetooth fallback — **no Android app required**, PIN confirmation, Nemo/Nautilus right-click send | `~54 MiB` | [Download `.deb`](https://github.com/srvdevil/sharepop/releases/latest) |
| **[PreviewPop](https://github.com/srvdevil/previewpop)** | macOS Quick Look (`Space`) | Press **Space** in Nemo to preview images/GIFs, PDFs, syntax-highlighted code, Markdown, CSV tables, JSON, read-only archives, folders & GPU-accelerated inline video/audio | **`0 MiB`** | [Download `.deb`](https://github.com/srvdevil/previewpop/releases/latest) |
| **[CursorPop](https://github.com/srvdevil/cursorpop)** | macOS Shake Pointer to Locate | Shake your mouse fast to smoothly enlarge your active cursor at 60 FPS (`96px+` HD theme or ultra-sharp vector), ignores fullscreen games *(X11)* | **`0% CPU`** / `~49 MiB` | [Download `.deb`](https://github.com/srvdevil/cursorpop/releases/latest) |
| **[PastePop](https://github.com/srvdevil/pastepop)** | Windows `Win+V` | Press **`Super+V`** for searchable text & image clipboard history at your pointer, with automatic `Ctrl+Shift+V` for terminals *(X11)* | `~49 MiB` | [Download `.deb`](https://github.com/srvdevil/pastepop/releases/latest) |
| **[SearchPop](https://github.com/srvdevil/searchpop)** | macOS Spotlight | Press **`Super+Space`** for fuzzy apps, recent files, folders, `plocate` search, safe calculator & web search *(X11)* | **`0 MiB`** | [Download `.deb`](https://github.com/srvdevil/searchpop/releases/latest) |

### Design Principles
- **Native & lightweight**: Built with standard Linux desktop libraries — no bundled browser runtimes or cloud accounts.
- **Privacy-first & local-only**: Zero analytics, zero cloud sync, strict read-only inspection, and owner-only local file permissions.
- **Honest compatibility**: Built and tested on **Linux Mint 22.3 (Cinnamon, X11)**. Feedback, bug reports, and multi-desktop/Wayland testing PRs are welcome in each repo's Discussions and Issues.
