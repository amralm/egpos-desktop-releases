# EGPOS Cashier for Windows — Official Releases

Official public distribution channel for Windows desktop installers of **EGPOS Cashier** (Windows 7 SP1 / 10 / 11 64-bit).

- **Latest Version:** `v1.4.0`
- **Direct Windows Installer (`64-bit`):** [EGPOS-Cashier-Setup_1.4.0_x64-setup.exe](https://github.com/amralm/egpos-desktop-releases/raw/main/downloads/v1.4.0/EGPOS-Cashier-Setup_1.4.0_x64-setup.exe)
- **SHA-256 Checksum:** `8828c5df849aea194682470ecace5443d2b2139673ecc75002a7764ed591884c`
- **Release Metadata Feed:** [`latest.json`](https://raw.githubusercontent.com/amralm/egpos-desktop-releases/main/latest.json)

## What's New in v1.4.0

- **Zero-Internet Cold-Start Offline POS:** Launches directly into a standalone local Arabic POS interface without any internet connection, backed by SQLite WAL + `synchronous=FULL` + FTS5 Arabic search and direct ESC/POS printing.
- **Hardware-Bound Ed25519 Subscription Licensing:** Verifies server-signed `license_envelope` payloads against embedded Ed25519 public keys, hardware fingerprint (`MachineGuid` + DPAPI), configurable offline check-in windows (`1..336h`), and a Tri-Anchor Monotonic Clock that locks billing on expiry or rollback tampering.
- **Offline Manager vs. Cashier RBAC (Argon2id + DPAPI):** Signed staff roster verification with 1-tap staff cards + account passwords, 5-fail cooldown (`429`), single-use Manager Override audit tokens, and automatic bidirectional sync upon reconnect.
