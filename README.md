# EGPOS Cloud Cashier for Windows

Official binary distribution repository for the **EGPOS Cloud Cashier** desktop application (`Windows 10 / 11 - 64-bit`).

## Features

- **Silent Thermal Printing & Cash Drawer Trigger**: Print 80mm / 58mm receipts silently and trigger RJ11 cash drawers in under a second without browser print dialogs.
- **USB & Network Printer Detection**: Automatic enumeration of connected Windows thermal printers plus direct raw ESC/POS TCP (`port 9100`) support.
- **Smart Barcode Scanner Protection**: Captures rapid USB barcode scanner input into the POS search bar even if keyboard focus was moved elsewhere.
- **Clean Full-Screen Cashier Mode (`F11`)**: Blocks accidental browser refresh/navigation shortcuts and supports automatic startup when opening the store terminal.
- **Instant Online Order Desktop Alerts**: Native Windows tray notifications whenever a new storefront order arrives.

## Installation

1. Download the official Windows installer (`v1.0.0`, `1.84 MB`): [EGPOS-Cashier-Setup_1.0.0_x64-setup.exe](https://github.com/amralm/egpos-desktop-releases/raw/main/downloads/v1.0.0/EGPOS-Cashier-Setup_1.0.0_x64-setup.exe) (or see [Releases](https://github.com/amralm/egpos-desktop-releases/releases/tag/v1.0.0)).
2. Run the installer on Windows 10 or Windows 11 (64-bit).
3. From your store dashboard (**App Marketplace** or **Settings -> Staff & POS**), click **Open My Store in Windows Cashier** (`egpos://connect?...`) to pair your store with one click.

## Release Integrity

- **v1.0.0 SHA-256**: `7fde185f6125292912dcfacdb04291e70da4e1c115debd66bc903d92a35c0b9d`
- Check [`latest.json`](https://raw.githubusercontent.com/amralm/egpos-desktop-releases/main/latest.json) for the current version number, byte size, and SHA-256 verification checksum.
