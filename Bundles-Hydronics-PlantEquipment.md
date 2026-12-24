# Plant Equipment — Hydronics

> **Bundle:** 💧 Hydronics

> ℹ️ This page has been updated to match MECHA version `0.5.0`.

Sizes the central plant components of hydronic systems in one tabbed window: expansion vessels (four methods), the safety valve of a heat generator and the distribution manifold. Each calculation can be saved in the project as a piece of equipment.

---

## Contents

- [Purpose](#purpose)
- [When to use it](#when-to-use-it)
- [Workflow](#workflow)
  - [Sizing an expansion vessel](#sizing-an-expansion-vessel)
  - [Sizing a safety valve](#sizing-a-safety-valve)
  - [Sizing a manifold](#sizing-a-manifold)
  - [Keeping a list of equipment](#keeping-a-list-of-equipment)
- [The window](#the-window)
- [Units](#units)
- [Expansion Vessel](#expansion-vessel)
  - [Solar](#solar)
  - [DHW](#dhw)
  - [Heating](#heating)
  - [Raccolta R](#raccolta-r)
- [Safety Valve](#safety-valve)
- [Manifold](#manifold)
- [Saved Equipment](#saved-equipment)
- [Menus](#menus)
- [Exporting the report](#exporting-the-report)
- [Theory panel](#theory-panel)
- [Practical tips](#practical-tips)

---

## Purpose

**Plant Equipment** covers:

- expansion vessel sizing for solar thermal systems, domestic hot water (DHW) systems, heating systems and according to **Raccolta R** (the Italian technical rules for hot-water heating systems);
- safety valve sizing for a heat generator;
- distribution manifold sizing from a table of the tees that leave it.

---

## When to use it

- To select an expansion vessel for a solar thermal circuit, a DHW system or a heating circuit, or to follow the Raccolta R method.
- To size or check the safety valve of a heat generator.
- To find the diameter of a distribution manifold from the branches connected to it.
- To keep a list of the central plant equipment of a job, with its codes and system names, and attach it to a report.

---

## Workflow

Open MECHA and click **Plant Equipment** in the **Hydronics** group. The window opens on the **Manifold** tab: click the tab you need.

### Sizing an expansion vessel

1. Open the **Expansion Vessel** tab and choose the sub-tab for your system: **Solar**, **DHW**, **Heating** or **Raccolta R**.
2. Fill in the input fields: the results update while you type.
3. Read **V<sub>n</sub>**, the nominal volume of the vessel: choose a commercial vessel that is at least that large.

### Sizing a safety valve

1. Open the **Safety Valve** tab.
2. Enter the generator power in **Pow.**, then **F** and **K**. **P<sub>MAX</sub>** is optional.
3. Read the discharge flow rate **Q** and the minimum passage area **A**.

### Sizing a manifold

1. Open the **Manifold** tab. The table is empty.
2. Click **Add Tee** for each tee size.
3. In each row choose **Piping Class**, **Diameter** and **Number of Flanges**.
4. Read **Equivalent Internal Area** and **Manifold Diameter**.

### Keeping a list of equipment

1. Fill in **Equipment Name**, **Equipment Code** and **System Name** at the top of the window.
2. Complete the calculation in the active tab and click **Save Equipment**.
3. Use **Menu → Save to Project** to write the project file.

See [Saved Equipment](#saved-equipment) for the details.

---

## The window

| Area | Content |
|---|---|
| Top fields | **Equipment Name**, **Equipment Code**, **System Name**. They are common to all the tabs and are needed only to save the equipment |
| Tabs | **Expansion Vessel** (with the sub-tabs **Solar**, **DHW**, **Heating**, **Raccolta R**), **Safety Valve**, **Manifold** |
| Bottom buttons | **Theory** (theory panel), **Saved Equipment** (shows or hides the table of saved equipment), **Save Equipment** |

In the tabs, some results are placed above the inputs: the tables below say which fields you fill in and which ones MECHA calculates.

---

## Units

The unit written next to a field can be changed: click it and choose from the menu. The change applies to all the fields of the same kind in this window. Some quantities that look alike are set separately: the pump head (H<sub>p</sub>, H<sub>pump</sub>) does not follow the other pressures, and the area of the safety valve does not follow the area of the manifold. The menu also lets you make the unit your default or restore the default one. In the tables, click the title of a column that has a unit.

The units in the tables of this page are the default ones.

---

## Expansion Vessel

### Solar

Sizes the diaphragm expansion vessel of a solar thermal circuit.

![Plant Equipment, Solar sub-tab with the Saved Equipment table](images/Bundles-Hydronics-PlantEquipment-1.png)

*Solar sub-tab with three saved vessels: the case on screen (Vc 400 L, e 0.04, Vp 20 L, k 1.1) gives Vu 39.60 L and Vn 81.75 L, and the Saved Equipment table lists EV-SOL-01, EV-SOL-02 and EV-SOL-03.*

**Inputs**

| Field | Description | Notes |
|---|---|---|
| V<sub>c</sub> | Total volume of fluid in the solar circuit | L |
| e | Expansion coefficient of the heat transfer fluid | Dimensionless; the Theory panel has the table by glycol content and temperature |
| V<sub>p</sub> | Volume of fluid in the solar panels | L |
| k | Safety coefficient | Pre-filled with 1.1 |
| P<sub>sv</sub> | Safety valve set pressure | barg |
| P<sub>hy</sub> | Hydrostatic pressure where the vessel is installed | barg |
| P<sub>d</sub> | Vaporization pressure of the fluid at the maximum operating temperature | barg; see the table in the Theory panel |
| H<sub>p</sub> | Pump head, as a pressure | bar; enter 0 if it does not apply (vessel not on the pump discharge side) |

**Outputs**

| Result | Description | Unit |
|---|---|---|
| V<sub>u</sub> | Useful volume of the vessel | L |
| V<sub>n</sub> | Nominal volume of the vessel | L |
| P<sub>0</sub> | Precharge pressure | barg |
| P<sub>er</sub> | Reduced safety valve pressure used in the sizing | barg |

**When results stay empty**

| Condition | Empty results |
|---|---|
| V<sub>c</sub>, e, V<sub>p</sub> or k missing | All |
| P<sub>hy</sub>, P<sub>d</sub> or H<sub>p</sub> missing | P<sub>0</sub>, P<sub>er</sub>, V<sub>n</sub> |
| P<sub>sv</sub> missing | P<sub>er</sub>, V<sub>n</sub> |
| P<sub>er</sub> not higher than P<sub>0</sub> | V<sub>n</sub> |

Negative values are not accepted.

---

### DHW

Sizes the expansion vessel of a domestic hot water system from its water content.

![Plant Equipment, DHW sub-tab](images/Bundles-Hydronics-PlantEquipment-2.png)

*DHW sub-tab: 500 L heated from 10 to 60 °C, with a fill pressure of 4 barg and a safety valve set at 6 barg, give Vn 39.2 L.*

**Inputs**

| Field | Description | Notes |
|---|---|---|
| V<sub>sp</sub> | Water content of the system (storage tank and piping) | L |
| T<sub>1</sub> | Initial (cold) water temperature | °C |
| T<sub>2</sub> | Maximum operating temperature | °C; must be higher than T<sub>1</sub> |
| P<sub>ar</sub> | System fill pressure | barg |
| P<sub>sv</sub> | Safety valve set pressure | barg |

**Outputs**

| Result | Description | Unit |
|---|---|---|
| V<sub>n</sub> | Nominal volume of the vessel | L |
| e<sub>1</sub> | Expansion coefficient at T<sub>1</sub>, for information only | — |
| e<sub>2</sub> | Expansion coefficient at T<sub>2</sub>, the one used for V<sub>n</sub> | — |
| P<sub>er</sub> | Reduced safety valve pressure used in the sizing | barg |

**When results stay empty**

| Condition | Empty results |
|---|---|
| Any input missing or not a number | All |
| V<sub>sp</sub> equal to zero | V<sub>n</sub> |
| T<sub>2</sub> not higher than T<sub>1</sub> | V<sub>n</sub> |
| P<sub>er</sub> not higher than P<sub>ar</sub> | V<sub>n</sub> |

Negative values (and temperatures below 0 °C) are not accepted.

---

### Heating

Sizes the diaphragm expansion vessel of a closed heating circuit, including a water reserve and the pump head.

![Plant Equipment, Heating sub-tab](images/Bundles-Hydronics-PlantEquipment-3.png)

*Heating sub-tab: 1000 L of water at 80 °C, with Phy 1.5 barg, Psv 3 barg and Hpump 0.4 bar, give Vn 385.7 L together with the intermediate values.*

**Inputs**

| Field | Description | Notes |
|---|---|---|
| T<sub>m</sub> | Maximum operating temperature | °C |
| V<sub>a</sub> | Total water volume of the system | L |
| P<sub>hy</sub> | Hydrostatic pressure where the vessel is installed | barg |
| P<sub>sv</sub> | Safety valve set pressure | barg |
| H<sub>pump</sub> | Pump head, as a pressure | bar; pre-filled with 0, which means vessel on the pump suction side |

**Outputs**

| Result | Description | Unit |
|---|---|---|
| V<sub>n</sub> | Nominal volume of the vessel | L |
| e | Expansion coefficient of the water (dimensionless) | — |
| n | Expansion coefficient of the water (percentage) | % |
| V<sub>v</sub> | Water reserve in the vessel | L |
| P<sub>0</sub> | Precharge pressure, **without** the pump head | barg |
| P<sub>r</sub> | Filling pressure of the system, **without** the pump head | barg |
| P<sub>er</sub> | Reduced safety valve pressure used in the sizing | barg |

> ℹ️ If the vessel is on the pump discharge side, P<sub>0</sub> and P<sub>r</sub> do not include H<sub>pump</sub>, while V<sub>n</sub> takes it into account. See the Theory panel for the precharge to set on the vessel.

**When results stay empty**

| Condition | Empty results |
|---|---|
| T<sub>m</sub>, V<sub>a</sub>, P<sub>hy</sub>, P<sub>sv</sub> or H<sub>pump</sub> missing | All |
| P<sub>sv</sub> too low: the reduced pressure does not exceed precharge pressure plus pump head | V<sub>n</sub> |

Negative values (and temperatures below 0 °C) are not accepted.

---

### Raccolta R

Sizes the expansion vessel with the Raccolta R method. It gives two nominal volumes at the same time, for a vessel **without diaphragm** and for a vessel **with diaphragm**.

> ⚠️ In this sub-tab the pressures are **absolute** (bara), unlike in the other sub-tabs.

![Plant Equipment, Raccolta R sub-tab](images/Bundles-Hydronics-PlantEquipment-4.png)

*Raccolta R sub-tab: 1000 L at 80 °C, with P1 2.5 bara and P2 3.5 bara, give Vn 245.5 L without diaphragm and 98.2 L with diaphragm.*

**Inputs**

| Field | Description | Notes |
|---|---|---|
| P<sub>atm</sub> | Atmospheric pressure | bara; pre-filled with 1 bara |
| P<sub>1</sub> | Initial pressure of the cold system | bara; Raccolta R asks for at least 1.5 bar |
| P<sub>2</sub> | Final pressure, from the safety valve set pressure | bara; see the Theory panel for the correction for height differences |
| V<sub>a</sub> | Total water volume of the system | L |
| t<sub>m</sub> | Maximum operating temperature | °C |

**Outputs**

| Result | Description | Unit |
|---|---|---|
| V<sub>n</sub> (without diaphragm) | Nominal volume of a vessel without diaphragm | L |
| V<sub>n</sub> (with diaphragm) | Nominal volume of a vessel with diaphragm | L |
| V<sub>e</sub> | Expansion volume of the water | L |
| n | Expansion coefficient of the water | % |

**When results stay empty**

| Condition | Empty results |
|---|---|
| Any input missing | All |
| P<sub>1</sub> not between zero and P<sub>2</sub> (P<sub>1</sub> must be greater than zero and lower than P<sub>2</sub>) | Both V<sub>n</sub> |
| P<sub>atm</sub> equal to zero | V<sub>n</sub> without diaphragm |

Negative values (and temperatures below 0 °C) are not accepted. MECHA does not show a warning if P<sub>1</sub> is lower than 1.5 bar: check this limit yourself.

---

## Safety Valve

Sizes the safety valve of a heat generator according to Raccolta R.

![Plant Equipment, Safety Valve tab](images/Bundles-Hydronics-PlantEquipment-5.png)

*Safety Valve tab: a 100 kW generator with F = 0.89 and K = 0.9 gives Q 172.41 kg/h and a minimum area A of 0.947 cm².*

**Inputs**

| Field | Description | Notes |
|---|---|---|
| Pow. | Heat output of the generator | kW |
| P<sub>MAX</sub> | Pressure noted for the valve | barg; only an annotation saved with the equipment, not used in the calculation |
| F | Pressure factor | Dimensionless; take it from the table in the Theory panel, according to the discharge pressure (set pressure plus the allowed overpressure) |
| K | Efflux coefficient of the valve | Dimensionless; from the manufacturer's data |

**Outputs**

| Result | Description | Unit |
|---|---|---|
| A | Minimum passage area of the valve | cm² |
| Q | Flow rate the valve must discharge | kg/h |

**When results stay empty**

| Condition | Empty results |
|---|---|
| Pow. missing or equal to zero | A, Q |
| F or K missing or equal to zero | A |

Pow., F and K must be greater than zero: zero and negative values are marked as out of range.

---

## Manifold

Finds the diameter of a distribution manifold from the tees with an outlet flow from it.

![Plant Equipment, Manifold tab](images/Bundles-Hydronics-PlantEquipment-6.png)

*Manifold tab with three tee rows in Steel UNI EN 10255, Light series (DN10 × 1, DN25 × 2, DN40 × 1): Equivalent Internal Area 4230.92 mm², Manifold Diameter 73.4 mm.*

**Inputs** (one row per tee size)

| Column | Description | Notes |
|---|---|---|
| Piping Class | Material and series of the branch pipe | From the pipe library |
| Diameter | Nominal diameter (DN) | The list follows the Piping Class |
| Inner Diameter | Internal diameter of the chosen pipe | Filled in from the library, mm |
| Number of Flanges | Number of outlets of this size on the manifold | At least 1 |

**Add Tee** adds a row; **Delete Tee** removes the last row of the table.

> ℹ️ A new row starts with the first pipe in the library and one flange, and it is included in the results at once: set it to one of your tees.

**Outputs**

| Result | Description | Unit |
|---|---|---|
| Equivalent Internal Area | Sum of the internal areas of all the outlets, already increased by 50 % | mm² |
| Manifold Diameter | Internal diameter of a circular section with that area | mm |

**When results stay empty:** both results are empty if the table has no rows or if the inner diameter of any row is missing.

---

## Saved Equipment

### Saving

**Save Equipment** saves the calculation of the **active tab**. To save it you need:

- **Equipment Name**, **Equipment Code** and **System Name** filled in (otherwise MECHA shows **Missing equipment data** and lists the missing fields);
- all the results of the tab (otherwise MECHA shows **Incomplete data**); in the **Manifold** tab also at least one tee.

MECHA saves name, code, system name, inputs and results; for the manifold, the Piping Class, Diameter and Number of Flanges of each row, plus the two results. If the same tab already has an equipment with the same name, MECHA asks whether to replace it.

**Save Equipment** keeps the equipment in the open project, not yet in the file: use **Menu → Save to Project** to write it. If the project has no file yet, MECHA asks where to save it. See [Projects](Concepts-Projects).

### The table

Click **Saved Equipment** to show or hide the table. It lists only the equipment of the active tab and changes when you change tab. The columns are **Equipment Name**, **Equipment Code**, **System Name**, the inputs and results of the tab (in the units of the window) and **Edited**.

| Action | How |
|---|---|
| Open an equipment | Select its row and click **Open Item**, or double-click the row. The fields of the tab and the three top fields are filled in again |
| Delete an equipment | Select its row and click **Delete Item**, then confirm |
| Copy the table | Right-click → **Copy table** for the whole table, or **Ctrl+C** for the selected row (the whole table if no row is selected), then paste into Excel or Word |

### Closing the window

If equipment has not yet been written to the project file, MECHA asks **"The equipment is not saved in the project file yet. Save it?"**: you can save, discard or cancel. When you close MECHA itself, or start or open another project, MECHA asks about the whole project instead.

---

## Menus

| Menu | Command | What it does |
|---|---|---|
| Menu | **Save to Project** | Writes the saved equipment in the project file. If no equipment has been saved yet, MECHA asks you to save at least one first |
| Menu | **Export...** | Opens the Export report window — see [Exporting the report](#exporting-the-report) |
| Menu | **Exit** | Closes the window |
| Edit | **Settings** | Present in the menu but disabled in this window |
| Info | **Online Wiki** | Opens this page in your web browser. If the browser cannot be opened, MECHA shows an error message |

---

## Exporting the report

> ⚠️ Report export is a beta feature: every PDF carries a diagonal **MECHA BETA** watermark, whatever your license.

**Menu → Export...** creates a PDF calculation report. The options of the Export report window, the cover page, the header and the footer are described in [Reports](Concepts-Reports). In this window you can export:

- **Selected calculation** — the row selected in the Saved Equipment table or, if no row is selected, the calculation on screen in the active tab. The report contains the equipment code and system name, the inputs, the results and, for the manifold, the table of the tees;
- **Whole module** — all the equipment saved in the project, with one table for each type.

With **Results and theory** the PDF also contains the theory of the active tab. If you leave the report title empty, the report is titled *Plant room components*.

---

## Theory panel

Click the green **Theory** button to open the panel. Each of the six tabs (**Solar**, **DHW**, **Heating**, **Raccolta R**, **Safety Valve**, **Manifold**) has its own page, and the panel follows the active tab. See [Theory Panel](Theory-Panel).

---

## Practical tips

- **Check the pressure type.** **Raccolta R** uses absolute pressures (bara); **Solar**, **DHW**, **Heating** and **Safety Valve** use gauge pressures (barg).
- **Check every manifold row.** Each row you add counts in the results, even before you choose its class and diameter.
- **Give each equipment its own name.** Saving again with the same name in the same tab replaces the previous one.
- **Check the results.** MECHA is a calculation aid: always verify the results before professional use.

---

> 🔍 **For the underlying theory**
> Open this module in MECHA and click the green **Theory** button.
> The panel contains formulas, working assumptions, validity ranges, and bibliographic references for the currently active tab.

---

*[← Back to Home](Home)*
