<div align="center">

<!-- ![CryptoPass Banner](assets/banner.png) -->

# 🔐 CryptoPass

**100% offline Android password manager with encrypted local storage and unlock via Biometrics, Master Password, QR Code, or NFC Tag.**

[![Version](https://img.shields.io/badge/version-3.0-blue.svg)](https://github.com/Manuelmine1/CryptoPass/releases)
[![Platform](https://img.shields.io/badge/platform-Android%206.0%2B-3DDC84.svg?logo=android&logoColor=white)](https://github.com/Manuelmine1/CryptoPass/releases)
[![Built with](https://img.shields.io/badge/built%20with-MIT%20App%20Inventor%202-F59E0B.svg)](https://appinventor.mit.edu/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](#license)

</div>

---

## ✨ Features

* **100% Offline & Encrypted:** Passwords are encrypted and stored locally on your device—no cloud or internet required.
* **4 Unlock Methods:** Biometrics (fingerprint), Master Password, QR Code, and NFC Tag.
* **Safe Clipboard:** Masks copied passwords on Android 13+ clipboard previews and supports secure clipboard clearing.
* **Local Backup & Restore:** Export and re-import your encrypted database directly from Settings.

> [!NOTE]
> Currently, this repository distributes the compiled **`.apk`** release.

---

## 📱 Screenshots

<!-- Replace placeholders with your actual screenshots -->

| Unlock | Vault | Add Entry | Settings |
| :---: | :---: | :---: | :---: |
| ![Unlock](screenshots/unlock_screen.png) | ![Vault](screenshots/vault_list.png) | ![Add Entry](screenshots/add_password.png) | ![Settings](screenshots/settings.png) |

---

## 💾 Backup, Restore & Unlock Settings

> [!WARNING]
> **Uninstalling CryptoPass permanently deletes the local database.** Always make a backup before uninstalling or switching devices.

* **Export Backup:** Go to **Settings → `Export Backup Database`** to save a copy of your encrypted database.
* **Import Backup:** Go to **Settings → `Import Backup Database`** to restore your saved database.  
  *Note: The first time you use this option, the app will request permissions. After granting them, run **`Import Backup Database`** once more to complete the import.*
* **Biometric Setup:** Configure fingerprint unlock via **Settings → `Setup fingerprint`**. If you uninstall and reinstall the app (even after importing your backup), **biometric unlock will stop working** and must be reconfigured via **`Setup fingerprint`** (hardware keys in Android Keystore are wiped upon uninstall or biometric changes).
* **Manual Master Password Entry:** To enable typing your master password manually, turn on the **`Manual password entry`** switch in **Settings**.

---

## 🧩 Components & Extensions

| Name | Type | Description |
| :--- | :--- | :--- |
| **BiometricVault** | Custom (`.aix`) | Hardware-backed AES-256 GCM encryption & biometric auth (`Android 6.0+`) |
| **SafeClipboard** | Custom (`.aix`) | Android 13+ sensitive clipboard masking (`EXTRA_IS_SENSITIVE`) & clear |
| **File** | Built-in | Local encrypted database read/write |
| **Sharing** | Built-in | Sharing/exporting backup files |

*Note: The custom extensions **BiometricVault** and **SafeClipboard** were developed with the help of **Gemini Antigravity**.*

---

## 📥 Installation

1. Download **`CryptoPass_v3.0.apk`** from [**Releases**](https://github.com/Manuelmine1/CryptoPass/releases) *(requires Android 6.0+ / API 23+)*.
2. Open the APK on your Android device and allow **"Install from unknown sources"** if prompted.
3. Install and open **CryptoPass**.

---

## 📜 License

Licensed under the **MIT License** (`Copyright (c) 2026 Manuelmine1`).  
You may use, modify, and distribute this project **with attribution** by keeping the copyright and license notice.

**Author:** [@Manuelmine1](https://github.com/Manuelmine1)
