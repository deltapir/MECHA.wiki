# Psychrometrics — HVAC

> **Bundle:** 🌡️ HVAC

> ℹ️ This page has been updated to match MECHA version `0.2.5`.

Calculates the complete psychrometric state of moist air: enter any two of the four primary parameters and MECHA derives all the others instantly.

---

## Contents

- [Psychrometrics — HVAC](#psychrometrics--hvac)
  - [Contents](#contents)
  - [Purpose](#purpose)
  - [When to use it](#when-to-use-it)
  - [Workflow](#workflow)
  - [Inputs](#inputs)
  - [Outputs — table columns](#outputs--table-columns)
  - [Advanced Properties panel](#advanced-properties-panel)
    - [Basic parameters](#basic-parameters)
    - [Humidity](#humidity)
    - [Pressures](#pressures)
  - [How the table works](#how-the-table-works)
    - [Entering values](#entering-values)
    - [Locking a cell](#locking-a-cell)
    - [The X / Tr pair](#the-x--tr-pair)
    - [Fog detection](#fog-detection)
    - [Validation errors](#validation-errors)
  - [Practical tips](#practical-tips)

---

## Purpose

The **Psychrometrics** module is a multi-row calculator for moist air states. Each row in the table represents one air condition: enter exactly two of the four primary parameters and MECHA fills in the remaining two automatically. The altitude field corrects the atmospheric pressure for the calculation site, so results are accurate even at high elevations.

For each row, an **Advanced Properties** panel shows the full set of derived quantities: specific volume, density, degree of saturation, and partial pressures.

---

## When to use it

- When analysing supply, return, extract, and outdoor air conditions on the same sheet
- When checking the psychrometric state of air at different points along an air-handling unit process
- When you need dew-point or wet-bulb temperature starting from dry-bulb and relative humidity
- When calculating air density or specific volume for fan or duct sizing
- When working at a site altitude significantly different from sea level

---

## Workflow

1. Open MECHA and click **Psychrometrics** on the splash screen.
2. Enter the **Altitude** (m above sea level) in the field at the top. Leave it at `0` for sea-level calculations. The atmospheric pressure is updated immediately.
3. The table opens with one empty row. Enter the **first** parameter — **Tbs**, **X**, **UR**, or **J** — in the corresponding cell. The cell is immediately **locked** (red border), meaning MECHA will always treat it as a fixed input.
4. Enter a **second** parameter. MECHA instantly calculates all remaining columns, including **Tr** and **Tbu**.
5. Click **Add** to insert a new row and repeat for the next air condition. Alternatively, press **Tab** after the last input cell of a row — MECHA creates a new row automatically and moves focus to its first cell.
6. To see the full set of derived properties for any row, click that row to select it, then click **Advanced Properties**.
7. Use **Delete** to remove selected rows.

---

## Inputs

| Field | Description | Unit | Notes |
|---|---|---|---|
| Altitude | Site elevation above sea level | m | Affects atmospheric pressure; default 0 |
| Note | Free-text label for the air condition | — | Optional; used as title in the Advanced Properties panel |
| Tbs | Dry-bulb temperature | °C | Primary parameter |
| X | Absolute humidity (moisture content) | g/kg | Primary parameter |
| UR | Relative humidity | % | Primary parameter |
| J | Specific enthalpy | kJ/kg | Primary parameter |
| Tr | Dew-point temperature | °C | Can be used as input instead of X or UR |
| Tbu | Wet-bulb temperature | °C | Can be used as input instead of one primary parameter |

Enter **at least two** parameters per row. The **first** value entered in a row is automatically locked (red border) and treated as the fixed reference. Subsequent values trigger a full recalculation; the locked cell always stays constant.

---

## Outputs — table columns

| Column | Description | Unit |
|---|---|---|
| Tbs | Dry-bulb temperature | °C |
| X | Absolute humidity | g/kg |
| UR | Relative humidity | % |
| J | Specific enthalpy | kJ/kg |
| Tr | Dew-point temperature | °C |
| Tbu | Wet-bulb temperature | °C |

The **locked cell** (the first value entered in a row) is highlighted with a **red border** — it is the fixed reference and is never overwritten by recalculations. All other cells show their calculated values in a standard style and update automatically whenever any unlocked cell is changed.

---

## Advanced Properties panel

Click **Advanced Properties** to open the side panel. The panel updates automatically as you select different rows or change values. It shows three sections for the currently selected row:

### Basic parameters
| Property | Unit |
|---|---|
| Dry-bulb temperature Tbs | °C |
| Dew-point temperature Tr | °C |
| Wet-bulb temperature Tbu | °C |
| Specific enthalpy J | kJ/kg |
| Specific volume v | m³/kg |
| Moist air density ρ | kg/m³ |

### Humidity
| Property | Unit |
|---|---|
| Absolute humidity X | g/kg |
| Specific humidity q | g/kg_moist |
| Relative humidity UR | % |
| Degree of saturation μ | % |

### Pressures
| Property | Unit |
|---|---|
| Atmospheric pressure P_atm | kPa |
| Saturation vapour pressure P_vs | kPa |
| Partial vapour pressure P_v | kPa |
| Dry-air partial pressure P_a | kPa |

If any validation error is detected for the selected row, it is shown in **red** at the top of the panel before the property tables.

---

## How the table works

### Entering values

Click a cell and type a value. The **first value entered in a row** is automatically locked (red border). Once a second value is entered, MECHA calculates all other columns immediately.

You can then **edit any unlocked cell** — by typing a new value, using the ↑↓ arrow keys, or scrolling the mouse wheel — and MECHA will recalculate all columns except the locked one, which remains constant.

Press **Tab** to move to the next input cell in the row; when the last column is reached, Tab moves to the first input column of the next row (a new row is added automatically if needed).

### Locking a cell

Each row has exactly **one locked cell** at a time (red border), which acts as the fixed reference for all recalculations. The lock is set automatically on the first value you enter in the row.

To change which cell is locked — for example, to continue the calculation with a different fixed parameter — **right-click** the locked cell and choose **Unlock**. Then, click on any cell and choose **Lock** from the context menu. 

> ⚠️ If you type a new value in a locked cell, all the other calculated values will be erased.

> The locked cell is never overwritten by MECHA regardless of what values are entered in other cells.

### The X / Tr pair

Absolute humidity **X** and dew-point temperature **Tr** are physically linked: setting one determines the other. When you enter a value in **X**, MECHA calculates **Tr** automatically and vice versa. If you lock **X**, the X/Tr pair is locked together.

### Fog detection

If the calculated relative humidity exceeds 100 % (supersaturated condition), the row is flagged with a **FOG** label. This indicates a physically inconsistent input combination; review the entered values.

### Validation errors

MECHA validates each row against physical constraints and operating ranges:

| Check | Condition flagged |
|---|---|
| Physical | Tbs < Tr |
| Physical | Tbs < Tbu |
| Physical | UR > 100 % |
| Range | Tbs outside −50 … 150 °C |
| Range | X outside 0 … 100 g/kg |
| Range | J outside −50 … 200 kJ/kg |
| Range | Altitude outside −5 000 … 10 000 m |

Errors are shown in the **Advanced Properties** panel in red. They do not prevent the calculation from running but indicate that the result may not be physically meaningful.

---

## Practical tips

- **Two parameters only**: entering more than two primary parameters in the same row is not supported — MECHA will use the two it detects first. Use locking to control which parameters are treated as inputs.
- **Altitude correction**: at 2 000 m the atmospheric pressure is roughly 80 kPa instead of 101 kPa. Always set the correct altitude when working on mountain projects — it affects absolute humidity, enthalpy, and partial pressures.
- **Dew point as input**: if you know Tbs and Tr from a probe measurement, enter both directly. MECHA derives X and UR automatically.
- **Multiple conditions**: use one row per air condition (supply, return, outdoor, mixed, etc.) and keep the Note column filled in so the Advanced Properties panel shows a meaningful title for each row.
- **Density for duct sizing**: use the density ρ from the Advanced Properties panel as the air density input in the Ductwork pressure-drop calculator when the supply temperature differs significantly from 20 °C.

---

> 🔍 **Theory panel not yet implemented for this module.**

---

*[← Back to Home](Home)*
