# First Launch & Libraries

> ℹ️ This page has been updated to match MECHA version `0.5.0`.

> Section: **Getting Started**

What to set up when you start MECHA for the first time, and how to make its libraries your own.

## Contents

- [MECHA is ready to use out of the box](#mecha-is-ready-to-use-out-of-the-box)
- [Recommended setup at first launch](#recommended-setup-at-first-launch)
- [What are the libraries?](#what-are-the-libraries)
  - [Using library files stored elsewhere](#using-library-files-stored-elsewhere)
  - [File map](#file-map)
- [Why build your own library?](#why-build-your-own-library)
  - [Use cases](#use-cases)
- [English translation of library files](#english-translation-of-library-files)
- [Managing your libraries](#managing-your-libraries)
  - [The Libraries window](#the-libraries-window)
  - [Adding a pipe material or size](#adding-a-pipe-material-or-size)
  - [Copying entries between a file and your library](#copying-entries-between-a-file-and-your-library)
  - [Other commands of the Menu](#other-commands-of-the-menu)
  - [Translating a file](#translating-a-file)
  - [Editing a translation file](#editing-a-translation-file)
- [Backups and Restore](#backups-and-restore)
  - [Automatic backups](#automatic-backups)
  - [Where are the default files?](#where-are-the-default-files)
  - [Getting new default entries after an update](#getting-new-default-entries-after-an-update)
  - [Restoring a file to its default](#restoring-a-file-to-its-default)
- [Libraries Not Available message](#libraries-not-available-message)

---

## MECHA is ready to use out of the box

After installation, MECHA works immediately — no additional configuration is required.
On the first launch MECHA copies its default libraries into your user folder: pipe catalogues, duct materials, insulation products, fluid properties and more are all pre-loaded with standard reference values.
MECHA opens in the language you chose in the installer.

That said, it is **strongly recommended** to spend a few minutes adapting MECHA to the way you work: the [recommended setup](#recommended-setup-at-first-launch) below lists what to do, in order.

---

## Recommended setup at first launch

All the paths below start from the menu bar of the main window.

1. **Check the language** — **Edit → Settings → General**, **Select Language**.
   *Why:* all the windows and library names follow it. Restart MECHA after changing it.

2. **Choose units and number format** — **Edit → Settings → Units of measurement**. Choose the **Presets** (**Metric** or **Imperial**), the **Decimal separator** (the factory setting is **Comma**: choose **Dot** if you write decimals with a point), the **Thousands Separator** and the **Significant figures**, then click **Save**.
   *Why:* every window you open from then on shows values the way you are used to reading them.

![Settings window, Units of measurement page](images/Getting-Started-First-Launch-1.png)

*The Units of measurement page of the Settings window: the Presets list, the number format (Decimal separator, Thousands Separator, Significant figures) and the unit of each quantity.*

3. **Set up your libraries** — **Edit → Libraries…**. Check the pipes, insulation, finishes and duct materials, and add what you actually buy or specify.
   *Why:* the dropdown menus of the calculation windows come from these files. See [Managing your libraries](#managing-your-libraries).

4. **Set your default values** — **Edit → Settings → Default Settings**. Choose a topic or an app in the list on the left and change the values in the **Value** column: each change is saved at once and applies to the windows you open afterwards. In the calculation windows that support it, you can also right-click a field and choose **Save as default for this app**.
   *Why:* new calculations start from your own design criteria instead of the factory ones. **Export…** saves your defaults to a `.mechadefaults` file, as a copy or to share them; **Import…** loads them after showing a preview.

5. **Enter your firm data** — **Edit → Settings → Design firm**: **Name**, **Address**, **VAT number**, **Contacts** and **Firm logo**, then click **Save**.
   *Why:* these data are printed in the header of every [report](Concepts-Reports), in any project.

6. **Adjust project phases and AHU texts** (only if you need them) — **Edit → Settings → Project Manager** edits the list of **Project Phases**; **Edit → Settings → AHU data sheet texts** edits the default requirements written in the AHU data sheet. Click **Save** in the page you change.
   *Why:* you write your standard wording once.

7. **Choose updates and telemetry** — **Edit → Settings → General**.
   - **Select to receive beta versions** is off by default: select it only if you want to try pre-release versions (see [Updates](Getting-Started-Installation#updates)).
   - **Send anonymous usage statistics** is on by default: MECHA collects telemetry data in aggregated and anonymous form, only to improve the software (EULA § 4). Clear the box to turn it off. The full list of what is and is not collected is in [Telemetry](Getting-Started-License#telemetry).

8. **Save your project before you start working** — **Menu → Save As**.
   *Why:* at start-up MECHA opens a temporary project, kept in memory only until you save it. See [Projects](Concepts-Projects).

> 💡 **Tip**
> Your libraries are in `%LOCALAPPDATA%\MECHA\libraries\` and your settings in `%LOCALAPPDATA%\MECHA\config\`. Updating MECHA does not reset them.

---

## What are the libraries?

Libraries are the data files that populate the dropdown menus and material selectors inside the calculation windows. They are what makes MECHA fully customizable for designers.

They are plain **JSON** (or **CSV**) files, stored in the `libraries` folder of your user profile:

```
%LOCALAPPDATA%\MECHA\libraries\
```

Type `%LOCALAPPDATA%\MECHA\libraries` in the address bar of File Explorer to open it.

At every start MECHA copies into this folder only the default files that are **missing**: it never overwrites a file that already exists, so your changes are safe across restarts and updates.

### Using library files stored elsewhere

You can also point MECHA to library files stored in another folder, for example a company library: open **Edit → Settings → Libraries**, click **Open** next to the library, choose the file and click **Save**. MECHA checks that the selected file is valid (for example *The selected file is not a valid piping.json.*).

| Field | Library |
|---|---|
| **Piping** | `piping.json` |
| **Insulation** | `insulation.json` |
| **Finishing** | `finishing.json` |
| **Fluid** | `Fluid.csv` |
| **Material duct** | `duct.json`: duct materials and weights, used by the HVAC Bill of Quantities |
| **Duct design** | `hvac_materials.json`: duct roughness, used to size ducts |

### File map

| File | Name in the Libraries window | Content | Example entries |
|---|---|---|---|
| `piping.json` | **Pipes** | Pipe materials and sizes, with inner and outer diameter and kg/m. MECHA ships with a short list of factory classes; more classes can be downloaded from the **Download** page of the MECHA website and imported with **Edit → Libraries…** (see [The Libraries window](#the-libraries-window)) | Factory classes: *Steel UNI EN 10255, Light series* — DN10 ÷ DN100; *Steel UNI EN 10255, Medium series* — DN6 ÷ DN150; *Steel UNI EN 10255, Heavy series*; *Galvanized steel EN 10255*; *Copper* |
| `insulation.json` | **Insulation** | Insulation materials with thermal conductivity, density and available thicknesses | *Rock wool* — 0.038 W/mK, 80 kg/m³, thicknesses 10–50 mm |
| `finishing.json` | **Finishes** | External finishing materials with thickness and surface weight | *Embossed aluminum foil* — 0.17 mm, 0.45 kg/m² |
| `duct.json` | **Ducts** | Duct materials, thickness and surface weight by size range | *Galvanized sheet steel* — 0.5 mm (up to 200 mm), 0.6 mm (201–450 mm), … |
| `hvac_materials.json` | **Duct roughness (HVAC materials)** | Duct materials with their surface roughness | *Smooth galvanized sheet steel* — 0.09 mm |
| `pipe_roughness.json` | **Pipe roughness** | Pipe roughness classes | *Smooth pipes (PE, stainless steel, copper)* — 0.02 mm |
| `pipe_fittings.json` | **Pipe fittings (ξ)** | Loss coefficients of the pipe fittings, used by Fluid Piping and Hydronic networks | Valves, elbows, junctions and other fittings |
| `Fluid.csv` | — | Heat-carrier fluids with tabulated properties by temperature and concentration | *Water*, *Water and Ethylene Glycol*, *Water and Propylene Glycol* |
| `gas_properties.json` | — | Gas properties for the Compressed Gas Piping window, where you choose only between *Dry air* and *Humid air* | *Dry air*, *Humid air* |

The names in *italics* are the English names shown in the calculation windows; the files themselves contain the Italian names, translated by the files in `translations\` (see below).

The folder also holds other files that MECHA manages by itself: leave them as they are.

---

## Why build your own library?

The default libraries contain standard reference values drawn from norms and handbooks.
In practice, the materials and products used on a project depend on your suppliers, company standards, and local market — and they rarely match the generic defaults exactly.

**Building your own library means:**
- Dropdown menus show only the products you actually buy or specify
- Pipe dimensions and weights match your supplier's actual catalogue
- Insulation thicknesses match the sizes available from your distributor
- Bill-of-materials outputs are ready to use without manual correction

### Use cases

**Mechanical installation contractor**
You always buy galvanised steel pipe from the same two suppliers.
You replace the default series in `piping.json` with your suppliers' exact DN series, weights and wall thicknesses.
Every project produces a BoM with the correct kg/m values — no manual adjustment needed.

**HVAC design consultancy**
You specify rockwool insulation in three thicknesses (30 / 50 / 80 mm) and one aluminium finishing only.
You trim `insulation.json` and `finishing.json` to those items.
The engineer never wastes time scrolling through products that are not on the project specification.

---

## English translation of library files

MECHA was built and initially designed in **Italian**.

When MECHA runs in a different language - for example, **English** - it looks for translated versions of the library files before falling back to the Italian originals.
Translated files follow the naming convention:

```
<filename>.en.json
```

They live in the `translations` folder inside your libraries folder (`%LOCALAPPDATA%\MECHA\libraries\translations\`):

```
libraries\
  piping.json          ← Italian (default)
  insulation.json      ← Italian (default)
  ...
  translations\
    piping.en.json     ← English translation
    insulation.en.json ← English translation
    ...
```

The translation files contain only the **translated strings**; values and numbers, on the other hand, are taken from the **original file**. This way, _there is no need to copy the entire file directly, thereby avoiding the risk of ending up with two versions of the same translated file containing different numbers_.

If a translated file is not found, MECHA silently uses the Italian version.

**What this means in practice:**
- Translations and translated files are only necessary when you want to make your libraries accessible to people who don't speak your language.
- When you modify the original library, there’s nothing stopping you from adding names and strings in your own language for convenience in the original library, without having to use translation files.

---

## Managing your libraries

The **Libraries** window lets you inspect, edit, copy and translate library files without editing JSON by hand. Open it from the main window with **Edit → Libraries…**. You can also reach it from **Edit → Settings → Libraries**, button **Wizard**.

### The Libraries window

Choose the type of library in the **Library** list at the top. The window then has two sides:

| Side | What it shows | Buttons |
|---|---|---|
| Left — **Open file** | A library file of your choice: from a colleague, a supplier or the default ones | **Open…**, **New**, **Save**, **Save as…**, **Close** |
| Right — **Library used by MECHA** | The library your calculation windows are reading now | **Save library**, **Discard changes** |

![Libraries window](images/Getting-Started-First-Launch-2.png)

*The Libraries window: on the left the open file (here the default piping.json), on the right the library used by MECHA; the arrows in the middle copy entries from one side to the other.*

- Both sides have **+ Add**, **− Delete**, **↑ Up**, **↓ Down**, **Expand** and **Collapse**. Double-click a value to edit it.
- The arrow buttons in the middle copy entries from one side to the other.
- Changes on the right are written to disk only when you click **Save library**.

### Adding a pipe material or size

1. Open **Edit → Libraries…** and keep **Pipes (piping.json)** in the **Library** list.
2. On the right, to create a new material, select **Pipe Materials** (the pipe materials node of the tree) and click **+ Add**: a new entry called *New material* appears; rename it (for example *Stainless steel*).
3. Select the material (or one of its sizes) and click **+ Add** to add a size.
4. Rename the size. MECHA accepts a nominal size (`DN20`), an outside diameter (`De32`) or inches (`1/2"`, `1"1/4`); any other name is refused.
5. Fill in **DN in** (inner diameter), **DN out** (outer diameter) and **kg/m**.
6. Click **Save library**.
7. Close the calculation window and open it again: the new material appears in the pipe lists.

> ℹ️ **Note**
> MECHA checks the library before saving it. If something is missing or not valid, a message explains what needs to be fixed and nothing is written.

### Copying entries between a file and your library

To bring entries **into your library**:

1. On the left, click **Open…** and choose a library file. If it is of another type, the right side switches to the same type.
2. Select one or more entries (or a whole series) and click **Selection →**, or click **All ⇒** to copy the whole file.
3. For each entry that already exists, choose **Replace**, **Skip**, **Replace all** or **Skip all**. The copied entries are shown in bold.
4. Click **Save library**.

To create a file **to share** with part of your library:

1. On the left, click **New**.
2. On the right, select the entries and click **← Selection** (or **⇐ All**).
3. Click **Save as…** and give the file a description.

### Other commands of the Menu

The **Menu** of the Libraries window repeats the file commands (**Import** copies the selected entries into the library, **Export** copies them into the open file) and adds:

- **Restore factory values (pipe fittings)**: puts the pipe fitting coefficients back to the default ones.
- **Insulation thicknesses: list** and **Insulation thicknesses: continuous (min and max)**: choose how the thicknesses of the selected insulation material are written.

### Translating a file

1. Open the Libraries window and select **Translation Mode** (close any file open on the left first).
2. Choose the **Target Language**.
3. Click **Create translations** and choose the library file to translate (`.json`, or `Fluid.csv`).
4. Write the translated strings in the **Final** column.
5. Click **Save**: MECHA writes the file in the `translations` folder next to the library.
6. Restart MECHA to use the translation.

### Editing a translation file

1. Open the Libraries window and select **Translation Mode**.
2. The **Open…** button becomes **Open Translation**: click it and choose the translation file.
3. Edit the strings in the **Final** column and click **Save**.
4. Restart MECHA.

---

## Backups and Restore

### Automatic backups

Every time you save a change from the Libraries window over an existing file, MECHA first creates a timestamped backup of that file.
The backup is placed in the same folder as the original, with this naming convention:

```
piping.json.bak.20260501-143022
```

The format is `<original filename>.bak.YYYYMMDD-HHmmss`.
Backups are never deleted automatically — you can remove them manually when no longer needed.

### Where are the default files?

The original (factory) library files are installed inside the installation folder: `C:\Program Files\MECHAnical\_internal\src\json\`. These files are **replaced** every time MECHA is updated.

At every start, MECHA copies the missing ones into your libraries folder:

```
%LOCALAPPDATA%\MECHA\libraries\
  piping.json
  insulation.json
  finishing.json
  duct.json
  hvac_materials.json
  pipe_roughness.json
  pipe_fittings.json
  gas_properties.json
  Fluid.csv
  translations\
    piping.en.json
    insulation.en.json
    ...
```

### Getting new default entries after an update

Because MECHA never overwrites your files, new entries shipped with a newer version are **not** added to the libraries you already have. To add them:

1. Open **Edit → Libraries…**.
2. On the left, click **Open…** and choose the default file in `C:\Program Files\MECHAnical\_internal\src\json\`.
3. Click **All ⇒** and, when asked about entries that already exist, choose **Skip all** to keep your values.
4. Click **Save library**.

### Restoring a file to its default

If you need to go back to the original shipped version of a library file:

1. Close MECHA
2. Delete (or rename) the file in `%LOCALAPPDATA%\MECHA\libraries\`, e.g. rename `piping.json` → `piping.json.old`
3. Start MECHA again — it copies the default file back, because it is missing

Alternatively, copy any `.bak.*` file back to the original name to roll back to a specific earlier version. For the pipe fittings you can also use **Menu → Restore factory values (pipe fittings)** in the Libraries window.

---

## Libraries Not Available message

If MECHA cannot copy the default libraries into your user folder, it shows the **Libraries Not Available** message at startup:

> *We were unable to prepare all the data libraries in the user folder (%LOCALAPPDATA%\MECHA\libraries). Some functions may not be available. Details have been saved in the log.*

The message lists up to five files that could not be prepared. Check that the folder `%LOCALAPPDATA%\MECHA\libraries` can be written (free disk space, permissions, antivirus) and restart MECHA. The log files are in `%LOCALAPPDATA%\MECHA\logs`.

---

*[← Back to Home](Home)*
