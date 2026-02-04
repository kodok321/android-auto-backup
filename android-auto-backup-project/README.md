# Android Auto Backup

Android Auto Backup is a portable Windows tool that automatically backs up Android data to a local computer using ADB (Android Debug Bridge).

The project focuses on **simplicity, privacy, and full user control**, allowing backups to be performed with a single click and without relying on cloud services or root access.

---

## ✨ Features

- Incremental backup (skip previously backed-up files using hash)
- Backup important files only (photos, videos, documents)
- Media-only backup mode (photos & videos)
- Backup modes:
  - All important files
  - Files created today
  - Custom date range
- Android storage usage detection (with confirmation)
- Optional auto-delete files on Android after backup
- Optional auto ZIP per backup folder
- Optional CSV backup report export
- Duplicate file detection (hash-based)
- Portable Windows executable (no Python installation required)
- Uses official ADB (no root required)

---

## 🖥️ Platform Support

- **OS:** Windows
- **Android:** Any Android device supporting ADB
- **Connection:** USB (ADB)

---

## 🔧 Requirements

- Windows PC
- Android phone
- USB cable
- USB Debugging enabled on Android
- `adb.exe` (Android SDK Platform Tools – official)

> `adb.exe` is **not included** in this repository and must be downloaded separately.

---

## 📦 Installation

### 1. Clone the Repository
```bash
git clone https://github.com/kodok321/android-auto-backup.git
cd android-auto-backup# android-auto-backup
