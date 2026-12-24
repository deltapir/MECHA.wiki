# Bill of Quantities — Hydronics

> **Bundle:** 💧 Hydronics

> ℹ️ This page has been updated to match MECHA version `0.5.0`.

Builds a piping takeoff table: each row is a pipe segment, and MECHA calculates its water weight, pipe weight, insulation and finishing surfaces, and the weight of the insulation and of the finishing. A grouped summary is generated on demand. In the program the window title is **Piping Computation**.

---

## Contents

- [Purpose](#purpose)
- [When to use it](#when-to-use-it)
- [Workflow](#workflow)
- [Inputs](#inputs)
  - [Available materials](#available-materials)
- [Outputs](#outputs)
- [Summary bar](#summary-bar)
- [Total report](#total-report)
- [Units](#units)
- [Saving in the project](#saving-in-the-project)
- [Exporting a report](#exporting-a-report)
- [Menu](#menu)
- [Practical tips](#practical-tips)

---

## Purpose

The **Bill of Quantities** window builds a row-by-row takeoff of all the pipe segments of a project. For each segment you choose the pipe material and the nominal diameter (DN) and enter the length; MECHA reads the inner diameter, the outer diameter and the linear mass from the **Pipes** library and calculates the weight of the water filling the pipe and the weight of the pipe.

Insulation and finishing can be switched on row by row. With insulation on, MECHA calculates the outer surface of the insulation (pipe plus insulation thickness on both sides) and its weight from the **Insulation** library. With finishing on, the finishing takes the same surface and its weight comes from the **Finishing** library. The **Total Weight** of each row adds up water, pipe, insulation and finishing.

Clicking **Total** produces a grouped report that adds up weights and surfaces by material and DN, ready to review or copy into a project document.

---

## When to use it

- When preparing the bill of materials for a piping tender or an as-built document
- To calculate the water volume of a piping network, for example to size the expansion vessels
- To estimate the total weight of pipes, water, insulation and finishing of a hydraulic network
- To calculate the insulation and finishing quantities (m²) for a supply order
- To check that the estimated quantities are consistent with the sizing done in [Fluid Piping](Bundles-Hydronics-Piping)

---

## Workflow

Open MECHA and click **Bill of Quantities** in the **Hydronics** group of the splash screen. The window opens with one empty row.

![Bill of Quantities table with three pipe segments and the summary bar](images/Bundles-Hydronics-BillOfQuantities-1.png)

*Piping takeoff of a small hydronic network: Supply main (DN25, 12.5 m), Return (DN40, 7 m) and Branch 3 (DN20, 3.25 m). MECHA fills in the Inner Diameter and Outer Diameter from the library, and the summary bar adds up Water 19.13 kg, Pipes 57.78 kg and Total 85.37 kg.*

1. For each pipe segment, fill in the row from left to right:
   - an optional **Name** to identify the segment (placeholder *Section name*);
   - the **Piping Material**, from the list of the **Pipes** library;
   - the **DN**: the list changes with the material;
   - **Inner Diameter** and **Outer Diameter** are filled in automatically (read-only);
   - the **Length Tub.** of the segment.
2. To insulate the segment, set **Insulation** to **Yes**, then choose the **Insulation Material** and the **Insulation Thickness**. The thickness must be one of those allowed by the material (see [Available materials](#available-materials)): click the field to open the list, or use its arrows to move from one allowed thickness to the next. If the field is empty, MECHA proposes the first allowed thickness. A thickness that the material does not allow turns the field red; hover over it to read the message (for example *Thickness not allowed by the material. Allowed thicknesses: 10, 20, 30, 40, 50*). Until you correct it, the insulation, finishing and weight results of that row stay empty.
3. To add a finishing layer, set **Finishing** to **Yes** and choose the **Finishing Material**. The finishing is laid on the insulation, so it needs **Insulation** set to **Yes**: its surface is the insulation surface.
4. The results of the row are recalculated at every change, also when you change the **Insulation Material** or the **Finishing Material** (the weights depend on them).
5. Click **Add** to append a new empty row. Alternatively, press **Tab** in the last enabled field of a row to move into the table, and keep pressing **Tab** up to the **Total Weight** cell of the last row: MECHA adds a new row and moves to its **Name** field.
6. To delete rows, select them and click **Remove**: all the selected rows are removed (with no selection, the row you are working in). With no row selected or active, **Remove** deletes the last row. When only one row is left, that row is cleared instead of deleted.
7. Watch the running totals in the [summary bar](#summary-bar) below the table.
8. Click **Total** to generate the grouped report in the **Computation** side panel.

![Insulation, finishing and weight columns of the Bill of Quantities table](images/Bundles-Hydronics-BillOfQuantities-2.png)

*The same table scrolled to the insulation, finishing and weight columns: Supply main has 30.0 mm of rock wool (Total Insulation 3.69 m², Insulation Weight 6.03 kg) and an embossed aluminum foil finishing (Total Finishing 3.69 m², Finishing Weight 1.66 kg), for a Total Weight of 44.25 kg; Branch 3 has 20.0 mm (0.69 m², 0.77 kg, Total Weight 7.32 kg) while Return has Insulation set to No, its insulation fields stay disabled and its Total Weight is 33.80 kg.*

---

## Inputs

| Field | Description | Default unit | Notes |
|---|---|---|---|
| Name | Label of the pipe segment | — | Optional; shown in the Total report and in the PDF |
| Piping Material | Pipe material and series | — | From the **Pipes** library; see the list below |
| DN | Nominal diameter | — | The list is updated according to the selected material |
| Inner Diameter | Internal pipe diameter | mm | Read-only; from the **Pipes** library |
| Outer Diameter | External pipe diameter | mm | Read-only; from the **Pipes** library |
| Length Tub. | Length of the pipe segment | m | Up to 1 000 000 m |
| Insulation | Insulation layer on/off | — | No / Yes; enables the next two fields |
| Insulation Material | Insulation product | — | From the **Insulation** library; its density sets the insulation weight |
| Insulation Thickness | Thickness of the insulation layer | mm | Up to 1000 mm; only the thicknesses allowed by the material (see below). Changing the material keeps the value: if the new material does not allow it, the field turns red |
| Finishing | Finishing layer on/off | — | No / Yes; enables the next field |
| Finishing Material | Finishing product | — | From the **Finishing** library; its weight per unit area sets the finishing weight |

Units can be changed: see [Units](#units).

### Available materials

The lists below are those of the libraries supplied with MECHA. You can use your own libraries (see [Practical tips](#practical-tips)).

**Pipe materials** (**Pipes** library):

| Material | Sizes |
|---|---|
| Steel UNI EN 10255, Light series | DN10 – DN100 |
| Steel UNI EN 10255, Medium series | DN6 – DN150 |
| Steel UNI EN 10255, Heavy series | DN6 – DN150 |
| Galvanized steel EN 10255 | 3/8" – 6" (inch sizes) |
| Copper | DN10 – DN100 |

More pipe classes can be added to the library: see [First Launch and Libraries](Getting-Started-First-Launch).

**Insulation materials** (**Insulation** library): each material has a density and the list of the thicknesses it allows.

| Material | Density | Allowed thicknesses | Temperature range |
|---|---|---|---|
| Rock wool | 80 kg/m³ | 10, 20, 30, 40, 50 mm | −50 °C to +250 °C |
| Expanded elastomer (NBR/EPDM) | 60 kg/m³ | 6, 10, 13, 19, 25, 32, 40, 50 mm | −40 °C to +110 °C |

**Finishing materials** (**Finishing** library): each material has a weight per unit area.

| Material | Weight |
|---|---|
| Embossed aluminum foil | 0.45 kg/m² |
| Aluminized glass cloth | 0.3 kg/m² |

---

## Outputs

All result columns are read-only and recalculated automatically. A column stays empty when the data it needs is missing (for example insulation switched off): MECHA never shows 0 in place of a missing result.

| Result | Description | Default unit |
|---|---|---|
| Inner Diameter | Internal bore of the selected pipe, from the library | mm |
| Outer Diameter | External diameter of the selected pipe, from the library | mm |
| Total Diameter | Outer diameter including the insulation on both sides; with Insulation set to No it equals the Outer Diameter | mm |
| Total Insulation | Outer surface of the insulation: Total Diameter × length | m² |
| Total Finishing | Surface of the finishing: the same as Total Insulation | m² |
| Insulation Weight | Weight of the insulation layer around the pipe, from the density of the **Insulation** library | kg |
| Finishing Weight | Weight of the finishing: Total Finishing × weight per unit area of the **Finishing** library | kg |
| Water Weight | Weight of the water filling the pipe bore over the given length | kg |
| Piping Weight | Weight of the bare pipe: linear mass of the library × length | kg |
| Total Weight | Weight of the whole row: Water Weight + Piping Weight + Insulation Weight + Finishing Weight | kg |

Insulation Weight is empty when **Insulation** is **No**, when the thickness is not allowed or when the library has no density for the material. Finishing Weight is empty when **Finishing** is **No**, when **Insulation** is **No** (the finishing has no surface) or when the library has no weight per unit area for the material.

**Total Weight** adds up the parts that are known. If the insulation thickness is not allowed, Total Weight stays empty.

---

## Summary bar

Below the table a summary bar shows the running totals. Each label appears only when its sum is greater than zero:

| Label | Description |
|---|---|
| **Water: …** | Sum of the **Water Weight** column |
| **Pipes: …** | Sum of the **Piping Weight** column |
| **Total: …** | Sum of the **Total Weight** column (water, pipe, insulation and finishing) |

When you select cells of a single column, a partial sum of the selection appears too. It works on seven columns: **Selected water** (Water Weight), **Selected pipes** (Piping Weight), **Selected total** (Total Weight), **Selected insulation** (Total Insulation), **Selected finishing** (Total Finishing), **Selected insulation weight** (Insulation Weight) and **Selected finishing weight** (Finishing Weight).

The summary bar has no total for the insulation and finishing surfaces or for their weights: you find them in the [Total report](#total-report).

---

## Total report

Clicking **Total** opens the **Computation** side panel (if it is closed) with the report **BoQ - Totals**:

- **SUMMARY** — **Water volume** (litres by default, following the volume unit set in **Edit → Settings → Units of measurement**), **Water weight** and **Overall total weight** (water, pipes, insulation and finishing) of all the rows.
- **PIPING** — the **Pipe** weight and the **Total** weight of all the rows, then per material; each material is broken down by DN, with pipe weight, total weight and total length. The **Name** of the rows appears in brackets after the DN, so that each line can be traced back to the table.
- **INSULATION** — the overall **Total** (surface, length and weight), then the rows with insulation grouped by material (surface, length and weight), **Thickness** and DN (surface and length).
- **FINISHING** — the overall **Total** (surface, length and weight), then the rows with finishing grouped by material (surface, length and weight) and DN (surface and length).

If a total cannot be complete, a red line under SUMMARY tells you how many rows are involved: *Incomplete total: rows with insulation or finishing without weight (data missing from the library or zero thickness): N.*

If you change a unit while the panel shows a report, the report is generated again in the new units.

![Total report in the side panel](images/Bundles-Hydronics-BillOfQuantities-3.png)

*The Total report opened in the side panel after clicking Total: SUMMARY gives a water volume of 19.1 L, a water weight of 19.13 kg and an overall total weight of 85.37 kg; PIPING groups the rows by material and DN, INSULATION totals 4.38 m², 15.75 m and 6.80 kg of rock wool and FINISHING 3.69 m², 12.50 m and 1.66 kg of embossed aluminum foil.*

---

## Units

The unit of each column is shown in its header. Click the header (or right-click it) to open the unit menu:

- the list of the available units — click one to use it for the column;
- **Use as the default for "…"** — make the unit permanent for that quantity;
- **Restore default** — go back to the default unit.

The change applies to this window, and it is saved in the project together with the table. The summary bar and the Total report follow the units you choose.

Default units: Inner Diameter, Outer Diameter, Total Diameter and Insulation Thickness in mm; Length Tub. in m; Total Insulation and Total Finishing in m²; Insulation Weight, Finishing Weight, Water Weight, Piping Weight and Total Weight in kg.

---

## Saving in the project

1. Choose **Menu → Save to Project** to store the table (rows, units and language) in the project file. MECHA confirms with *Piping estimate saved to the project.* See [Projects](Concepts-Projects).
2. The window title shows when the table has changes not yet saved.
3. If you close the window with unsaved changes, MECHA asks *The estimate has unsaved changes. Save it to the project?* (**Save**, **Discard**, **Cancel**).
4. When you open a project with a saved bill of quantities, the rows are loaded back. If a material is no longer in the library, the row takes the first material of the list.

---

## Exporting a report

**Menu → Export...** opens the usual **Export report** window: see [Reports](Concepts-Reports) for all its options. In this window:

- **Whole module** exports the list of all the rows (*Bill of quantities items*, with the weight columns too) followed by a *Totals* table with the sums of Length Tub., Total Insulation, Total Finishing, Insulation Weight, Finishing Weight, Water Weight, Piping Weight and Total Weight.
- **Selected calculation** exports one row: the one selected in the table or, if no row is selected, the first one.

The grouped breakdown of the **Total** panel is not part of the PDF.

> ⚠️ Report export is a beta feature: every PDF carries a diagonal **MECHA BETA** watermark, whatever your license. See [Reports](Concepts-Reports) and [License & Beta](Getting-Started-License).

---

## Menu

| Menu | Item | What it does |
|---|---|---|
| Menu | **Save to Project** | Saves the table in the project (see [Saving in the project](#saving-in-the-project)) |
| Menu | **Export...** | Exports a PDF report (see [Exporting a report](#exporting-a-report)) |
| Menu | **Exit** | Closes the window |
| Edit | **Settings** | Opens the **Settings** window (or brings it to the front if it is already open) |
| Info | **Online Wiki** | Opens this page in your default browser. If the browser cannot be opened, MECHA shows *Unable to open the Online Wiki in the browser.* |

---

## Practical tips

- **Diameters are automatic**: choosing a material and a DN fills the diameter cells from the library. You do not need to look up the cross-section data.
- **Name your rows**: a short label (for example "Supply main", "Return branch 2") makes the Total report much easier to read when the table has many rows.
- **Insulation thickness**: pick it from the list of the material (click the field, or use the arrows). If you switch to a material that does not allow the thickness already in the field, the field turns red and the results of the row stay empty until you choose an allowed one.
- **Thickness as a range**: in your own **Insulation** library a material can list its thicknesses as a continuous range (minimum–maximum) instead of a list. In that case you type any thickness inside the range, and an out-of-range value is flagged with the message *Thickness not allowed by the material: from … to …*.
- **Insulation surface**: it is calculated on the outside of the insulation, that is the outer diameter of the pipe plus the thickness on both sides, so it is larger than the surface of the bare pipe.
- **Finishing needs insulation**: the finishing takes the surface of the insulation, so with **Insulation** set to **No** its surface and weight stay empty, and the Total report warns you that the total is incomplete.
- **Weights and rounding**: the sums in the summary bar and in the Total report are made on the unrounded values, so the sum of the rounded weights shown in the rows can differ by a few hundredths of a kilogram.
- **Libraries**: pipes, insulation and finishing come from the **Pipes**, **Insulation** and **Finishing** libraries. To use different files, open **Edit → Settings → Libraries**, click **Open** next to the library, choose the file and click **Save** (see [First Launch and Libraries](Getting-Started-First-Launch)). The **Insulation** and **Finishing** libraries are shared with the duct Bill of Quantities, which has the same insulation and finishing weight columns: see [Bill of Quantities — HVAC](Bundles-HVAC-BillOfQuantities). The libraries are read when the window opens: close and reopen **Bill of Quantities** to see the change.
- **Check the results.** MECHA is a calculation aid: always verify the results before professional use.

---

*[← Back to Home](Home)*
