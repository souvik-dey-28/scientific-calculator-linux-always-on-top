<!-- NAV_START -->
> **Navigation:** [🏠 Code (`main`)](https://github.com/souvik-dey-28/scientific-calculator-linux-always-on-top/tree/main) | [📥 `downloads` Branch](https://github.com/souvik-dey-28/scientific-calculator-linux-always-on-top/tree/downloads) | [📦 Releases & Assets](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/tag/v1.0.1) | [🌐 Live Web / Download Center](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/) | [📖 `DOWNLOAD.md`](https://github.com/souvik-dey-28/scientific-calculator-linux-always-on-top/blob/main/DOWNLOAD.md) | [🚀 Unified Hub](https://github.com/souvik-dey-28/TCS-Scientific-Calculator)
>
> **Direct Assets (`v1.0.1`):** [⬇️ Setup (.EXE)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe) · [⬇️ Installer (.MSI)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-1.0.1-win-x64.msi) · [⬇️ Portable (.EXE)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe) · [⬇️ Chrome Extension (.ZIP)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/tcs-scientific-calculator-chrome-extension.zip) · [🌐 Open Web Calculator](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/live-web/Calculator.html)
<!-- NAV_END -->

# Scientific Calculator — Always on Top (Ubuntu & Kali Linux)

A dedicated **Always on Top** copy of the Ubuntu / Kali Linux Python 3 + Tkinter TCS iON Scientific Calculator (`../scientific-calculator-linux`), featuring a header **● On Top / ○ Pin** toggle (`-topmost`, enabled by default).

## Download & Prerequisites (Ubuntu / Kali)
Install Python 3, Tkinter, and Pillow from `apt`:
```bash
sudo apt update
sudo apt install -y python3 python3-tk python3-pil python3-pil.imagetk
```
- **Python Official Downloads**: https://www.python.org/downloads/

## How to Run, Install & Package (`.deb`)
```bash
cd scientific-calculator-linux-always-on-top
chmod +x run.sh install.sh build_deb.sh

# 1. Run directly (starts pinned Always on Top)
./run.sh

# 2. Install side-by-side to user app menu (~/.local/share/applications)
./install.sh

# 3. Build a .deb package for Ubuntu / Kali
./build_deb.sh
sudo apt install ./dist/tcs-scientific-calculator-always-on-top_1.0.1_all.deb

# 4. Run unit tests
python3 -m unittest test_engine.py -v
```

## Folder Structure
```text
scientific-calculator-linux-always-on-top/
├── app.py                                       # Tkinter GUI with -topmost Pin toggle
├── calculator_engine.py                         # Pure Python port of oscZenoedited.js
├── test_engine.py                               # Unit tests (unittest)
├── run.sh                                       # Launcher script
├── install.sh                                   # Side-by-side ~/.local installer
├── build_deb.sh                                 # Builds .deb package (v1.0.1)
├── scientific-calculator-always-on-top.desktop  # Freedesktop .desktop entry
├── assets/
│   ├── Sprite.png                               # TCS header icon sprite sheet
│   └── app-icon.png                             # 128x128 launcher icon
├── README.md                                    # Markdown guide
└── DOWNLOAD_AND_GUIDE.txt                       # Plain-text download, structure & improvement guide
```

## Future Improvements
1. **Wayland Topmost Compatibility**: Support compositor hints / GTK4 layer-shell or XWayland guidance for strict Wayland desktops (e.g., GNOME Wayland) where `-topmost` may behave differently than X11.
2. **Persist Pin & Window Coordinates**: Save pin state and window `(x, y)` position to `~/.config/tcs-scientific-calculator-aot/config.json`.
3. **Window Opacity Control & Prebuilt `.deb` Releases**: Add transparency slider and GitHub Actions `.deb`/`.AppImage` release downloads.



## Direct Downloads & Assets (`v1.0.1`)

- **All-in-One Download Portal**: [https://souvik-dey-28.github.io/TCS-Scientific-Calculator/](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/)
- **Live TCS Web Calculator**: [https://souvik-dey-28.github.io/TCS-Scientific-Calculator/live-web/Calculator.html](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/live-web/Calculator.html)
- **GitHub Releases (All Installers)**: [https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/tag/v1.0.1](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/tag/v1.0.1)

| Download | File Name | Direct Link |
| :--- | :--- | :--- |
| Unified Web & Download Center | Hosted via GitHub Pages | [Open Unified Site](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/) |
| Platform Package (`.ZIP`) | `scientific-calculator-linux-always-on-top.zip` | [Download from `downloads` branch](https://github.com/souvik-dey-28/scientific-calculator-linux-always-on-top/raw/downloads/packages/scientific-calculator-linux-always-on-top.zip) |
| Windows Setup Wizard (`.EXE`) | `TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe` (`49.25 MB`) | [Download Setup .EXE](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe) |
| Windows Installer (`.MSI`) | `TCS-Scientific-Calculator-1.0.1-win-x64.msi` (`48.46 MB`) | [Download .MSI](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-1.0.1-win-x64.msi) |
| Windows Portable Always-on-Top (`.EXE`) | `TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe` (`133.29 MB`) | [Download Portable .EXE](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe) |
| Chrome Extension (`.ZIP`) | `tcs-scientific-calculator-chrome-extension.zip` (`30 KB`) | [Download Extension .ZIP](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/tcs-scientific-calculator-chrome-extension.zip) |
| Local Download Card (`.HTML`) | `download.html` | [Download HTML](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/download.html) |

> **Why installers are in Releases & `downloads` branch:** GitHub rejects commits containing files over `100 MB` (Portable `.EXE` is `133.29 MB`), so binaries are served directly through **GitHub Releases** and linked from [`downloads`](https://github.com/souvik-dey-28/scientific-calculator-linux-always-on-top/tree/downloads) & [`DOWNLOAD.md`](./DOWNLOAD.md).