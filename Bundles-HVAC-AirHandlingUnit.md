# Air Handling Unit — HVAC

> **Bundle:** 🌡️ HVAC

> ℹ️ This page has been updated to match MECHA version `0.5.0`.

> ⚠️ **New module, evolving.** The Air Handling Unit window is new and may change in the next versions.

Sizes an air handling unit (AHU) built as a diagram of blocks: you assemble sources, filters, coils, humidifiers, fans and two-stream sections (heat recovery unit, desiccant wheel), and MECHA calculates the air state at every node and the size of every component, for a Summer and a Winter scenario. The result can be handed to the manufacturer as a technical data sheet.

---

## Contents

- [Air Handling Unit — HVAC](#air-handling-unit--hvac)
  - [Contents](#contents)
  - [Purpose](#purpose)
  - [When to use it](#when-to-use-it)
  - [Workflow](#workflow)
    - [Build a new unit from a template](#build-a-new-unit-from-a-template)
    - [Add, move and connect sections](#add-move-and-connect-sections)
    - [Two-stream sections](#two-stream-sections)
    - [Set the two scenarios](#set-the-two-scenarios)
    - [Read the results](#read-the-results)
    - [Write the requirements for the manufacturer](#write-the-requirements-for-the-manufacturer)
    - [Export the documents](#export-the-documents)
  - [Inputs](#inputs)
    - [Toolbar](#toolbar)
    - [Catalogue](#catalogue)
    - [Properties of the selected section](#properties-of-the-selected-section)
    - [General unit data](#general-unit-data)
    - [Section panels](#section-panels)
  - [Outputs](#outputs)
  - [Calculation modes](#calculation-modes)
  - [Windows and dialogs](#windows-and-dialogs)
    - [Context menus](#context-menus)
    - [Requirements for the manufacturer](#requirements-for-the-manufacturer)
    - [Tags under the symbols](#tags-under-the-symbols)
    - [AHU data sheet texts (Settings)](#ahu-data-sheet-texts-settings)
  - [Saving in the project and exporting](#saving-in-the-project-and-exporting)
    - [Export](#export)
  - [Practical tips](#practical-tips)

---

## Purpose

The **Air Handling Unit** window designs an AHU as a chain of blocks. The air flows from left to right: from the sources (outdoor air, room return) through the treatment sections to the supply and the exhaust.

For every connection between two blocks MECHA calculates the full air state (flow rate, dry-bulb temperature, humidity ratio, relative humidity, enthalpy, dew point, wet-bulb temperature, density). For every section it calculates the sizing data: power, fluid flow rates, steam, condensate, electric power, air-side pressure drop and fan pressure.

The unit has **one layout** and **two scenarios**, *Summer* and *Winter*. Each section has its own parameters and its own on/off state in each scenario (for example the cooling coil is on in Summer and off in Winter). The final sizing of every component is the **Maximum** of the two scenarios.

All the air of the unit is at one pressure, derived from the site **Altitude**.

---

## When to use it

- For a first sizing of an AHU: coil powers, water and steam flow rates, condensate, fan flow and pressure
- To check Summer and Winter conditions on the same layout
- To see the transformations on the psychrometric chart
- To prepare the technical data sheet to send to the manufacturer for an offer
- To compare different layouts (all outdoor air, with recirculation, with or without humidification)

---

## Workflow

### Build a new unit from a template

1. Open MECHA and click **AHU** on the splash screen.
2. Click **New from template** and choose the starting diagram: **All outdoor air**, **With recirculation**, **With heat recovery** or **Empty**. If a diagram already exists, MECHA asks for confirmation (the replacement can be undone).
3. Click **Automatic layout** to realign the blocks in calculation order.

<!-- ![Air Handling Unit window](images/Bundles-HVAC-AirHandlingUnit-1.png) -->

### Add, move and connect sections

1. Open a group of the **Catalogue** and drag a section onto the diagram. You can also double-click it to add it at the end of the chain.
2. To insert a section in the chain, drop it **on a connection**: upstream and downstream blocks reconnect by themselves. Only sections with one inlet and one outlet can be inserted this way: the [two-stream sections](#two-stream-sections) cannot.
3. To change the order, drag a block **onto a connection** between other blocks.
4. To connect two blocks by hand, drag from the outlet port of one to the inlet port of the other. MECHA refuses connections that would create a loop: recirculation is not modelled as a closed loop, the **Room return** is a source with known conditions.
5. Select a block to edit it in the **Properties** dock. Press **Delete** to remove the selected block or connection.
6. Use the mouse wheel to zoom and drag the background to pan.

<!-- ![Catalogue and diagram](images/Bundles-HVAC-AirHandlingUnit-2.png) -->

If an operation is not possible, the status bar shows *"Operation not possible: …"* with the reason.

### Two-stream sections

The **Heat recovery unit** and the **Desiccant wheel** *(in development)* are the only sections with **two inlets and two outlets**: two separate air streams cross the block without mixing. The numbers **1** and **2** next to the ports of the block show which inlet goes to which outlet (inlet 1 → outlet 1, inlet 2 → outlet 2).

- **Connect them by hand**, port by port: drag from an outlet port to an inlet port. They cannot be dropped on a connection, because they do not have a single inlet and a single outlet.
- The section is calculated only when **both** inlets are connected.
- The air leaving side 1 cannot come back into side 2 of the same section (for example pre-cooling → cooling coil → reheating of the same stream): MECHA rejects the connection as a loop, because the diagram is calculated per section, not per side.
- **Active in this scenario** switches off both sides together: both streams pass through unchanged.
- In the **Fan** section, **Sections served by the fan** lists a two-stream section with **one row per side** (for example *Heat recovery — outdoor air*, *Heat recovery — exhaust*, *Wheel — process*, *Wheel — regeneration*): tick each side on the fan that serves it.
- In the data sheet and in the calculation report the air of a two-stream section is shown as **Inlet 1**, **Inlet 2**, **Outlet 1** and **Outlet 2**; the other sections only have **Inlet** and **Outlet**.

Panels, results and tips of each section:

- [Heat Recovery Unit](Bundles-HVAC-AirHandlingUnit-HeatRecovery) *(in development)*
- [Desiccant Wheel](Bundles-HVAC-AirHandlingUnit-DesiccantWheel) *(in development)*

<!-- ![Two-stream section in the diagram](images/Bundles-HVAC-AirHandlingUnit-11.png) -->

### Set the two scenarios

1. Enter the **Altitude** of the site.
2. Choose the **Scenario** (*Summer* or *Winter*) in the toolbar. The diagram and the tables show the scenario you select.
3. Select each source and enter its flow rate and its air conditions for the scenario. Do the same for the treatment sections.
4. For a section that is not used in the scenario, clear **Active in this scenario**: the section becomes a pass-through and the air leaves as it enters.
5. Repeat with the other scenario.

### Read the results

1. Look at the colour and at the message under the section name: *Not calculated*, *Calculation OK*, *Warning*, *Error*.
2. Open the **Node table** to see the state of the air at every node. Click a row to highlight the node on the diagram, or click a node on the diagram to select its row.
3. Open **Sizing** to see, for every section, the value in Summer, in Winter, the **Maximum** and the scenario that determines it.
4. Open **Psychrometric chart** to see the transformations of the current scenario.

<!-- ![Node table](images/Bundles-HVAC-AirHandlingUnit-3.png) -->

### Write the requirements for the manufacturer

1. Select a section and open the **Requirements for the manufacturer** tab of the Properties dock.
2. Edit the pre-filled text: delete lines, change them, add new ones. One line is one requirement.
3. For the whole machine, click **Unit** and use the same tab.

### Export the documents

1. Save with **Menu → Save to project** if you want to keep the unit in the project.
2. Open **Menu → Export...** and choose the document (see [Export](#export)).
3. Complete the [Export report window](Concepts-Reports) and click **Export**.

---

## Inputs

### Toolbar

| Field | Description | Notes |
|---|---|---|
| **Scenario** | Calculation scenario shown in the diagram and in the tables | *Summer* or *Winter* |
| **Altitude** | Site altitude; it sets the pressure of the whole AHU | From −500 to 10 000 m |
| **Volumetric flow dependent on density** | Checked: the volumetric flow of each section refers to the local air state (it changes with density). Unchecked: it is constant in every section | The volumetric flow of the sources is always entered at the source state |
| **New from template** | Creates the diagram from a typical template | **All outdoor air**, **With recirculation**, **With heat recovery**, **Empty** |
| **Automatic layout** | Realigns the blocks in calculation order | |
| **Unit** | Shows the [General unit data](#general-unit-data) | |
| **Theory** | Opens the Theory panel | Green button |

### Catalogue

Drag a section from the catalogue onto the diagram or onto a connection.

| Group | Sections |
|---|---|
| **Sources and sinks** | **Outdoor air intake**, **Room return**, **Custom inlet**, **Supply**, **Exhaust** |
| **Flow** | **Mixing**, **Splitter**, **Empty section / plenum / silencer**, **Filter** |
| **Thermal treatments** | **Heating** (hot water, steam or electric), **Cooling and dehumidification** (chilled / glycol water or direct expansion), **Dehumidification only** |
| **Humidification** | **Adiabatic humidification**, **Steam humidification** |
| **Ventilation** | **Fan**, **Heat recovery unit** *(in development)*, **Desiccant wheel** *(in development)* |
| **Custom** | **Custom** |

### Properties of the selected section

These fields are shown once for the selected section.

| Field | Description | Notes |
|---|---|---|
| **Name** | Name of the section (it appears in the diagram and in the report) | |
| **Active in this scenario** | If unchecked the section is bypassed: the air leaves as it enters | Valid for the scenario selected in the toolbar |
| Message line | Result of the section: *Not calculated*, *Calculation OK*, *Warning* or *Error*, with the explanation | Read only |
| **Calculation** tab | The parameters and results of the section | See [Section panels](#section-panels) |
| **Requirements for the manufacturer** tab | Free text for the manufacturer | **Restore default text**, **Insert item…** |
| **Tags** tab | The lines of text written under the symbol of the section, in the diagram and in the report | Disabled while no section is selected; see [Tags under the symbols](#tags-under-the-symbols) |

### General unit data

Click **Unit**, or select no block. The values are printed on the technical data sheet.

| Field | Description | Notes |
|---|---|---|
| **AHU tag** | Tag of the unit | For example `AHU-01` |
| **Service / served zone** | What the unit serves | For example *Ground floor offices* |
| **Quantity** | Number of identical units | |
| **Installation** | Position of the unit | **Indoor**, **Outdoor**, **Rooftop** |
| **Document revision** | Revision of the document | For example `Rev. 0` |
| **Notes** | Final notes of the technical data sheet | Free text, printed at the end of the document |
| Unit requirements | General requirements of the machine | In the **Requirements for the manufacturer** tab |

### Section panels

Fields have a unit on the right: you can change it as in the other windows. Every input has a tooltip with the quantity and its typical range. Result fields are read only. Where a pressure drop is requested, it is used to calculate the fan pressure; it does not change the air state.

**Heat recovery unit** and **Desiccant wheel** *(in development)*: see [Heat Recovery Unit](Bundles-HVAC-AirHandlingUnit-HeatRecovery) and [Desiccant Wheel](Bundles-HVAC-AirHandlingUnit-DesiccantWheel).

**Sources: Outdoor air intake, Room return, Custom inlet**

| Field | Description | Notes |
|---|---|---|
| **Entered flow rate** | Which flow rate you type | **Volumetric** (at the source state) or **Mass (dry air)**; the other is calculated |
| **Volumetric flow rate** | Air flow at the source state | |
| **Dry air mass flow rate** | Mass flow of dry air | |
| **Counts as outdoor air** | The flow rate is included in the outdoor air % | Custom inlet only |
| **Known quantities** | The two psychrometric quantities you enter | **T + RH**, **T + X**, **T + h**, **T + Tdp**, **T + Twb**, **X + RH**, **X + h**, **RH + h**; MECHA calculates the others |
| **Dry bulb temperature**, **Relative humidity**, **Humidity ratio**, **Enthalpy**, **Dew point temperature**, **Wet bulb temperature** | Air state of the source | Only the two selected quantities are editable |

**Supply**

| Field | Description | Notes |
|---|---|---|
| **Target temperature** | Desired supply temperature | Optional |
| **Target relative humidity** | Desired supply relative humidity | Optional |
| **Temperature tolerance** | Allowed deviation before the warning | Default 0.5 K |
| **Relative humidity tolerance** | Allowed deviation before the warning | Default 5 points |
| Results | **Volumetric flow rate**, **Dry air mass flow rate**, **Temperature deviation**, **Relative humidity deviation** | Read only |

**Exhaust**

| Field | Description | Notes |
|---|---|---|
| Results | **Volumetric flow rate**, **Dry air mass flow rate** | Read only; the section has no inputs |

**Mixing**

| Field | Description | Notes |
|---|---|---|
| Results | **Volumetric flow rate**, **Dry air mass flow rate**, **Outdoor air** (%), **Liquid water (fog)** | Read only; flow rates and states come from the inlets. A warning is shown if the mixture falls in the fog zone |

**Splitter**

| Field | Description | Notes |
|---|---|---|
| **Outlets** table | One row per outlet: **Name**, **Type**, **Value**, **Calculated flow rate** | Type: m³/h, kg/h, % or *remainder* (at most one) |
| **Add outlet** / **Delete outlet** | Add or remove an outlet | The air state is the same on every outlet |

**Empty section / plenum / silencer**

| Field | Description | Notes |
|---|---|---|
| **Air side pressure drop** | Pressure drop of the section | Used for the fan pressure |

**Filter**

| Field | Description | Notes |
|---|---|---|
| **Filtration class** | Class according to ISO 16890 / EN 1822 | **ISO Coarse**, **ISO ePM10**, **ISO ePM2.5**, **ISO ePM1**, **E10**, **E11**, **E12**, **H13**, **H14**; you can also type a different class |
| **Initial pressure drop** | Clean filter | |
| **Final pressure drop** | Filter to be replaced | |
| **Design pressure drop** | Value used for the fan pressure | If empty it is left to the supplier |

**Heating**

| Field | Description | Notes |
|---|---|---|
| **Type** | Coil supply | **Hot water**, **Steam**, **Electric** |
| **Set value** | What you impose | **Outlet temperature** or **Power** |
| **Outlet air temperature** | Air temperature after the coil | If you set the temperature |
| **Power** | Heat output supplied to the air | If you set the power |
| **Air side pressure drop** | Pressure drop of the section | Used for the fan pressure |
| **Fluid**, **Glycol concentration**, **Fluid inlet temperature**, **Fluid outlet temperature** | Water side of the coil | Hot water type |
| **Fluid mass flow rate**, **Fluid volumetric flow rate**, **Fluid mean density**, **Fluid specific heat** | Water side results | Read only |
| **Steam pressure (absolute)** | Pressure of the supply steam | Steam type |
| **Steam flow rate = condensate**, **Saturation temperature** | Steam side results | Read only |
| **Electric power** | Electric power of the coil | Electric type, read only |

**Cooling and dehumidification**

| Field | Description | Notes |
|---|---|---|
| **Type** | Coil supply | **Chilled / glycol water** or **Direct expansion** |
| **Outlet** | How the outlet state is defined | **Set (T and RH)**: known outlet T and RH. **Ideal (T only)**: saturated outlet if below the dew point |
| **Outlet air temperature** | Air temperature after the coil | |
| **Outlet relative humidity** | Relative humidity after the coil | Set mode |
| **Air side pressure drop** | Pressure drop of the section | Used for the fan pressure |
| **Total cooling capacity**, **Sensible power**, **Latent power**, **Sensible heat ratio (SHR)**, **Condensate flow rate**, **Inlet air dew point** | Results | Read only |
| **Fluid**, **Glycol concentration**, **Fluid inlet temperature**, **Fluid outlet temperature** | Water side of the coil | Chilled / glycol water type |
| **Fluid mass flow rate**, **Fluid volumetric flow rate**, **Fluid mean density**, **Fluid specific heat** | Water side results | Read only |

**Dehumidification only**

| Field | Description | Notes |
|---|---|---|
| **Outlet temperature** | Temperature stated by the manufacturer | |
| **Humidity value set** | Which humidity value you impose | **Outlet humidity ratio** or **Outlet dew point**; the other is calculated |
| **Outlet humidity ratio** / **Outlet dew point temperature** | Manufacturer's data | |
| **Air side pressure drop** | Pressure drop of the section | Used for the fan pressure |
| Results | **Water removed**, **Power exchanged with the air**, **Sensible power**, **Latent power**, **Outlet relative humidity** | Read only |

**Adiabatic humidification**

| Field | Description | Notes |
|---|---|---|
| **Set value** | What you impose | **Outlet temperature**, **Outlet relative humidity** or **Saturation efficiency** |
| **Outlet air temperature** | Between the wet bulb and the inlet temperature | |
| **Outlet relative humidity** | | |
| **Saturation efficiency** | | |
| **Air side pressure drop** | Pressure drop of the section | Used for the fan pressure |
| Results | **Evaporated water**, **Enthalpy of the evaporated water** | Read only. If the inlet air is already in fog (for example right after a mixing section in the fog zone) the section shows an error: the air is saturated and cannot take more water. Switch the section off in that scenario, or heat the air upstream |

**Steam humidification**

| Field | Description | Notes |
|---|---|---|
| **Set value** | What you impose | **Outlet relative humidity** or **Outlet humidity ratio** |
| **Outlet relative humidity** / **Outlet humidity ratio** | | |
| **Steam pressure (absolute)** | Pressure of the steam | If empty: steam at 100 °C (1.013 bar) |
| **Treat as isothermal** | If checked the air temperature does not change; otherwise the small rise due to the steam is calculated | |
| **Air side pressure drop** | Pressure drop of the section | Used for the fan pressure |
| Results | **Humidification steam flow rate**, **Equivalent steam power**, **Temperature rise** | Read only |

**Fan**

| Field | Description | Notes |
|---|---|---|
| **External static pressure** | Pressure required by the ducts and terminals outside the unit | |
| **Air temperature rise** | Supplier's data (heating due to the motor) | Empty or 0 = neglected |
| **Sections served by the fan** | Tick the sections served by this fan: their pressure drop is added to the total pressure | **Propose the sections of the branch** ticks the sections crossed by the air flowing through the fan. A [two-stream section](#two-stream-sections) has one row per side |
| Results | **Air flow (at the inlet)**, **Dry air mass flow rate**, **Internal pressure drops**, **Total pressure**, **Heat given to the air** | Read only. The efficiency and the electric power of the fan are not calculated: they are supplier's data |

**Custom**

| Field | Description | Notes |
|---|---|---|
| **Known quantities** | The two quantities you enter for the outlet air state | Same combinations as the sources |
| Outlet air state | **Dry bulb temperature**, **Relative humidity**, **Humidity ratio**, **Enthalpy**, **Dew point temperature**, **Wet bulb temperature** | |
| **Air side pressure drop** | Pressure drop of the section | Used for the fan pressure |
| Results | **Power (+ supplied to the air)**, **Sensible power**, **Latent power**, **Water (+ added, − removed)**, **Process** | Read only |

---

## Outputs

| Result | Description | Unit |
|---|---|---|
| **Node table**: **No.**, **Node**, **From → To** | Number and name of each node, and the sections it connects. The number is the same on the diagram | — |
| **Flow rate** | Volumetric air flow at the node | m³/h (unit changeable) |
| **Tdb** | Dry-bulb temperature | °C |
| **X** | Humidity ratio | g/kg dry air |
| **UR** | Relative humidity | % |
| **J** | Specific enthalpy | kJ/kg dry air |
| **Tdp** | Dew point temperature | °C |
| **Twb** | Wet-bulb temperature | °C |
| **ρ** | Air density | kg/m³ |
| **Notes** | Free text of the node | — |
| **Sizing**: **Section**, **Quantity**, **Unit** | One row per quantity of each active section: air flow, powers, fluid and steam flow rates, condensate, electric power, fan pressures, air-side pressure drop; for the heat recovery unit and the desiccant wheel also the recovered power, the water removed and the pressure drop of each side | as shown in the **Unit** column |
| **Summer**, **Winter**, **Maximum**, **Scenario** | Value in each scenario, the larger value (in absolute terms), and the scenario that determines it | — |
| **Psychrometric chart** | Nodes (numbered as on the diagram) and transformations of the current scenario | — |
| Results on the diagram | Colour of the border of each block according to the result; sections switched off are shown semi-transparent | — |

You can edit the air state in the node table **only** on the rows of the sources (outdoor air, room return, custom inlet): write two quantities and MECHA updates the source block. The other rows are read only. **Name** and **Notes** of the nodes are saved in the project.

<!-- ![Sizing table](images/Bundles-HVAC-AirHandlingUnit-4.png) -->
<!-- ![Psychrometric chart](images/Bundles-HVAC-AirHandlingUnit-5.png) -->

---

## Calculation modes

Most sections let you choose which value you impose:

| Section | Choice | Options |
|---|---|---|
| Sources | **Entered flow rate** | **Volumetric**, **Mass (dry air)** |
| Sources, Custom | **Known quantities** | Two quantities from T, RH, X, h, Tdp, Twb |
| Heating | **Type** / **Set value** | **Hot water**, **Steam**, **Electric** / **Outlet temperature**, **Power** |
| Cooling and dehumidification | **Type** / **Outlet** | **Chilled / glycol water**, **Direct expansion** / **Set (T and RH)**, **Ideal (T only)** |
| Dehumidification only | **Humidity value set** | **Outlet humidity ratio**, **Outlet dew point** |
| Adiabatic humidification | **Set value** | **Outlet temperature**, **Outlet relative humidity**, **Saturation efficiency** |
| Steam humidification | **Set value** | **Outlet relative humidity**, **Outlet humidity ratio** |
| Splitter | **Type** of each outlet | m³/h, kg/h, %, *remainder* |
| Desiccant wheel *(in development)* | **Humidity value set** / **Heat transferred to the process** | **Outlet humidity ratio**, **Outlet dew point** / **None (constant enthalpy)**, **Enthalpy increase**, **Set outlet temperature** |

---

## Windows and dialogs

### Context menus

Right-click a block:

| Item | Effect |
|---|---|
| **Rename…** | Changes the name of the section |
| **Active in this scenario** | Switches the section on or off in the current scenario (sections in the chain and [two-stream sections](#two-stream-sections)) |
| **Duplicate** | Copies the block with its parameters |
| **Add outlet** | Adds an outlet (**Splitter** only) |
| **Disconnect (upstream and downstream reconnect)** | Detaches the block from the diagram without deleting it |
| **Delete** | Deletes the block; if it was in the chain, upstream and downstream reconnect |

Right-click a connection: **Delete connection**.

### Requirements for the manufacturer

Every section has its own text, pre-filled with the default text of its type. The text belongs to the project: if you change the default texts later, the sections already placed do not change.

- One line = one requirement. Lines starting with `#` are subheadings.
- **Restore default text** replaces the text with the default one (MECHA asks for confirmation).
- **Insert item…** appends a line of the default text, to restore a deleted line.
- A new section uses the text in the language of the interface.

<!-- ![Requirements for the manufacturer](images/Bundles-HVAC-AirHandlingUnit-7.png) -->

### Tags under the symbols

The **Tags** tab of the selected section sets the lines of text written under its symbol in the diagram. The same lines appear in the diagram printed in the technical data sheet and in the calculation report. The tab is disabled while no section is selected.

- One line = one tag line. Empty lines are not drawn.
- Text between braces is a **placeholder**: MECHA replaces it with the result of the section for the scenario selected in the toolbar. `{potenza}` gives the number and the unit of the units system in use (for example `12.5 kW`); `{potenza:n}` gives the number only, for example `{t_in:n} - {t_out}`.
- A placeholder that is unknown, or has no value (for example a result of a section that is off or not calculated, or a quantity the section does not have), is shown as **—**. The data you enter yourself (section name, filter class, coil fluid temperatures, steam pressure) and the inlet air, when it is known, stay visible even if the section is off or not calculated. The rest of the line is free text.
- Every section starts with the default tags of its type (for example the filter shows its class, a hot water coil shows the fluid temperatures and the power). As soon as you edit the text, the section keeps its own tags, saved in the project. **Restore default tags** goes back to the defaults of that type: it does not ask for confirmation, but **Edit → Undo** takes it back.
- **Typing `{` opens the list of placeholders** with a description. Go on typing to narrow the list: the filter works on the first letters of the placeholder name, and the list closes when nothing matches. Press **Enter**, **Tab** or click to insert the whole placeholder, for example `{t_in}`.
- Hovering the text field shows the same list as a tooltip.

The placeholder names are the same in every interface language; the descriptions are translated.

| Placeholder | Description | Unit |
|---|---|---|
| `{nome}` | Section name | Text |
| `{classe}` | Filter class | Text |
| `{portata}` | Air flow rate | Units system |
| `{t_aria_in}` | Inlet air temperature | Units system |
| `{t_aria_out}` | Outlet air temperature | Units system |
| `{ur_in}` | Inlet relative humidity | % |
| `{ur_out}` | Outlet relative humidity | % |
| `{x_in}` | Inlet absolute humidity | Units system |
| `{x_out}` | Outlet absolute humidity | Units system |
| `{potenza}` | Power exchanged (heat recovery: recovered) | Units system |
| `{dp}` | Air-side pressure drop | Units system |
| `{t_in}` | Coil fluid inlet temperature | Units system |
| `{t_out}` | Coil fluid outlet temperature | Units system |
| `{portata_fluido}` | Coil fluid volume flow rate | Units system |
| `{portata_fluido_massica}` | Coil fluid mass flow rate | kg/h |
| `{pressione_vapore}` | Steam pressure | Units system (absolute pressure) |
| `{portata_acqua}` | Water or steam added (humidification) | kg/h |
| `{condensa}` | Condensate flow rate | kg/h |
| `{pressione}` | Fan total pressure | Units system |
| `{potenza_el}` | Electrical power | Units system |
| `{efficienza}` | Heat recovery efficiency | % |
| `{acqua_rimossa}` | Water removed by the rotor | kg/h |

### AHU data sheet texts (Settings)

The default texts can be customised in the MECHA Settings: open the Settings from the main window and choose **AHU data sheet texts**.

1. Choose the item in the list: **Unit (general requirements)**, one of the section types, or **Final notes**.
2. Choose the **Text language** (Italian or English).
3. Edit the text: one line per requirement, `#` for a subheading. The items you have changed appear in **bold**.
4. **Restore factory text** puts back the factory text of the selected item in the selected language; **Restore all** does it for every item and every language (and asks for confirmation).
5. Click **Save**. MECHA asks what to do if you close the page with unsaved texts.

Only the texts that differ from the factory ones are stored, so improved factory texts in a new MECHA version reach you if you have not changed them.

The custom texts travel with the other defaults: when you export defaults to a `.mechadefaults` file, MECHA asks whether to export the custom texts too; when you import a file that contains them, MECHA asks whether to import them (your texts for the same items are replaced). This lets a firm share its standard texts with colleagues.

<!-- ![AHU data sheet texts](images/Bundles-HVAC-AirHandlingUnit-10.png) -->

---

## Saving in the project and exporting

**Save to project.** **Menu → Save to project** stores the whole unit in the project (diagram, positions, parameters of both scenarios, altitude, requirements, general data, names and notes of the nodes). When you close the window with unsaved changes, MECHA asks whether to save. See [Projects](Concepts-Projects).

**Undo and Redo.** Use **Edit → Undo** and **Edit → Redo** (Ctrl+Z and Ctrl+Y) for changes to the diagram and to the parameters.

**Settings of the window.** **Settings**, **Restore default values** and **Defaults of this app…** are not available in this window.

### Export

**Menu → Export...** asks which document to create and then opens the usual [Export report window](Concepts-Reports):

| Document | Content |
|---|---|
| **Technical data sheet for the manufacturer** | General unit data and general requirements; the functional diagram with the node tables for Summer and Winter; one sheet per section with the air at inlet and outlet in both scenarios (**Inlet 1**, **Inlet 2**, **Outlet 1**, **Outlet 2** for the two-stream sections), the sizing data, warnings and the requirements of the section; utilities summary (powers, flow rates, steam, condensate, fan pressures); psychrometric charts; final notes. It does not contain the theory |
| **Technical data sheet, without sections that are off or pass-through without requirements** | Same as above, leaving out the sections that are off in both scenarios and the empty sections without requirements |
| **Calculation report** | The calculation for you: general data, diagram with node tables, sheets of the sections, utilities summary and charts. It does not contain the requirements of the manufacturer |

Reports are PDF files with a diagonal **MECHA BETA** watermark, whatever your license. See [Reports](Concepts-Reports) and [License & Beta](Getting-Started-License) for what is sent when you export (EULA § 4).

<!-- ![Export dialog](images/Bundles-HVAC-AirHandlingUnit-9.png) -->

---

## Practical tips

- Start from a template and modify it: it is faster than building the diagram from scratch.
- Enter the **Room return** as a source with the room conditions. Recirculation is a mixing of outdoor air and return, never a closed loop.
- Give the sections meaningful names: they appear in the diagram, in the tables and in the data sheet.
- Switch a section off in the scenario where it is not used instead of deleting it.
- Check the **Maximum** column of **Sizing**: it is the value to ask the manufacturer for.
- If a section shows *Warning* or *Error*, read the message under its name: it tells you which value to correct.
- Connect the two streams of a heat recovery unit or of a wheel to the right ports: inlet 1 goes to outlet 1, inlet 2 to outlet 2 (see [Two-stream sections](#two-stream-sections)).
- Fill the **Fan** pressures last: tick the sections it serves, or use **Propose the sections of the branch**, so the internal pressure drops are added.
- In **Supply**, set the target temperature and relative humidity to be warned when the unit does not reach them.
- Short example: **With recirculation** template, 5 000 m³/h of outdoor air, Summer 32 °C / 50 % RH, Winter −5 °C / 80 % RH. Cooling coil on in Summer, outlet 12 °C / 95 % RH; heating and steam or adiabatic humidification on in Winter. Compare the **Maximum** column and export the data sheet.
- Change units from the label at the right of a field (as in the other windows) or from the Settings.
- **Check the results.** MECHA is a calculation aid: always verify the results before professional use.

<!-- ![Properties of a section](images/Bundles-HVAC-AirHandlingUnit-6.png) -->
<!-- ![General unit data](images/Bundles-HVAC-AirHandlingUnit-8.png) -->

---

> 🔍 **For the underlying theory**
> Open this module in MECHA and click the green **Theory** button.
> The panel contains formulas, working assumptions, validity ranges, and bibliographic references for the currently active tab.

*[← Back to Home](Home)*
