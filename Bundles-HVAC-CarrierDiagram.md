# Carrier Diagram — HVAC

> **Bundle:** 🌡️ HVAC

> ℹ️ This page has been updated to match MECHA version `0.5.0`.

> ⚠️ **This module is currently under active design and development.**
> Features, workflows, and UI elements described here may change between versions.
> Some sections are provisional and will be updated as the module is finalised.

An interactive psychrometric chart that plots air states as labelled points and connects them with process arrows, giving a full visual picture of any HVAC air-treatment workflow.

---

## Contents

- [Carrier Diagram — HVAC](#carrier-diagram--hvac)
  - [Contents](#contents)
  - [Purpose](#purpose)
  - [When to use it](#when-to-use-it)
  - [Workflow](#workflow)
    - [Step 1 — Set the site altitude](#step-1--set-the-site-altitude)
    - [Step 2 — Define air state points](#step-2--define-air-state-points)
    - [Step 3 — Add transformations](#step-3--add-transformations)
    - [Step 4 — Read point details](#step-4--read-point-details)
  - [Inputs](#inputs)
    - [Global settings](#global-settings)
    - [Points table](#points-table)
  - [Outputs](#outputs)
    - [Diagram](#diagram)
    - [Advanced Properties panel](#advanced-properties-panel)
  - [Curve families](#curve-families)
  - [Customising the chart](#customising-the-chart)
  - [Practical tips](#practical-tips)

---

## Purpose

The **Carrier Diagram** module provides a fully interactive psychrometric chart for moist air. You define any number of **air state points** by entering two or more psychrometric parameters; MECHA calculates all missing properties, plots the points on the diagram, and optionally connects them with **transformation arrows** to represent heating, cooling, humidification, mixing, and other air-treatment processes.

The chart is calibrated for the site altitude you specify, keeping all plotted curves and computed values consistent with the actual atmospheric pressure at the project location.

---

## When to use it

- When documenting the full psychrometric process cycle of an air-handling unit (AHU)
- When presenting supply, return, outdoor, mixed, and post-treatment air states on a single visual
- When checking that a proposed air-treatment sequence is physically coherent (e.g. no supersaturation)
- When you need a quick read of derived properties (density, specific volume, partial pressures) for any plotted air state

---

## Workflow

### Step 1 — Set the site altitude

1. Open MECHA and click **Carrier Diagram** on the splash screen.
2. Enter the **Altitude** (m above sea level) in the field at the top of the window. All chart curves and calculated properties update immediately.

### Step 2 — Define air state points

3. Click **Open Side Panel** to show the three side docks: **Points**, **Transformations**, and **Advanced Properties**.
4. In the **Points** dock, click **Add** to insert a new row.
5. Fill in the point **Name** (optional but recommended) and at least **two** psychrometric parameters — **Tbs**, **X**, **UR**, **J**, **Tr**, or **Tbu**. MECHA calculates all remaining parameters automatically.
6. The point appears immediately on the diagram as a coloured symbol at the correct (Tbs, X) coordinates.
7. To change the colour, shape, or size of a point, click the coloured square in the **Color** column. A dialog opens with a colour picker, shape selector, and size spinbox.
8. Repeat from step 4 for each additional air state.

### Step 3 — Add transformations

9. In the **Transformations** dock, click **Add** to insert a new transformation row.
10. Assign a **Name**, a **Type**, and select the **Input** and **Output** points by index.
11. Click **Edit** to modify an existing transformation; click **Delete** to remove it.
12. Transformations are drawn as coloured lines or arrows between the corresponding points on the diagram.

### Step 4 — Read point details

13. Click any row in the **Points** table (or click a symbol directly on the diagram) to select that point.
14. The **Advanced Properties** dock updates immediately and shows the full set of derived psychrometric quantities for that point.

---

## Inputs

### Global settings

| Field | Description | Unit | Notes |
|---|---|---|---|
| Altitude | Site elevation above sea level | m | Corrects atmospheric pressure; default 0 |

### Points table

The psychrometric input fields (Tbs, X, UR, J, Tr, Tbu), the two-parameter rule, cell locking, the X/Tr pair linkage, fog detection, and validation errors all work exactly as described in the [Psychrometrics](Bundles-HVAC-Psychrometrics) module.

The only column that differs from the Psychrometrics table is **Flow Rate**: each point can optionally carry an associated air flow rate, which is used in mixing-process calculations.

| Column | Description | Unit | Notes |
|---|---|---|---|
| Color | Visual indicator | — | Click to open the point editor (colour, shape, size) |
| Name | Free-text label for the air state | — | Used as the title in the Advanced Properties panel |
| **Flow Rate** | Air flow associated with the point | — | ⚠️ Feature under development; used for mixing calculations |
| Tbs … Tbu | Psychrometric parameters | — | See [Psychrometrics](Bundles-HVAC-Psychrometrics) for full details |

---

## Outputs

### Diagram

The chart is drawn with **Tbs** (dry-bulb temperature, °C) on the horizontal axis and **X** (absolute humidity, g/kg) on the vertical axis — the standard Carrier orientation. The following elements are plotted simultaneously:

| Element | Description |
|---|---|
| Isotherms | Vertical lines at constant Tbs |
| Iso-humidity lines | Horizontal lines at constant X |
| Relative humidity curves | Curved iso-UR lines from 5 % to 100 % |
| Enthalpy lines | Diagonal iso-J lines |
| Specific volume lines | Iso-v curves |
| Density lines | Iso-ρ curves |
| Points | Coloured symbols at (Tbs, X) for each defined air state |
| Transformations | Coloured lines connecting Input → Output points |

### Advanced Properties panel

When a point is selected, the panel shows:

**Basic parameters**

| Property | Unit |
|---|---|
| Dry-bulb temperature Tbs | °C |
| Dew-point temperature Tr | °C |
| Wet-bulb temperature Tbu | °C |
| Specific enthalpy J | kJ/kg |
| Specific volume v | m³/kg |
| Moist air density ρ | kg/m³ |

**Humidity**

| Property | Unit |
|---|---|
| Absolute humidity X | g/kg |
| Specific humidity q | g/kg_moist |
| Relative humidity UR | % |
| Degree of saturation μ | % |

**Pressures**

| Property | Unit |
|---|---|
| Atmospheric pressure P_atm | kPa |
| Saturation vapour pressure P_vs | kPa |
| Partial vapour pressure P_v | kPa |
| Dry-air partial pressure P_a | kPa |

If any validation error is detected for the selected point (e.g. Tbs < Tr, UR > 100 %, parameter out of range), it is shown in **red** at the top of the panel.

---

## Curve families

The chart renders six independent curve families. Each family can be shown or hidden and fully styled from the **legend panel** on the right edge of the chart.

| Family | Description | Default spacing |
|---|---|---|
| Isotherms | Constant dry-bulb temperature | 1 °C |
| Iso-humidity (X) | Constant absolute humidity | 5 g/kg |
| Relative humidity (UR) | Constant relative humidity | 20 % |
| Enthalpy (J) | Constant specific enthalpy | 10 kJ/kg |
| Specific volume (v) | Constant specific volume | 0.05 m³/kg |
| Density (ρ) | Constant moist air density | 0.02 kg/m³ |

---

## Customising the chart

- **Toggle a curve family** — click its entry in the legend panel to show or hide it entirely.
- **Change curve style** — click the style icon next to a family name in the legend to open the curve style dialog. You can change colour, line width, opacity, and the spacing between plotted lines (e.g. show one isotherm every 5 °C instead of every 1 °C).
- **Customise a point** — click the coloured square in the **Color** column of the Points table. Available shapes: Circle, Square, Triangle, Diamond, Star, Hexagon. Size is adjustable via a spinbox.
- **Select a point from the diagram** — click any plotted symbol directly on the chart; the corresponding row is highlighted in the Points table and the Advanced Properties panel updates automatically.
- **Theme awareness** — the chart background, grid, and default curve colours adapt automatically when you switch between light and dark themes in MECHA settings.

---

## Practical tips

- **Two parameters minimum**: a point with fewer than two parameters is stored in the table but will not appear on the diagram until at least two values are entered.
- **Name your points**: names like "Outdoor", "Supply", "Return", "After coil" make the Advanced Properties panel and the Transformations log much easier to read.
- **Altitude matters**: at 2 000 m above sea level the atmospheric pressure is roughly 80 kPa instead of 101 kPa. The saturation curve and enthalpy lines shift visibly — always set the correct altitude before interpreting results.
- **Validation errors**: if the Advanced Properties panel shows a red error block, the entered parameter combination is physically inconsistent (e.g. Tbs below dew point). Correct the inputs before using the values in a design calculation.
- **Clicking a point on the chart**: clicking a symbol on the diagram is the fastest way to inspect a specific air state — no need to scroll through the Points table first.
- **Shared license**: the Carrier Diagram and the [Psychrometrics](Bundles-HVAC-Psychrometrics) calculator share the same license bundle (`module.HVAC_Psicrometria`). Both are unlocked together.
- **Check the results.** MECHA is a calculation aid: always verify the results before professional use.

---

*[← Back to Home](Home)*
