# Steam Tables — Steam and Condensate

> **Bundle:** ♨️ Steam and Condensate

> ℹ️ This page has been updated to match MECHA version `0.5.0`.

Gives the properties of saturated water and dry saturated steam. You type one quantity, the gauge pressure or the temperature; MECHA calculates the other one on the saturation curve and shows, for the liquid and for the steam, the specific enthalpy, specific volume, density and dynamic viscosity, together with the latent heat of vaporization.

---

## Contents

- [Purpose](#purpose)
- [When to use it](#when-to-use-it)
- [Workflow](#workflow)
  - [From the pressure (pressure → temperature and properties)](#from-the-pressure-pressure--temperature-and-properties)
  - [From the temperature (temperature → pressure and properties)](#from-the-temperature-temperature--pressure-and-properties)
  - [Keeping several cases and opening them again](#keeping-several-cases-and-opening-them-again)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Units](#units)
- [Property History](#property-history)
- [Menus](#menus)
- [Save to Project](#save-to-project)
- [Exporting the report](#exporting-the-report)
- [Theory panel](#theory-panel)
- [Practical tips](#practical-tips)

---

## Purpose

The **Steam Tables** module is the table of saturated steam in electronic form. At saturation pressure and temperature are not independent: knowing one of them fixes the other. You choose which one to type (**Pressure** or **Temperature**); the other field is filled in by MECHA. For the same state the window shows:

- the **saturated liquid** (column **Liquid**) and the **dry saturated steam** (column **Steam**): specific enthalpy, specific volume, density and dynamic viscosity of each;
- the **Latent heat**, the difference between the enthalpy of the steam and that of the liquid.

The properties are those of the IAPWS-IF97 industrial formulation. The module does not calculate superheated steam, and it does not mix the two phases: it gives the two limit states, the liquid just before boiling and the steam just after it.

---

## When to use it

- To find the saturation temperature of the steam at a given pressure, or the pressure at a given temperature
- To read the latent heat of vaporization, for example to know how much heat a kilogram of steam gives up when it condenses
- To get the density or the specific volume of the steam to use in other calculations (see [Steam Piping](Bundles-Steam-Piping) and [Condensate and Flash Steam Piping](Bundles-Steam-Condensate))
- To compare the properties of several pressures or temperatures side by side
- To keep a list of the states you have looked up and save it in the project

---

## Workflow

### From the pressure (pressure → temperature and properties)

1. Open MECHA and click **Steam Tables** in the **Steam and Condensate** group of the splash screen.
2. Check that the **Pressure** option is selected (it is selected when the window opens).
3. Type the gauge pressure in the **Pressure** field. The unit next to it is the gauge bar (`barg`); see [Units](#units) to change it.
4. The **Temperature** field (disabled) shows the saturation temperature, and the **Output** group shows the properties. The results update as you type.
5. Read the **Latent heat** and, in the two columns, the properties of the **Liquid** and of the **Steam**.
6. Click **Save Property** to add the state to the Property History.

![Steam Tables window in Pressure mode with 5 bar(g) and the Property History with three saved states](images/Bundles-Steam-SteamTables-1.png)

*Saturated steam at 5 bar(g): saturation temperature 158.919 °C, latent heat 2085.36 kJ/kg, steam density 3.18 kg/m³ and steam enthalpy 2756.23 kJ/kg. The Property History also lists the 150 °C and 10 bar(g) cases.*

### From the temperature (temperature → pressure and properties)

1. Select the **Temperature** option. The **Pressure** field is now the one that is disabled.
2. Type the temperature in the **Temperature** field (°C when the window opens).
3. The **Pressure** field shows the saturation pressure (gauge) and the results update.

![Steam Tables window in Temperature mode with 150 °C and the Property History with three saved states](images/Bundles-Steam-SteamTables-2.png)

*Saturated steam at 150 °C: saturation pressure 3.748 bar(g), latent heat 2113.67 kJ/kg, liquid density 917.01 kg/m³ and steam density 2.55 kg/m³. The Property History also lists the 5 bar(g) and 10 bar(g) cases.*

### Keeping several cases and opening them again

1. For every state you want to keep, type the value and click **Save Property**. The **Steam Property Timeline** panel opens by itself the first time.
2. Click **Property History -->** (the button changes to **Property History <--**) to open or close the panel at any time.
3. Select a row and click **Open Properties**: the window goes back to that mode and that value, and shows the results again.
4. Use **Up**, **Down** and **Delete Property** to order the list or to remove a row. See [Property History](#property-history).

---

## Inputs

| Field | Description | Notes |
|---|---|---|
| Pressure (option and field) | Saturation pressure, **gauge** | `barg` when the window opens. Allowed from about −1.007 to 164.278 bar(g), that is from 0.0061 to 165.29 bar(a). It starts empty |
| Temperature (option and field) | Saturation temperature | °C when the window opens. Allowed from 0.01 to 350 °C. It starts empty |
| Theory | Opens and closes the Theory panel | The green button in the row of buttons at the bottom of the window, to the left of **Save Property**. See [Theory panel](#theory-panel) |

Only one of the two fields is active: the one next to the selected option. The other is disabled and is filled in by MECHA. When you switch option, the field that was the result becomes the input and the results are recalculated from it.

A value outside the allowed range turns the field red and no result is shown; the disabled field is emptied. With an empty field the results stay empty as well.

The pressure is always **gauge**: this window has no gauge/absolute box. To use an absolute pressure, subtract 1.01325 bar, the standard atmosphere that MECHA uses in this window whatever your altitude.

---

## Outputs

All the fields are read-only. Every numeric field shows its unit next to it; the default units are in the table.

| Result | Description | Unit |
|---|---|---|
| Temperature / Pressure (the field that is not active) | Saturation temperature (in Pressure mode) or gauge saturation pressure (in Temperature mode) | °C / bar(g) |
| Latent heat | Latent heat of vaporization: enthalpy of the steam minus enthalpy of the liquid | kJ/kg |
| hf | Specific enthalpy of the saturated liquid (column **Liquid**) | kJ/kg |
| vf | Specific volume of the saturated liquid | m³/kg |
| ρf | Density of the saturated liquid | kg/m³ |
| μf | Dynamic viscosity of the saturated liquid | µPa·s |
| hs | Specific enthalpy of the dry saturated steam (column **Steam**) | kJ/kg |
| vs | Specific volume of the dry saturated steam | m³/kg |
| ρs | Density of the dry saturated steam | kg/m³ |
| μs | Dynamic viscosity of the dry saturated steam | µPa·s |

In the symbols, **f** stands for the liquid and **s** for the steam (the **Liquid** and **Steam** columns of the **Output** group).

---

## Units

Click the unit shown next to a field, or on the unit in a column header of the Property History, to open a menu of the available units. The change applies to all the fields of the same quantity, in this window only, and is saved in the project together with the Property History. The values already written are converted.

| Quantity | Units available |
|---|---|
| Pressure (always gauge) | bar, kPa, MPa, psi (shown as `psig`) |
| Temperature | °C, K, °F |
| Specific enthalpy (and Latent heat) | kJ/kg, J/kg, kcal/kg, BTU/lb |
| Specific volume | m³/kg, ft³/lb |
| Density | kg/m³, lb/ft³ |
| Dynamic viscosity | Pa·s, mPa·s, µPa·s, cP |

The menu also contains **Use as the default for "<quantity>"**, which saves the chosen unit in your Settings as the default for that quantity, and **Restore default**, which goes back to the standard one.

This window has no Settings page of its own and no **Restore Default Settings**: the **Settings** item of the **Edit** menu is present but disabled.

---

## Property History

The **Property History** keeps the states you have looked up. It is the panel **Steam Property Timeline**, on the side of the window.

1. Click **Save Property**: the state is added to the table. The panel opens by itself if it was closed. If the field is empty or the value is not valid, MECHA shows a **No properties** message ("Enter a valid value before saving the properties.") and does not add the row.
2. Click **Property History -->** to open the panel (the button then reads **Property History <--**) and the same button to close it.
3. The table has one row per state, with these columns: **Mode** (Pressure or Temperature: which quantity you typed), **Pressure [barg]**, **Temperature [°C]**, **ρf**, **ρs**, **hf**, **hs** and **Latent heat**. The unit of each column is in square brackets in the header and follows the unit you have chosen (for example **Pressure [psig]**). The **Mode** column is always shown; the others can be hidden with **Edit → Table columns...** (see [Menus](#menus)).
4. Select a row and use the buttons:
   - **Open Properties** — loads that state back into the window;
   - **Delete Property** — removes the row;
   - **Up** / **Down** — moves the row in the list.
   If no row is selected, MECHA says **No rows selected** and asks you to select one first.

The table does not store the results: each row remembers only the **Mode** and the value you typed, and the other values are calculated again every time the row is shown. This is why a change of unit is applied to the rows already saved.

---

## Menus

| Menu | Item | What it does |
|---|---|---|
| Menu | **Save to Project** | Stores the Property History in the open project — see [Save to Project](#save-to-project) |
| Menu | **Export...** | Opens the Export report window — see [Exporting the report](#exporting-the-report) |
| Menu | **Exit** | Closes the window. If the Property History has unsaved changes, MECHA asks whether to save them first (**Unsaved changes**: "The history is not in the project yet. Save it?") |
| Edit | **Table columns...** | Chooses which columns of the Property History are shown (on screen and in the report). The item is disabled when the report options of your license do not include it; in the current beta version all options are available — see [Reports](Concepts-Reports#beta-and-report-levels) |
| Edit | **Settings** | Present in the menu but disabled in this window |
| Info | **Online Wiki** | Opens this page in your web browser. If the browser cannot be opened, MECHA shows an error message |

---

## Save to Project

Use **Menu → Save to Project** to store the Property History, together with the units you have chosen, in the open project. If the table is empty, MECHA shows **Empty history** ("Save at least one property in the history before exporting it.") and stores nothing. When the project has been saved, MECHA confirms with **Save Complete**: "Property history saved in the project." When the table has changes that are not in the project yet, MECHA asks if you want to save them before closing the window. See [Projects](Concepts-Projects).

---

## Exporting the report

> ⚠️ Report export is a beta feature: every PDF carries a diagonal **MECHA BETA** watermark, whatever your license.

**Menu → Export...** creates a PDF calculation report. The options of the Export report window, the cover page, the header and the footer are described in [Reports](Concepts-Reports). In this window you can export:

- **Selected calculation** — the state on screen, or the row selected in the Property History. The report contains:
  - the **input data**: which quantity the calculation started from (pressure or temperature) and its value;
  - the **results**: the other quantity (temperature or pressure), and the nine properties of the table of [Outputs](#outputs), each with its unit;
  - a warning if the properties of a state cannot be calculated.
- **Whole module** — the Property History, with the columns you have chosen, one row per state. It is available only when the table contains rows.

If the window has no valid state, MECHA tells you that there is nothing to export. With **Results and theory** the theory chapter of this window is added to the PDF (see [Theory panel](#theory-panel)). The report does not contain checks or verification outcomes: the module only gives the properties.

---

## Theory panel

The green **Theory** button, in the row of buttons at the bottom of the window, to the left of **Save Property** (the order is **Theory**, **Save Property**, **Property History -->**), opens and closes the Theory panel on the side of the window. The panel is closed when the window opens. See [Theory Panel](Theory-Panel).

---

## Practical tips

- **The pressure is gauge.** 5 bar(g) is 6.013 bar(a). If your data are absolute, subtract 1.01325 bar before typing; with the temperature there is nothing to convert.
- **Type only the active field.** The disabled field shows the result and cannot be edited: to start from the other quantity, select its option first.
- **Mind the Mode of the Property History.** A row saved in Pressure mode reopens with the pressure you typed, and the temperature is calculated again; a row saved in Temperature mode does the opposite.
- **Use it as a quick look-up.** For the steam density and the latent heat at the pressure of your plant, type the pressure and read the **Steam** column and the **Latent heat**: the same values feed [Steam Piping](Bundles-Steam-Piping) and [Condensate and Flash Steam Piping](Bundles-Steam-Condensate).
- **Several states side by side.** Save one row per state and open the Property History: it is the quickest way to compare, for example, 3, 5 and 10 bar(g). Exporting the **Whole module** report gives the same table in a PDF.
- **Units.** Change the unit of a quantity once and the rows already saved follow; the choice is stored in the project together with the history.
- **Saturation only.** For superheated steam, or for a mixture of liquid and steam, this window gives only the two limits. The share of flash steam of a condensate drain is calculated in [Condensate and Flash Steam Piping](Bundles-Steam-Condensate).
- **Check the results.** MECHA is a calculation aid: always verify the results before professional use.

---

> 🔍 **For the underlying theory**
> Open this module in MECHA and click the green **Theory** button.
> The panel contains formulas, working assumptions, validity ranges, and bibliographic references for this window.

---

*[← Back to Home](Home)*
