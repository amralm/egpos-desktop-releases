# EGPOS Cashier for Windows — Official Releases

Official public distribution channel for Windows desktop installers of **EGPOS Cashier** (Windows 7 SP1 / 10 / 11 64-bit).

- **Latest Version:** `v1.2.1`
- **Direct Windows Installer (`64-bit`):** [EGPOS-Cashier-Setup_1.2.1_x64-setup.exe](https://github.com/amralm/egpos-desktop-releases/raw/main/downloads/v1.2.1/EGPOS-Cashier-Setup_1.2.1_x64-setup.exe)
- **SHA-256 Checksum:** `02ec39d1d9083fdc39c014c039b6993f26ea894495ce0aa8339ad8d8e9e6dae8`
- **Release Metadata Feed:** [`latest.json`](https://raw.githubusercontent.com/amralm/egpos-desktop-releases/main/latest.json)

## What's New in v1.2.1

- **True Windows 7 SP1 / 10 / 11 (64-bit) Binary Compatibility:** Built with the native MSVC toolchain + `YY-Thunks` and `ole32` shims (`OS/Subsystem 6.1`, zero `bcryptprimitives.dll` / `combase.dll` / `api-ms-win-core-winrt*` / `api-ms-win-core-synch-l1-2-0.dll` imports).
- **Local Emergency Cash Vault (SQLite WAL + synchronous=FULL + FTS5 + Windows DPAPI):** Protects cash-only emergency sales against sudden power cuts, with sub-3ms Arabic & barcode lookup and 3-layer loopback security.
- **GDI Arabic Thermal Receipt Rasterizer & Drawer Control:** Silent thermal receipt printing (58mm/80mm) and instant cash drawer kick, plus `--low-spec` and `--headless-bridge` modes.
