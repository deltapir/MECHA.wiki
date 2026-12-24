# Hydronic Networks — Hydronics

> **Bundle:** 💧 Hydronics

> ℹ️ This page has been updated to match MECHA version `0.3.0.3-beta`.

Calculates the pressure drops of a whole hydronic network drawn as a tree: you size and verify each pipe section, add fittings and components with their own losses, and MECHA finds the critical path and the head required from the pump.

---

## Contents

- [Hydronic Networks — Hydronics](#hydronic-networks--hydronics)
  - [Contents](#contents)
  - [Purpose](#purpose)
  - [When to use it](#when-to-use-it)
  - [Workflow](#workflow)
    - [Building a network from the pump](#building-a-network-from-the-pump)
    - [Editing a section](#editing-a-section)
    - [Adding local losses to a section](#adding-local-losses-to-a-section)
    - [Saving and reopening a network](#saving-and-reopening-a-network)
  - [Inputs](#inputs)
    - [Section tab](#section-tab)
    - [Local losses tab](#local-losses-tab)
    - [Network group](#network-group)
  - [Outputs](#outputs)
    - [Network tree](#network-tree)
    - [Summary](#summary)
    - [Warnings](#warnings)
  - [Flow rate modes](#flow-rate-modes)
  - [Saved networks panel](#saved-networks-panel)
  - [Saving in the project](#saving-in-the-project)
  - [Exporting the report](#exporting-the-report)
  - [Messages you may see](#messages-you-may-see)
  - [Known limits](#known-limits)
  - [Practical tips](#practical-tips)

---

## Purpose

The **Hydronic Networks** window (window title: *Hydronic network pressure drops*) calculates the pressure drops of a branched hydronic network, starting from the pump and going down to the terminals.

- Each **section** of the network is a pipe run with its own fluid, material, DN, length and flow rate. The *Section* tab works exactly like [Fluid Piping](Bundles-Hydronics-Piping): the same fields, the same checks and the same automatic DN sizing.
- **Fittings** (from the ξ library of the pipes) and **components** with a known pressure drop (coils, heat exchangers, meters, valves…) can be added to each section in the *Local losses* tab.
- MECHA adds up the pressure drops along every path from the pump, finds the **critical path** (the path with the highest cumulative pressure drop) and gives the **pump head**, including a margin that you set.

---

## When to use it

- To calculate the pump head of a heating or chilled-water distribution with several branches
- To find which circuit is the most unfavourable, and how far each other terminal is from it (imbalance)
- To keep, in one place, the data of every section: DN, velocity, pressure gradient, fittings and components
- To save several alternative networks in the same project and to put one of them in a PDF report

For a single pipe run without a network, use [Fluid Piping](Bundles-Hydronics-Piping).

---

## Workflow

### Building a network from the pump

1. Open MECHA and click **Hydronic Networks** on the main page, in the **Hydronics** group.
2. In the **Network** group on the right, type the network **Name** (optional now: MECHA asks for it when you save), choose how the flow rates are entered (**Flow rates**) and, if you wish, set the **Pump margin**. See [Flow rate modes](#flow-rate-modes).
3. In the **Section** tab fill the **Fluid Properties**, **Piping** and **Calculations** groups, the **Piping length** and, if you want a name, the **Section name** (empty = automatic name T1, T2…). The fields are the ones described in [Fluid Piping](Bundles-Hydronics-Piping#inputs).
4. In the network tree, select the **Pump** row and click **Add section**. The new section starts from the pump.
5. To continue downstream, select the section you have just added, change the fields in the *Section* tab and click **Add section** again: the new section is added **downstream** of the selected one.
6. To start a **branch**, select the section whose upstream node is the branching point and click **Add branch**: the new section starts from the same node as the selected one.
7. Repeat for all the sections. Use **Duplicate branch**, **Move…**, **Up**, **Down** and **Delete** to change the structure (see [Network tree](#network-tree)).
8. Read the **Summary** below the tree and check the **Warnings** list.

### Editing a section

1. Select the section in the network tree: its data go back into the *Section* tab.
2. Change the fields you need.
3. Click **Update section**. Fittings and components of the section stay as they are.

A section that is added is always an end section, so its flow rate (or heat load and temperature difference) is required. When the flow rates are calculated from the terminals, the intermediate sections take the sum of the downstream branches and do not need it.

### Adding local losses to a section

1. Select the section in the tree and open the **Local losses** tab. The **Selected section** group shows its name, DN, flow rate and velocity.
2. For a fitting, open the **Fittings** sub-tab, pick an entry from the catalogue (use **Search a fitting…** to filter it), set the **Quantity** and click **Add to section**.
3. For a component with a manufacturer's pressure drop, open the **Components** sub-tab, enter **Name**, **Category**, **Δp**, **Quantity** (and a **Note**) and click **Add to section**.
4. To change or delete an item, select it in the list and use **Update** or **Remove**.

### Saving and reopening a network

1. Click **Save network**. If the network has no name, MECHA asks for one.
2. The network appears in the **Saved networks** panel and is stored in the project (see [Saving in the project](#saving-in-the-project)).
3. To reopen it, select it in the panel and click **Open network**.

<!-- ![Hydronic Networks window with a network and its summary](images/Bundles-Hydronics-Networks-1.png) -->

---

## Inputs

### Section tab

The **Fluid Properties**, **Piping** and **Calculations** groups are copied from the [Fluid Piping](Bundles-Hydronics-Piping) window and work in the same way (fluid, temperature, glycol percentage, velocity and pressure-gradient limits, material, DN and automatic sizing, flow rate or heat load, check mode). Please refer to that page for the description of each field.

The **Pressure losses** group is simplified, because fittings and components are entered in the *Local losses* tab:

| Field | Description | Notes |
|---|---|---|
| Piping length | Length of the section | Required |
| Additional Pressure Losses | Extra losses of the section | Empty = 0 |
| Total Pressure Losses | Read-only: distributed loss plus additional losses | Does **not** include fittings and components |
| Section name | Name shown in the tree and in the report | Empty = automatic name (T1, T2…) |

Buttons:

| Button | What it does |
|---|---|
| Add section | Adds a new section with the form data, downstream of the selected section (or right after the pump if the network is empty) |
| Add branch | Adds a new section with the form data as a branch from the same upstream node as the selected section |
| Update section | Applies the form data to the selected section |
| Delete | Deletes the selected section and the whole downstream branch |

The window has no KV calculation, no **Concentrated Pressure Drop** dialog and no *Recent calculations* panel: the equivalent of the dialog is the *Local losses* tab.

<!-- ![Section tab filled in for one section](images/Bundles-Hydronics-Networks-2.png) -->

### Local losses tab

| Group | Field | Description | Notes |
|---|---|---|---|
| Selected section | Name, DN, Flow rate, Velocity | Read-only data of the section selected in the tree | |

**Fittings sub-tab**

| Field | Description | Notes |
|---|---|---|
| Search a fitting… | Filters the catalogue by name | |
| Catalogue | Fittings by category: Valves, Elbows, Transitions, Junctions, Terminal units, Miscellaneous | Comes from the pipe ξ library (see [First Launch and Libraries](Getting-Started-First-Launch)). **Generic fitting (manual ξ)** is always available |
| Quantity | Number of identical fittings | Typical value 1–10 |
| Manual ξ | Enter ξ by hand instead of the library value | The **Source of ξ** is required |
| ξ, Reference velocity, Δp | Read-only preview of the fitting | Updates while you type |

If the DN of the section is not in the library entry, the window shows *Section DN not in the library: no ξ* and the fitting is not calculated. A fitting placed at a junction refers to the velocity of the section it is assigned to.

The list of the fittings of the section has the columns **Type**, **Parameters**, **Quantity**, **ξ**, **Δp**. Buttons: **Add to section**, **Update**, **Remove**.

**Components sub-tab**

| Field | Description | Notes |
|---|---|---|
| Name | Name of the component | e.g. AHU coil, Plate heat exchanger, Heat meter |
| Category | Coil, Heat exchanger, Generator, Terminal, Meter, Filter / dirt separator, Valve, Other | |
| Δp | Pressure drop at the design flow rate | Manufacturer data; typical 5–50 kPa |
| Quantity | Number of identical components | Must be greater than 0 |
| Note | Free note | Data source, model, manufacturer |
| Library, Use, Save to library, Delete from library | Your own list of components | Saved on your computer, not in the project |

The list of the components has the columns **Name**, **Category**, **Δp**, **Quantity**, **Note**. Buttons: **Add to section**, **Update**, **Remove**.

The ξ values come from the pipe ξ library, which can be edited with the library wizard of MECHA (see [First Launch and Libraries](Getting-Started-First-Launch)). The components you save with **Save to library** are stored in a separate user library, shared by all projects.

<!-- ![Local losses tab with fittings and components](images/Bundles-Hydronics-Networks-3.png) -->

### Network group

| Field | Description | Notes |
|---|---|---|
| Name | Name of the network | Used in the Saved networks panel and in the report |
| Flow rates | `From terminals to pump` or `From pump to terminals` | See [Flow rate modes](#flow-rate-modes) |
| Pump margin | Allowance on the head required from the pump | % — typical 0–20 %; empty = 0; a negative or non-numeric value shows *Invalid pump margin.* |
| Pump flow rate | Rating or design flow rate of the pump | Optional. It does **not** change the section flow rates; if it differs from the calculated sum a warning appears. Empty = calculated sum |

---

## Outputs

### Network tree

The tree shows the whole network. The first row is the **Pump**. Sections that follow one another are on the same level; a branch is indented under the section it starts from. The tree is read-only: to change a section, select it and edit the *Section* tab. Double-clicking a row brings the *Section* tab to the front.

| Column | Description |
|---|---|
| Section | Section name |
| Downstream node | Node at the end of the section |
| Material, DN, Fluid | Pipe and fluid of the section |
| T | Fluid temperature |
| L | Length |
| Q | Flow rate (calculated sections show the tooltip *Calculated flow rate: sum of the downstream branches.*) |
| v | Velocity |
| R | Pressure gradient (distributed loss per metre) |
| Δp friction | Distributed pressure drop of the section |
| Σξ | Sum of the ξ of the fittings of the section |
| Δp fittings | Pressure drop of the fittings |
| Δp comp. | Pressure drop of the components |
| Δp extra | Additional pressure losses of the section |
| Δp section | Total pressure drop of the section |
| Cumulative Δp | Pressure drop from the pump to the end of the section |
| Imbalance | Only on end sections: difference between the critical path Δp and the Δp of that path |

Rows of the critical path are shown in **bold**. The name of a section with warnings is orange, and its tooltip lists them. Click the header of a column with a unit to change the unit.

Actions on the tree (buttons of the window, or right-click menu on the tree, which also has **Add section** and **Add branch**):

| Action | What it does |
|---|---|
| Duplicate branch | Copies the selected section with all downstream sections |
| Move… | Connects the selected section (with its branch) to another node |
| Up / Down | Moves the section up or down among the branches of the same node |
| Delete | Deletes the selected section and the downstream branch; if the branch has more sections, MECHA asks for confirmation |

### Summary

| Result | Description | Unit |
|---|---|---|
| Critical path | Sequence of the sections of the most unfavourable circuit | — |
| Critical path Δp | Pressure drop of the critical path | Pa |
| Pump Head | Head required from the pump, with the pump margin | bar (selectable) |
| Pump flow rate | The one entered in the Network group, otherwise the calculated sum of the sections | m³/h |
| Warnings | Number of warnings in the list | — |

The unit shown next to each result can be changed by clicking the unit label. Critical path, Critical path Δp and Pump Head appear only when the whole network can be calculated; otherwise they stay empty.

### Warnings

The **Warnings** list in the **Network** group lists everything that prevents or limits the calculation (missing data, values outside the limits, library entries not found…). Errors are in red. Double-click a warning to select the section it refers to.

<!-- ![Network tree, Summary and Warnings](images/Bundles-Hydronics-Networks-4.png) -->

---

## Flow rate modes

| Mode | What you enter | What MECHA does |
|---|---|---|
| From terminals to pump | The flow rate only on the end sections | The flow rate of every other section is the sum of the downstream branches |
| From pump to terminals | The flow rate on every section | MECHA checks the balance at every node and warns if a section flow rate is not the sum of the downstream branches |

---

## Saved networks panel

Click **Saved networks** to show or hide the panel with the networks saved in the project.

| Column | Description |
|---|---|
| Name | Name of the network |
| Sections | Number of sections |
| Head | Pump head (empty if the network cannot be fully calculated) |

Buttons:

| Button | What it does |
|---|---|
| New network | Clears the window to draw a new network |
| Open network | Loads the selected network into the window |
| Delete network | Removes the selected network from the list (MECHA asks for confirmation) |

If the current network has unsaved changes, MECHA asks whether to save, discard or cancel before opening or starting another one.

<!-- ![Saved networks panel](images/Bundles-Hydronics-Networks-5.png) -->

---

## Saving in the project

Networks are stored in the MECHA project file together with the units chosen in the window. Use **Save network** or the menu **Menu → Save to project**: if the network on screen has changes, it is first added to the list of saved networks. When you close the window with unsaved changes MECHA asks *The network is not saved in the project yet. Save it?*

See [Projects](Concepts-Projects) for how the project file works.

---

## Exporting the report

Use **Menu → Export...** to create the PDF report. The report contains, for each network: the network data (flow rate mode, pump margin, pump flow rate if entered), the table of the sections, the table of the fittings, the table of the components, the summary (critical path, Δp, pump head, pump flow rate) and the warnings. Choose a single network or the whole module in the **Export report** window.

See [Reports](Concepts-Reports) for all the options of the Export report window.

<!-- ![Export report window for a hydronic network](images/Bundles-Hydronics-Networks-6.png) -->

> ℹ️ The **Theory** button of the window opens the theory of the module, including the *Theory and calculation procedure* chapter of the report when you choose **Results and theory**.

---

## Messages you may see

| Message | When |
|---|---|
| Invalid segment data — *Check these data in the Section tab: …* | You click Add section, Add branch or Update section with a missing or invalid value (the list names it: temperature, glycol percentage, DN, length, additional losses, flow rate, power, temperature difference) |
| Missing data — *Enter the component name, Δp (≥ 0) and quantity (> 0).* | Adding or updating a component with incomplete data |
| *The pipe ξ library is empty: use the generic fitting with manual ξ.* | The ξ library has no entries |
| Entries no longer in the library | You open a network with fittings whose library entry has been removed: the calculation uses the last known ξ |
| Unsaved changes — *The current network has unsaved changes. Save it before continuing?* | Opening or starting another network |
| No network selected | Open network with no network selected in the panel |
| No network — *Draw and save at least one network before saving to the project.* | Save to project with nothing to save |
| Component library not saved: … | The user library of components could not be written |
| Network not readable: … | A saved network cannot be read |
| Failed to save project: … | The project could not be updated |
| *Calculation failed: see the log.* | Unexpected error in the calculation |

Typical warnings in the list (the text is completed with section names and values): the network has no sections; section not connected to the pump; fluid or temperature missing; fluid not in the fluid library or outside its limits; flow rate missing; flow rate of a section not equal to the sum of the downstream branches; pump flow rate different from the calculated sum; DN or material not in the piping library; length missing; velocity or pressure gradient above the limit or below the minimum; fitting entry no longer in the ξ library; fitting with no ξ for the DN; manual ξ missing or without source; component Δp missing; negative quantity.

---

## Known limits

- The network is a **tree**: every node has one section coming in, so loops are not possible (*Node …: more than one incoming section, the network must be a tree.*).
- Supply and return are not modelled separately: you draw one tree with the sections you want to add up.
- There is no KV calculation and no valve authority in this window.
- Fittings have no parameters other than the quantity; the ξ is read from the library by the DN of the section.
- The tree is read-only; changes are made in the *Section* and *Local losses* tabs.
- No graphic schematic of the network is shown.

---

## Practical tips

- Set the **Flow rates** mode before drawing: with *From terminals to pump* you only need the flow rate on the end sections.
- Select the **Pump** row to add more than one section starting from the pump, or use **Add branch** on the first section.
- Use **Duplicate branch** for identical risers or terminal groups, then edit the copy.
- Leave **Section name** empty for automatic names, or name the sections after the plant (e.g. *Riser 1*) to find them in the report.
- Set the velocity and pressure-gradient limits in the *Section* tab: sections outside the limits appear in the Warnings list.
- The **Imbalance** column shows which terminals are far from the critical path and may need balancing.
- Double-click a warning to go straight to the section that causes it.
- If the **Pump Head** is empty, read the Warnings list: the network cannot be fully calculated until every section has the data it needs.
- Save the network before closing the window: the project keeps only the saved networks.
- **Check the results.** MECHA is a calculation aid: always verify the results before professional use.

---

> 🔍 **For the underlying theory**
> Open this module in MECHA and click the green **Theory** button.
> The panel contains formulas, working assumptions, validity ranges, and bibliographic references for the currently active tab.

---

*[← Back to Home](Home)*
