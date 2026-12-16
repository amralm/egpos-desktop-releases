# EGPOS Cashier for Windows — Official Releases

Official public distribution channel for Windows desktop installers of **EGPOS Cashier** (Windows 7 SP1 / 10 / 11 64-bit).

- **Latest Version:** `v1.1.0`
- **Direct Windows Installer (`64-bit`):** [EGPOS-Cashier-Setup_1.1.0_x64-setup.exe](https://github.com/amralm/egpos-desktop-releases/raw/main/downloads/v1.1.0/EGPOS-Cashier-Setup_1.1.0_x64-setup.exe)
- **SHA-256 Checksum:** `a21af87f7b6f641cd8af31cd30f64a220f4f51e8787279a5bb758782057f70fb`
- **Release Metadata Feed:** [`latest.json`](https://raw.githubusercontent.com/amralm/egpos-desktop-releases/main/latest.json)

## What's New in v1.1.0

- **Windows 7 SP1 / 10 / 11 (64-bit) Compatibility:** Targets NT 6.1 subsystem with `YY-Thunks` and `ole32` compatibility shims, eliminating modern-only DLL import failures on Windows 7 SP1.
- **Low-Spec Hardware Mode (2GB–4GB RAM / Win7):** Automatically tunes WebView2 renderer process limits, disk/media caches, and GPU compositing for older POS terminals, plus `--low-spec` flag.
- **Headless Bridge Fallback (`--headless-bridge`):** On bare Windows 7 machines without WebView2 Runtime, keeps the local `127.0.0.1:19100` print & drawer bridge running (~9 MB RAM) and opens the cloud POS in the default browser.
- **GDI Arabic Thermal Receipt Rasterizer:** Renders shaped RTL Arabic receipts cleanly via Win32 GDI `GS v 0` bands (58mm & 80mm) for any ESC/POS TCP/9100 or USB/Spooler printer.
- **Active Printer & Quick Drawer Controls:** Virtual printer filtering, active printer selection in Launcher + bidirectional sync with the web POS, and instant cash drawer kick from the system tray.
