# Psychrometrics — HVAC

> **Bundle:** 🌡️ HVAC

> ℹ️ This page has been updated to match MECHA version `0.5.0`.

Calculates the complete psychrometric state of moist air: enter two data for each air condition and MECHA derives all the others instantly. Each row of the table is one air condition.

---

## Contents

- [Psychrometrics — HVAC](#psychrometrics--hvac)
  - [Contents](#contents)
  - [Purpose](#purpose)
  - [When to use it](#when-to-use-it)
  - [Workflow](#workflow)
    - [Scenario A — Air state from dry-bulb temperature and relative humidity](#scenario-a--air-state-from-dry-bulb-temperature-and-relative-humidity)
    - [Scenario B — Start from the dew point or the absolute humidity](#scenario-b--start-from-the-dew-point-or-the-absolute-humidity)
    - [Scenario C — Start from the wet-bulb temperature](#scenario-c--start-from-the-wet-bulb-temperature)
    - [Scenario D — Change the datum you keep fixed](#scenario-d--change-the-datum-you-keep-fixed)
  - [Inputs](#inputs)
  - [Outputs](#outputs)
    - [Table columns](#table-columns)
    - [Advanced Properties panel](#advanced-properties-panel)
  - [How the table works](#how-the-table-works)
    - [Locking and the two data of a row](#locking-and-the-two-data-of-a-row)
    - [The X / Tdp pair](#the-x--tdp-pair)
    - [Fog](#fog)
    - [Limits and warnings](#limits-and-warnings)
    - [Units](#units)
  - [Menu](#menu)
  - [Altitude defaults](#altitude-defaults)
  - [Saving in the project](#saving-in-the-project)
  - [Exporting a report](#exporting-a-report)
  - [Practical tips](#practical-tips)

---

## Purpose

The **Psychrometrics** window is a multi-row calculator for moist air states. For each row you give **two** data among dry-bulb temperature, absolute humidity, relative humidity, enthalpy, dew point and wet-bulb temperature; MECHA fills in the remaining columns. The **Altitude** field corrects the atmospheric pressure for the site, so results are right also at high elevations.

For the selected row, the **Advanced Properties** panel shows the full set of derived quantities: specific volume, density, specific humidity, degree of saturation and partial pressures.

---

## When to use it

- When analysing supply, return, extract and outdoor air conditions on the same sheet.
- When checking the state of the air at the points of an air-handling process.
- When you need the dew point or the wet-bulb temperature starting from dry-bulb temperature and relative humidity.
- When you need the density or the specific volume of the air.
- When the site altitude is very different from sea level.

---

## Workflow

1. Open MECHA and click **Psychrometrics**.
2. Type the **Altitude** (m) in the field at the top. The field starts with your default altitude (see [Altitude defaults](#altitude-defaults)); an empty field means 0 m (sea level).
3. Work in the first row of the table (use **Add** for more rows). Type a **Notes** label, then the first datum, then the second one.

![Psychrometrics window with a calculated row](images/Bundles-HVAC-Psychrometrics-1.png)

*Office room in summer: dry-bulb 25 °C and RH 50 % at sea level give X 9.88 g/kg, J 50.32 kJ/kg, Tdp 13.9 °C and Twb 17.9 °C.*

### Scenario A — Air state from dry-bulb temperature and relative humidity

1. Click the **Tdb** cell and type the temperature. The cell is locked automatically: a **red border** marks it as the fixed datum.
2. Press **Tab** until you reach **RH** (or click it) and type the relative humidity. As soon as the second datum is entered, MECHA calculates **X**, **J**, **Tdp** and **Twb**.
3. The cell of the second datum gets a **yellow border**: the two highlighted cells are the two data MECHA used.
4. Press **Tab** after **J** (the last cell of the sequence **Tdb → X → RH → J**): a new row is created and the cursor moves to its first cell.

### Scenario B — Start from the dew point or the absolute humidity

1. Type the first datum in the **Tdp** cell or in the **X** cell.
2. MECHA calculates the other one of the pair immediately and locks **both** cells with the red border (see [The X / Tdp pair](#the-x--tdp-pair)).
3. Type a second datum in **Tdb**, **RH** or **J**: the row is complete.

### Scenario C — Start from the wet-bulb temperature

1. Type the first datum in the **Twb** cell. It is locked and the cells **X**, **RH**, **J** and **Tdp** of the row are **greyed out**, because with the wet-bulb temperature as fixed datum the second datum can only be the dry-bulb temperature.
2. Type **Tdb**: the row is calculated.

### Scenario D — Change the datum you keep fixed

1. Right-click the locked cell and choose **Unlock cell**.
2. Right-click the cell you want to keep fixed and choose **Lock cell**.
3. Edit the other datum: MECHA recalculates everything but the locked cell.

---

## Inputs

| Field | Description | Unit | Notes |
|---|---|---|---|
| **Altitude** | Site elevation above sea level | m | Valid from −500 to 10 000 m. Corrects the atmospheric pressure. Empty = 0 m |
| **Notes** | Free-text label of the air condition | — | Optional. It is the title of the **Advanced Properties** panel and the name of the point in the report; without it MECHA uses *Row n* |
| **Tdb** | Dry-bulb temperature | °C | Limits −50 … 150 °C |
| **X** | Absolute humidity | g/kg | Limits 0 … 100 g/kg |
| **RH** | Relative humidity | % | Limits 0 … 100 % |
| **J** | Specific enthalpy | kJ/kg | Limits −50 … 200 kJ/kg |
| **Tdp** | Dew-point temperature | °C | Limits −50 … 100 °C. It can be a datum: see [The X / Tdp pair](#the-x--tdp-pair) |
| **Twb** | Wet-bulb temperature | °C | Limits −50 … 100 °C. It can be a datum |

The limits are shown in the unit you have chosen for the column. The cell of a result is calculated by MECHA; the cells of the data are the ones you type. Decimal separator and number format follow your **Settings**.

To change a value you can type it, press the **↑** / **↓** keys or turn the **mouse wheel** over the cell: each step is 0.1 in the unit of the cell, and the value stops at the limits of the column.

---

## Outputs

### Table columns

| Result | Description | Unit |
|---|---|---|
| **Tdb** | Dry-bulb temperature | °C |
| **X** | Absolute humidity | g/kg |
| **RH** | Relative humidity | % |
| **J** | Specific enthalpy | kJ/kg |
| **Tdp** | Dew-point temperature | °C |
| **Twb** | Wet-bulb temperature | °C |

Cells with a **red border** are the locked datum; the cell with a **yellow border** is the second datum used for the calculation. The other cells show calculated values and are updated whenever a datum changes.

### Advanced Properties panel

Click **Advanced Properties**: the panel **Comprehensive Psychrometric Properties** opens at the right of the window and the button becomes **Hide Advanced Properties**. The panel shows the row you select in the table and updates when you change the row or a value. Its title is the **Notes** of the row (or *Row n*). It is closed when the window opens.

If the row has fewer than two data, the panel shows *Enter at least two parameters for the calculation.*; with no row selected, *No row selected.*

**Basic parameters**

| Property | Unit |
|---|---|
| Dry-bulb temperature (Tdb) | °C |
| Dew point temperature (Tdp) | °C |
| Wet-bulb temperature (Twb) | °C |
| Enthalpy (J) | kJ/kg |
| Specific volume (v) | m³/kg |
| Density of moist air (ρ) | kg/m³ |

**Humidity**

| Property | Unit |
|---|---|
| Absolute humidity (X) | g/kg |
| Specific humidity (q) | g/kg (of moist air) |
| Relative humidity (RH) | % |
| Saturation level (μ) | % |
| Suspended liquid water (fog) | g/kg — only when the row is in fog (see [Fog](#fog)) |

**Pressure**

| Property | Unit |
|---|---|
| Atmospheric pressure (P_atm) | kPa |
| Saturation vapor pressure (P_vs) | kPa |
| Vapor pressure (P_v) | kPa |
| Partial pressure of dry air (P_a) | kPa |

Temperatures, X, J, density and specific humidity are shown in the unit chosen in the table; the other quantities have fixed units.

![Advanced Properties panel](images/Bundles-HVAC-Psychrometrics-2.png)

*Advanced Properties of the same office air: specific volume, density, saturation level and vapour pressures for the selected row.*

---

## How the table works

### Locking and the two data of a row

Each row is calculated from **two** data. The first one you type among **Tdb**, **RH**, **J** and **Twb** is **locked automatically** (red border) and is never overwritten by MECHA. The second datum you type is the *partner* (yellow border). If you type a third value, MECHA uses it together with the locked datum, instead of the previous partner.

You can edit any unlocked cell by typing, with the arrow keys or with the mouse wheel: MECHA recalculates the other cells and keeps the locked one fixed.

To move the lock, right-click the locked cell → **Unlock cell**, then right-click another cell → **Lock cell**. Only one cell per row (or the X / Tdp pair) can be locked at a time.

> ⚠️ If you type a new value in a locked cell, all the other cells of the row are erased and you start again from that datum.

### The X / Tdp pair

**X** and **Tdp** are linked: one determines the other. When you type the **first** datum of a row in **X** or in **Tdp**:

- MECHA calculates the other one of the pair at once;
- **both** cells are locked (red border);
- the row waits for a second datum, to be typed in **Tdb**, **RH** or **J**.

Unlocking one of the two cells unlocks the pair. With the pair locked, the second datum is used together with **X** (or with **Tdp** if **X** is empty).

If you typed **X**, **Tdp** is a result and follows the state of the air: in fog it is equal to **Tdb**. The result is the same whichever datum you type first.

### Fog

When the row contains liquid water in excess (fog), the **RH** cell shows the label **FOG** instead of a number. With air that is only just saturated, with no liquid water in excess, the **RH** cell shows **100 %**, not **FOG**.

In the **Advanced Properties** panel, a row in fog shows:

- **Saturation level (μ)** equal to 100 %;
- the line **Suspended liquid water (fog)**, with the amount of liquid water in g/kg;
- no **Relative humidity (RH)** line.

Example: **Tdb** 20 °C and **X** 20 g/kg give **FOG** in the **RH** cell; the panel shows **Saturation level (μ)** 100.00 % and **Suspended liquid water (fog)** 5.30 g/kg.

The criterion that decides when a row is in fog, and the meaning of the other values in that zone, are explained in the **Theory** panel (green **Theory** button, sections on the wet-bulb temperature and on fog).

### Limits and warnings

- A value outside the limits of its column is marked as out of range in the cell, with the allowed range, and is **not used in the calculation**: the results of the row are cleared until you correct it.
- If the **Tdp** you typed is higher than **Tdb**, the cells **Tdb** and **Tdp** are highlighted, the row has no results and the **Advanced Properties** panel shows only the error: the state is not possible.
- If you enter **Tdb** and **J** and the enthalpy is higher than the saturated air at that **Tdb** can have, the row stays without results and MECHA shows no message. The reason is explained in the **Theory** panel; change **Tdb** or **J**.
- If the **Altitude** is outside −500 … 10 000 m, all the cells of the table are disabled until you correct it.

The **Advanced Properties** panel lists the problems of the selected row in red under **Validation Errors**:

| Message | When |
|---|---|
| *Dry bulb temperature (Tdb) below dew point temperature (Tdp)* | Tdb < Tdp |
| *Dry bulb temperature (Tdb) below wet bulb temperature (Twb)* | Tdb < Twb |
| *Relative humidity above 100%* | RH > 100 % |
| *Temperature out of valid range [−50, 150 °C]* | Tdb outside the range |
| *Absolute humidity out of valid range [0, 100 g/kg]* | X outside the range |
| *Relative humidity out of valid range [0, 100%]* | RH negative |
| *Enthalpy out of valid range [−50, 200 kJ/kg]* | J outside the range |
| *Altitude outside the valid range [−500, 10000 m]* | Altitude outside the range |

The ranges in the messages are written in the unit you are using.

### Units

Click the unit of a column (in the column header) or the unit next to **Altitude**: a menu lists the available units. The change applies to the whole column, in this window only, and is saved in the project together with the table. **RH** is always in %.

---

## Menu

| Menu | Item | What it does |
|---|---|---|
| Menu | **Save to Project** | Saves the table in the project (see [Saving in the project](#saving-in-the-project)) |
| Menu | **Export...** | Exports a PDF report (see [Exporting a report](#exporting-a-report)) |
| Menu | **Exit** | Closes the window |
| Edit | **Settings** | Opens the **Settings** window |
| Edit | **Restore Default Settings** | Puts the altitude back to the default value (MECHA asks for confirmation if it is different) |
| Edit | **Default settings for this app…** | Manages the saved defaults of this window |
| Info | **Online Wiki** | Opens this page in your default browser. If the browser cannot be opened, MECHA shows *Unable to open the Online Wiki in the browser.* |

Buttons under the table: **Add** adds a row; **Delete** removes the selected rows (MECHA asks *Delete {n} selected row(s)?*, or says *Select at least one row to delete.* if no row is selected); **Advanced Properties** opens the panel; the green **Theory** button, next to it, opens the **Theory** panel at the right of the window (closed when the window opens; the page is loaded the first time you click). It explains the formulas (ASHRAE Handbook — Fundamentals / PsychroLib), the calculation path for each pair of data, the interface fields and a glossary. If the **Comprehensive Psychrometric Properties** panel is also open, the two panels share the space at the right.

---

## Altitude defaults

The **Altitude** field opens with your default value, shared with the other HVAC windows. Right-click on the field: **Save as default for this app**, **Save as default for all HVAC**, **Restore Factory Settings**. The factory value is 0 m.

---

## Saving in the project

Choose **Menu → Save to Project** to store the table in the project (see [Projects](Concepts-Projects)). The window has a single item in the project: saving again updates it, and reopening the project fills the table again.

MECHA saves the **Altitude**, the **Notes**, the **two data of each row** (the locked datum and the second datum) and the **units** you chose; calculated cells are recalculated when the project is opened. For this reason, to save, **each row that has values must have both the locked datum (red) and the second datum (yellow)**, otherwise MECHA shows:

| Message | Meaning |
|---|---|
| **Failed save** — *The rows {n} do not contain either the locked data (red) or the data to be saved (yellow): both are required to save to the project.* | Complete or delete the rows listed |
| **Failed save** — *The altitude is outside the limits: correct it before saving to the project.* | Correct the **Altitude** |

When you close the window with changes not yet in the project, MECHA asks **Unsaved changes** — *The changes are not in the project yet. Save them?* (**Save**, **Discard**, **Cancel**). If some rows are incomplete it says **Incomplete data** … *Continue without saving?*

---

## Exporting a report

**Menu → Export...** opens the usual **Export report** window: see [Reports](Concepts-Reports) for its options. The PDF contains:

- the general data: **Altitude** and atmospheric pressure;
- the air states: one point for each row that has at least two data (name from **Notes**, or *Point n*), with the input data and the properties of the **Advanced Properties** panel;
- the theory chapter, when you choose results + theory in the export window;
- the warnings of the window: fog zone, Tdb below Tdp or Twb, RH above 100 %, values outside the validity range, altitude outside the range.

> ⚠️ Report export is a beta feature: every PDF carries a diagonal **MECHA BETA** watermark, whatever your license. See [Reports](Concepts-Reports) and [License & Beta](Getting-Started-License).
>
> Telemetry, from EULA § 4: "Exported reports: number and originating module (never the content, title, file name or report language)".

---

## Practical tips

- **Two data only**: a row is calculated from two data. A third value replaces the previous partner; use **Lock cell** to decide which datum stays fixed.
- **Altitude**: set the right altitude for mountain sites; it changes the atmospheric pressure, and so **X**, **J**, the density and the partial pressures. For example, the same 32 °C / 50 % air has X = 15.0 g/kg at sea level and 16.9 g/kg at 1 000 m.
- **Dew point from a probe**: if you measured **Tdb** and **Tdp**, type them directly: MECHA derives **X** and **RH**.
- **Several conditions**: use one row per condition (outdoor, indoor, supply, mixed…) and fill in **Notes**: the panel and the report take the names from there.
- **Fog**: **FOG** in the **RH** cell means the row contains liquid water; the **Advanced Properties** panel shows how much. Air that is only just saturated shows **100 %**, not **FOG**. If you were not expecting fog, check the data you typed.
- **Row without results**: with **Tdb** and **J** the row stays empty, with no message, if **J** is too high for that **Tdb**. Check the two data; the **Theory** panel explains why.
- **Below 0.01 °C**: the relative humidity refers to ice, not to liquid water. If you only have a meteorological relative humidity (referred to water) for a sub-zero temperature, start from **Tdp** or **X** instead of **RH**. The **Theory** panel explains the reference.
- **Displayed rounding**: results are shown rounded: **Tdb**, **Tdp** and **Twb** to 0.1 °C, **X** to 0.01 g/kg, **RH** to 0.1 %, **J** to 0.01 kJ/kg. With the **X** / **Tdp** pair locked, the calculation uses the one you typed; the other cell is a rounded result.
- **Check the results.** MECHA is a calculation aid: always verify the results before professional use.

---

> 🔍 **For the underlying theory**
> Open this module in MECHA and click the green **Theory** button.
> The panel contains formulas, working assumptions, validity ranges, and bibliographic references for the currently active tab.

*[← Back to Home](Home)*
