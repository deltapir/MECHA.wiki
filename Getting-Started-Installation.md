# Installation

> ℹ️ This page has been updated to match MECHA version `0.5.0`.

> Section: **Getting Started**

How to download, install, update and uninstall MECHA on Windows.

## Contents

- [Requirements](#requirements)
- [Download](#download)
- [Installation](#installation-1)
- [Antivirus warning](#antivirus-warning)
- [First launch](#first-launch)
  - [The main page](#the-main-page)
- [Where MECHA stores your data](#where-mecha-stores-your-data)
- [Updates](#updates)
- [Uninstalling](#uninstalling)

---

## Requirements

- **Operating system**: Windows 10 version 1809 or later, or Windows 11 — **64-bit only**
- **Administrator rights**: needed only to install, update and uninstall. MECHA itself runs as a normal user.

---

## Download

1. Go to the [GitHub Releases page](https://github.com/deltapir/MECHA/releases), which lists all the versions, newest first
2. Under **Assets** of the version you want, download the installer `MECHA_<version>.exe` (for example `MECHA_0.5.0.exe`)

Alternatively, visit the [download page of the website](https://www.mechautilities.com/en/download/).

> ℹ️ **Note**
> Always download MECHA from the official GitHub Releases page or from the official website. Do not use third-party mirrors.

---

## Installation

1. Run the downloaded file `MECHA_<version>.exe`
2. If Windows SmartScreen shows a warning, click **More info → Run anyway**
3. Choose the installer language (**Italiano** or **English**)
4. Read the [EULA](https://github.com/deltapir/MECHA/blob/main/EULA_EN.txt), shown in the language you chose, and accept it to continue. When you update MECHA, this page appears again only if the EULA has changed
5. Accept the default installation folder (`C:\Program Files\MECHAnical`)
6. Optionally select the task that creates a desktop icon (it is not selected by default)
7. Click **Finish**. You can start MECHA directly from the last page of the installer

The licenses of the third-party components used by MECHA are installed with it: open **Third-party licenses** in the MECHA folder of the Start menu.

> ℹ️ **Upgrading from 0.2.6 or earlier**
> Since version 0.2.7, libraries and settings are stored in your user folder instead of the installation folder. If the installer finds version 0.2.6 or earlier, it asks to perform a **clean installation** and first saves a backup copy of your libraries and settings in `Documents\MECHA_backup_...`.

---

## Antivirus warning

MECHA is built with PyInstaller, which some antivirus engines flag as a false positive.
If your antivirus blocks the installer or the application:

1. Check that the file was downloaded from the official GitHub Releases page or from the official website
2. Add the installation folder to your antivirus exclusion list:
   - **Windows Defender**: *Windows Security → Virus & threat protection → Exclusions → Add → Folder* → select `C:\Program Files\MECHAnical`
3. Re-run the installer or the application

For what MECHA sends over the network, see [Telemetry](Getting-Started-License#telemetry).

---

## First launch

1. Start **MECHA** from the Start menu (or from the desktop icon, if you created it)
2. The MECHA main page appears (see [The main page](#the-main-page))
3. Follow the [recommended setup at first launch](Getting-Started-First-Launch#recommended-setup-at-first-launch): language, units, libraries, default values and firm data

> ℹ️ **Note**
> On the first launch MECHA copies the default libraries into your user folder, so the first start may take a little longer.

### The main page

![MECHA main page](images/Getting-Started-Installation-1.png)

*The MECHA main window with its menu bar, the module groups and the version number at the bottom.*

Each button of the main page opens a calculation window. The buttons are grouped by bundle: **HVAC** and **Hydronics** in the top row, **Steam and Condensate** and **Compressed Gases** in the bottom row.

| Bundle | Buttons |
|---|---|
| **HVAC** | [Ductwork](Bundles-HVAC-Ductworks) · Duct networks · [AHU](Bundles-HVAC-AirHandlingUnit) · [Carrier Diagram](Bundles-HVAC-CarrierDiagram) · [Bill of Quantities](Bundles-HVAC-BillOfQuantities) · [Psychrometrics](Bundles-HVAC-Psychrometrics) |
| **Hydronics** | [Fluid Piping](Bundles-Hydronics-Piping) · [Plant Equipment](Bundles-Hydronics-PlantEquipment) · [Hydronic networks](Bundles-Hydronics-Networks) · [Bill of Quantities](Bundles-Hydronics-BillOfQuantities) |
| **Steam and Condensate** | Steam Piping · Steam Tables · Condensate and Flash Steam Piping |
| **Compressed Gases** | Compressed Gas Piping |

The buttons marked **...** are not active: those functions are *in development*.

The menu bar of the main page holds the general commands:

| Menu | Commands |
|---|---|
| **Menu** | **Open Project** (Ctrl+O), **New Project** (Ctrl+N), **Save** (Ctrl+S), **Save As** (Ctrl+Shift+S), **Project Manager**, **Recent Files**, **Close Project**, **Exit** — see [Projects](Concepts-Projects) |
| **Edit** | **Settings**, **Libraries…** — see [First Launch and Libraries](Getting-Started-First-Launch) |
| **Tools** | **Unit Converter** |
| **Help** | **Information**, **Online Wiki** (opens the [Home](Home) page of this wiki) |

The bottom bar shows the current version of MECHA and, when a new version is available, the **Update Available** label (see [Updates](#updates)).

---

## Where MECHA stores your data

| Folder | Content |
|---|---|
| `C:\Program Files\MECHAnical\` | The application (replaced at every update) |
| `%LOCALAPPDATA%\MECHA\libraries\` | Your editable libraries (pipes, ducts, insulation, fluids…) — see [First Launch and Libraries](Getting-Started-First-Launch) |
| `%LOCALAPPDATA%\MECHA\config\` | Your settings, default values and firm data |
| `%LOCALAPPDATA%\MECHA\logs\` | Log files |
| `%LOCALAPPDATA%\MECHA\cache\` | Cache |
| `Downloads\MECHA_Updates\` | Installers downloaded by MECHA when you update |

Tip: type `%LOCALAPPDATA%\MECHA` in the address bar of File Explorer to open the folder.

Your projects (`.mecha` files) are where you save them.

---

## Updates

MECHA checks for a new version every time it starts. When one is available:

1. The **Update Available** message appears: click **Download**
2. In the **Info** window, click **Download Update**
3. MECHA downloads the installer and starts it. Save your work, close MECHA and follow the installer

You can open the **Info** window at any time with **Help → Information**. Updates never overwrite your libraries in `%LOCALAPPDATA%\MECHA\libraries\`.

By default MECHA looks only for stable releases. To receive Beta (pre-release) versions too, see [Updates and beta versions](Getting-Started-License#updates-and-beta-versions).

> ⚠️ **If your version number ends in `-beta`**
> When **Select to receive beta versions** is not selected, MECHA offers you the latest stable release, **even if its version number is lower** than the one you have. To keep receiving Beta versions, select that option in **Edit → Settings → General**.
>
> Do not re-save a project made with MECHA 0.3.0 or later using version 0.2.9 or older: those versions do not know the new data and would silently drop it. Keep a copy of the project if you need to go back.

---

## Uninstalling

Use the standard Windows method:
*Settings → Apps → Installed apps → MECHA → Uninstall*

If MECHA is running, the uninstaller offers to close it. Then it asks you to choose the uninstallation mode:

| Button | Mode | What is removed |
|---|---|---|
| **Yes** | **Complete** (recommended) | MECHA and all user data (settings, libraries, logs, cache, license) |
| **No** | **Standard** (default) | MECHA and the license data; your personal settings and libraries are kept |
| **Cancel** | **Minimal** | Only the MECHA executable files; all personal data is kept for future reinstallations |

Choose **Complete** for a clean reinstallation of MECHA or if you want to remove it entirely.
The installers saved in `Downloads\MECHA_Updates\` are not removed: delete them by hand if you no longer need them.

---

*[← Back to Home](Home)*
