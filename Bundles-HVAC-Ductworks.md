# Ductwork — Canali HVAC

> **Bundle:** 🌡️ HVAC

> ℹ️ This page has been updated to match MECHA version `0.2.5`.

Sizes and verifies individual duct branches: given a flow rate it dimensions the duct cross-section against one or more design constraints; given a known cross-section it calculates the maximum allowable flow rate.

---

## Contents

- [Ductwork — Canali HVAC](#ductwork--canali-hvac)
  - [Contents](#contents)
  - [Purpose](#purpose)
  - [When to use it](#when-to-use-it)
  - [Workflow](#workflow)
  - [Inputs](#inputs)
  - [Outputs](#outputs)
  - [Calculation modes](#calculation-modes)
    - [Flow rate → Dimension](#flow-rate--dimension)
    - [Dimension → Flow rate](#dimension--flow-rate)
  - [Practical tips](#practical-tips)

---

## Purpose

The **Ductwork** module sizes and verifies individual duct branches using the Darcy–Weisbach equation with the Colebrook–White friction factor. Air properties (density, kinematic viscosity) are derived automatically from the air temperature.

It supports both **rectangular** and **circular** cross-sections and operates in two workflow directions:

- **Flow rate → Dimension** — given the flow rate, dimensions the duct cross-section so that pressure drop, velocity, or both stay within the design limits. The missing dimension can be calculated automatically or entered manually.
- **Dimension → Flow rate** — given a duct of known cross-section, calculates the maximum flow rate it can carry without exceeding pressure drop, velocity, or both constraints simultaneously.

---

## When to use it

- During preliminary HVAC design to size the main supply and return branches
- To check that velocity and pressure drop stay within comfort or energy limits on a critical branch
- To back-calculate the maximum flow rate a given duct section can carry without exceeding design thresholds
- When retrofitting an existing ductwork network and you need to verify hydraulic performance

---

## Workflow

1. Open MECHA and click **Ductwork** on the splash screen.
2. Enter the **air temperature** (°C). Density and kinematic viscosity are updated immediately.
3. Set the design limits — **max velocity** (m/s) and **max pressure drop** (Pa/m).
4. Select the **geometry**: Rectangular or Circular.
5. Select the **duct material** from the dropdown. The roughness ε is filled in automatically from `hvac_materials.json`; you can override it manually.
6. Enter the duct **dimensions** (A and B in mm for rectangular, D in mm for circular).  
   Use the **Step** field to define the rounding increment (default 25 mm). Arrow keys ↑↓ and the mouse scroll wheel adjust dimensions by one step at a time.
7. Select the **Type of Calculation** from the dropdown (see [Calculation modes](#calculation-modes) below).
8. Enter the **flow rate** (m³/h) if required by the selected mode.
9. Read the results — velocity, pressure drop per metre, and equivalent diameter — updated in real time.

---

## Inputs

| Field | Description | Unit | Notes |
|---|---|---|---|
| Temperature | Air dry-bulb temperature | °C | Used to compute ρ and ν |
| Max velocity | Design velocity limit | m/s | Used as constraint in sizing and flow-rate modes |
| Max pressure drop | Design PDC limit | Pa/m | Used as constraint in sizing and flow-rate modes |
| Geometry | Rectangular or Circular | — | Switches the active dimension fields |
| Material | Duct material | — | Sets ε automatically from library |
| Roughness ε | Absolute roughness | mm | Editable; overrides the library value |
| A | Side of rectangular duct | mm | |
| B | Side of rectangular duct | mm | |
| D | Diameter of circular duct | mm | |
| Step | Rounding increment for dimensions | mm | Default 25 mm |
| Aspect ratio | Max ratio A/B (rectangular only) | — | Highlighted in red when exceeded |
| Flow rate | Volume flow rate | m³/h | Input when not in Flow Rate mode |

---

## Outputs

| Result | Description | Unit |
|---|---|---|
| Density ρ | Air density at the given temperature | kg/m³ |
| Kinematic viscosity ν | Air kinematic viscosity at the given temperature | m²/s |
| Equivalent diameter D_eq | Hydraulic diameter of a rectangular duct | mm |
| Velocity | Mean air velocity in the duct | m/s |
| Pressure drop | Distributed pressure loss per unit length | Pa/m |
| Flow rate | Maximum allowable flow rate (Flow Rate mode only) | m³/h |

Results are highlighted in **green** when within the design limits and in **red** when the limit is exceeded.

---

## Calculation modes

Select the direction from the **Calculation type** dropdown. The active constraint checkboxes (P for pressure drop, V for velocity) update automatically.

Alternatively, you can use the constraint checkboxes to select which limits to apply:

| Checkboxes | Applied constraint |
|---|---|
| P only | Flow rate limited by max pressure drop |
| V only | Flow rate limited by max velocity |
| P + V | Flow rate limited by both — the more restrictive value applies |

### Flow rate → Dimension

> Modes: **Pressure Drop** · **Velocity** · **PDC + Velocity**

Known inputs: flow rate, duct geometry, and the constraint limits.  
The module calculates velocity and pressure drop per metre for the given cross-section and highlights each result in **green** (within limit) or **red** (exceeded).

The active constraint determines what is checked:

| Mode | Checked constraint |
|---|---|
| Pressure Drop | Pressure drop per metre ≤ max PDC |
| Velocity | Mean velocity ≤ max velocity |
| PDC + Velocity | Both constraints simultaneously |

**Manual sizing** — enter the dimensions directly and read the verification results.  
**Auto-sizing** — let MECHA calculate one missing dimension:

- **Rectangular duct**: check the checkbox next to **A** (MECHA calculates A given B and the active constraint) or next to **B** (calculates B given A). Only one side can be auto-sized at a time.
- **Circular duct**: check the checkbox next to **D** to calculate the diameter.

The auto-sized dimension is always rounded **up** to the next multiple of the Step value, so the constraint is guaranteed to be met.

### Dimension → Flow rate

> Mode: **Flow Rate**

Known inputs: duct cross-section (all dimensions entered manually), constraint limits.  
MECHA calculates the **maximum flow rate** the duct can carry without exceeding the active constraints.

When both pressure-drop and velocity constraints are active, the result is the more restrictive of the two.

---

## Practical tips

- **Step size**: keep the step at 25 mm or 50 mm for rectangular ducts to match standard fabrication sizes.
- **Aspect ratio**: a ratio greater than 3:1 increases pressure losses and fabrication cost. MECHA flags the violation in red; consider splitting the section into two parallel branches or switching to a larger single dimension.
- **Rectangular vs circular**: for equal flow, a circular duct always has a lower pressure drop per metre. Use rectangular only where ceiling plenum height is the binding constraint.
- **Library synchronisation**: roughness values come from `hvac_materials.json` in the `libraries\` folder. Editing it in the Settings Wizard takes effect immediately after a restart.
- **Temperature effect**: air density and viscosity change significantly with temperature. Always set the correct supply-air temperature before sizing.
- **Auto-sizing rounding**: the auto-sized dimension is always rounded up (conservative), never down, so the calculated pressure drop and velocity will always be at or below the constraint — never above.

---

> 🔍 **Theory in the MECHA - Ductwork panel not yet implemented**

---

*[← Back to Home](Home)*