## Table of Contents
- [0.5.0](#050)
  - [New](#new)
  - [Edit](#edit)
  - [Fix](#fix)
- [0.3.0 (pre-release)](#030-pre-release)
  - [New](#new-1)
  - [Edit](#edit-1)
  - [Fix](#fix-1)
- [0.2.9](#029)
  - [New](#new-2)
  - [Edit](#edit-2)
  - [Fix](#fix-2)
- [0.2.7](#027)
  - [New](#new-3)
  - [Edit](#edit-3)
- [0.2.6](#026)
  - [New](#new-4)
  - [Fix](#fix-3)
- [0.2.5](#025)
  - [New](#new-5)
  - [Edit](#edit-4)
  - [Fix](#fix-4)
- [0.2.4](#024)
  - [Fix](#fix-5)
  - [Edit](#edit-5)
  - [New](#new-6)
- [0.2.3](#023)
  - [New](#new-7)
  - [Fix](#fix-6)
- [0.2.2](#022)
  - [New](#new-8)
  - [Fix](#fix-7)
- [0.2.1](#021)
  - [Fix](#fix-8)
  - [New](#new-9)

# 0.5.0

MECHA is still distributed as a **free beta** (EULA § 1 and § 3). This version brings to everyone the features of the 0.3.0 beta series, plus new corrections and improvements. If you use v0.2.9, everything below is new for you.

⚠️ marks the changes that can **alter your results** when you reopen an old calculation.

## New

- **PDF report export** with results, theory, glossary, your logo and document data (beta feature, see below).
- **AHU sizing**, **Duct networks** and **Hydronic networks**: three new windows.
- **Libraries**: pipes, ducts and insulation downloadable from the MECHA website, a two-sided window to copy items, and an editable fittings library.
- **Projects**: a temporary project is ready at startup, and MECHA asks before closing unsaved calculations.
- **Tables**: choose the columns to show and copy the table to Excel or Word.
- **Theory panel** in every window that has a theory page, and **Online Wiki** (*Info* menu) in most windows.
- **Psychrometrics**: new input pairs *dew point + RH* and *dew point + enthalpy*.
- **AHU tags**: type `{` to choose from the list of placeholders; new ones for humidity, coil fluid flow rate and condensate.
- **Bill of quantities**: weight of insulation and finish.
- **Compressed gas piping**: condensate separator option.

## Edit

- ⚠️ **Steam piping**: a warning appears from Mach 0.3, and no result is shown from Mach 1.
- ⚠️ **Steam tables**: the saturation range ends at 350 °C (it was 373.95 °C).
- **Plant equipment**: the Manifold updates at every choice of series and DN.
- **Condensate piping**: tooltips on all input fields and clearer columns in *Recent calculations*.
- **Interface**: more consistent English terms; project messages and the Libraries window follow the chosen language; the AHU diagram follows the theme.
- **Theory pages** revised for most windows.
- **Installer**: smaller, removes the old internal files when updating, and includes the third-party licences. Your settings, libraries and projects are not touched.
- **Base components**: Python 3.14, PySide6 6.12 and KaTeX 0.19.1.
- **Security updates** of the Python libraries used by MECHA (EULA § 7).
- **Licence agreement**: EULA **1.2** (v0.2.9 had 1.0). The contact e-mail address is new, and the list of anonymous usage data in § 4 also includes the number of exported reports with their originating module and the clicks on the update download button. You can turn off the statistics in *Settings*.

## Fix

- ⚠️ **Fluid piping, hot water**: the viscosity of water was wrong and pressure drops were overestimated. They are now lower by about 8.5 % at 60 °C and 16 % at 80 °C.
- ⚠️ **Fluid piping, other corrections**: flow rate from power and valve Kv use the actual density; local losses use ξ from the shared library; an empty length gives no total pressure drop.
- ⚠️ **Steam and condensate piping**: roughness now depends on the material (galvanised steel 0.15 mm, copper 0.0015 mm; it was 0.046 mm for all).
- ⚠️ **DHW expansion vessel**: it was undersized, by about 20 % when heating from 10 to 60 °C (500 L: 39.2 L, it was 31.2 L).
- ⚠️ **Factory piping library**: wrong data corrected.
  - Copper: DN15 inner diameter 13.0 mm and 0.393 kg/m; DN20 0.863 kg/m.
  - Galvanised steel EN 10255, inner diameters from 1/2" to 4": 16.7, 22.3, 27.9, 36.6, 42.5, 53.9, 69.7, 81.7 and 106.3 mm.
  - **If MECHA is already installed, you keep your own copy of the library: correct these values in the library manager.**
- ⚠️ **Psychrometrics and Carrier diagram**: results no longer depend on the order of the inputs; a typed dew point is no longer rounded; in fog the excess water is treated as liquid; the wet-bulb temperature cannot exceed boiling; impossible states are reported and clear the old results.
- ⚠️ **Invalid or missing inputs** give no result instead of a wrong one (Plant equipment, compressed gas piping).
- ⚠️ **HVAC bill of quantities**: correct sheet thickness on the boundary between two size bands, and no result outside the bands.
- **Propylene glycol**: no freezing point is shown above 60 % (it was 0 °C).
- **Input limits**: values between −1 and 0 are now flagged when the minimum is 0.
- **Libraries**: numbers typed with a comma are saved correctly, and saving no longer overwrites other changes.
- **Dark theme**: the tree rows of the network windows are readable.

**Still in beta**

- **Report export** is a beta feature: every PDF carries a "MECHA BETA" watermark.
- **AHU**, **Duct networks** and **Hydronic networks** may change in the next versions.
- **Do not re-save a project made with 0.3.0 or later using MECHA 0.2.9 or older**: the new data would be silently lost. Keep a copy if you need to go back.

As with every MECHA version, results must always be verified before any professional or design use (EULA § 1).

# 0.3.0 (pre-release)

Beta series 0.3.0, 0.3.0.1, 0.3.0.2, 0.3.0.3 and 0.3.0.4: **pre-releases**, offered only to users who enabled beta updates in *Settings*. Everyone else stayed on 0.2.9. All the features below are included in 0.5.0. Some corrections change the results: **results may differ from the previous versions.**

## New

- **Export your calculations to PDF** (*Menu → Export...*) from every calculation window. Archival PDF (PDF/A-1b), results only or results and theory, report language independent from the app language, your firm and client logos, report templates (`.mtr` files).
- **The PDF report is a formal document**: cover page with table of contents, Results chapter, Theory chapter with numbered formulas and glossary, footer with notes, version and page number.
- **Customizable table columns** (*Menu → Table columns...*) and **Copy table** (right click or Ctrl+C) straight into Excel and Word.
- **Projects always ready to save**: a temporary project is ready as soon as MECHA starts, and MECHA asks before closing windows or projects with unsaved results.
- **AHU sizing (Air Handling Unit)**: designs an air handling unit as a diagram of blocks, with Summer and Winter scenarios, psychrometric chart of the treatments, technical data sheet for the manufacturer and calculation report. Heat recovery unit and desiccant wheel are still in development.
- **Duct networks**: pressure drop of a whole ductwork network, fittings library with Caleffi ξ coefficients, index (most unfavourable) circuit, branches and optional fan flow rate.
- **Hydronic networks**: pressure drop of a whole tree-shaped hydronic network, with branches, free outlets (flow rate and Δp), calculated pump head and automatic DN sizing.
- **Downloadable libraries** from the MECHA website (pipes by standard, galvanised and stainless steel ducts, insulation, roughness values), a two-sided **Libraries window** and an editable **fittings library**.
- **Bill of quantities**: weight of insulation and finish.
- **Compressed gas piping**: new *Condensate separator* checkbox for humid compressed air.
- **Theory panel**: one common button and panel in every window that has a theory page, also in Ductwork, Psychrometrics and Fluid piping.
- **Tooltips** on the input fields of the HVAC windows (quantity and typical range).

## Edit

- Project files move to **format 1.2** to store the new document and client fields. Older projects open normally and are upgraded when you save them. If you open a file created by a newer MECHA version, you are warned and the original file is protected.
- **Anonymous usage statistics** also count exported reports per module (never their content, title, file name or language). See EULA § 4 for the data collected and never collected; you can turn them off in *Settings*.
- The license agreement is updated to **EULA 1.1**.
- **Propylene glycol**: fluid data cover temperatures up to 120 °C.
- **Main page**: the buttons of the *Hydronics* group are arranged on a 2×2 grid.
- Report fonts are now **Inter** and **Source Sans 3** (SIL Open Font License).

## Fix

- **Psychrometrics**: wet-bulb temperature limited to boiling; fog (excess water) handled as liquid; physically impossible states are reported.
- **Steam tables**: saturation range limited to 350 °C.
- **Propylene glycol**: no freezing point above 60 % concentration (it was shown as 0 °C).
- **Fluid piping**: water limited to 0–100 °C; flow rate from power, valve Kv and water viscosity use the actual density; local losses use ξ from the shared library; an empty length gives no total Δp; internal diameters of galvanised steel per EN 10255.
- **Compressed gas piping**: an invalid pressure gives no result.
- **HVAC bill of quantities**: correct sheet thickness on the boundary between two size bands, and no result outside the bands.
- Several **English translations** corrected, and dependencies updated to versions with security fixes.

**Still in beta**

- Report export is a **beta feature**: every PDF carries a "MECHA BETA" watermark, whatever your license.
- **AHU sizing**, **Duct networks** and **Hydronic networks** are new and may change in the next versions.
- ⚠️ **Do not re-save a 0.3.0.x-beta project with MECHA 0.2.9 or older**: those versions do not know the new data and would silently drop it. Keep a copy if you need to go back.

# 0.2.9

## New

- Defaults let users highly customize each section, menu and numbers of MECHA.
- You can easily share defaults with your colleagues.

## Edit

- Now the names of the four modules are: HVAC, Hydronic, Steam and Condensate, Compressed Gases.
- Added contact email and links to the MECHA homepage and GitHub repository in the info window.

## Fix

- No flickering while opening “Theory” windows.

# 0.2.7

## New

- _Metric_ and _imperial_ unit systems: every module can now work in SI or US/imperial units.
- _Unit Converter_: a new standalone window, available from the Tools menu.
- _Number formatting_: choose how decimal places and thousand separators are displayed.

## Edit

- _No admin privileges_ required: MECHA now runs without administrator rights, so you no longer need to involve your IT department.
- _Units settings tab_: a new tab in the Settings window lets you customize the units of measurement for each MECHA module.
- HVAC module: pressure drop calculations now account for site _altitude_.

# 0.2.6

## New

- Projects! From now on you can save all your calculations inside *.mecha files. This means you can have a single file for each of your projects and all the calculations well organized within the file itself.
- Project Manager is a new interface where you can insert important information about the current project and see all the calculations made for that project.

## Fix

- Wiki Online can be reached directly from the Main Page.
- Fixed some typos.

# 0.2.5

## New

- Hello World! From now on, MECHA will also be available in English. You can easily set your preferred language (for now, Italian and English) on the settings page.
- New English version of MECHA website.
- New Wiki Page in the GitHub page: here you can understand **how to use** MECHA. Some pages are still under active writing phase. As much as possible, I’ll try to keep these pages updated.
- Your json libraries can also be shared with your colleagues in different languages: just edit the json translation files. In this way you don't need to duplicate the whole json library with the translation, but provide only the json translation files.
- New theory for Piping Interface.
- From now on, changelog will be in english only!

## Edit

- The setting page has a new GUI: a preview of what's coming in future versions 🙂
- The calculation of the manifold in the plant equipment module is now compliant with the ANTA association calculation method
- The Wizard GUI has been improved and now supports editing translation files

## Fix

- Corrected the name of the Carrier diagram

# 0.2.4

## Fix

- Corretto lo sfondo nelle impostazioni e nella pagina Info in funzione del tema (chiaro/scuro) del sistema

## Edit

- Modificato il nome delle pagine per renderlo coerente con la Main Page
- Miglioramenti grafici alla Main Page
- Migliorata la visualizzazione del pannello di Teoria in tutta l’applicazione
- Miglioramento al tasto di Teoria: ora è verde e facilmente riconoscibile in ogni modulo!

## New

- Aggiunta la finestra di calcolo e dimensionamento delle tubazioni per **aria compressa**. Attualmente sono supportate l’aria secca e l’aria umida.
- Aggiunta la teoria per la finestra di dimensionamento delle tubazioni con aria compressa.
- Aggiunto il file `pipe_roughness.json` in libreria in cui è riportata la rugosità delle tubazioni: questo file è liberamente personalizzabile dall’utente tramite il Wizard presente in MECHA.
- Aggiunta tubazione di acciaio zincato nel file `piping.json`

# 0.2.3

## New

- Nuova finestra per il calcolo delle tubazioni di recupero condensa comprensiva di pagina di teoria
- Aggiunta la pagina di teoria per la finestra sul dimensionamento delle tubazioni di vapore

## Fix

- Migliorata la visualizzazione delle pagine di teoria

# 0.2.2

## New

- Aggiunta finestra di calcolo delle tubazioni per vapore
- Aggiunto pop-up all’avvio di MECHA che avvisa quando è presente un nuovo aggiornamento

## Fix

- Aggiustata l’unità di misura delle perdite di carico lineari nella finestra “HVAC - Canali”

# 0.2.1

## Fix

- Risolto un bug nel computo tubazioni quando si aggiunge/rimuove una riga
- Risolto un bug nel computo tubazioni: ora premendo TAB la nuova riga viene creata quando si arriva all’ultima colonna

## New

- Aggiunto il calcolo delle proprietà del vapore