# Heat Recovery Unit — Air Handling Unit

> **Bundle:** 🌡️ HVAC

> ℹ️ This page has been updated to match MECHA version `0.5.0`.

> ⚠️ **In development.** This section is new and may change in the next versions.

A **two-stream section** of the [Air Handling Unit](Bundles-HVAC-AirHandlingUnit) window: it recovers heat from the exhaust air to the outdoor air. The two streams do not mix and do not exchange vapour.

---

## Contents

- [Heat Recovery Unit — Air Handling Unit](#heat-recovery-unit--air-handling-unit)
  - [Contents](#contents)
  - [Purpose](#purpose)
  - [When to use it](#when-to-use-it)
  - [Workflow](#workflow)
  - [Inputs](#inputs)
  - [Outputs](#outputs)
  - [Practical tips](#practical-tips)

---

## Purpose

The **Heat recovery unit** (in the **Ventilation** group of the catalogue) has two inlets and two outlets:

- **Inlet 1 → Outlet 1**: outdoor air → supply
- **Inlet 2 → Outlet 2**: return air → exhaust

MECHA calculates the outlet state of both streams from the **Temperature efficiency** you enter, together with the recovered power, the condensate and the pressure drop of each side for the fans.

---

## When to use it

- To include a plate or run-around coil heat recovery in the unit and see its effect in Summer and Winter
- To know the recovered power and the condensate to drain
- To bring the pressure drops of the two sides into the supply and exhaust fans

---

## Workflow

1. In the [Air Handling Unit](Bundles-HVAC-AirHandlingUnit) window click **New from template** and choose **With heat recovery**. You get a ready diagram: outdoor air, filter, heat recovery unit, cooling coil, post-heating coil, steam humidification, supply fan and supply on the first stream; room return, filter, exhaust fan and exhaust on the second. Alternatively, drag **Heat recovery unit** from the **Ventilation** group of the **Catalogue**.
2. Connect the unit **by hand**, port by port (see [Two-stream sections](Bundles-HVAC-AirHandlingUnit#two-stream-sections)): the outdoor air to inlet 1, the room return to inlet 2. It cannot be dropped on a connection.
3. Select the block and fill the **Calculation** tab of the Properties dock for each scenario (**Summer**, **Winter**).
4. To exclude the unit in a scenario, clear **Active in this scenario**: both streams pass through unchanged.
5. In the **Fan** of each branch tick the side it serves (*Heat recovery — outdoor air* or *Heat recovery — exhaust*).

<!-- ![Heat recovery unit panel](images/Bundles-HVAC-AirHandlingUnit-HeatRecovery-1.png) -->

---

## Inputs

| Field | Description | Notes |
|---|---|---|
| **Temperature efficiency** | Efficiency stated by the manufacturer (EN 308), referred to the outdoor air | %; typical 50…80 % for plate exchangers, 40…60 % for run-around coils |
| **Pressure drop, outdoor air side** | Pressure drop of side 1, used for the fan pressure | Pa; typical 100…250 Pa |
| **Pressure drop, exhaust side** | Pressure drop of side 2, used for the fan pressure | Pa; typical 100…250 Pa |

Fields have a unit on the right that you can change, as in the other windows.

---

## Outputs

Read only.

| Result | Description | Unit |
|---|---|---|
| **Recovered power** | Power exchanged between the two streams | kW |
| **Outdoor air outlet temperature** | Temperature leaving by outlet 1 | °C |
| **Exhaust outlet temperature** | Temperature leaving by outlet 2 | °C |
| **Exhaust outlet relative humidity** | Relative humidity leaving by outlet 2 | % |
| **Condensate** | Condensate of the two sides | kg/h |
| **Exhaust side efficiency** | Efficiency referred to the exhaust side | % |
| **Flow ratio exhaust / outdoor air** | Ratio between the dry air flow rates | — |

The full air state of the four ports is in the **Node table** and in the data sheet (**Inlet 1**, **Inlet 2**, **Outlet 1**, **Outlet 2**). The **Sizing** table and the utilities summary of the report show the recovered power and the condensate to drain.

---

## Practical tips

- Enter the efficiency stated by the manufacturer **at the design flow rates** of the unit.
- Read the message under the section name: MECHA warns when the efficiency entered is possible only thanks to condensation, and when there is a frost risk on a side where condensation occurs.
- Enter the pressure drops of both sides: they enter the fans of the two branches.
- The exhaust side takes its state from the **Room return**: check its flow rate and conditions in each scenario.
- **Check the results.** MECHA is a calculation aid: always verify the results before professional use.

---

> 🔍 **For the underlying theory**
> Open this module in MECHA and click the green **Theory** button.
> The panel contains formulas, working assumptions, validity ranges, and bibliographic references for the currently active tab.

*[← Back to Home](Home)*
