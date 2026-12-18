# EGPOS Cashier for Windows — Official Releases

Official public distribution channel for Windows desktop installers of **EGPOS Cashier** (Windows 7 SP1 / 10 / 11 64-bit).

- **Latest Version:** `v1.2.2`
- **Direct Windows Installer (`64-bit`):** [EGPOS-Cashier-Setup_1.2.2_x64-setup.exe](https://github.com/amralm/egpos-desktop-releases/raw/main/downloads/v1.2.2/EGPOS-Cashier-Setup_1.2.2_x64-setup.exe)
- **SHA-256 Checksum:** `4114a93eab219c2ab4925824cc02ba7904b06bab2ac57f378b46b2193035d181`
- **Release Metadata Feed:** [`latest.json`](https://raw.githubusercontent.com/amralm/egpos-desktop-releases/main/latest.json)

## What's New in v1.2.2

- **Launcher Connectivity & Version SSOT Fix:** Fixed false-positive offline banner caused by CORS on `api.egpos.store` and fixed false-positive update banner by reading runtime `version` directly from `127.0.0.1:19100/health`.
- **True Windows 7 SP1 / 10 / 11 (64-bit) Binary Compatibility:** Native MSVC build with `YY-Thunks` and `ole32` shims (`OS/Subsystem 6.1`, zero Win8+ DLL imports).
- **Local Emergency Cash Vault (SQLite WAL + synchronous=FULL + FTS5 + Windows DPAPI) & GDI Arabic Thermal Printing.**
