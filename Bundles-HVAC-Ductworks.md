# Ductwork — HVAC

> **Bundle:** 🌡️ HVAC

> ℹ️ This page has been updated to match MECHA version `0.5.0`.

Checks, sizes and verifies a single air duct: given a flow rate it calculates velocity and pressure losses of a known duct, or finds the size that meets your limits; given a known duct it calculates the maximum flow rate it can carry. Rectangular and circular ducts are supported.

---

## Contents

- [Ductwork — HVAC](#ductwork--hvac)
  - [Contents](#contents)
  - [Purpose](#purpose)
  - [When to use it](#when-to-use-it)
  - [Workflow](#workflow)
    - [Checking a known duct](#checking-a-known-duct)
    - [Sizing a duct](#sizing-a-duct)
    - [Finding the maximum flow rate](#finding-the-maximum-flow-rate)
  - [Inputs](#inputs)
    - [Properties](#properties)
    - [Duct](#duct)
    - [Calculations](#calculations)
  - [Outputs](#outputs)
  - [Calculation modes](#calculation-modes)
    - [Type of Calculation and the P / V boxes](#type-of-calculation-and-the-p--v-boxes)
    - [Checking a known duct (Pressure losses, Velocity, PL and Velocity)](#checking-a-known-duct-pressure-losses-velocity-pl-and-velocity)
    - [Sizing (boxes A, B, D)](#sizing-boxes-a-b-d)
    - [Maximum flow rate (Flow rate)](#maximum-flow-rate-flow-rate)
  - [Units and default values](#units-and-default-values)
  - [Recent Calculations and saving in the project](#recent-calculations-and-saving-in-the-project)
  - [Exporting a report](#exporting-a-report)
  - [Messages you may see](#messages-you-may-see)
  - [Practical tips](#practical-tips)

---

## Purpose

The **Ductwork** window checks and sizes individual air duct branches. The air properties (density and kinematic viscosity) are calculated from the air temperature and from the altitude of the site; the roughness comes from the duct material.

You can use it in three ways:

- **Check a known duct** — you enter the duct and the flow rate; MECHA calculates the velocity and the pressure losses per metre and tells you whether they stay within your limits.
- **Size a duct** — you enter the flow rate and your limits; MECHA finds the missing dimension (side A, side B, or the diameter) as a multiple of the **Step**.
- **Find the maximum flow rate** — you enter the duct and your limits; MECHA calculates the largest flow rate that respects them.

The equations and the working assumptions are not repeated here: they are in the green **Theory** panel of the window (see the box at the end of this page).

---

## When to use it

- During preliminary HVAC design, to size the main supply and return branches
- To check that velocity and pressure losses stay within comfort or energy limits on a critical branch
- To find the maximum flow rate that an existing or assumed duct can carry within your limits
- To compare a rectangular and a circular solution for the same flow rate
- To keep a list of the ducts you have calculated, save it in the project and export it as a PDF report

> The sizing of a whole network of ducts with fittings is the subject of the *Duct networks* window, which is not described on this wiki yet.

---

## Workflow

Open MECHA and click **Ductwork** on the splash screen.

![Ductwork window](images/Bundles-HVAC-Ductworks-1.png)

*Office supply duct, 600 × 400 mm in smooth galvanized sheet steel, carrying 3000 m³/h at 20 °C and sea level (Type of Calculation: PL and Velocity): Pressure Losses 0.28 Pa/m and Velocity 3.47 m/s are both within the limits (1.0 Pa/m and 5.0 m/s) and turn green.*

### Checking a known duct

1. In **Properties** enter the **Temperature** and the **Altitude** of the site (leave the Altitude empty for sea level). **Density** and **Viscosity kin.** are updated.
2. Choose the **Material**. The **Roughness** is filled in from the library.
3. Enter the limits **Pressure losses max.** and **Max. velocity**.
4. Choose the **Geometry** (**Rectangular** or **Circular**).
5. In **Type of Calculation** choose **Pressure losses**, **Velocity** or **PL and Velocity**, depending on the limit you want to verify.
6. In **Duct** type the dimensions: **A** and **B** for a rectangular duct, **Diameter** for a circular one. Leave the boxes next to them unticked.
7. In **Calculations** type the **Flow rate**.
8. Read **Pressure losses**, **Velocity** and **Diameter eq.**. The values that you are verifying turn green if they are within the limit and red if they are not.

### Sizing a duct

1. Fill in **Properties** as in the previous scenario. In **Type of Calculation** choose the limits to respect: **Pressure losses**, **Velocity** or **PL and Velocity**.
2. Choose the **Geometry**.
3. Set the **Step**: the size will be a multiple of it (default 25 mm).
4. Rectangular duct: type one side and tick the box next to the side you want MECHA to calculate. For example, type **B** and tick the box next to **A**: the **A** field is greyed out and MECHA fills it in. Circular duct: tick the box next to **Diameter**.
5. Type the **Flow rate**.
6. Read the calculated dimension, **Pressure losses**, **Velocity** and **Diameter eq.**.

![Sizing a rectangular duct](images/Bundles-HVAC-Ductworks-2.png)

*Sizing side A of the same supply duct: with B = 300 mm and 3000 m³/h, ticking the box next to A makes MECHA calculate A = 575 mm (a multiple of the 25 mm Step), with Pressure Losses 0.66 Pa/m, Velocity 4.83 m/s and Diameter eq. 448 mm.*

### Finding the maximum flow rate

1. Fill in **Properties** and the limits as above.
2. In **Type of Calculation** choose **Flow rate**. The **Flow rate** field becomes read-only: it is now a result.
3. Tick the **P** box, the **V** box, or both, to choose which limits apply (see [below](#type-of-calculation-and-the-p--v-boxes)).
4. Type the dimensions of the duct.
5. Read the **Flow rate**, with the **Pressure losses** and the **Velocity** that correspond to it.

![Maximum flow rate](images/Bundles-HVAC-Ductworks-3.png)

*Maximum flow rate of a 500 × 300 mm duct with Type of Calculation set to Flow rate and both limits applied: Flow rate becomes a result, 2700.00 m³/h, limited by the velocity (5.00 m/s), with Pressure Losses of 0.75 Pa/m.*

---

## Inputs

The window has three groups: **Properties**, **Duct** and **Calculations**. A line to the right of each numeric field shows its unit: you can change it (see [Units and default values](#units-and-default-values)).

### Properties

| Field | Description | Notes |
|---|---|---|
| **Temperature** | Air temperature | Used to calculate density and viscosity |
| **Altitude** | Altitude of the site above sea level | From −500 to 10 000 m. Empty = sea level. Outside this range the field turns red, the value is not used and no results are shown. It affects density and viscosity |
| **Density** | Air density | Calculated from Temperature and Altitude: it is recalculated, and overwritten, every time you change one of them |
| **Viscosity kin.** | Kinematic viscosity of the air | Calculated from Temperature and Altitude, like Density |
| **Pressure losses max.** + **P** box | Limit of the pressure losses per metre of duct | Pa/m by default. The **P** box says that this limit is applied |
| **Max. velocity** + **V** box | Limit of the air velocity | m/s by default. The **V** box says that this limit is applied |
| **Material** | Duct material | The list comes from the *Material duct* library |
| **Geometry** | **Rectangular** or **Circular** | Enables the fields of the chosen shape |
| **Roughness** | Absolute roughness of the duct wall | mm. It is filled in when you choose the material, with the value of the library (for example 0.03 mm for PVC and 0.09 mm for smooth galvanized sheet steel); you can overwrite it |
| **Type of Calculation** | What MECHA checks or calculates | **Pressure losses**, **Velocity**, **PL and Velocity**, **Flow rate** — see [Calculation modes](#calculation-modes) |

### Duct

| Field | Description | Notes |
|---|---|---|
| **A** + box | Side A of the rectangular duct | mm. The box asks MECHA to calculate this side |
| **B** + box | Side B of the rectangular duct | mm. The box asks MECHA to calculate this side |
| **Diameter** + box | Diameter of the circular duct | mm. The box asks MECHA to calculate the diameter |
| **Step** | Increment of the dimensions | mm, default 25. See [below](#step) |
| **Ratio** + box | Maximum ratio between the longer and the shorter side | Rectangular only. See [below](#ratio) |

With a rectangular duct the **Diameter** field is disabled and empty; with a circular duct **A**, **B** and **Ratio** are disabled.

#### Step

The **Step** is the increment of the dimensions:

- click in **A**, **B** or **Diameter** and press the **↑** or **↓** key, or turn the mouse wheel over the field: the value goes up or down by one step (it does not go below 0);
- when MECHA calculates a dimension (sizing), it rounds it **up** to the next multiple of the step, so the limits are respected;
- when you change the **Step**, the dimensions already typed are rounded to the nearest multiple of the new step.

#### Ratio

The **Ratio** field is the maximum ratio between the longer and the shorter side (default **3**, that is 3:1). You can type values from 1 to 99.99. The box next to it turns the check on and off (on by default); it is disabled for a circular duct.

The check only **signals**: if the ratio of the sides is above the limit, the **A**, **B** and **Ratio** fields are highlighted. MECHA does not stop the calculation and does not change the size.

### Calculations

| Field | Description | Notes |
|---|---|---|
| **Flow rate** | Air flow rate | m³/h by default. It is an input, except in **Flow rate** mode, where it is a result |

---

## Outputs

| Result | Description | Unit |
|---|---|---|
| **Flow rate** | Maximum flow rate allowed by the active limits (only in **Flow rate** mode) | m³/h |
| **Pressure losses** | Pressure losses per metre of duct | Pa/m |
| **Velocity** | Mean air velocity in the duct | m/s |
| **Diameter eq.** | Equivalent diameter of the section (for a circular duct, the diameter) | mm |
| **A**, **B** or **Diameter** | The dimension calculated by MECHA, when its box is ticked | mm |
| **Density**, **Viscosity kin.** | Air properties calculated from temperature and altitude | kg/m³, m²/s |

**Pressure losses** and **Velocity** are shown on a green background when the value is within the limit that is applied and on a red background when it is not. If you enter something that cannot be calculated (an empty or invalid field), the results stay empty: MECHA never shows 0 in place of a missing value.

![Results in green and in red](images/Bundles-HVAC-Ductworks-4.png)

*A 1000 × 500 mm duct carrying 9500 m³/h: Pressure Losses (0.41 Pa/m) are within the 1.0 Pa/m limit and turn green, while Velocity (5.28 m/s) is above the 5.0 m/s limit and turns red.*

---

## Calculation modes

### Type of Calculation and the P / V boxes

The **Type of Calculation** menu and the **P** and **V** boxes next to the limits are always in agreement:

| Type of Calculation | P box | V box | Limit applied |
|---|---|---|---|
| **Pressure losses** | on | off | Pressure losses max. |
| **Velocity** | off | on | Max. velocity |
| **PL and Velocity** | on | on | Both |
| **Flow rate** | on | on | Both, until you change the boxes |

- At least one of the two boxes is always on: if you untick the only box that is on, MECHA ticks the other one.
- Outside **Flow rate** mode, ticking or unticking a box changes the menu (for example, ticking **V** while **Pressure losses** is selected changes it to **PL and Velocity**).
- In **Flow rate** mode the menu stays on **Flow rate** and you choose the limits with the boxes.

### Checking a known duct (Pressure losses, Velocity, PL and Velocity)

You type the dimensions and the flow rate; MECHA calculates **Pressure losses**, **Velocity** and **Diameter eq.** and colours green or red the results that are being verified:

| Mode | What is verified |
|---|---|
| **Pressure losses** | Pressure losses ≤ Pressure losses max. |
| **Velocity** | Velocity ≤ Max. velocity |
| **PL and Velocity** | Both limits at the same time |

### Sizing (boxes A, B, D)

Tick a box next to a dimension and MECHA calculates it, instead of you typing it:

- **Rectangular duct** — tick the box next to **A** (you type **B**) or next to **B** (you type **A**). Only one of the two boxes can be ticked: ticking one unticks the other.
- **Circular duct** — tick the box next to **Diameter**.

MECHA looks for the smallest multiple of the **Step** that respects all the limits that are active (**P**, **V** or both). You need a **Flow rate** greater than 0. The **Ratio** is not used to choose the size: it only highlights the sides if the ratio is above the limit.

The sizing boxes are not available in **Flow rate** mode (they are disabled and unticked).

### Maximum flow rate (Flow rate)

You type the dimensions of the duct (all of them, no sizing box) and choose with the **P** and **V** boxes which limits apply. MECHA calculates the maximum **Flow rate** that respects them; if both are active, the flow rate that respects both is the result. **Pressure losses** and **Velocity** show the values that correspond to that flow rate.

---

## Units and default values

**Units.** Click the unit shown to the right of a field (or on the header of a column of the table of recent calculations): a menu lists the available units. The change applies to all the fields of the same quantity, in this window only, and is saved in the project together with the recent calculations. The menu also has **Use as the default for "…"** and **Restore default**, to make the unit permanent.

**Default values.** When the window opens the fields are filled in with default values: for example 20 °C, altitude 0 m, 5 m/s, 1 Pa/m, step 25 mm, ratio 3 with the check on, **Rectangular**, **Pressure losses** and **PVC**. You can change them:

- right-click on a field: **Save as default for this app** or **Save as default for all HVAC**, and **Restore Factory Settings**;
- **Edit → Restore Default Settings**: puts all the fields back to the default values (MECHA asks for confirmation if some of them are different);
- **Edit → Default settings for this app…**: opens the Settings page with the default values of this window.

<!-- ![Unit menu and default values](images/Bundles-HVAC-Ductworks-5.png) -->

---

## Recent Calculations and saving in the project

The **Calculations** group has three buttons: **Save Duct**, **Recent Calculations -->** and the green **Theory** button.

1. Click **Save Duct** to add the duct on screen to the table. You need a valid flow rate (greater than 0) and valid dimensions; otherwise MECHA warns you.
2. Click **Recent Calculations -->** to show or hide the **Recent Calculations** panel with the table.
3. The table has the columns **Name**, **Geometry**, **Flow rate**, **A**, **B**, **Verification**, **Pressure Drop**, **Vel.**, **Temperature** and **Material**. Double-click the **Name** to rename the row (new rows are named *Duct 1*, *Duct 2*…).
4. Select a row and use the buttons below the table:
   - **Open Duct** loads the row back into the window and recalculates (flow rate, altitude, temperature, limits, material, geometry, dimensions and type of calculation);
   - **Delete Duct** removes the row;
   - **Up** and **Down** move the row.
5. Choose **Menu → Save to Project** to store the table and the units in the project. See [Projects](Concepts-Projects).
6. If you close the window while the table has changes that are not in the project, MECHA asks **The recent calculations are not in the project yet. Save them?** (**Save**, **Discard**, **Cancel**).

You can choose which columns to show with **Edit → Table columns...** (see [Table columns](Concepts-Reports#table-columns)).

![Recent Calculations panel](images/Bundles-HVAC-Ductworks-6.png)

*Recent Calculations panel with three solutions for 3000 m³/h saved with Save Duct: rectangular 600 × 400 mm, circular 500 mm, and rectangular 575 × 300 mm (side A sized by MECHA).*

---

## Exporting a report

**Menu → Export...** opens the usual **Export report** window: see [Reports](Concepts-Reports) for all its options. In this window:

- **Selected calculation** exports one duct: the one selected in the table or, if no row is selected, the duct on screen. The PDF lists the inputs (geometry, material, flow rate, dimensions, temperature, altitude, limits, type of check) and the results (velocity and unit pressure drop), followed by the **Outcome**: *Verified*, *Not verified (out of limits)* or *Cannot be verified (missing data)*. The outcome refers to the maximum limits, as on screen; the ratio of the sides is not part of it.
- **Whole module** exports the table of recent calculations, with the outcome of each duct and a summary (for example *3 of 4 ducts verified*). The columns are those chosen with **Edit → Table columns...**.

<!-- ![Export report window](images/Bundles-HVAC-Ductworks-7.png) -->

> ⚠️ Report export is a beta feature: every PDF carries a diagonal **MECHA BETA** watermark, whatever your license. See [Reports](Concepts-Reports) and [License & Beta](Getting-Started-License).

---

## Messages you may see

| Message | What it means |
|---|---|
| **Invalid data** — *Enter a valid flow rate (> 0).* | **Save Duct** needs a flow rate greater than 0 |
| **Invalid data** — *Enter valid duct dimensions.* | **Save Duct** needs valid dimensions |
| **No rows selected** — *Select a row in the table before opening the duct.* (or *…before deleting it.*, *…before moving it.*) | **Open Duct**, **Delete Duct**, **Up** and **Down** work on the selected row |
| **No calculation** — *Save at least one channel in your recent calculations before exporting to the project.* | **Save to Project** with an empty table |
| **Error** — *Failed to save project: …* | The project could not be saved |
| **Save Complete** — *Duct calculations saved in the project.* | The table is now in the project |
| **Unsaved changes** — *The recent calculations are not in the project yet. Save them?* | You are closing the window with changes not yet saved |
| The Altitude field is red and the results are empty | The altitude is outside −500…10 000 m |

---

## Practical tips

- **Step size**: a step of 25 mm or 50 mm is a convenient choice to match common fabrication sizes.
- **Ratio**: a ratio of the sides above 3:1 is generally best avoided in practice, because it makes the duct more expensive to build and tends to increase pressure losses. This is a practical rule of thumb, not a rule of the program: MECHA only highlights the sides when the ratio is above the limit you set.
- **Comparing solutions**: size the same flow rate in **Rectangular** and in **Circular** geometry and click **Save Duct** each time: the table shows both solutions side by side.
- **Material library**: the list of materials and their roughness come from the *Material duct* library. To use a different file, open **Edit → Settings → Libraries** (from this window or from the main window), click **Open** next to **Material duct**, choose the file and click **Save** (see [First launch](Getting-Started-First-Launch)). The list is read when the window opens: close and reopen **Ductwork** to see the change.
- **Temperature and altitude**: air density and viscosity change with both. Set the temperature of the air in the duct and the altitude of the site before sizing.
- **Auto-sizing rounding**: the calculated dimension is always rounded up to the next step, so the pressure losses and the velocity are at or below the limits.
- **Online help**: **Info → Online Wiki** opens this page in your browser.
- **Check the results.** MECHA is a calculation aid: always verify the results before professional use.

---

> 🔍 **For the underlying theory**
> Open this module in MECHA and click the green **Theory** button.
> The panel contains formulas, working assumptions, validity ranges, and bibliographic references for the currently active tab.

*[← Back to Home](Home)*
