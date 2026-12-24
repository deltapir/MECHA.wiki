# Use Case — Psychrometric Analysis

> ℹ️ This page has been updated to match MECHA version `0.5.0`.

A complete example with the **Psychrometrics** window: collect the air states of a summer design (outdoor and indoor), derive a state from a probe measurement, see what changes at altitude, then save and export. The values are realistic; the results shown were calculated with MECHA's calculation functions.

---

## Contents

- [Use Case — Psychrometric Analysis](#use-case--psychrometric-analysis)
  - [Contents](#contents)
  - [The problem](#the-problem)
  - [Step 1 — Outdoor air](#step-1--outdoor-air)
  - [Step 2 — Indoor air](#step-2--indoor-air)
  - [Step 3 — A state from a probe measurement](#step-3--a-state-from-a-probe-measurement)
  - [Step 4 — Read the full properties](#step-4--read-the-full-properties)
  - [Step 5 — The same air at 1 000 m](#step-5--the-same-air-at-1-000-m)
  - [Step 6 — Save and export](#step-6--save-and-export)
  - [What you have learned](#what-you-have-learned)

---

## The problem

For an office you must write down the design air states of the summer: **outdoor air at 32 °C and 50 % relative humidity**, **indoor air at 26 °C and 50 %**. A technician has also measured, in the room, a dry-bulb temperature of **26 °C** and a dew point of **12 °C**. You need the absolute humidity, the enthalpy, the dew point and the wet-bulb temperature of each state, the density of the outdoor air, and you want to know how the outdoor state changes at 1 000 m.

Window used: [Psychrometrics](Bundles-HVAC-Psychrometrics).

---

## Step 1 — Outdoor air

1. Open MECHA and click **Psychrometrics**.
2. Leave **Altitude** at 0 m (an empty field also means sea level).
3. In the first row, type **Notes** = *Outdoor*.
4. Click **Tdb** and type **32**. The cell is locked: it gets a red border.
5. Click **RH** and type **50**.

Result:

| Tdb | X | RH | J | Tdp | Twb |
|---|---|---|---|---|---|
| 32.0 °C | 14.96 g/kg | 50 % | 70.49 kJ/kg | 20.3 °C | 23.7 °C |

The **RH** cell has a yellow border: **Tdb** (red) and **RH** (yellow) are the two data MECHA used.

<!-- ![Outdoor row calculated](images/Use-Cases-Psychrometric-Analysis-1.png) -->

---

## Step 2 — Indoor air

1. Click **Add**: a new row appears (or press **Tab** after **J** in the previous row).
2. Type **Notes** = *Indoor*, **Tdb** = 26 and **RH** = 50.

Result:

| Tdb | X | RH | J | Tdp | Twb |
|---|---|---|---|---|---|
| 26.0 °C | 10.50 g/kg | 50 % | 52.91 kJ/kg | 14.8 °C | 18.7 °C |

The difference of absolute humidity between outdoor and indoor air (14.96 − 10.50 ≈ 4.5 g/kg) is the moisture to be removed by the air treatment.

---

## Step 3 — A state from a probe measurement

The technician measured **26 °C** and a dew point of **12 °C**.

1. Add a row, **Notes** = *Probe in room*.
2. Type **Tdb** = 26 (locked, red border), then **Tdp** = 12.

Result: **X** = 8.73 g/kg, **RH** = 41.7 %, **J** = 48.41 kJ/kg, **Twb** = 17.3 °C. The room is drier than the design state of Step 2.

> If you start from **Tdp** (or **X**), MECHA calculates the other one at once and locks both cells. Then type **Tdb** as the second datum.

To see how a different datum works, right-click **Tdb** → **Unlock cell**, then right-click **Tdp** → **Lock cell**: now the dew point is the fixed datum and you can change **Tdb** to see how **RH** moves, keeping the moisture content constant.

---

## Step 4 — Read the full properties

1. Click the **Outdoor** row to select it.
2. Click **Advanced Properties**.

The panel **Comprehensive Psychrometric Properties** shows, for the outdoor air at sea level:

| Property | Value |
|---|---|
| Specific volume (v) | 0.89 m³/kg |
| Density of moist air (ρ) | 1.15 kg/m³ |
| Specific humidity (q) | 14.74 g/kg |
| Saturation level (μ) | 48.80 % |
| Atmospheric pressure (P_atm) | 101.33 kPa |
| Saturation vapor pressure (P_vs) | 4.76 kPa |
| Vapor pressure (P_v) | 2.38 kPa |
| Partial pressure of dry air (P_a) | 98.95 kPa |

Select another row: the panel follows the selection. Click **Hide Advanced Properties** to close it.

<!-- ![Advanced Properties panel for the outdoor row](images/Use-Cases-Psychrometric-Analysis-2.png) -->

---

## Step 5 — The same air at 1 000 m

1. Type **Altitude** = 1000. All rows are recalculated; the locked and partner data stay as you typed them.

For the **Outdoor** row (32 °C, 50 %): **X** = 16.91 g/kg, **J** = 75.50 kJ/kg, **Twb** = 23.4 °C, and in the panel **P_atm** = 89.87 kPa and **ρ** = 1.02 kg/m³. At the same temperature and relative humidity, the air carries more water per kilogram of dry air and is less dense.

2. Type **Altitude** = 0 again to go back to sea level.

---

## Step 6 — Save and export

1. Choose **Menu → Save to Project** to store the table in the project (see [Projects](Concepts-Projects)). Each row with values needs a locked datum (red) and a second datum (yellow); otherwise MECHA lists the incomplete rows.
2. Choose **Menu → Export...** to get a PDF with the **Altitude**, the atmospheric pressure and one point for each row (see [Reports](Concepts-Reports)). Report export is a beta feature: the PDF carries a diagonal **MECHA BETA** watermark, whatever your license.

---

## What you have learned

- Each row is calculated from **two** data: the first is locked (red), the second is highlighted (yellow).
- **Tdp** and **X** go together: the first one you type locks both.
- **Advanced Properties** gives density, specific volume and partial pressures.
- The **Altitude** changes the whole table at once.
- A fog state (beyond saturation) shows **FOG** in the **RH** cell: see [Psychrometrics](Bundles-HVAC-Psychrometrics#fog).

If you changed the unit of a column or the default altitude, the numbers of your window can be different from the ones of this example. For the theory behind the results, click the green **Theory** button in the **Psychrometrics** window: the panel explains the formulas, the calculation path for each pair of data and a glossary of the fields. See also [Theory Panel](Theory-Panel).

---

*[← Back to Home](Home)*
