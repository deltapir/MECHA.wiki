# Plant Equipment — Fluids

> **Bundle:** 💧 Fluids
> ℹ️ This page has been updated to match MECHA version `0.2.5`.

Groups the sizing tools for central plant components in hydronic systems — all accessible from a single tabbed window. Additional equipment will be added to this module in future releases.

---

## Contents

- [Plant Equipment — Fluids](#plant-equipment--fluids)
  - [Contents](#contents)
  - [Purpose](#purpose)
  - [When to use it](#when-to-use-it)
  - [Workflow](#workflow)
  - [Tabs overview](#tabs-overview)
  - [Expansion Vessel tab](#expansion-vessel-tab)
    - [Solar sub-tab](#solar-sub-tab)
    - [DHW sub-tab](#dhw-sub-tab)
    - [Heating sub-tab](#heating-sub-tab)
    - [Raccolta R sub-tab](#raccolta-r-sub-tab)
  - [Safety Valve tab](#safety-valve-tab)
  - [Manifold tab](#manifold-tab)
    - [How to use it](#how-to-use-it)
    - [Table columns](#table-columns)
    - [Outputs](#outputs)
  - [Practical tips](#practical-tips)

---

## Purpose

**Plant Equipment** covers the central hydronic components in hydronic systems. 

It provides:

- Expansion vessel sizing for four system types (solar, DHW, heating, Raccolta R method)
- Safety valve sizing for heat generators
- Distribution manifold sizing from a branch-by-branch tee table

All sub-calculations share the same window, making it easy to cross-check sizing during early-stage design.

---

## When to use it

- When selecting an expansion vessel for a solar thermal system, a DHW boiler, a heating circuit, or when following the Raccolta R method
- When sizing or checking the safety valve required on a heat generator
- When computing the minimum manifold diameter from the tee connections of a distribution header
- During tender preparation to produce consistent sizing documentation for all central plant items in one place

---

## Workflow

1. Open MECHA and click **Plant Equipment** on the splash screen.
2. The window opens on the **Expansion Vessel** tab. Select the appropriate sub-tab for your system type (Solar, DHW, Heating or Raccolta R).
3. Fill in all input fields for that sub-tab. Results update automatically as you type.
4. Switch to the **Safety Valve** tab to size the relief valve for the heat generator.
5. Switch to the **Manifold** tab to compute the header diameter from the branch tee list.
6. Click the green **Theory** button at any time to open the theory panel for the currently active tab.

---

## Tabs overview

| Tab | What it sizes |
|---|---|
| **Expansion Vessel → Solar** | Expansion vessel for solar thermal systems |
| **Expansion Vessel → DHW** | Expansion vessel for domestic hot water systems |
| **Expansion Vessel → Heating** | Expansion vessel for heating systems |
| **Expansion Vessel → Raccolta R** | Expansion vessel per Raccolta R method |
| **Safety Valve** | Safety valve throat area and flow rate for a heat generator |
| **Manifold** | Equivalent manifold diameter from branch tee table |

---

## Expansion Vessel tab

### Solar sub-tab

Sizes the expansion vessel for a closed solar-heated heating circuit.
> ℹ️ Please, refer to the built-in theory panel for further information.
---

### DHW sub-tab

Sizes the expansion vessel for a domestic hot water (DHW) storage system using the boiler volume.
> ℹ️ Please, refer to the built-in theory panel for further information.
---

### Heating sub-tab

Sizes the expansion vessel for a closed heating circuit, accounting for thermal expansion of the water and the pump head.
> ℹ️ Please, refer to the built-in theory panel for further information.
---

### Raccolta R sub-tab

Implements the **Raccolta R** method for expansion vessel sizing. It calculates two nominal volumes in parallel — one for vessels without a diaphragm and one for vessels with a diaphragm/membrane — letting you choose the appropriate vessel type.
> ℹ️ Please, refer to the built-in theory panel for further information.
---

## Safety Valve tab

Sizes the safety valve required on a heat generator. The calculation procedure follows Raccolta R.
> ℹ️ Please, refer to the built-in theory panel for further information.
---

## Manifold tab

Determines the minimum manifold diameter.

### How to use it

1. Click **Add Tee** to add a branch row to the table.
2. For each row, select the **Piping Class** from the dropdown (populated from `piping.json`). The **Diameter** dropdown updates automatically with the available DN sizes for that piping class.
3. Select the **Diameter** (DN) of the branch tee.
4. The **Inner Diameter** column is filled in automatically from the piping library.
5. Set the **Number Flanges** (spinbox) to the number of outlets of this DN size on the manifold.
6. Repeat for each tee size. Click **Delete Tee** to remove the last row.
7. Read the results at the bottom of the tab.

### Table columns

| Column | Description | Notes |
|---|---|---|
| Piping Class | Material and standard of the branch pipe | From `piping.json` |
| Diameter | Nominal diameter (DN) | Updates when Piping Class changes |
| Inner Diameter | Internal bore of the selected pipe | Auto-filled from library |
| Number Flanges | Quantity of tees at this DN on the manifold | Spinbox, minimum 1 |

### Outputs

| Result | Description | Unit |
|---|---|---|
| Equivalent Internal Area | Sum of all branch internal areas × 1.5 | mm² |
| Manifold Diameter | Minimum manifold internal diameter | mm |

---

## Practical tips

- **Expansion vessel sizing:** the four sub-tabs use different methods but all derive from the Raccolta R method;
- **Theory panel:** each sub-tab (Solar, DHW, Heating, Raccolta R, Safety Valve, Manifold) has its own theory page. The panel updates automatically when you switch tabs.

---

> 🔍 **For the underlying theory**
> Open this module in MECHA and click the green **Theory** button.
> The panel contains formulas, working assumptions, validity ranges, and bibliographic references for the currently active tab.

---

*[← Back to Home](Home)*
