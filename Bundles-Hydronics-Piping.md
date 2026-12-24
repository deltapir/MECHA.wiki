# Fluid Piping — Hydronics

> **Bundle:** 💧 Hydronics

> ℹ️ This page has been updated to match MECHA version `0.5.0`.

Sizes and verifies individual pipe branches for liquid circuits: given a flow rate or heat load it dimensions the pipe to a commercial nominal diameter; given a known pipe it verifies velocity and pressure drop or back-calculates the maximum allowable flow rate.

> ℹ️ To calculate the pressure drops of a whole branched network and the pump head, use [Hydronic Networks](Bundles-Hydronics-Networks).

---

## Contents

- [Purpose](#purpose)
- [When to use it](#when-to-use-it)
- [Workflow](#workflow)
  - [Sizing a branch (flow rate or heat load → DN)](#sizing-a-branch-flow-rate-or-heat-load--dn)
  - [Checking a known pipe (DN → velocity / pressure drop)](#checking-a-known-pipe-dn--velocity--pressure-drop)
  - [Finding the maximum flow rate (DN → flow rate)](#finding-the-maximum-flow-rate-dn--flow-rate)
- [Inputs](#inputs)
  - [Fluid Properties](#fluid-properties)
  - [Piping](#piping)
  - [Calculations](#calculations)
  - [Pressure losses](#pressure-losses)
- [Outputs](#outputs)
- [Calculation modes](#calculation-modes)
  - [Calculate: Heat load / Flow rate](#calculate-heat-load--flow-rate)
  - [Check modes](#check-modes)
  - [Check = Flow rate](#check--flow-rate)
  - [Auto-sizing (DN checkbox)](#auto-sizing-dn-checkbox)
- [Concentrated Pressure Drop dialog](#concentrated-pressure-drop-dialog)
- [Recent Calculations](#recent-calculations)
- [Menus](#menus)
- [Save to Project](#save-to-project)
- [Exporting the report](#exporting-the-report)
- [Theory panel](#theory-panel)
- [Practical tips](#practical-tips)

---

## Purpose

The **Fluid Piping** module sizes and checks individual branches of liquid heating, cooling, or chilled-water circuits. It covers pure water and water–glycol mixtures (ethylene or propylene glycol) and selects commercial nominal diameters (DN) from the pipe material library.

It operates in two workflow directions:

- **Flow rate / heat load → DN** — given the thermal load and temperature differential (or directly the flow rate), it finds the smallest DN that satisfies the active design limits.
- **DN → flow rate** — given a known pipe, it calculates the flow rate that corresponds to the limits you set (velocity, pressure drop, or both).

---

## When to use it

- During preliminary heating or cooling circuit design to size each branch DN
- To verify that an existing or assumed DN keeps velocity and pressure drop within acceptable limits
- To find the flow rate a given pipe section can carry at the limits you set
- To account for concentrated pressure losses at fittings (elbows, tees, valves) via the dedicated dialog
- To keep a list of the pipes you have calculated and save it in the project

---

## Workflow

### Sizing a branch (flow rate or heat load → DN)

1. Open MECHA and click **Fluid Piping** on the splash screen.
2. In the **Fluid Properties** group, select the **Fluid** from the dropdown (water, or a water–glycol mixture). (ℹ️ The fluids can be personalized using the [Libraries](Getting-Started-First-Launch))
3. Enter the **Temperature**. Density, viscosity, specific heat, and solidification temperature update automatically.
4. If you use a glycol mixture, enter the **Percentage Glycol**.
5. Set the design limits — **Velocity** and/or **Pressure losses** (Min. and Max.).
6. In the **Piping** group, select the **Material** (pipe series).
7. In the **Calculations** group, set **Calculate**:
   - `Heat load` — you enter the **Flow rate** and MECHA calculates the heat load;
   - `Flow rate` — you enter the **Heat load** and the **dT**, and MECHA calculates the flow rate.
8. In **Check**, select `Pressure losses`, `Velocity` or `Both`.
9. Tick the **DN** checkbox. MECHA goes through the DN list of the material and selects the smallest diameter that satisfies the active limits.
10. Read the selected DN, the velocity and the pressure losses in the **Calculations** group, and the result of the **Check** field.

![Fluid Piping window with an auto-sized branch and the Recent Calculations panel](images/Bundles-Hydronics-Piping-1.png)

*Chilled-water branch at 7 °C with dT 5 °C: 40 kW give 6.89 m³/h, auto-selected DN50, 0.83 m/s and 171.96 Pa/m (Verified). The Recent Calculations panel also lists the 20 kW and 30 kW branches.*

### Checking a known pipe (DN → velocity / pressure drop)

1. Follow steps 1–8 above, but **do not** tick the DN checkbox.
2. Select the desired **DN** from the dropdown.
3. Results update in real time. The **Check** field shows **✓ Verified** (green) if the values are inside the Min–Max range of the active limits, **⚠ Out of range** if they are not, and **✗ Missing data** if some data needed for the check is missing.

### Finding the maximum flow rate (DN → flow rate)

1. Follow steps 1–4 above and select the **Material** and the **DN** manually.
2. In **Check**, select `Flow rate`.
3. Enter the limits in the **Velocity** and **Pressure losses** rows (in this mode the first column is relabelled **Max**; see [Check = Flow rate](#check--flow-rate)).
4. Read the **Flow rate**, the **Heat load**, the **Velocity** and the **Pressure losses** that result.

---

## Inputs

### Fluid Properties

| Field | Description | Notes |
|---|---|---|
| Fluid | Carrier fluid | Water or a water–glycol mixture; the list comes from the fluid library |
| Temperature | Operating fluid temperature (°C) | Pure water: properties valid from 0 to 100 °C. For mixtures the limits depend on the concentration (see [Practical tips](#practical-tips)) |
| Percentage Glycol | Glycol concentration (%) | Used only for glycol mixtures; from 10 to 90 % |
| Velocity — Min. / Max. | Design velocity limits (m/s) | Used as limits for the check and for the sizing |
| Pressure losses — Min. / Max. | Design limits of the distributed pressure drop (Pa/m) | Used as limits for the check and for the sizing |

The two tick boxes next to the **Velocity** and **Pressure losses** limits show which limits are active. They follow the **Check** selection.

### Piping

| Field | Description | Notes |
|---|---|---|
| Material | Pipe material and series | From the pipe library. The factory classes are *Steel UNI EN 10255, Light series*, *Medium series* and *Heavy series*, *Galvanized steel EN 10255* and *Copper*; the classes you import are added to the list (see [Practical tips](#practical-tips)) |
| DN | Nominal diameter | Selected automatically (DN checkbox ticked) or manually |
| Dint | Internal pipe diameter (mm) | Read-only; set from the DN |
| Insulating Thickness | Thickness of the insulation (mm) | Used only to calculate Dext tot |
| Dext | External pipe diameter (mm) | Read-only; set from the DN |
| Dext tot | External diameter including insulation (mm) | Read-only; Dext + 2 × insulation thickness |

### Calculations

| Field | Description | Notes |
|---|---|---|
| Calculate | Quantity that MECHA calculates | `Heat load` or `Flow rate` |
| Heat load | Thermal power transported (kW) | Input when Calculate = `Flow rate`; result when Calculate = `Heat load` |
| Flow rate | Volumetric flow rate (m³/h) | Input when Calculate = `Heat load`; result when Calculate = `Flow rate` |
| dT | Temperature difference between supply and return (°C) | Used for the conversion between heat load and flow rate; the sign is ignored (5 and −5 give the same result) |
| Check | Limits against which the pipe is checked or sized | `Pressure losses`, `Velocity`, `Both`, `Flow rate` |

### Pressure losses

| Field | Description | Notes |
|---|---|---|
| Piping length | Length of the pipe run (m) | Multiplied by the distributed pressure drop |
| Concentrated Pressure Drop (button) | Opens the dialog for fittings and valves | See [Concentrated Pressure Drop dialog](#concentrated-pressure-drop-dialog) |
| Concentrated Pressure Drop (field) | Concentrated pressure losses (Pa) | Starts from 0; replaced by the result of the dialog when you close it, then kept up to date at every recalculation |
| Additional Pressure Losses | Other losses to add (Pa) | For example equipment or a heat exchanger. Empty = 0 |
| SKID valve authority | Valve authority of the skid, with the **kV** (m³/h) and **kVs** fields next to it | The field is not editable: the authority is fixed at 0.5, **kV** is calculated and **kVs** is not active. See the note below |

> ⚠️ The **SKID valve authority** row (authority fixed at 0.5, **kV** computed, **kVs** not active) is a feature still being defined and may change in future versions.

---

## Outputs

| Result | Description | Unit |
|---|---|---|
| Density | Fluid density at the given temperature and concentration | kg/m³ |
| Dynamic Viscosity | Dynamic viscosity of the fluid | Pa·s |
| Kinematic Viscosity | Kinematic viscosity of the fluid | m²/s |
| Specific Heat | Specific heat of the fluid | kJ/(kg·K) |
| Solidification Temperature | Freezing point of the fluid | °C |
| Velocity (Calculations group) | Mean fluid velocity in the pipe | m/s |
| Pressure losses (Calculations group) | Distributed pressure drop per unit length | Pa/m |
| Total Pressure Losses | Distributed + concentrated + additional losses | Pa |
| Check | ✓ Verified / ⚠ Out of range / ✗ Missing data | — |

The fluid property fields turn red and show no result when the temperature or the glycol percentage is outside the valid range of the fluid data.

Every numeric field shows its unit of measure next to it.

---

## Calculation modes

### Calculate: Heat load / Flow rate

| Calculate | You enter | MECHA calculates |
|---|---|---|
| `Heat load` | Flow rate, dT | Heat load |
| `Flow rate` | Heat load, dT | Flow rate |

In both cases velocity, pressure losses and DN check are calculated from the flow rate.

### Check modes

| Check | Active limits | What MECHA does |
|---|---|---|
| `Pressure losses` | Pressure losses only | Verifies the pressure drop against its limits; with auto-sizing it finds the DN that satisfies it |
| `Velocity` | Velocity only | Verifies the velocity against its limits; with auto-sizing it finds the DN that satisfies it |
| `Both` | Pressure losses and velocity | Both limits must be satisfied |
| `Flow rate` | Both | Calculates the flow rate for the selected DN — see below |

The **Check** field shows **✓ Verified** when the value is inside the Min–Max range of the active limits, **⚠ Out of range** when it is outside, **✗ Missing data** when the data needed for the check is not complete.

### Check = Flow rate

With `Flow rate` selected in **Check**, MECHA does not check a flow rate you entered: it **calculates** the flow rate that the selected DN carries at the limits you set.

- The **Max** fields of the limits are disabled, and the limit columns are relabelled: the first column (the one normally called **Min.**) becomes **Max**, the second shows **-**. The values you enter in the first column are the limits that are used.
- Both limits (velocity and pressure losses) are active. If both give a flow rate, **the lower of the two** is used.
- **Calculate**, **dT**, **Heat load**, **Flow rate** and the **Check** result field are disabled. The flow rate is calculated; the heat load is calculated with the dT already entered.
- The **DN** checkbox is disabled: select the DN manually from the dropdown.

### Auto-sizing (DN checkbox)

When the **DN** checkbox is ticked:

- The DN dropdown is disabled (MECHA controls it).
- MECHA goes through the DNs of the selected material, starting from the smallest, and selects the first one that satisfies the active limits.
- The result is a commercial DN that is no larger than strictly necessary.

When the checkbox is unticked, the DN dropdown is enabled again for manual selection.

---

## Concentrated Pressure Drop dialog

Click the **Concentrated Pressure Drop** button to open the **Concentrated Pressure Drop** dialog. It is modal: the main window is available again when you close it.

- The dialog lists fittings and valves (bends, tees, branches and confluences, contractions and enlargements, ball, butterfly, check and shut-off valves, strainer, radiator passage, etc.). For each one it shows the **Coefficient ξ** for the current DN, the quantity **N°** (you enter it) and the resulting **Δp [Pa]**.
- A **Summary** shows the total **Concentrated pressure drop**. The Δp are shown in the unit of the main window.
- The dialog uses the density and velocity of the pipe and the selected DN. If you later change the DN, the flow rate or the temperature, the concentrated losses are **updated automatically** with the fittings you chose: there is no need to open the dialog again.
- Click **Return to menu** (or close the window): the total replaces the value of the **Concentrated Pressure Drop** field in the main window, and the total pressure losses are updated.
- For galvanised steel the sizes in inches use the coefficients of the matching DN (1/2" = DN15, 3/4" = DN20, …).
- If a fitting you chose has no coefficient for the current DN (for example DN6 and DN8), its coefficient field is empty and the concentrated and total pressure losses are not shown: remove that fitting or add its coefficient to the library.

The coefficients come from the pipe fittings library, the same one used by Hydronic Networks, which you can customise (see [First Launch and Libraries](Getting-Started-First-Launch)).

---

## Recent Calculations

The **Recent Calculations** panel keeps the pipes you have calculated.

1. Click **Save Piping**: the current pipe is added to the table with the name *Piping N*. The panel opens by itself if it was closed. If the flow rate or the diameter is not greater than zero, MECHA shows an **Invalid data** message and does not add the row.
2. Click **Recent Calculations -->** (the button changes to **Recent Calculations <--**) to open or close the panel.
3. The table shows one row per pipe, with these columns: **Name**, **Material**, **Flow rate**, **Heat load**, **DN**, **Check**, **Pressure Drop**, **Vel.**, **Temperature**, **dT**, **Tube Length**, **Concentrated losses**, **P. Distributed**, **P. Additional** and **P. Totals**. **Pressure Drop** is the distributed pressure drop per unit length (Pa/m); the last four columns are pressure losses (total, in the unit you have chosen). Some columns can be hidden with **Edit → Table columns...** (see [Menus](#menus)).
4. Select a row and use the buttons:
   - **Open Piping** — loads that pipe back into the window (fluid, material, DN, limits, fittings of the dialog);
   - **Remove Piping** — deletes the row;
   - **Up** / **Down** — moves the row in the list.
   If no row is selected, MECHA asks you to select one first.

---

## Menus

| Menu | Item | What it does |
|---|---|---|
| Menu | **Export...** | Opens the Export report window — see [Exporting the report](#exporting-the-report) |
| Menu | **Save to Project** | Stores the table of the Recent Calculations in the open project — see [Save to Project](#save-to-project) |
| Menu | **Exit** | Closes the window. If the Recent Calculations have unsaved changes, MECHA asks whether to save them first |
| Edit | **Table columns...** | Chooses which columns of the Recent Calculations table are shown (on screen and in the report). The item is disabled when the report options of your license do not include it; in the current beta version all options are available — see [Reports](Concepts-Reports#beta-and-report-levels) |
| Edit | **Settings** | Present in the menu but disabled in this window |
| Edit | **Restore Default Settings** | Puts the fields of the window back to your default values. If some fields differ from the defaults, MECHA asks for confirmation first |
| Edit | **Default settings for this app…** | Opens the Settings page with the default values of this window |
| Info | **Online Wiki** | Opens this page in your web browser. If the browser cannot be opened, MECHA shows an error message |

---

## Save to Project

Use **Menu → Save to Project** to store the table of the Recent Calculations in the open project. If there is no row, MECHA tells you to save at least one pipe first. When the table has changes that are not in the project yet, MECHA asks if you want to save them before closing the window. See [Projects](Concepts-Projects).

---

## Exporting the report

> ⚠️ Report export is a beta feature: every PDF carries a diagonal **MECHA BETA** watermark, whatever your license.

**Menu → Export...** creates a PDF calculation report. The options of the Export report window, the cover page, the header and the footer are described in [Reports](Concepts-Reports). In this window you can export:

- **Selected calculation** — the calculation on screen, or the row selected in the Recent Calculations table. For one pipe the report contains:
  - the **input data**: fluid, glycol percentage (if any), temperature, material, nominal diameter, flow rate, heat load, dT, insulating thickness, piping length, concentrated and additional pressure losses, velocity and pressure-gradient limits, and the **Check** mode;
  - the **results**: velocity, pressure losses per unit length, distributed losses and total losses;
  - the outcome of the check (verified, not verified, or not verifiable because of missing data);
  - warnings, if any: out of limits, missing data, DN chosen automatically, fluid properties outside the limits of the fluid data.
- **Whole module** — the Recent Calculations table, with the columns you have chosen and an extra **Outcome** column, followed by a summary of how many pipes are verified out of those checked and the same warnings. It is available only when the table contains rows.

If the window has no valid calculation, MECHA tells you that there is nothing to export. With **Results and theory** the theory chapter of this window is added to the PDF.

---

## Theory panel

The green **Theory** button, next to **Save Piping** and **Recent Calculations -->**, opens and closes the Theory panel on the side of the window. The panel is closed when the window opens. See [Theory Panel](Theory-Panel).

---

## Practical tips

- **Enter the dT before the heat load.** The conversion between heat load and flow rate needs a dT different from zero; the sign is ignored, so chilled water can be entered as −5 or 5.
- **Velocity 0.5–1.5 m/s** is a common range for heating circuits; **1.0–2.5 m/s** for chilled-water circuits. Adjust the limits before using auto-sizing.
- **Pressure drop 100–300 Pa/m** is a typical design range for secondary heating circuits. For long runs use the lower end to limit the pump head.
- **Temperature**: pure water properties are valid from 0 to 100 °C; outside this range the field turns red and no result is shown. If the circuit works at another temperature (for example 80 °C), change the field before reading the fluid properties — viscosity and density change significantly.
- **Glycol mixtures**: the concentration goes from 10 to 90 %. Each concentration has its own temperature range and the maximum is 125 °C for ethylene glycol and 120 °C for propylene glycol. Outside these limits the field turns red and no result is shown: correct the temperature or the concentration. For propylene glycol above 60 % the data table gives no solidification temperature, so that field shows **-**.
- **Auto-sizing with `Both`** selects the DN that satisfies velocity and pressure drop together. If no DN meets both, relax one of the limits.
- **More pipe classes.** The **Material** list starts with the factory classes (*Steel UNI EN 10255* in three series, *Galvanized steel EN 10255* and *Copper*). More pipe classes can be downloaded from the MECHA website and imported from **Edit → Libraries…**: see [First Launch and Libraries](Getting-Started-First-Launch).
- **Insulating Thickness** affects only Dext tot; it has no effect on the hydraulic calculation.
- **Check the results.** MECHA is a calculation aid: always verify the results before professional use.

---

> 🔍 **For the underlying theory**
> Open this module in MECHA and click the green **Theory** button.
> The panel contains formulas, working assumptions, validity ranges, and bibliographic references for this window.

---

*[← Back to Home](Home)*
