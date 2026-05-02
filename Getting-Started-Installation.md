# Installation

> ℹ️ This page has been updated to match MECHA version `0.2.4`.

> Section: **Getting Started**

How to download, install, and launch MECHA for the first time on Windows.

## Contents

- [Installation](#installation)
  - [Contents](#contents)
  - [Requirements](#requirements)
  - [Download](#download)
  - [Installation](#installation-1)
  - [Antivirus Warning](#antivirus-warning)
  - [First Launch](#first-launch)
  - [Uninstalling](#uninstalling)

---

## Requirements

- **OS**: Windows 10/11 (64-bit)
- **Disk space**: ~500 MB
- **RAM**: 4 GB minimum, 8 GB recommended

---

## Download

1. Go to the [GitHub Releases page](https://github.com/YourOrg/MECHA/releases/latest)
2. Under **Assets**, download `MECHA_Setup_X.X.XX_ONEDIR.exe`

Alternatively, visit the [website](https://www.mechautilities.com/it/download/) to download the latest version more comfortably.

> ℹ️ **Note**
> Always download from the official GitHub Releases page. Do not use third-party mirrors.

---

## Installation

1. Run the downloaded file `MECHA_Setup_X.X.XX_ONEDIR.exe`
2. If Windows SmartScreen shows a warning, click **More info → Run anyway**
   *(the app is not code-signed yet; this is expected)*
3. Follow the installer wizard and accept the default installation path
   (`C:\Program Files\MECHAnical`)
4. Click **Finish** 

---

## Antivirus Warning

MECHA is built with PyInstaller, which some antivirus engines flag as a false positive.
If your antivirus blocks the installer or the application:

1. Check that the file was downloaded from the official GitHub Releases page
2. Add the installation folder to your antivirus exclusion list:
   - **Windows Defender**: *Windows Security → Virus & threat protection → Exclusions → Add → Folder* → select `C:\Program Files\MECHAnical`
3. Re-run the installer or the application

This is a known false positive with PyInstaller-packaged applications. MECHA does not contain malware, viruses and does not transmit sensitive data at all.

---

## First Launch

1. Double-click the **MECHA** desktop shortcut (or run `MECHA.exe` from the install folder)
2. The MECHA home page appears 
3. Start design!

   

> ℹ️ **Note**
> First launch may take a few seconds longer while the application initialises its cache and configuration files. Subsequent launches are faster.

---

## Uninstalling

Use the standard Windows method:
*Settings → Apps → Installed apps → MECHAnical → Uninstall*

Alternatively, you can use the `unins000.exe` file in `C:\Program Files\MECHAnical`.

User data and cache stored outside the installation folder are **not** removed automatically. They can be found at:
- `%LOCALAPPDATA%\MECHA\` — logs and cache
- `%USERPROFILE%\Documents\MECHA\` *(if applicable)* — user configuration

At the start of the uninstallation process, you can choose from the following file removal options:
- **Minimal**: Removes MECHA but keeps all personal data on your PC for future use (settings, libraries, and license);
- **Standard**: The default option — removes MECHA and the license but keeps your personal settings and libraries;
- **Complete**: removes MECHA and all files. Recommended option for a clean installation of MECHA or if you simply want to get rid of MECHA.

---

*[← Back to Home](Home)*
