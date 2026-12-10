# EGPOS Cloud Cashier for Windows

Official binary distribution repository for the **EGPOS Cloud Cashier** desktop application (`Windows 10 / 11 - 64-bit`).

## Features

- **Silent Thermal Printing & Cash Drawer Trigger**: Print 80mm / 58mm receipts silently and trigger RJ11 cash drawers in under a second without browser print dialogs.
- **USB & Network Printer Detection**: Automatic enumeration of connected Windows thermal printers plus direct raw ESC/POS TCP (`port 9100`) support.
- **Smart Barcode Scanner Protection**: Captures rapid USB barcode scanner input into the POS search bar even if keyboard focus was moved elsewhere.
- **Clean Full-Screen Cashier Mode (`F11`)**: Blocks accidental browser refresh/navigation shortcuts and supports automatic startup when opening the store terminal.
- **Instant Online Order Desktop Alerts**: Native Windows tray notifications whenever a new storefront order arrives.

## Installation

1. Download the latest signed release installer from [Releases](https://github.com/amralm/egpos-desktop-releases/releases/latest) (`EGPOS-Cashier-Setup_<version>_x64-setup.exe`).
2. Run the installer on Windows 10 or Windows 11 (64-bit).
3. From your store dashboard (**App Marketplace** or **Settings -> Staff & POS**), click **Open My Store in Windows Cashier** (`egpos://connect?...`) to pair your store with one click.

## Release Integrity

Check [`latest.json`](https://raw.githubusercontent.com/amralm/egpos-desktop-releases/main/latest.json) for the current version number, byte size, and SHA-256 verification checksum.
