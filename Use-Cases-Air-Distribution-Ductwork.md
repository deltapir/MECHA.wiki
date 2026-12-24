# Use Case — Air Distribution Ductwork

> ℹ️ This page has been updated to match MECHA version `0.5.0`.

A complete example with the **Ductwork** window: size the supply branch of an office floor, compare a rectangular and a circular solution, check a duct that is too small and find the maximum flow rate of a duct. The values are realistic; the results shown were calculated with MECHA's calculation functions.

---

## Contents

- [Use Case — Air Distribution Ductwork](#use-case--air-distribution-ductwork)
  - [Contents](#contents)
  - [The problem](#the-problem)
  - [Step 1 — Air properties and limits](#step-1--air-properties-and-limits)
  - [Step 2 — Size the rectangular duct](#step-2--size-the-rectangular-duct)
  - [Step 3 — Compare with a circular duct](#step-3--compare-with-a-circular-duct)
  - [Step 4 — Check a duct that is too small](#step-4--check-a-duct-that-is-too-small)
  - [Step 5 — Maximum flow rate of a duct](#step-5--maximum-flow-rate-of-a-duct)
  - [Step 6 — Save and export](#step-6--save-and-export)
  - [What you have learned](#what-you-have-learned)

---

## The problem

The main supply branch of an office floor must carry **3 000 m³/h** of air at **20 °C**. The site is at sea level. The duct is made of smooth galvanized sheet steel. The design limits are **5 m/s** for the velocity and **1 Pa/m** for the pressure losses. In the ceiling void there is room for a height of **300 mm** (side **B**).

You need: the size of the rectangular duct, the diameter of a circular alternative, a check of a 400 mm circular duct that the contractor proposes, and the flow rate that a 500 × 400 mm duct can carry.

Window used: [Ductwork](Bundles-HVAC-Ductworks).

---

## Step 1 — Air properties and limits

1. Open MECHA and click **Ductwork**.
2. In **Properties** type **Temperature** = 20 °C. Leave **Altitude** at 0 m (an empty field also means sea level).
   - **Density** and **Viscosity kin.** are calculated: about **1.205 kg/m³** and **1.50e-05 m²/s**.
3. Type **Pressure losses max.** = 1 Pa/m and **Max. velocity** = 5 m/s.
4. In **Material** choose **Smooth galvanized sheet steel**: **Roughness** becomes **0.09 mm** (value of the standard library).
5. In **Type of Calculation** choose **PL and Velocity**: the **P** and **V** boxes are both on.

<!-- ![Properties filled in for the use case](images/Use-Cases-Air-Distribution-Ductwork-1.png) -->

---

## Step 2 — Size the rectangular duct

1. Set **Geometry** = **Rectangular**.
2. In **Duct** check that **Step** = 25 mm. Leave the **Ratio** at 3 with its box ticked.
3. Type **B** = 300 mm and tick the box next to **A**: the **A** field is greyed out because MECHA will calculate it.
4. In **Calculations** type **Flow rate** = 3000 m³/h.

Result:

| Quantity | Value |
|---|---|
| **A** | **575 mm** (the next multiple of 25 mm that respects both limits) |
| **Velocity** | 4.83 m/s (green, below 5 m/s) |
| **Pressure losses** | 0.66 Pa/m (green, below 1 Pa/m) |
| **Diameter eq.** | 448 mm |

The ratio of the sides is 575 / 300 ≈ 1.9, below the limit of 3: the sides are not highlighted.

5. Click **Save Duct**. The **Recent Calculations** panel opens with a new row; double-click its **Name** and call it *Supply 575x300*.

<!-- ![Rectangular duct sized](images/Use-Cases-Air-Distribution-Ductwork-2.png) -->

---

## Step 3 — Compare with a circular duct

1. Untick the box next to **A**, then set **Geometry** = **Circular**. The sides are disabled and **Diameter** is enabled.
2. Tick the box next to **Diameter**. The flow rate (3000 m³/h) and the limits stay the same.

Result: **Diameter = 475 mm**, **Velocity** 4.70 m/s, **Pressure losses** 0.50 Pa/m.

In this case the velocity limit decides the size. To see it, untick the **V** box: MECHA shows **Type of Calculation** = **Pressure losses** and the diameter falls to 425 mm, but with a velocity of 5.87 m/s, above the 5 m/s limit, which is no longer applied. Tick **V** again to get back to **PL and Velocity**.

3. Click **Save Duct** and rename the row *Supply Ø475*.

---

## Step 4 — Check a duct that is too small

The contractor proposes a circular duct of 400 mm.

1. Untick the box next to **Diameter**, so that the diameter is an input again.
2. Type **Diameter** = 400 mm. Keep **Type of Calculation** = **PL and Velocity** and **Flow rate** = 3000 m³/h.

Result: **Velocity** 6.63 m/s and **Pressure losses** 1.16 Pa/m, both **red**: the duct does not respect either limit. Save it with **Save Duct** if you want to document the check, and call it *Contractor Ø400*.

<!-- ![Duct that exceeds the limits](images/Use-Cases-Air-Distribution-Ductwork-3.png) -->

---

## Step 5 — Maximum flow rate of a duct

How much air can a 500 × 400 mm duct carry within the same limits?

1. Set **Geometry** = **Rectangular** and type **A** = 500 mm and **B** = 400 mm.
2. In **Type of Calculation** choose **Flow rate**. The **Flow rate** field is now a result; the **P** and **V** boxes are both on.

Result: **Flow rate = 3 600 m³/h**, with **Velocity** 5.00 m/s and **Pressure losses** 0.61 Pa/m. The limiting value is the velocity: at 5 m/s the pressure losses are still below 1 Pa/m.

3. For comparison, set **Geometry** = **Circular** and **Diameter** = 400 mm: the maximum flow rate is **2 262 m³/h** (velocity 5.00 m/s, pressure losses 0.68 Pa/m). It is clear that the contractor's duct is too small for 3 000 m³/h.

---

## Step 6 — Save and export

1. Choose **Menu → Save to Project** to store the rows of the table in the project (see [Projects](Concepts-Projects)).
2. Choose **Menu → Export...**. With **Scope → Selected calculation** you export the row selected in the table; with **Whole module** you export the whole table with the outcome of each duct (see [Reports](Concepts-Reports)).

<!-- ![Table of recent calculations](images/Use-Cases-Air-Distribution-Ductwork-4.png) -->

---

## What you have learned

- Sizing a duct: type one side, tick the box of the other side, read the size as a multiple of the **Step**.
- **PL and Velocity** respects both limits: look at which one decides the size.
- The same flow rate, the same limits: a circular and a rectangular duct are compared in a few clicks with **Save Duct**.
- **Flow rate** mode turns the question around: given the duct, how much air can it carry.

If you changed the *Material duct* library or the default values, the numbers of your window can be different from the ones of this example. For the theory behind the results, open the green **Theory** button in the [Ductwork](Bundles-HVAC-Ductworks) window.

---

*[← Back to Home](Home)*
