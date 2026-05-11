# Fluid Piping — Fluids

> **Bundle:** 💧 Fluids

> ℹ️ This page has been updated to match MECHA version `0.2.5`.

Sizes and verifies individual pipe branches for liquid circuits: given a flow rate or heat load it dimensions the pipe to a commercial nominal diameter; given a known pipe it verifies velocity and pressure drop or back-calculates the maximum allowable flow rate.

---

## Contents

- [Fluid Piping — Fluids](#fluid-piping--fluids)
  - [Contents](#contents)
  - [Purpose](#purpose)
  - [When to use it](#when-to-use-it)
  - [Workflow](#workflow)
    - [Sizing a branch (flow rate or heat load → DN)](#sizing-a-branch-flow-rate-or-heat-load--dn)
    - [Checking a known pipe (DN → velocity / pressure drop)](#checking-a-known-pipe-dn--velocity--pressure-drop)
    - [Finding maximum flow rate (DN → flow rate)](#finding-maximum-flow-rate-dn--flow-rate)
  - [Inputs](#inputs)
    - [Fluid Properties](#fluid-properties)
    - [Piping](#piping)
    - [Calculations](#calculations)
    - [Pressure Losses](#pressure-losses)
  - [Outputs](#outputs)
  - [Calculation modes](#calculation-modes)
    - [Heat load / Flow rate (Calculate Dropdown)](#heat-load--flow-rate-calculate-dropdown)
    - [Check mode (Check Dropdown)](#check-mode-check-dropdown)
    - [Auto-sizing (DN checkbox)](#auto-sizing-dn-checkbox)
  - [Concentrated Pressure Drop dialog](#concentrated-pressure-drop-dialog)
  - [Practical tips](#practical-tips)

---

## Purpose

The **Fluid Piping** module sizes and checks individual branches of liquid heating, cooling, or chilled-water circuits. It covers pure water and water–glycol mixtures and selects commercial nominal diameters (DN) from the pipe material library.

It operates in two workflow directions:

- **Flow rate / heat load → DN** — given the thermal load and temperature differential (or directly the flow rate), it finds the smallest DN that satisfies the active design constraints.
- **DN → flow rate / heat load** — given a known pipe, it calculates the maximum flow rate / heat load it can carry without exceeding pressure drop, velocity, or both constraint simultaneously .

---

## When to use it

- During preliminary heating or cooling circuit design to size each branch DN
- To verify that an existing or assumed DN keeps velocity and pressure drop within acceptable limits
- To find the maximum flow rate a given pipe section can carry without exceeding design thresholds
- To determine the KV coefficient required for a control valve on a skid (⚠️ still in development)
- To account for concentrated pressure losses at fittings (elbows, tees, valves) via the dedicated dialog

---

## Workflow

### Sizing a branch (flow rate or heat load → DN)

1. Open MECHA and click **Fluids Piping** on the splash screen.
2. In the **Fluid Properties** group, select the **Fluid** from the dropdown (`Water`, `Water + Ethylene Glycol`, or `Water + Propylene Glycol`). (ℹ️ The fluids can be personalized using the [Libraries](Getting-Started-First-Launch))
3. Enter the fluid **Temperature** (°C). Density, viscosity, specific heat, and solidification temperature update automatically.
4. If using a glycol mixture, enter the **Glycol Percentage** (%).
5. Set the design limits — velocity and/or pressure drop minimum and maximum values.
6. In the **Piping** group, select the **Material** (pipe series). The DN dropdown is populated from `piping.json`.
7. In the **Calculations** group, use **ComboCalculation** to select `Heat load` or `Flow rate` depending on which quantity you know.
8. Enter the **Heat load** (kW) and the temperature differential (**dT**, °C) — *or* enter the **Flow rate** (m³/h) directly.
9. Select the **Check** mode (`Pressure Drop`, `Velocity`, or `Both`).
10. Tick the **DN** checkbox. MECHA iterates through the material's DN list and selects the smallest diameter that satisfies all active constraints.
11. Read the selected DN, velocity, pressure drop, and KV from the results area.

### Checking a known pipe (DN → velocity / pressure drop)

1. Follow steps 1–8 above but **do not** tick the DN checkbox.
2. Select the desired **DN** from the dropdown manually.
3. Select the desired **Check** mode.
4. Results update in real time. The **Check** field turns green (✓ Verified) if constraints are satisfied, amber (⚠ Out of range) if not.

### Finding maximum flow rate (DN → flow rate)

1. Follow steps 1–6 above.
2. Select the DN from the dropdown manually (DN checkbox must be unchecked).
3. In **Check**, select `Flow Rate`. The flow rate, heat load, velocity, and pressure drop fields become outputs.
4. Set the maximum velocity and/or pressure drop constraints.
5. Read the maximum allowable flow rate and the corresponding heat load in the results.

---

## Inputs

### Fluid Properties

| Field | Description | Unit | Notes |
|---|---|---|---|
| Fluid | Type of carrier fluid | — | Water, Water + Ethylene Glycol, Water + Propylene Glycol |
| Temperature | Operating fluid temperature | °C | Range −50 to 150 |
| Glycol Percentage | Glycol concentration by weight | % | Active only for glycol mixtures; 0–100 |
| Velocity Min. / Max. | Design velocity limits | m/s | Used as constraints for sizing and flow-rate modes |
| Pressure Drop Min. / Max. | Design distributed pressure drop limits | Pa/m | Used as constraints for sizing and flow-rate modes |

### Piping

| Field | Description | Unit | Notes |
|---|---|---|---|
| Material | Pipe material and series | — | Populated from `piping.json`; user-editable library |
| DN | Nominal diameter | — | Selected automatically (auto-sizing) or manually |
| D_int | Internal pipe diameter | mm | Read-only; set from DN selection |
| Insulating Thickness | Insulation layer thickness | mm | Used only to compute D_ext tot |
| D_ext | Pipe external diameter | mm | Read-only; set from DN selection |
| D_ext tot | External diameter including insulation | mm | Read-only; D_ext + 2 × insulation thickness |

### Calculations

| Field | Description | Unit | Notes |
|---|---|---|---|
| Calculate | Select which thermal quantity is the input | — | `Heat load` or `Flow rate` |
| Heat load | Thermal power to be transported | kW | Input when Calculate = Heat load |
| Flow rate | Volumetric flow rate | m³/h | Input when Calculate = Flow rate; output in Flow Rate check mode |
| dT | Temperature differential between supply and return | °C | Default 5; used only for heat load ↔ flow rate conversion |
| Check | Active constraint for sizing / verification | — | `Pressure Drop`, `Velocity`, `Both`, `Flow Rate` |

### Pressure Losses

| Field | Description | Unit | Notes |
|---|---|---|---|
| Piping length | Length of the pipe run | m | Multiplied by the distributed pressure drop |
| Concentrated Pressure Drop (button) | Opens the dedicated concentrated losses dialog | — | See [Concentrated Pressure Drop dialog](#concentrated-pressure-drop-dialog) |
| Concentrated Pressure Drop | Direct entry of concentrated losses | Pa | Overrides dialog result if entered manually |
| Additional Pressure Losses | Miscellaneous extra losses to add | Pa | e.g. equipment, heat exchanger |
| SKID valve authority | Desired authority of the control valve on the skid | — | Default 0.5; used to compute the required KV |

---

## Outputs

| Result | Description | Unit |
|---|---|---|
| Density (ρ) | Fluid density at the given temperature and concentration | kg/m³ |
| Dynamic Viscosity | Dynamic viscosity of the mixture | Pa·s |
| Kinematic Viscosity | Kinematic viscosity of the mixture | m²/s |
| Specific Heat | Specific heat of the mixture | kJ/(kg·K) |
| Solidification Temperature | Freezing point of the mixture | °C |
| Velocity | Mean fluid velocity in the selected DN | m/s |
| Pressure Drop (distributed) | Pressure drop per unit length | Pa/m |
| Total Pressure Losses | Sum of distributed + concentrated + additional losses | Pa |
| KV | Flow coefficient required for the control valve at the given authority | — |
| Check | Verification result: ✓ Verified / ⚠ Out of range / ✗ Missing data | — |

Fluid property outputs display a red background and a dash (`-`) when the selected temperature or concentration falls outside the valid range of the fluid data.

---

## Calculation modes

### Heat load / Flow rate (Calculate Dropdown)

Controls the direction of the thermal calculation:

| ComboCalculation | Input | Output |
|---|---|---|
| `Heat load` | Flow rate (m³/h), dT (°C) | Heat load (kW) |
| `Flow rate` | Heat load (kW), dT (°C) | Flow rate (m³/h) |

In both cases the selected DN, velocity, pressure drop, and KV are always computed.

### Check mode (Check Dropdown)

| Mode | Active constraint | What MECHA checks or computes |
|---|---|---|
| `Pressure Drop` | PDC only | Checks PDC ≤ PDC Max; auto-sizing finds DN where PDC ≤ limit |
| `Velocity` | Velocity only | Checks v ≤ v Max; auto-sizing finds DN where v ≤ limit |
| `Both` | PDC and velocity | Both constraints must be satisfied simultaneously |
| `Flow Rate` | PDC Max and/or v Max | Finds the maximum flow rate the selected DN can carry |

In `Flow Rate` mode, the heat load, flow rate, and velocity become outputs. The DN checkbox is disabled.

### Auto-sizing (DN checkbox)

When the **DN** checkbox is ticked:

- The DN dropdown is disabled (MECHA controls it).
- MECHA iterates through all DNs available for the selected material, starting from the smallest, and selects the first DN that satisfies all active constraints.
- The result is a commercial DN that is no larger than strictly necessary.

When the checkbox is unticked, the DN dropdown is re-enabled for manual selection.

---

## Concentrated Pressure Drop dialog

Click the **Concentrated Pressure Drop** button to open the dedicated dialog. It lists standard fitting types (elbows, tees, reducers, gate valves, check valves, etc.) with their resistance coefficients, **<u>automatically matched to the current DN</u>**.

Enter the number of each fitting type. The dialog computes the total concentrated pressure drop and writes the result back to the **Concentrated Pressure Drop** field in the main window. The dialog updates if the DN changes.

The fitting coefficients are stored in `constant.json` (user-editable library).

---

## Practical tips

- **Always set dT before entering heat load.** If dT is zero the flow rate conversion produces no result.
- **Velocity 0.5–1.5 m/s** is a common range for heating circuits; **1.0–2.5 m/s** for chilled-water circuits. Adjust the limits before using auto-sizing.
- **Pressure drop 100–300 Pa/m** is a typical design range for secondary heating circuits. For long runs, use the lower end to limit pump head.
- **Water at 20 °C** is the default starting point. If the circuit operates at different temperatures (e.g. 80 °C for high-temperature heating), change the temperature field before reading fluid properties — viscosity and density change significantly.
- **Glycol mixtures**: entering a percentage outside the tabulated range (10–90%) causes all fluid property fields to display `-` with a red background. Correct the concentration or temperature before proceeding.
- **Auto-sizing with `Both` constraints** selects the DN that satisfies both velocity and pressure drop simultaneously. If no DN in the library meets both criteria simultaneously, consider relaxing one constraint.
- **Insulating Thickness** affects only the total external diameter (D_ext tot) — it has no effect on hydraulic calculations. Use it to check space requirements in confined ducts or shafts.
- **Pipe material library** (`piping.json`) can be customised: add custom pipe series or specific DN values directly in the library file (see [First Launch and Libraries](Getting-Started-First-Launch)).

---

> 🔍 **Theory panel not yet implemented for this module.**

---

*[← Back to Home](Home)*
