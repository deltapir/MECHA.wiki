# Condensate and Flash Steam Piping — Steam and Condensate

> **Bundle:** ♨️ Steam and Condensate

> ℹ️ This page has been updated to match MECHA version `0.5.0`.

Sizes and verifies the pipes of a condensate drain: from the pressure upstream and downstream of the steam trap and the condensate flow rate, it calculates how much flash steam forms and checks the velocity in the four sections of the line, choosing the nominal diameter (DN) of each one automatically or checking the DN you select.

---

## Contents

- [Purpose](#purpose)
- [When to use it](#when-to-use-it)
- [Workflow](#workflow)
  - [Sizing the four sections (pressures and flow rate → DN)](#sizing-the-four-sections-pressures-and-flow-rate--dn)
  - [Checking a known pipe (manual DN)](#checking-a-known-pipe-manual-dn)
- [Inputs](#inputs)
  - [General Conditions](#general-conditions)
  - [The four sections S1–S4](#the-four-sections-s1s4)
- [Outputs](#outputs)
- [Automatic sizing and check](#automatic-sizing-and-check)
- [Units and default values](#units-and-default-values)
- [Recent Calculations](#recent-calculations)
- [Menus](#menus)
- [Save to Project](#save-to-project)
- [Exporting the report](#exporting-the-report)
- [Theory panel](#theory-panel)
- [Practical tips](#practical-tips)

---

## Purpose

The **Condensate and Flash Steam Piping** module looks at the discharge of a steam trap. The hot condensate that comes from the equipment at pressure **P1** is released into a line at the lower pressure **P2**: part of it evaporates (*flash steam*) and the rest stays liquid. From the two pressures and the total condensate flow rate, the module calculates:

- the saturation temperature at P1 and at P2;
- the share of flash steam (**Quality**), the **Flash steam flow rate** and the **Flash liquid flow rate**;
- for each of the four sections of the line, the diameter, the flow rate and the mean velocity, with a check against the velocity limits (**Min.** and **Max.**) that you set.

The four sections are:

| Section | Path | Fluid in the pipe |
|---|---|---|
| **S1** | Equipment --> Steam trap | Hot condensate, at P1 |
| **S2** | Steam trap --> Flash steam separator | Flash steam, at P2 |
| **S3** | Flash steam separator --> Condensate Pipework | Residual liquid, at P2 |
| **S4** | Flash steam separator --> Secondary Steam Pipework | Flash steam, at P2 |

The module only checks the **velocity**: it does not show a pressure drop. For each section it works in two ways:

- **Pressures and flow rate → DN** — with **Automatic Sizing** on, MECHA finds the DN whose velocity falls between your **Min.** and **Max.** limits.
- **DN → velocity** — with **Automatic Sizing** off, you choose the DN and MECHA tells you whether the velocity is inside the limits.

---

## When to use it

- To size the condensate line that leaves a piece of equipment, up to the steam trap (S1)
- To size the pipe between the steam trap and a flash steam separator (S2) and the two lines that leave the separator: the condensate return (S3) and the flash steam line (S4)
- To know how much flash steam a drain produces at the pressures you have
- To verify that the DNs you have already chosen keep the velocity within acceptable limits
- To keep a list of the drains you have calculated and save it in the project

For the steam supply pipes, see [Steam Piping](Bundles-Steam-Piping). For the full set of saturation properties at a pressure or a temperature (enthalpy, density, latent heat), see [Steam Tables](Bundles-Steam-SteamTables).

---

## Workflow

### Sizing the four sections (pressures and flow rate → DN)

1. Open MECHA and click **Condensate and Flash Steam Piping** in the **Steam and Condensate** group of the splash screen.
2. In the **General Conditions** group, choose the pressure reference in the box next to each pressure: `bar(g)` (gauge) or `bar(a)` (absolute). Then type **P1 - Steam Pipework** (the pressure upstream of the steam trap) and **P2 - Condensate Pipework** (the pressure downstream of it). P1 must be higher than P2.
3. Type the **Flow rate**: the total condensate flow rate, in kg/h.
4. The **Flash steam calculation** group (**Tsat at P1**, **Tsat at P2**, **Quality**, **Flash steam flow rate**, **Flash liquid flow rate**) and the four sections update when you press Enter or leave the field, and when you change a list.
5. Keep **Automatic Sizing** ticked (it is ticked when the window opens). MECHA selects the DN of every section.
6. If needed, change the velocity limits (**Constraints**: **Min.** and **Max.**) and the **Piping** material of each section. The results follow immediately.
7. Read, for every section, the **DN**, the **Diameter** (inner and outer), the **Flow rate**, the **Velocity** and the result of the check (**✓ Verified** or **⚠ Out of range**).
8. Click **Save Piping** to add the drain to the Recent Calculations.

![Condensate and Flash Steam Piping window with the four sections sized and the Recent Calculations panel](images/Bundles-Steam-Condensate-1.png)

*Condensate at 8 bar(g) discharged to 0.5 bar(g) with a Flow rate of 1000 kg/h and Automatic Sizing on: Quality 12.35 % gives 123.49 kg/h of flash steam and 876.51 kg/h of residual liquid, and the four sections are sized at DN20 (S1), DN50 (S2), DN15 (S3) and DN50 (S4), all Verified. The Recent Calculations panel also lists the 500 kg/h and 1500 kg/h cases.*

### Checking a known pipe (manual DN)

1. Follow steps 1–4 above.
2. Untick **Automatic Sizing** to choose the DN of all four sections by hand, or untick only the box next to the **DN** list of the sections you want to choose by hand.
3. Select the **Piping** material and the **DN** in each section.
4. Read the **Velocity** and the check result of the section. It shows **✓ Verified** (green) if the velocity is between **Min.** and **Max.**, **⚠ Out of range** if it is not, and **✗ Missing data** if some data is missing or not valid.

![Condensate and Flash Steam Piping window with the DN chosen by hand and section S2 out of range](images/Bundles-Steam-Condensate-2.png)

*Condensate at 10 bar(a) discharged to 2 bar(a) with a Flow rate of 2500 kg/h and Automatic Sizing off: with DN50 chosen in S2 the flash steam (292.97 kg/h) travels at 31.13 m/s, above the 25 m/s Max., and S2 shows Out of range while S1, S3 and S4 are Verified.*

---

## Inputs

### General Conditions

| Field | Description | Notes |
|---|---|---|
| P1 - Steam Pipework | Pressure upstream of the steam trap | Absolute or gauge according to the box next to it (`bar(g)` / `bar(a)`). It starts empty. It must be higher than P2 |
| P2 - Condensate Pipework | Pressure downstream of the steam trap, in the condensate pipework | Same box and same range as P1. If it is not lower than P1 the field turns red and no result is shown |
| Flow rate | Total condensate flow rate (kg/h) | Starts empty. From 0.01 to 100 000 kg/h. If it is empty or zero (once both pressures are valid) the field turns red and no result is shown |
| Automatic Sizing | Selects the DN of all four sections automatically | Ticked when the window opens. It switches on or off the box of every section together; see [Automatic sizing and check](#automatic-sizing-and-check) |

The pressures are accepted from about 0.006 bar(a) to 165 bar(a) (the range of the steam data), whichever reference you choose. A pressure outside the range turns the field red and no result is shown.

### The four sections S1–S4

Each section has its own group, with the same fields. Section S1 is titled **S1: Equipment --> Steam trap**, S2 **S2: Steam trap --> Flash steam separator**, S3 **S3: Flash steam separator --> Condensate Pipework** and S4 **S4: Flash steam separator --> Secondary Steam Pipework**.

| Field | Description | Notes |
|---|---|---|
| Piping | Pipe material and series | A list for every section. From the pipe library: the factory classes are *Steel UNI EN 10255, Light series*, *Medium series* and *Heavy series*, *Galvanized steel EN 10255* and *Copper*; the classes you import are added to the list (see [Practical tips](#practical-tips)). It sets the DNs that are available |
| DN | Nominal diameter | A list, with a checkbox next to it. With the box ticked MECHA selects the DN and the list is disabled; with the box unticked you choose the DN |
| Constraints — Min. / Max. | Velocity limits of the section (m/s) | From 0.01 to 200 m/s, with Min. not greater than Max. Factory values: see [Units and default values](#units-and-default-values) |

---

## Outputs

**Flash steam calculation**

| Result | Description | Unit |
|---|---|---|
| Tsat at P1 | Saturation temperature at the upstream pressure | °C |
| Tsat at P2 | Saturation temperature at the downstream pressure | °C |
| Quality | Share, by mass, of the condensate that evaporates when the pressure drops from P1 to P2 | % |
| Flash steam flow rate | Flow rate of the flash steam | kg/h |
| Flash liquid flow rate | Flow rate of the residual liquid | kg/h |

**For each section S1–S4**

| Result | Description | Unit |
|---|---|---|
| Diameter | Two values, inner and outer diameter of the selected DN. The calculation uses the inner one | mm |
| Flow rate | Flow rate of the section: in S1 the total condensate flow rate, in S2 and S4 the flash steam, in S3 the residual liquid | kg/h |
| Velocity | Mean velocity in the pipe | m/s |
| Check (the field under **Constraints**, without a label) | ✓ Verified / ⚠ Out of range / ✗ Missing data | — |

Every numeric field shows its unit of measure next to it. The window does not show a pressure drop: only the velocity is checked. In S2 the velocity refers to the flash steam alone; the criteria and the assumptions are explained in the **Theory** panel.

When the pressures or the flow rate are missing or not valid, when P1 is not higher than P2, or when the flash quality is outside the physical range, the results stay empty and the four sections show **✗ Missing data**. If the velocity limits of one section are not valid (empty, zero, or Min. higher than Max.), the fields turn red and only that section stays empty.

---

## Automatic sizing and check

**Automatic Sizing** (General Conditions) and the checkbox next to the **DN** list of each section work together:

- Ticking or unticking **Automatic Sizing** ticks or unticks the box of all four sections.
- Unticking the box of one section unticks **Automatic Sizing**; when the boxes of all four sections are ticked again, **Automatic Sizing** is ticked again.
- The **DN** list of a section is disabled while its box is ticked (MECHA controls it) and enabled when it is not.

When the box of a section is ticked:

- MECHA goes through the DNs of the material of that section, starting from the smallest, and selects the first one whose velocity is **between the Min. and the Max.** of the section. The result is a commercial DN that is no larger than strictly necessary.
- If no DN of the material gives a velocity inside the limits, MECHA does **not** change the DN: the one that was already in the list is kept, and the check field shows **⚠ Out of range**. Relax the limits, change the material, or choose the DN by hand.

The check field shows **✓ Verified** when the velocity is between **Min.** and **Max.** (inclusive) and **⚠ Out of range** when it is below the Min. or above the Max. Every section is checked on its own limits.

---

## Units and default values

**Units.** Click the unit shown next to a field (or on the header of a column of the Recent Calculations table) to open a menu of the available units. The change applies to all the fields of the same quantity, in this window only, and is saved in the project together with the recent calculations. For the pressures, right-click the **bar(g)** / **bar(a)** box, or choose **Change unit…** at the end of its list.

**Default values.** When the window opens the fields are filled in with default values; the pressures and the **Flow rate** always start empty. The factory values are:

| Setting | Factory value |
|---|---|
| Pressure references (P1 and P2) | `bar(g)` |
| Automatic Sizing | on |
| Piping (all sections) | *Steel UNI EN 10255, Light series* |

| Section | Min. (m/s) | Max. (m/s) |
|---|---|---|
| S1 | 0.3 | 1 |
| S2 | 15 | 25 |
| S3 | 0.3 | 1.5 |
| S4 | 15 | 25 |

You can change the defaults:

- right-click on a field: **Save as default for this app** or **Save as default for all Steam and Condensate**, and **Restore Factory Settings**;
- **Edit → Restore Default Settings**: puts all the fields back to the default values (MECHA asks for confirmation if some of them are different);
- **Edit → Default settings for this app…**: opens the Settings page with the default values of this window.

---

## Recent Calculations

The **Recent Calculations** panel keeps the drains you have calculated.

1. Click **Save Piping**: the current calculation is added to the table with the name *Condensate piping N*. The panel opens by itself if it was closed. If the pressures are not valid or the flow rate is not greater than zero, MECHA shows an **Invalid data** message and does not add the row.
2. Click **Recent Calculations -->** (the button changes to **Recent Calculations <--**) to open or close the panel.
3. The table shows one row per calculation, with these columns: **Name**, **Material S1**, **P2** and **P1** (with `(a)` or `(g)`), **Flow rate** (the total condensate), **DN S1** and **Flow rate S1**, **DN S2** and **Flow rate S2**, **DN S3** and **Flow rate S3**, **DN S4** and **Flow rate S4**. Some columns can be hidden with **Edit → Table columns...** (see [Menus](#menus)).
4. Select a row and use the buttons:
   - **Open Piping** — loads that calculation back into the window: pressures, flow rate, materials, DNs, limits and automatic sizing;
   - **Remove Piping** — deletes the row;
   - **Up** / **Down** — moves the row in the list.
   If no row is selected, MECHA says **No rows selected** and asks you to select one first.

The table does not store the outcome of the check: open the row to see it again.

---

## Menus

| Menu | Item | What it does |
|---|---|---|
| Menu | **Save to Project** | Stores the table of the Recent Calculations in the open project — see [Save to Project](#save-to-project) |
| Menu | **Export...** | Opens the Export report window — see [Exporting the report](#exporting-the-report) |
| Menu | **Exit** | Closes the window. If the Recent Calculations have unsaved changes, MECHA asks whether to save them first (**Unsaved changes**) |
| Edit | **Table columns...** | Chooses which columns of the Recent Calculations table are shown (on screen and in the report). The item is disabled when the report options of your license do not include it; in the current beta version all options are available — see [Reports](Concepts-Reports#beta-and-report-levels) |
| Edit | **Settings** | Present in the menu but disabled in this window |
| Edit | **Restore Default Settings** | Puts the fields of the window back to your default values. If some fields differ from the defaults, MECHA asks for confirmation first |
| Edit | **Default settings for this app…** | Opens the Settings page with the default values of this window |
| Info | **Online Wiki** | Opens this page in your web browser. If the browser cannot be opened, MECHA shows an error message |

---

## Save to Project

Use **Menu → Save to Project** to store the table of the Recent Calculations, together with the units you have chosen, in the open project. If there is no row, MECHA tells you to save at least one calculation first. When the table has changes that are not in the project yet, MECHA asks if you want to save them before closing the window. See [Projects](Concepts-Projects).

---

## Exporting the report

> ⚠️ Report export is a beta feature: every PDF carries a diagonal **MECHA BETA** watermark, whatever your license.

**Menu → Export...** creates a PDF calculation report. The options of the Export report window, the cover page, the header and the footer are described in [Reports](Concepts-Reports). In this window you can export:

- **Selected calculation** — the calculation on screen, or the row selected in the Recent Calculations table. For one drain the report contains:
  - the **input data**: pressure upstream (P1) and of the condensate network (P2), each with its reference (absolute or gauge), and the condensate flow rate;
  - the **results**: flash quality (%), flash steam flow rate and residual condensate flow rate;
  - a table of the four sections with material, DN, flow rate, velocity, minimum and maximum velocity and the outcome of each check, and how many sections are verified out of four;
  - warnings, if any: velocity out of the limits, missing data, DN chosen automatically.
- **Whole module** — the Recent Calculations table, with the columns you have chosen and an extra **Outcome** column, followed by a summary of how many drains are verified and the same warnings. It is available only when the table contains rows.

If the window has no valid calculation, MECHA tells you that there is nothing to export. With **Results and theory** the theory chapter of this window is added to the PDF.

---

## Theory panel

The green **Theory** button, in the row of buttons at the bottom of the window, to the left of **Save Piping** (the order is **Theory**, **Save Piping**, **Recent Calculations -->**), opens and closes the Theory panel on the side of the window. The panel is closed when the window opens. See [Theory Panel](Theory-Panel).

---

## Practical tips

- **Pressures first, and in the right scale.** Check the box next to each pressure before typing: 8 bar(g) and 8 bar(a) are different. P1 and P2 have their own box. The reference is saved with every row of the Recent Calculations (`(g)` or `(a)`).
- **P1 must be higher than P2.** Otherwise the P2 field turns red and the results stay empty.
- **Adjust the limits to your design criteria.** The factory limits are only a starting point; the flash steam sections (S2 and S4) have much higher velocity limits than the liquid ones (S1 and S3). Change them before relying on the automatic sizing, and save your own values as defaults (see [Units and default values](#units-and-default-values)).
- **S2 is the most sensitive section.** Downstream of the trap the flash steam and the liquid travel together: if S2 is **Out of range**, increase its DN or, if the automatic sizing cannot find one, review its limits. The working assumptions are in the **Theory** panel.
- **When automatic sizing finds no DN.** The DN is not changed (it is the one that was already in the list) and the section is flagged **⚠ Out of range**: do not trust that DN, choose a different one by hand or change the limits or the material.
- **One material per section.** Every section has its own **Piping** list; the Recent Calculations table shows only the material of S1.
- **Several drains.** Use **Save Piping** after each case and compare them in the table; **Open Piping** brings one back into the window.
- **More pipe classes.** The **Piping** lists start with the factory classes. More pipe classes can be downloaded from the MECHA website and imported from the main window, **Edit → Libraries…**: see [First Launch and Libraries](Getting-Started-First-Launch). The list is read when the window opens: close and reopen **Condensate and Flash Steam Piping** to see the change.
- **Check the results.** MECHA is a calculation aid: always verify the results before professional use.

---

> 🔍 **For the underlying theory**
> Open this module in MECHA and click the green **Theory** button.
> The panel contains formulas, working assumptions, validity ranges, and bibliographic references for this window.

---

*[← Back to Home](Home)*
