# First Launch & Libraries

> ℹ️ This page has been updated to match MECHA version `0.2.5`.

> Section: **Getting Started**

Important instructions and guidelines before you start using MECHA

## Contents

- [First Launch \& Libraries](#first-launch--libraries)
  - [Contents](#contents)
  - [MECHA is ready to use out of the box](#mecha-is-ready-to-use-out-of-the-box)
  - [What are the libraries?](#what-are-the-libraries)
    - [File map](#file-map)
  - [Why build your own library?](#why-build-your-own-library)
    - [Use cases](#use-cases)
  - [English translation of library files](#english-translation-of-library-files)
  - [Managing your libraries with the Wizard](#managing-your-libraries-with-the-wizard)
    - [What you can do in the Wizard](#what-you-can-do-in-the-wizard)
    - [Typical workflow: adding a new pipe material](#typical-workflow-adding-a-new-pipe-material)
    - [Translating a file](#translating-a-file)
    - [Editing a translation file](#editing-a-translation-file)
  - [Backups and Restore](#backups-and-restore)
    - [Automatic backups](#automatic-backups)
    - [Where are the default files?](#where-are-the-default-files)
    - [Restoring a file to its default](#restoring-a-file-to-its-default)

---

## MECHA is ready to use out of the box

After installation, MECHA works immediately — no additional configuration is required.
All calculation modules load their default datasets on first launch: pipe catalogues, duct materials, insulation products, fluid properties, and more are all pre-loaded with standard reference values.

That said, it is **strongly recommended** to build and maintain your own libraries as early as possible, or at the very least _modify the default one_.
The more the libraries reflect the products and materials you actually use, the faster and more accurate your day-to-day work becomes.

---

## What are the libraries?

Libraries are the data files that populate the dropdown menus and material selectors inside every calculation module. Libraries are the files that make MECHA fully customizable for designers.

They are plain **JSON** (or **CSV**) files, stored in the `libraries\` folder inside the MECHA installation directory:

```
C:\Program Files\MECHAnical\libraries\
```

MECHA reads these files at startup. If a file is not found at the configured path, it falls back to the default bundled version.

### File map

| File | Content | Example entries |
|---|---|---|
| `piping.json` | Pipe materials and nominal diameters | *Acciaio UNI EN 10255 Serie leggera* — DN15 ÷ DN200 with inner/outer diameter and kg/m |
| `duct.json` | Duct materials, thickness and surface weight by size range | *Lamiera zincata* — 0.5 mm (≤200 mm side), 0.6 mm (201–450 mm), … |
| `insulation.json` | Insulation materials with thermal conductivity, density and available thicknesses | *Lana di roccia* — λ=0.038 W/mK, ρ=80 kg/m³, thicknesses 10–50 mm |
| `finishing.json` | External finishing materials with thickness and surface weight | *Guaina alluminio goffrato* — 0.8 mm, 0.45 kg/m² |
| `hvac_materials.json` | HVAC-specific materials with their own surface roughness for pressure-drop calculations | *Galvanized Steel Sheet* — ε=0.09 mm |
| `pipe_roughness.json` | Pipe roughness classes for pressure-drop calculations | *Tubazioni Lisce (PE, INOX, RAME)* — ε=0.02 mm |
| `Fluid.csv` | Heat-carrier fluids with thermophysical properties for 2-D interpolation (temperature × concentration) for different fluid| Water, Ethylene Glycol–Water 10–90 %, Propylene Glycol–Water |
| `gas_properties.json` | Gas thermodynamic properties for compressed-gas piping | Dry air and Humid Air |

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
You replace the default `piping.json` with your suppliers' exact DN series, weights and wall thicknesses.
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
<filename>.en.json   (or .en.csv)
```

They live in the `libraries\translations` folder:

```
libraries\
  piping.json          ← Italian (default)
  insulation.json      ← Italian (default)
  ...
  translations\
    piping.en.json       ← English translation
    insulation.en.json   ← English translation
    ...
```

The translation files contain only the **translated strings**; values and numbers, on the other hand, are taken from the **original file**. This way, _there is no need to copy the entire file directly, thereby avoiding the risk of ending up with two versions of the same translated file containing different numbers_.

If a translated file is not found, MECHA silently uses the Italian version.

**What this means in practice:**
- Translations and translated files are only necessary when you want to make your libraries accessible to people who don't speak your language.
- When you modify the original library, there’s nothing stopping you from adding names and strings in your own language for convenience in the original library, without having to use translation files.

---

## Managing your libraries with the Wizard

MECHA includes a built-in **Library Management Module** - AKA **Wizard** - (accessible from *Main Page → Edit → Settings → Libraries → Wizard*) that lets you create, inspect, and modify your library files without editing JSON by hand.

### What you can do in the Wizard

- **Open** any library file from `libraries\` or from any external path
- **Browse** the full tree of materials and entries in a structured view
- **Edit** values inline (double-click a cell to edit)
- **Add** new materials or entries with the **+** button
- **Remove** materials or entries with the **−** button
- **Reorder** entries up/down with the arrow buttons
- **Export** a selection from the current library to a standalone JSON file (useful for sharing a subset or creating a template)
- **Import** entries from an external JSON file into the active library (merge workflow)
- **Save** changes back to the file with a single click

### Typical workflow: adding a new pipe material

1. Open the Wizard from *Settings → Libraries → Wizard*
2. Click **Open** and select `libraries/piping.json`
3. In the tree, expand **Materiali Tubazioni** ( which means **piping material**)
4. Click **+** to add a new material group — type a name (e.g. *Copper*)
5. Add individual DN entries with the inner diameter, outer diameter and kg/m values
6. Click **Save**
7. Restart MECHA (or reload the module) — the new material appears in every pipe-sizing dropdown

> ℹ️ **Note**
> The Wizard validates the file structure before saving. If a required field is missing or has an incompatible type, an error message explains exactly what needs to be fixed.
> Always keep a backup of your library files before making bulk changes — the Wizard creates automatic backups with a timestamp suffix when overwriting an existing file.

### Translating a file
1. Open the Wizard from *Settings → Libraries → Wizard*
2. Activate the **Translation Mode**
3. Click on the **Create translatons** button
4. You will be asked to chose the `json` file to translate
5. The wizard will read the file and display its structure, along with the strings to be translated
6. Select the target language from the supported languages
7. Translate the strings and save without changing the name and withous changing the saving directory: **keep the name and location suggested by MECHA**
8. When you **reboot**, MECHA will automatically read the translation files

### Editing a translation file
1. Open the Wizard from *Settings → Libraries → Wizard*
2. Activate the **Translation Mode**
3. The **Open** button becomes **Open Translation**: click on it
4. You will be asked to open the `json` translation file
5. Edit the strings and save without changing the name and withous changing the saving directory: **keep the name and location suggested by MECHA**
8. When you **reboot**, MECHA will automatically read the translation files


## Backups and Restore

### Automatic backups

Every time you save a change through the Library Wizard, MECHA automatically creates a timestamped backup of the file **before** overwriting it.
The backup is placed in the same folder as the original, with this naming convention:

```
piping.json.bak.20260501-143022
```

The format is `<original filename>.bak.YYYYMMDD-HHmmss`.
Backups are never deleted automatically — you can remove them manually when no longer needed.

### Where are the default files?

The default library files are shipped with the installer and written to the `libraries\` folder on first install:

```
C:\Program Files\MECHAnical\libraries\
  piping.json
  insulation.json
  finishing.json
  duct.json
  hvac_materials.json
  pipe_roughness.json
  gas_properties.json
  Fluid.csv
  translations\
    piping.en.json
    insulation.en.json
    ...
```

The installer uses a **do-not-overwrite** policy: if a file already exists in `libraries\` (e.g. after an update), the installer **skips it** to protect your customisations.
This means updating MECHA to a new version will never reset your libraries.

### Restoring a file to its default

If you need to go back to the original shipped version of a library file:

1. Delete (or rename) the current file in `libraries\`  
   e.g. rename `piping.json` → `piping.json.old`
2. Re-run the MECHA installer — it will copy the default file back since the target no longer exists
3. Restart MECHA

Alternatively, copy any `.bak.*` file back to the original name to roll back to a specific earlier version.

You can find the original libraries files in this folder `MECHAnical\_internal\src\json`, as well. Keep in mind that these files are **replaced** every time MECHA is updated.

---

*[← Back to Home](Home)*
