# Compressed Gas Piping — Compressed Gases

> **Bundle:** ⚡ Compressed Gases

> ℹ️ This page has been updated to match MECHA version `0.5.0`.

Sizes and verifies a single compressed-air pipe: given the flow rate in normal cubic metres per hour (Nm³/h) it finds the smallest nominal diameter (DN) that respects your limits on velocity and pressure loss per metre; given a known pipe it checks velocity and pressure loss, or finds the maximum flow rate the pipe can carry. The gas can be **Dry air** or **Humid air**.

---

## Contents

- [Purpose](#purpose)
- [When to use it](#when-to-use-it)
- [Workflow](#workflow)
  - [Sizing a pipe for a given flow rate](#sizing-a-pipe-for-a-given-flow-rate)
  - [Checking a known pipe](#checking-a-known-pipe)
  - [Finding the maximum flow rate](#finding-the-maximum-flow-rate)
  - [Humid air: moisture and condensate](#humid-air-moisture-and-condensate)
    - [With and without a condensate separator](#with-and-without-a-condensate-separator)
- [Inputs](#inputs)
  - [Fluid Properties](#fluid-properties)
  - [Piping](#piping)
  - [Calculations](#calculations)
- [Outputs](#outputs)
- [Calculation modes](#calculation-modes)
  - [Check and the V / P boxes](#check-and-the-v--p-boxes)
  - [The result of the check](#the-result-of-the-check)
  - [Auto-sizing (DN checkbox)](#auto-sizing-dn-checkbox)
  - [Check = Flow rate](#check--flow-rate)
  - [Dry air and Humid air](#dry-air-and-humid-air)
  - [Pressure: gauge or absolute](#pressure-gauge-or-absolute)
- [Recent Calculations](#recent-calculations)
- [Menus](#menus)
- [Save to Project](#save-to-project)
- [Exporting the report](#exporting-the-report)
- [Theory panel](#theory-panel)
- [Practical tips](#practical-tips)

---

## Purpose

The **Compressed Gas Piping** window sizes and checks a single branch of a compressed-air network. You choose the gas (**Dry air** or **Humid air**), enter the **Room Temperature** (the ambient temperature around the pipe), the pressure of the gas in the network and the flow rate, and select the pipe material and the roughness class. MECHA calculates the velocity and the pressure loss per metre of pipe (Pa/m) and compares them with the limits you set.

You can use it in three ways:

- **Size a pipe** — you enter the flow rate and your limits; MECHA selects the smallest DN of the chosen material that respects the maximum limits.
- **Check a known pipe** — you choose the DN; MECHA calculates velocity and pressure loss and tells you whether they are within your limits.
- **Find the maximum flow rate** — you choose the DN and your limits; MECHA calculates the largest flow rate that respects them.

With **Humid air** the window also shows the moisture content of the air at the compressor intake and in the pipe, the dew points and the condensate; you can also say whether a condensate separator is installed downstream of the compressor.

The equations and the working assumptions are not repeated here: they are in the green **Theory** panel of the window (see the box at the end of this page).

---

## When to use it

- To size the main line or a branch of a compressed-air network at the design flow rate
- To check that an existing or assumed DN keeps velocity and pressure loss within your limits
- To find the flow rate that a given pipe can carry within your limits
- To see how pressure, temperature or the pipe material change velocity and pressure loss
- To estimate the moisture content, the dew points and the condensate of humid compressed air
- To keep a list of the pipes you have calculated, save it in the project and export it as a PDF report

---

## Workflow

### Sizing a pipe for a given flow rate

1. Open MECHA and click **Compressed Gas Piping** on the splash screen.
2. In the **Fluid Properties** group, choose the **Gas**: **Dry air** or **Humid air**.
3. Enter the **Room Temperature**: it is the ambient temperature around the pipe, which the gas reaches inside the pipe.
4. Enter the **Pressure** of the network and choose **bar(g)** (gauge) or **bar(a)** (absolute) in the box next to it.
5. Set the limits of the **Velocity** and of the **Pressure losses** (**Min.** and **Max.**). The **V** and **P** boxes show which limits apply (see [Check and the V / P boxes](#check-and-the-v--p-boxes)).
6. In the **Piping** group, choose the **Material** and, if you want, the **Roughness** class. If the pipe is insulated, enter the **Insulating Thickness**.
7. In the **Calculations** group, choose **Check**: **Pressure losses**, **Velocity** or **Both**.
8. Tick the box next to **DN** in the **Piping** group. MECHA goes through the DN list of the material, starting from the smallest, and selects the first one that respects the maximum limits.
9. Enter the **Flow rate** in Nm³/h (or in kg/h).
10. Read the selected **DN**, the **Velocity** and the **Pressure losses** in the **Calculations** group, and the result box of the **Piping** group, which shows **OK** when the pipe is within the limits.

![Compressed Gas Piping window with an auto-sized pipe and the Recent Calculations panel](images/Bundles-CompressedGases-Piping-1.png)

*Dry air at 7 bar(g) and 20 °C with Check set to Both, auto-sized DN and 20 mm of insulation: 1200 Nm³/h (1551.480 kg/h) need DN65, with Velocity 11.788 m/s and Pressure losses 228.173 Pa/m (OK). The Recent Calculations panel also lists the 300 and 600 Nm³/h pipes (DN40 and DN50).*

### Checking a known pipe

1. Follow steps 1–7 above, but **do not** tick the box next to **DN**.
2. Choose the **DN** from the dropdown of the **Piping** group. **Dint**, **Dext** and **Dext tot** are filled in from the library.
3. Enter the **Flow rate**.
4. Read **Velocity** and **Pressure losses**. The result box of the **Piping** group shows **OK** (green) if they respect the limits, **INCREASE DIAMETER** or **DECREASE DIAMETER** (highlighted) if they do not (see [The result of the check](#the-result-of-the-check)).

### Finding the maximum flow rate

1. Follow steps 1–6 of the sizing scenario and choose the **DN** from the dropdown.
2. In **Check**, choose **Flow rate**. The box next to **DN** is switched off and disabled, because the DN must be chosen by you.
3. Tick the **V** box, the **P** box, or both, to choose which limits apply, and enter the **Max.** values.
4. Read the **Flow rate** (in Nm³/h and in kg/h) with the **Velocity** and the **Pressure losses** that correspond to it.

![Maximum flow rate of a known pipe](images/Bundles-CompressedGases-Piping-3.png)

*Maximum flow rate of a DN40 pipe with dry air at 6 bar(g) and 20 °C, with Check set to Flow rate and both limits ticked: Flow rate becomes a result, 354.375 Nm³/h (458.172 kg/h), limited by the Pressure losses (300.000 Pa/m), with Velocity 10.609 m/s.*

### Humid air: moisture and condensate

1. In **Gas**, choose **Humid air**. The fields of the intake air and the moisture results, greyed out with **Dry air**, become active.
2. Enter **Room Temperature** and **Pressure** of the network as usual.
3. Describe the air that enters the compressor: **Temp. Suction**, **RH Suction** (relative humidity, in %) and **Pressure Suction** (always absolute, in bar(a)).
4. Say whether there is a condensate separator downstream of the compressor: tick **Condensate Separator** if there is one, leave it unticked if there is not (it is unticked by default). See [With and without a condensate separator](#with-and-without-a-condensate-separator) below.
5. Complete the pipe data and the flow rate as in the sizing scenario.
6. Read **X Suction** and **T<sub>DP</sub> Suction** (moisture content and dew point of the intake air), and in the **Calculations** group **Specific Humidity Pipework**, **T<sub>DP</sub> Pipework** and **Condensate** (in kg/h). Hover over the **Condensate** field: the tooltip tells you whether there is condensation due to the cooling to the **Room Temperature** (*Yes* or *No*) and where the condensate goes:
   - with the separator: *Condensate drained by the separator, due to cooling to T_eq=… °C: …*
   - without the separator: *Condensate forming in the pipe, due to cooling to T_eq=… °C: …*

   (T_eq is the **Room Temperature**).
7. If the separator is **not** ticked and **T<sub>DP</sub> Pipework** is higher than the **Room Temperature**, the air cools down in the pipe and condensate forms in it: the **Condensate** field shows how much (kg/h), and the **Room Temperature** and **T<sub>DP</sub> Pipework** fields are highlighted. Their tooltip shows a message of this kind: *⚠ PDP (47.86 °C) > Room Temperature (25.0 °C): as it cools in the pipework down to the room temperature, the compressed air falls 22.9 °C below the pressure dew point and condensate forms in the pipes. Install separators with condensate drains, or a dryer.* (the numbers depend on your data). With the separator ticked this notice does not appear.

#### With and without a condensate separator

The **Condensate Separator** box tells MECHA what happens to the condensate after the compressor:

| | Separator not ticked | Separator ticked |
|---|---|---|
| Moisture of the air in the network (**Specific Humidity Pipework**) | The moisture of the intake air (the same as **X Suction**) | Only the moisture left after cooling to the **Room Temperature** |
| **T<sub>DP</sub> Pipework** | Dew point of the compressed air that enters the network | Greyed out: it is the **Room Temperature** when condensate is drained (never higher) |
| **Condensate** | Forms in the pipe | Is drained by the separator |
| Condensation notice on **Room Temperature** and **T<sub>DP</sub> Pipework** | Shown when the dew point is above the **Room Temperature** | Not shown |

![Humid air: moisture content, dew points and condensate](images/Bundles-CompressedGases-Piping-2.png)

*Humid air at 8 bar(g) with a Room Temperature of 25 °C, taken in at 30 °C, 70 % RH and 1 bar(a), with Check set to Both, auto-sized DN and no condensate separator: 300 Nm³/h need DN40, with Velocity 7.107 m/s and Pressure losses 168.843 Pa/m. X Suction is 19.052 g/kg, T_DP Suction 23.93 °C, Specific Humidity Pipework 19.052 g/kg, T_DP Pipework 66.52 °C and Condensate 6.538 kg/h; Room Temperature and T_DP Pipework are highlighted and their tooltip shows the condensation notice.*

![Humid air with a condensate separator](images/Bundles-CompressedGases-Piping-4.png)

*The same air with the Condensate Separator ticked: Specific Humidity Pipework drops to 2.195 g/kg and T_DP Pipework, greyed out, equals the Room Temperature (25.00 °C). The Condensate (6.538 kg/h) is drained by the separator and the condensation notice is not shown.*

---

## Inputs

The window has three groups: **Fluid Properties**, **Piping** and **Calculations**. A unit of measure is shown next to every numeric field; you can change it (see [Practical tips](#practical-tips)). The fields filled in with a default value (for example 20 °C and 7 bar(g)) can be left as they are.

### Fluid Properties

| Field | Description | Notes |
|---|---|---|
| Gas | Gas in the pipe | **Dry air** or **Humid air**. Changing the gas puts the **Max.** velocity back to the default value of that gas |
| Room Temperature | Ambient temperature around the pipe, which the gas reaches inside the pipe (°C) | Used for the gas properties. If you leave it empty, MECHA uses your default value |
| Pressure | Pressure of the gas in the network | The box next to it chooses **bar(g)** or **bar(a)**. If you leave it empty, MECHA uses your default value. See [Pressure: gauge or absolute](#pressure-gauge-or-absolute) |
| Velocity — V box, Min. / Max. | Velocity limits (m/s) | The **Max.** value is the limit used for sizing. Empty = default value |
| Pressure losses — P box, Min. / Max. | Limits of the pressure loss per metre (Pa/m) | The **Max.** value is the limit used for sizing. Empty = default value |
| Temp. Suction | Temperature of the air at the compressor intake (°C) | **Humid air** only |
| RH Suction | Relative humidity of the air at the intake (%) | **Humid air** only |
| Pressure Suction | Absolute pressure of the air at the intake (bar(a)) | **Humid air** only; always absolute |
| Condensate Separator | Tick it if there is a condensate separator downstream of the compressor | **Humid air** only (greyed out with **Dry air**); not ticked by default. See [With and without a condensate separator](#with-and-without-a-condensate-separator) |

### Piping

| Field | Description | Notes |
|---|---|---|
| Material | Pipe material and series | From the pipe library |
| Insulating Thickness | Thickness of the insulation (mm) | Used only to calculate Dext tot |
| DN | Nominal diameter | Chosen from the dropdown, or selected by MECHA when the box next to it is ticked |
| Roughness | Roughness class of the pipe | From the pipe roughness library; the value in mm is shown next to the class |

### Calculations

| Field | Description | Notes |
|---|---|---|
| Check | What the pipe is checked or sized against | **Pressure losses**, **Velocity**, **Both**, **Flow rate** — see [Calculation modes](#calculation-modes) |
| Flow rate | Flow rate of the gas | In Nm³/h and in kg/h, in two linked fields: enter one and MECHA fills in the other. It is a result when **Check** is **Flow rate**. The reference conditions of the normal cubic metre are given in the Theory panel |

Under the groups there is a row of three buttons: the green **Theory** button, **Save Piping** and **Recent Calculations -->**.

---

## Outputs

| Result | Description | Unit |
|---|---|---|
| Kinematic Viscosity | Kinematic viscosity of the gas | m²/s |
| Dynamic Viscosity | Dynamic viscosity of the gas | Pa·s |
| Density | Density of the gas at the **Room Temperature** and at the pressure of the network | kg/m³ |
| Compressibility Factor | Compressibility factor, followed by the model used in brackets: *(Ideal)* for dry air at low pressure, *(ASHRAE)* for humid air | — |
| X Suction | Moisture content of the air at the intake (**Humid air**) | g/kg |
| T<sub>DP</sub> Suction | Dew point of the air at the intake (**Humid air**) | °C |
| Dint | Internal pipe diameter, from the DN | mm |
| Dext | External pipe diameter, from the DN | mm |
| Dext tot | External diameter including the insulation: Dext + 2 × insulating thickness | mm |
| Roughness (value) | Roughness of the class chosen | mm |
| Result box of the Piping group | **OK**, **INCREASE DIAMETER** or **DECREASE DIAMETER** | — |
| Reynolds | Reynolds number | — |
| Specific Humidity Pipework | Moisture content of the air in the network (**Humid air**): without the separator it is the moisture of the intake air (the same as **X Suction**); with the separator it is the moisture left after cooling to the **Room Temperature** | g/kg |
| T<sub>DP</sub> Pipework | Dew point of the compressed air in the network, at the network pressure (**Humid air**): without the separator it is the dew point of the air that enters the network; with the separator the field is greyed out and the dew point is the **Room Temperature** when condensate is drained (never higher) | °C |
| Condensate | Mass of water that condenses per hour when the air cools down to the **Room Temperature** (**Humid air**): it forms in the pipe without the separator, it is drained by the separator with it | kg/h |
| Velocity (Calculations group) | Mean velocity of the gas in the pipe | m/s |
| Pressure losses (Calculations group) | Pressure loss per metre of pipe | Pa/m |

With **Dry air** the moisture results are not calculated: they show **-** (the **Condensate** field shows 0.000).

---

## Calculation modes

### Check and the V / P boxes

The **Check** field of the **Calculations** group and the **V** and **P** boxes of the **Fluid Properties** group work together:

| Check | V box | P box | What MECHA does |
|---|---|---|---|
| **Pressure losses** | off | on | Considers the pressure loss only |
| **Velocity** | on | off | Considers the velocity only |
| **Both** | on | on | Considers both |
| **Flow rate** | as you set them | as you set them | Calculates the flow rate — see [Check = Flow rate](#check--flow-rate) |

Choosing a value in **Check** sets the boxes. You can also tick and untick the boxes: the **Check** field follows (both ticked = **Both**, only **P** = **Pressure losses**, only **V** = **Velocity**). At least one box always stays ticked: if you untick the last one, MECHA ticks the other.

### The result of the check

The result box of the **Piping** group compares **Velocity** and **Pressure losses** with the **Min.** and **Max.** limits that apply:

| Result | Meaning |
|---|---|
| **OK** (green) | The values that apply are inside the **Min.**–**Max.** range |
| **INCREASE DIAMETER** (highlighted) | At least one value is above its **Max.** limit: the pipe is too small |
| **DECREASE DIAMETER** (highlighted) | No value is above its **Max.** limit, but at least one is below its **Min.** limit: the pipe is too large |

A value above the **Max.** limit always wins over a value below the **Min.** limit. With the default **Min.** limits (0) the result **DECREASE DIAMETER** appears only if you enter a higher **Min.** limit.

### Auto-sizing (DN checkbox)

When the box next to **DN** is ticked:

- The DN dropdown is disabled (MECHA controls it).
- MECHA goes through the DNs of the selected material, starting from the smallest, and selects the first one whose velocity and pressure loss respect the **Max.** limits that apply (the **Min.** limits are not used for the choice).
- The result is a commercial DN that is no larger than strictly necessary.
- If no DN respects the limits, MECHA selects the largest DN of the material and the result box shows **INCREASE DIAMETER**.

When the box is unticked, the dropdown is enabled again for manual selection.

### Check = Flow rate

With **Flow rate** selected in **Check**, MECHA does not check a flow rate you entered: it **calculates** the largest flow rate that the selected DN can carry within the **Max.** limits.

- Choose which limits apply with the **V** and **P** boxes. If both are ticked, the lower of the two flow rates is the result.
- The **Flow rate** fields (Nm³/h and kg/h) show the result.
- The box next to **DN** is unticked and disabled: choose the DN from the dropdown.

### Dry air and Humid air

| | Dry air | Humid air |
|---|---|---|
| Intake fields (**Temp. Suction**, **RH Suction**, **Pressure Suction**) | Disabled | Active |
| **Condensate Separator** | Greyed out | Active (not ticked by default) |
| Moisture results (**X Suction**, **T<sub>DP</sub> Suction**, **Specific Humidity Pipework**, **T<sub>DP</sub> Pipework**, **Condensate**) | Show **-** (**Condensate**: 0.000) | Calculated |
| **Compressibility Factor** | *(Ideal)*; above 15 bar(a) the value is calculated and highlighted | *(ASHRAE)* |
| Maximum **Pressure** | No maximum | 50 bar(a) |

With **Humid air** the **Density** and the viscosities of the gas are calculated for the air in the network: with the **Condensate Separator** ticked they use the drier air that remains after the separator, so they differ slightly from the values without it (and so can velocity and pressure loss).

Velocity, pressure loss, the **DN** choice and the **Check** work in the same way for both gases. The conversion between Nm³/h and kg/h uses the normal density of the selected gas: when you change the gas, the kg/h value is recalculated from the Nm³/h value.

### Pressure: gauge or absolute

The box next to **Pressure** chooses the reference: **bar(g)** is the pressure above the atmosphere, **bar(a)** is the absolute pressure. MECHA adds the standard atmosphere (1.01325 bar) to a gauge pressure. **Pressure Suction** is always absolute.

The pressure must be at least 0.01 bar(a) (and at most 50 bar(a) for **Humid air**). If the value is out of range, the field turns red and its tooltip shows the valid range; if it is not a number, the tooltip asks for a numeric value. In both cases MECHA does not update the results until the value is valid. When the pressure is valid, the tooltip of the field shows the active model and the validation range.

---

## Recent Calculations

The **Recent Calculations** panel keeps the pipes you have calculated.

1. Click **Save Piping**: the pipe on screen is added to the table with the name *Piping N*. The panel opens by itself if it was closed. If the flow rate or the diameter is not greater than zero, MECHA shows an **Invalid data** message (*Enter a valid flow rate and diameter (> 0).*) and does not add the row.
2. Click **Recent Calculations -->** (the button changes to **Recent Calculations <--**) to open or close the panel.
3. The table shows one row per pipe, with the columns **Name**, **Gas**, **Material**, **Flow rate**, **DN**, **Check**, **Pressure Drop**, **Vel.**, **Pressure** and **Temperature**. **Check** is the type of check you chose (for example **Both**); **Pressure Drop** is the pressure loss per metre (Pa/m); **Pressure** is followed by **(g)** or **(a)**. The units are in the headers of the columns. Double-click the **Name** to rename a row. Some columns can be hidden with **Edit → Table columns...** (see [Menus](#menus)).
4. Select a row and use the buttons below the table:
   - **Open Piping** — loads that pipe back into the window (gas, material, DN, limits, roughness, intake data, boxes, including **Condensate Separator**) and recalculates. Pipes saved in a project made with an earlier version load with the **Condensate Separator** box not ticked;
   - **Remove Piping** — deletes the row;
   - **Down** / **Up** — moves the row in the list.
   If no row is selected, MECHA shows the message **No rows selected** (*Select a row in the table before opening it.* / *…before deleting it.* / *…before moving it.*).

---

## Menus

| Menu | Item | What it does |
|---|---|---|
| Menu | **Save to Project** | Stores the table of the Recent Calculations in the open project — see [Save to Project](#save-to-project) |
| Menu | **Export...** | Opens the Export report window — see [Exporting the report](#exporting-the-report) |
| Menu | **Exit** | Closes the window. If the Recent Calculations have unsaved changes, MECHA asks whether to save them first |
| Edit | **Table columns...** | Chooses which columns of the Recent Calculations table are shown (on screen and in the report). The item is disabled when the report options of your license do not include it; in the current beta version all options are available — see [Reports](Concepts-Reports#beta-and-report-levels) |
| Edit | **Settings** | Present in the menu but disabled in this window |
| Edit | **Restore Default Settings** | Puts the fields of the window back to your default values. If some fields differ from the defaults, MECHA asks for confirmation first |
| Edit | **Default settings for this app…** | Opens the Settings page with the default values of this window |
| Info | **Online Wiki** | Opens this page in your web browser. If the browser cannot be opened, MECHA shows an error message |

---

## Save to Project

Use **Menu → Save to Project** to store the table of the Recent Calculations, together with the units you have chosen, in the open project. If there is no row, MECHA shows **No calculation** (*Save at least one pipe in the recent calculations before exporting to the project.*). When the table is saved, MECHA shows **Save Complete** (*Piping calculations saved in the project.*).

If you close the window while the table has changes that are not in the project yet, MECHA asks **Unsaved changes** — *The recent calculations are not in the project yet. Save them?* (**Save**, **Discard**, **Cancel**). See [Projects](Concepts-Projects).

---

## Exporting the report

> ⚠️ Report export is a beta feature: every PDF carries a diagonal **MECHA BETA** watermark, whatever your license. See [Reports](Concepts-Reports) and [License & Beta](Getting-Started-License).

**Menu → Export...** creates a PDF calculation report. The options of the Export report window, the cover page, the header and the footer are described in [Reports](Concepts-Reports). In this window you can export:

- **Selected calculation** — the pipe selected in the Recent Calculations table or, if no row is selected, the pipe on screen. The report contains:
  - the **input data**: gas, temperature, pressure (with its reference, g or a), flow rate in Nm³/h, the intake data (for **Humid air**), material, nominal diameter, roughness class, insulating thickness, velocity and pressure-loss limits, and the **Check** type;
  - the **results**: velocity and pressure loss per unit length;
  - the outcome of the check (verified, or not verified with the advice to increase or reduce the diameter);
  - warnings, if any: out of limits, DN chosen automatically.
- **Whole module** — the Recent Calculations table, with the columns you have chosen and an extra **Outcome** column, followed by a summary of how many pipes are verified (for example *2 of 3 pipes verified*) and the same warnings. It is available only when the table contains rows.

If the window has no valid calculation, MECHA tells you that there is nothing to export. With **Results and theory** the theory chapter of this window is added to the PDF.

---

## Theory panel

The green **Theory** button, in the row of buttons at the bottom of the window, to the left of **Save Piping** (the order is **Theory**, **Save Piping**, **Recent Calculations -->**), opens and closes the Theory panel on the side of the window. The panel is closed when the window opens. See [Theory Panel](Theory-Panel).

---

## Practical tips

- **Pressure reference first.** Check whether the box next to **Pressure** says **bar(g)** or **bar(a)** before typing the value: 7 bar(g) and 7 bar(a) are not the same pressure.
- **Empty fields.** If you leave **Room Temperature**, **Pressure**, a **Min.** or **Max.** limit, or an intake field empty, MECHA uses your default value (**Edit → Default settings for this app…**). Without a default value for **Room Temperature** or **Pressure**, no result is shown.
- **Limits are yours.** The default limits (**Max.** 15 m/s and 300 Pa/m, **Min.** 0) are the factory values of the window; replace them with the limits of your specification before sizing.
- **Min. limits.** The **Min.** limits only affect the result of the check (**DECREASE DIAMETER**); the sizing looks only at the **Max.** limits.
- **Auto-sizing with Both.** The selected DN respects velocity and pressure loss together. If no DN does, the largest DN is selected and the result is **INCREASE DIAMETER**: relax one of the limits or split the flow in more pipes.
- **Flow rate in kg/h.** You can enter the flow rate in either unit; the other is updated when you press Enter or leave the field.
- **Insulating Thickness** affects only **Dext tot**; it has no effect on velocity and pressure loss.
- **Humid air.** The intake fields (**Temp. Suction**, **RH Suction**, **Pressure Suction**) are used only with **Humid air**; with **Dry air** they are disabled.
- **Condensate Separator.** Tick it only if a separator is really installed downstream of the compressor: the air in the network is then calculated drier, and so are density, viscosity, velocity and pressure loss. Left unticked, the air in the network keeps the moisture of the intake air.
- **Condensation warning.** With **Humid air** and without the separator, if the **Room Temperature** and **T<sub>DP</sub> Pipework** fields are highlighted, **T<sub>DP</sub> Pipework** is higher than the **Room Temperature** and condensate forms in the pipe: tick **Condensate Separator** if you have one (the notice goes away), otherwise plan separators and condensate drains, or a dryer.
- **Units.** Click the unit shown next to a field (or on the header of a column of the Recent Calculations table) to open a menu of the available units. For the pressure, right-click the **bar(g)** / **bar(a)** box, or choose **Change unit…** at the end of its list. The flow rate in Nm³/h has a fixed unit. Right-click on a field that has a default value (for example **Room Temperature** or the limits) to save its value as default (**Save as default for this app**) or to go back to the factory value (**Restore Factory Settings**).
- **Libraries.** The materials, the roughness classes and the gas properties come from the libraries of MECHA; see [First Launch and Libraries](Getting-Started-First-Launch).
- **Online help.** **Info → Online Wiki** opens this page in your browser.
- **Check the results.** MECHA is a calculation aid: always verify the results before professional use.

---

> 🔍 **For the underlying theory**
> Open this module in MECHA and click the green **Theory** button.
> The panel contains formulas, working assumptions, validity ranges, and bibliographic references for this window.

---

*[← Back to Home](Home)*
