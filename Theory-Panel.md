# Theory Panel

> ℹ️ This page has been updated to match MECHA version `0.3.0.1-beta`.

> Section: **Core Concepts**

Some calculation windows in MECHA include a built-in **Theory** panel that documents the formulas, assumptions and sources behind each result. Panels are added progressively: this page lists the windows that already have one.

## Contents

- [The Theory button](#the-theory-button)
- [Windows with a Theory panel](#windows-with-a-theory-panel)
- [What the Theory panel is for](#what-the-theory-panel-is-for)
- [Available offline](#available-offline)
- [Structure of a theory page](#structure-of-a-theory-page)
- [Theory in the PDF report](#theory-in-the-pdf-report)

---

## The Theory button

Every window that has a theory panel shows a green **Theory** button.
The button looks the same in all windows, so you can always find it easily.

Clicking the button **opens or closes the Theory panel** on the side of the window. The panel is closed when the window opens.

![Theory button](images/theory-button.svg)

---

## Windows with a Theory panel

| Window | Bundle | Theory pages |
|---|---|---|
| [Plant Equipment](Bundles-Hydronics-PlantEquipment) | 💧 Hydronics | One page per tab: **Safety Valve**, **Manifold**, and the **Expansion Vessel** sub-tabs **Solar**, **DHW**, **Heating**, **Raccolta R**. The panel follows the active tab |
| [Fluid Piping](Bundles-Hydronics-Piping) | 💧 Hydronics | Fluid piping |
| [Hydronic Networks](Bundles-Hydronics-Networks) | 💧 Hydronics | Hydronic networks |
| [Steam Piping](Bundles-Steam-Piping) | ♨️ Steam and Condensate | Steam |
| [Condensate and Flash Steam Piping](Bundles-Steam-Condensate) | ♨️ Steam and Condensate | Condensate network |
| [Steam Tables](Bundles-Steam-SteamTables) | ♨️ Steam and Condensate | Steam tables (saturated water and steam) |
| [Compressed Gas Piping](Bundles-CompressedGases-Piping) | ⚡ Compressed Gases | Compressed gas piping |
| [Ductwork](Bundles-HVAC-Ductworks) | 🌡️ HVAC | Ductwork |

---

## What the Theory panel is for

The Theory panel answers the question *"where does this result come from?"* without leaving the application.

**For the engineer doing the calculation**
- Check that the method used matches the one required by the project specification or by the applicable standard
- Check validity ranges and working assumptions before trusting a result
- Find the bibliographic source to quote in a design report or calculation note

**For anyone reviewing the work**
- Understand which model and which equation produced a given output
- Trace every result back to a published reference

---

## Available offline

Theory pages are installed together with MECHA.
They do **not** need an internet connection: the full content, equations included, is available offline. The pages are shown in the language of the interface (English or Italian).

---

## Structure of a theory page

Theory pages share a common structure. The exact titles can vary slightly from page to page:

| Section | What you find |
|---|---|
| **Overview** | What the window calculates, its inputs and outputs |
| **Formulas** | The equations used, numbered, in the same order as the calculation, each with the meaning of every symbol |
| **Assumptions and limitations** | Working assumptions and validity ranges |
| **Interface fields** | *(some pages)* The fields of the window, group by group |
| **Sources** | Standards, handbooks and papers cited in the page |
| **Glossary** | The symbols used in the page and in the window, with units and a short description |

Some pages have additional sections, for example the tables of coefficients used by the Safety Valve tab, or the calculation path for each gas in the Compressed Gas Piping window.

---

## Theory in the PDF report

When you export a report from a window with a Theory panel, choose **Content → Results and theory** in the **Export report** window: the theory pages become the chapter *Theory and calculation procedure* of the PDF. The *Overview* and *Interface fields* sections are not copied into the report. See [Reports](Concepts-Reports#chapter-2--theory-and-calculation-procedure).

---

*[← Back to Home](Home)*
