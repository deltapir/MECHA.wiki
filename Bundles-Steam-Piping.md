# Steam Piping — Steam and Condensate

> **Bundle:** ♨️ Steam and Condensate

> ℹ️ This page has been updated to match MECHA version `0.5.0`.

Sizes and verifies individual steam pipes: given the heat output or the mass flow rate it dimensions the pipe to a commercial nominal diameter; given a known pipe it verifies velocity and pressure drop or back-calculates the maximum allowable flow rate. The steam properties are taken from the pressure you enter.

> ℹ️ This page describes **saturated steam**. Superheated steam is *(in development)*: see [Steam properties](#steam-properties).

---

## Contents

- [Purpose](#purpose)
- [When to use it](#when-to-use-it)
- [Workflow](#workflow)
  - [Sizing a branch (heat output or flow rate → DN)](#sizing-a-branch-heat-output-or-flow-rate--dn)
  - [Checking a known pipe (DN → velocity / pressure drop)](#checking-a-known-pipe-dn--velocity--pressure-drop)
  - [Finding the maximum flow rate (DN → flow rate)](#finding-the-maximum-flow-rate-dn--flow-rate)
- [Inputs](#inputs)
  - [Fluid Properties](#fluid-properties)
  - [Piping](#piping)
  - [Calculations](#calculations)
- [Outputs](#outputs)
- [Calculation modes](#calculation-modes)
  - [Calculate: Heat Output / Flow rate](#calculate-heat-output--flow-rate)
  - [Check modes](#check-modes)
  - [Check = Flow rate](#check--flow-rate)
  - [Auto-sizing (DN checkbox)](#auto-sizing-dn-checkbox)
  - [Steam properties](#steam-properties)
- [Velocity warning](#velocity-warning)
- [Units and default values](#units-and-default-values)
- [Recent Calculations](#recent-calculations)
- [Menus](#menus)
- [Save to Project](#save-to-project)
- [Exporting the report](#exporting-the-report)
- [Theory panel](#theory-panel)
- [Practical tips](#practical-tips)

---

## Purpose

The **Steam Piping** module sizes and checks individual branches of saturated steam distribution. The steam properties (density, saturation temperature, enthalpy, viscosity, latent heat) come from the pressure; the module then selects a commercial nominal diameter (DN) from the pipe material library, or checks the diameter you choose.

It operates in two workflow directions:

- **Heat output / flow rate → DN** — given the heat output or the mass flow rate of the steam, it finds the smallest DN that satisfies the active design limits.
- **DN → flow rate** — given a known pipe, it calculates the flow rate that corresponds to the limits you set (velocity, pressure drop, or both).

---

## When to use it

- During the design of a steam distribution to size the DN of each branch
- To verify that an existing or assumed DN keeps velocity and pressure drop within acceptable limits
- To find the steam flow rate (and the heat output) a given pipe can carry at the limits you set
- To keep a list of the pipes you have calculated and save it in the project

For the pipes that carry the condensate and the flash steam, see [Condensate and Flash Steam Piping](Bundles-Steam-Condensate). For the saturation temperature, density and latent heat of the steam at a given pressure, see [Steam Tables](Bundles-Steam-SteamTables).

---

## Workflow

### Sizing a branch (heat output or flow rate → DN)

1. Open MECHA and click **Steam Piping** on the splash screen.
2. In the **Fluid Properties** group, choose the pressure reference in the box next to **Pressure**: `bar(a)` (absolute) or `bar(g)` (gauge). Then type the **Pressure** of the steam.
3. The steam properties on the right (**Saturation Temperature**, **Density**, **Enthalpy**, **Dynamic Viscosity**, **Latent Heat**) update when you press Enter or leave the field. The **Steam** list shows **Saturated** and **Temperature** shows the saturation temperature: both are read-only.
4. Set the design limits — **Velocity** and/or **Pressure losses** (Min. and Max.).
5. In the **Piping** group, select the **Material** (pipe series).
6. If the pipe is insulated, type the **Insulating Thickness**.
7. In the **Calculations** group, set **Calculate**:
   - `Heat Output` — you enter the **Flow rate** (kg/h) and MECHA calculates the heat output;
   - `Flow rate` — you enter the **Heat Output** (kW) and MECHA calculates the flow rate.
8. In **Check**, select `Pressure losses`, `Velocity` or `Both`.
9. Tick the checkbox next to **DN**. MECHA goes through the DN list of the material and selects the smallest diameter that satisfies the active limits.
10. Read the selected DN, the velocity and the pressure losses in the **Calculations** group, and the result of the **Check** field.

![Steam Piping window with an auto-sized branch and the Recent Calculations panel](images/Bundles-Steam-Piping-1.png)

*Saturated steam at 5 bar(g) (Saturation Temperature 158.92 °C) with Calculate set to Flow rate, Check set to Both, auto-sized DN and 50 mm of insulation: 1000 kW of Heat Output need 1726.32 kg/h and DN80, with Velocity 28.46 m/s and Pressure losses 280.82 Pa/m (Verified). The Recent Calculations panel also lists the 250 kW and 500 kW pipes (DN50 and DN65).*

### Checking a known pipe (DN → velocity / pressure drop)

1. Follow steps 1–8 above, but **do not** tick the DN checkbox.
2. Select the desired **DN** from the dropdown.
3. The results update when you press Enter or leave a field, and when you change a list. The **Check** field shows **✓ Verified** (green) if the values are inside the Min–Max range of the active limits, **⚠ Out of range** if they are not, and **✗ Missing data** if some data needed for the check is missing or not valid.

### Finding the maximum flow rate (DN → flow rate)

1. Follow steps 1–2 above and select the **Material** and the **DN** manually.
2. In **Check**, select `Flow rate`.
3. Enter the limits in the **Velocity** and **Pressure losses** rows (in this mode the first column is relabelled **Max**; see [Check = Flow rate](#check--flow-rate)).
4. Read the **Flow rate**, the **Heat Output**, the **Velocity** and the **Pressure losses** that result.

![Maximum flow rate of a known pipe with Check set to Flow rate](images/Bundles-Steam-Piping-2.png)

*Maximum flow rate of a DN80 pipe with saturated steam at 8 bar(g) (Saturation Temperature 175.42 °C) and 50 mm of insulation, with Check set to Flow rate and both limits ticked (Max 30 m/s and 300 Pa/m): Flow rate becomes a result, 2169.14 kg/h (1223.21 kW of Heat Output), limited by the Pressure losses (299.98 Pa/m), with Velocity 24.36 m/s.*

---

## Inputs

### Fluid Properties

| Field | Description | Notes |
|---|---|---|
| Steam | Steam type | Read-only in this version: **Saturated**. **Superheated** is in the list but cannot be selected yet *(in development)* |
| Temperature | Steam temperature (°C) | For saturated steam it shows the saturation temperature and is greyed out; it is not an input |
| Pressure | Steam pressure | Absolute or gauge according to the box next to it (`bar(a)` / `bar(g)`). It starts empty. Values outside the range of the steam data (from about 0.006 bar(a) to 165 bar(a)) turn the field red and no result is shown |
| Velocity — Min. / Max. | Design velocity limits (m/s) | Used as limits for the check and for the sizing. Factory values: 10 and 30 m/s |
| Pressure losses — Min. / Max. | Design limits of the pressure drop per unit length (Pa/m) | Used as limits for the check and for the sizing. Factory values: 150 and 300 Pa/m |

The two tick boxes next to the **Velocity** and **Pressure losses** limits show which limits are active. They follow the **Check** selection; ticking or unticking them changes **Check** accordingly, and at least one of the two always stays ticked.

### Piping

| Field | Description | Notes |
|---|---|---|
| Material | Pipe material and series | From the pipe library. The factory classes are *Steel UNI EN 10255, Light series*, *Medium series* and *Heavy series*, *Galvanized steel EN 10255* and *Copper*; the classes you import are added to the list (see [Practical tips](#practical-tips)) |
| Insulating Thickness | Thickness of the insulation (mm) | Used only to calculate Dext tot; from 0 to 500 mm |
| DN | Nominal diameter | Selected automatically (checkbox next to it ticked) or manually |
| Dint | Internal pipe diameter (mm) | Read-only; set from the DN |
| Dext | External pipe diameter (mm) | Read-only; set from the DN |
| Dext tot | External diameter including insulation (mm) | Read-only; Dext + 2 × insulation thickness |
| Friction Factor | Friction factor of the pipe | Read-only result |

### Calculations

| Field | Description | Notes |
|---|---|---|
| Calculate | Quantity that MECHA calculates | `Heat Output` or `Flow rate` |
| Heat Output | Thermal power carried by the steam (kW) | Input when Calculate = `Flow rate`; result when Calculate = `Heat Output`. It is linked to the flow rate through the **Latent Heat** of the steam |
| Flow rate | Mass flow rate of the steam (kg/h) | Input when Calculate = `Heat Output`; result when Calculate = `Flow rate`. The volumetric flow rate in m³/h next to it is always a result |
| Check | Limits against which the pipe is checked or sized | `Pressure losses`, `Velocity`, `Both`, `Flow rate` |

The **Flow rate** and **Heat Output** fields accept values up to 99 999 (kg/h and kW).

---

## Outputs

| Result | Description | Unit |
|---|---|---|
| Saturation Temperature | Boiling temperature at the given pressure | °C |
| Density | Steam density at the given pressure | kg/m³ |
| Enthalpy | Specific enthalpy of the steam | kJ/kg |
| Dynamic Viscosity | Dynamic viscosity of the steam | µPa·s |
| Latent Heat | Heat released per kilogram of steam when it condenses | kJ/kg |
| Dint, Dext, Dext tot | Diameters of the selected DN, without and with insulation | mm |
| Friction Factor | Friction factor of the pipe | — |
| Flow rate (m³/h) | Volumetric flow rate of the steam | m³/h |
| Heat Output / Flow rate | The quantity that you did not enter (see **Calculate**) | kW / kg/h |
| Reynolds number | Flow regime in the pipe | — |
| Velocity (Calculations group) | Mean steam velocity in the pipe | m/s |
| Pressure losses (Calculations group) | Distributed pressure drop per unit length | Pa/m |
| Check | ✓ Verified / ⚠ Out of range / ✗ Missing data | — |

The pressure drop is given **per metre of pipe**: the window has no length field, so for a whole branch multiply the result by the length of the run.

Every numeric field shows its unit of measure next to it.

---

## Calculation modes

### Calculate: Heat Output / Flow rate

| Calculate | You enter | MECHA calculates |
|---|---|---|
| `Heat Output` | Flow rate (kg/h) | Heat Output, volumetric flow rate |
| `Flow rate` | Heat Output (kW) | Flow rate (kg/h and m³/h) |

In both cases velocity, pressure losses and DN check are calculated from the flow rate.

### Check modes

| Check | Active limits | What MECHA does |
|---|---|---|
| `Pressure losses` | Pressure losses only | Verifies the pressure drop against its limits; with auto-sizing it finds the DN that satisfies it |
| `Velocity` | Velocity only | Verifies the velocity against its limits; with auto-sizing it finds the DN that satisfies it |
| `Both` | Pressure losses and velocity | Both limits must be satisfied |
| `Flow rate` | Both | Calculates the flow rate for the selected DN — see below |

The **Check** field shows **✓ Verified** when the value is inside the Min–Max range of the active limits, **⚠ Out of range** when it is outside (above the Max or below the Min), **✗ Missing data** when the data needed for the check is not complete. All four limit fields must be filled in, even if one of the two limits is not active: with an empty limit the **Check** field shows **✗ Missing data**.

### Check = Flow rate

With `Flow rate` selected in **Check**, MECHA does not check a flow rate you entered: it **calculates** the flow rate that the selected DN carries at the limits you set.

- The **Max** fields of the limits are disabled, and the limit columns are relabelled: the first column (the one normally called **Min.**) becomes **Max**, the second shows **-**. The values you enter in the first column are the limits that are used.
- Both limits (velocity and pressure losses) are active. If both give a flow rate, **the lower of the two** is used.
- **Flow rate** and **Heat Output** are both results and cannot be edited, and the **Check** result field is empty: no verdict is given in this mode.
- The **DN** checkbox is disabled: select the DN manually from the dropdown.

### Auto-sizing (DN checkbox)

When the checkbox next to **DN** is ticked:

- The DN dropdown is disabled (MECHA controls it).
- MECHA goes through the DNs of the selected material, starting from the smallest, and selects the first one whose velocity and/or pressure drop do not exceed the **Max** of the active limits.
- The result is a commercial DN that is no larger than strictly necessary.
- If no DN of the material satisfies the limits, MECHA keeps the largest one and the **Check** field shows **⚠ Out of range**.
- The **Min** limits are not used to choose the DN: if the selected DN gives a value below a **Min**, the **Check** field shows **⚠ Out of range**.

When the checkbox is unticked, the DN dropdown is enabled again for manual selection.

### Steam properties

The **Steam** list has two entries, **Saturated** and **Superheated**, but it is disabled: in this version the module calculates **saturated steam** only, for which pressure and temperature are linked, and for this reason **Temperature** is not an input. **Superheated** steam *(in development)* will be available in a future version.

---

## Velocity warning

Steam can reach high velocities. When the velocity gets close to the speed of sound in the steam, the **Velocity** field turns yellow: hover over it to read the explanation (the calculated pressure drop is no longer reliable). If the flow rate cannot pass through the pipe at all, MECHA shows no velocity, pressure drop, Reynolds number or friction factor (and, with **Check** = `Flow rate`, no flow rate and no heat output either), the **Velocity** field turns red and the **Check** field shows a red ✗ status. In both cases increase the DN or reduce the flow rate. The criteria are explained in the **Theory** panel.

---

## Units and default values

**Units.** Click the unit shown next to a field (or on the header of a column of the Recent Calculations table) to open a menu of the available units. The change applies to all the fields of the same quantity, in this window only, and is saved in the project together with the recent calculations. For the pressure, right-click the **bar(a)** / **bar(g)** box, or choose **Change unit…** at the end of its list.

**Default values.** When the window opens the fields are filled in with default values: for example **bar(a)**, **Heat Output**, the **Pressure losses** check, the limits 10–30 m/s and 150–300 Pa/m, and the *Steel UNI EN 10255, Light series* material. The pressure always starts empty. You can change the defaults:

- right-click on a field: **Save as default for this app** or **Save as default for all Steam and Condensate**, and **Restore Factory Settings**;
- **Edit → Restore Default Settings**: puts all the fields back to the default values (MECHA asks for confirmation if some of them are different);
- **Edit → Default settings for this app…**: opens the Settings page with the default values of this window.

---

## Recent Calculations

The **Recent Calculations** panel keeps the pipes you have calculated.

1. Click **Save Piping**: the current pipe is added to the table with the name *Piping N*. The panel opens by itself if it was closed. If the flow rate or the diameter is not greater than zero, MECHA shows an **Invalid data** message and does not add the row.
2. Click **Recent Calculations -->** (the button changes to **Recent Calculations <--**) to open or close the panel.
3. The table shows one row per pipe, with these columns: **Name**, **Steam**, **Pressure** (with `(a)` or `(g)`), **Temperature**, **Material**, **DN**, **Flow rate**, **Check**, **Calculate**, **Pressure Drop** and **Vel.**. **Check** and **Calculate** show the options you chose, not the outcome of the check. **Pressure Drop** is the pressure drop per unit length (Pa/m). Some columns can be hidden with **Edit → Table columns...** (see [Menus](#menus)).
4. Select a row and use the buttons:
   - **Open Piping** — loads that pipe back into the window;
   - **Remove Piping** — deletes the row;
   - **Up** / **Down** — moves the row in the list.
   If no row is selected, MECHA says **No rows selected** and asks you to select one first.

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

Use **Menu → Save to Project** to store the table of the Recent Calculations, together with the units you have chosen, in the open project. If there is no row, MECHA tells you to save at least one pipe first. When the table has changes that are not in the project yet, MECHA asks if you want to save them before closing the window. See [Projects](Concepts-Projects).

---

## Exporting the report

> ⚠️ Report export is a beta feature: every PDF carries a diagonal **MECHA BETA** watermark, whatever your license.

**Menu → Export...** creates a PDF calculation report. The options of the Export report window, the cover page, the header and the footer are described in [Reports](Concepts-Reports). In this window you can export:

- **Selected calculation** — the calculation on screen, or the row selected in the Recent Calculations table. For one pipe the report contains:
  - the **input data**: steam type, pressure (with its reference, absolute or gauge), material, nominal diameter, heat output, flow rate, insulating thickness, velocity and pressure-gradient limits (minimum and maximum), and the **Check** mode;
  - the **results**: velocity and pressure losses per unit length;
  - the outcome of the check (verified, not verified, or not verifiable because of missing data); with **Check** = `Flow rate` no outcome is given;
  - warnings, if any: out of limits, missing data, DN chosen automatically.
- **Whole module** — the Recent Calculations table, with the columns you have chosen and an extra **Outcome** column, followed by a summary of how many pipes are verified out of those checked and the same warnings. It is available only when the table contains rows.

If the window has no valid calculation, MECHA tells you that there is nothing to export. With **Results and theory** the theory chapter of this window is added to the PDF.

---

## Theory panel

The green **Theory** button, in the row of buttons at the bottom of the window, to the left of **Save Piping** (the order is **Theory**, **Save Piping**, **Recent Calculations -->**), opens and closes the Theory panel on the side of the window. The panel is closed when the window opens. See [Theory Panel](Theory-Panel).

---

## Practical tips

- **Type the pressure first.** Every steam property depends on it: until the pressure is valid the properties and the results stay empty and **Check** shows **✗ Missing data**.
- **Gauge or absolute?** Check the box next to **Pressure** before typing: 5 bar(g) and 5 bar(a) are different steam states. The reference is saved with every row of the Recent Calculations (`(g)` or `(a)`).
- **Starting from the load.** If you know the thermal load of the user, set **Calculate** = `Flow rate`, type the **Heat Output** and read the steam flow rate.
- **Keep all four limits filled in.** The factory values are 10–30 m/s and 150–300 Pa/m; adjust them before using auto-sizing. With auto-sizing only the **Max** values choose the DN, the **Min** values are used by the **Check** field.
- **Auto-sizing with `Both`** selects the DN that satisfies velocity and pressure drop together. If no DN meets both, relax one of the limits, or choose a pipe material with larger diameters.
- **Small DN, large flow rate.** If the velocity is very high MECHA warns you (see [Velocity warning](#velocity-warning)): increase the DN or reduce the flow rate.
- **Insulating Thickness** affects only Dext tot; it has no effect on the hydraulic calculation.
- **Pressure drop per metre.** The result does not include the length of the pipe or any fitting: use it to compare the branch with your limits, then multiply by the length.
- **More pipe classes.** The **Material** list starts with the factory classes. More pipe classes can be downloaded from the MECHA website and imported from the main window, **Edit → Libraries…**: see [First Launch and Libraries](Getting-Started-First-Launch). The list is read when the window opens: close and reopen **Steam Piping** to see the change.
- **Check the results.** MECHA is a calculation aid: always verify the results before professional use.

---

> 🔍 **For the underlying theory**
> Open this module in MECHA and click the green **Theory** button.
> The panel contains formulas, working assumptions, validity ranges, and bibliographic references for this window.

---

*[← Back to Home](Home)*
