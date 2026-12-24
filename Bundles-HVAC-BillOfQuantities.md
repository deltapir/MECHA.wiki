# Bill of Quantities — HVAC

> **Bundle:** 🌡️ HVAC

> ℹ️ This page has been updated to match MECHA version `0.5.0`.

Builds a duct takeoff table: each row is a duct segment, and MECHA calculates its surface, sheet metal thickness, weight, insulation and finishing surfaces, and the weight of the sheet, of the insulation and of the finishing. A grouped summary is generated on demand. In the program the window title is **HVAC BoQ**.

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

The **Bill of Quantities** window builds a row-by-row takeoff of the duct segments of a project. For each segment you enter the material, the cross-section type, the dimensions and the length; MECHA calculates the lateral surface, the sheet metal thickness and the weight from the material library.

Insulation and finishing can be switched on row by row. MECHA then calculates the outer surface of the insulation (duct plus insulation thickness) and of the finishing (on top of the insulation, if present), and their weights from the **Insulation** and **Finishing** libraries. The **Total Weight** of each row adds up the duct sheet, the insulation and the finishing.

Clicking **Total** produces a grouped report that adds up surfaces and weights by duct type, material and dimensions.

---

## When to use it

- When preparing the bill of materials for a ductwork tender or an as-built document
- To estimate the total sheet metal weight of a duct network after sizing it
- To estimate the weight of the whole ductwork, including insulation and finishing
- To calculate the insulation and finishing quantities (m²) for a supply order
- To check that the estimated quantities match a site survey

---

## Workflow

Open MECHA and click **Bill of Quantities** in the HVAC group of the splash screen. The window opens with one empty row.

![Bill of Quantities window](images/Bundles-HVAC-BillOfQuantities-1.png)

*Duct takeoff of a small network: Supply main (rectangular 400 × 300 mm), Return (circular 250 mm) and Branch 3 (rectangular 800 × 400 mm in spiral galvanized sheet steel). MECHA calculates Surface 14.00 / 4.71 / 8.40 m² and Sheet Metal Thickness 0.6 / 0.6 / 1.0 mm for each row, and the summary bar adds up Ducts 27.11 m², Insulation 26.20 m² and Total weight 234.34 kg.*

1. For each duct segment, fill in the row from left to right:
   - an optional **Name** to identify the segment (placeholder *Item name*);
   - the **Duct Material**, from the list of the duct material library;
   - the **Type**: **Rectangular** or **Circular**;
   - **Dim A**: the width (rectangular) or the diameter (circular);
   - **Dim B**: the height (rectangular). For **Circular** the field is disabled and set to zero;
   - the **Length** of the segment.
2. To insulate the segment, set **Insulation** to **Yes**, then choose the **Insulation Material** and the **Insulation Thickness**. The thickness must be one of those allowed by the material (see [Available materials](#available-materials)): click the field to open the list, or use its arrows to move from one allowed thickness to the next. If the field is empty, MECHA proposes the first allowed thickness. A thickness that the material does not allow turns the field red; hover over it to read the message (for example *Thickness not allowed by the material. Allowed thicknesses: 10, 20, 30, 40, 50*). Until you correct it, the insulation, finishing and weight results of that row stay empty.
3. To add a finishing layer, set **Finishing** to **Yes** and choose the **Finishing Material**. The finishing thickness is not entered: it comes from the finishing library.
4. The results of the row are recalculated at every change, also when you change the **Insulation Material** or the **Finishing Material** (the weight depends on them).
5. Click **Add** to append a new empty row. Alternatively, press **Tab** in the last enabled field of a row: MECHA adds a new row and moves to its first field.
6. To delete rows, select them and click **Remove**: all the selected rows are removed (with no selection, the row you are working in). With no row selected or active, **Remove** deletes the last row. When only one row is left, that row is cleared instead of deleted.
7. Watch the running totals in the [summary bar](#summary-bar) below the table.
8. Click **Total** to generate the grouped report in the **Bill of Quantities** side panel.

![Insulation, finishing and weight columns of the table](images/Bundles-HVAC-BillOfQuantities-2.png)

*The same table scrolled to the insulation, finishing and weight columns: Supply main has 30 mm of rock wool (Total Insulation 16.40 m², Insulation Weight 36.48 kg) and a finishing (Total Finishing 16.41 m², Finishing Weight 7.39 kg), for a Total Weight of 109.81 kg; Branch 3 has 50 mm of rock wool (9.80 m², 36.40 kg, Total Weight 102.34 kg) while Return has Insulation set to No, its insulation fields stay disabled and its Total Weight is 22.20 kg.*

---

## Inputs

| Field | Description | Default unit | Notes |
|---|---|---|---|
| Name | Label of the duct segment | — | Optional; shown in the Total report and in the PDF |
| Duct Material | Duct sheet material | — | From the *Material duct* library; see the list below |
| Type | Cross-section shape | — | Rectangular or Circular |
| Dim A | Width (rectangular) or diameter (circular) | mm | Up to 10 000 mm |
| Dim B | Height (rectangular only) | mm | Up to 10 000 mm; disabled and zeroed for Circular |
| Length | Length of the segment | m | Up to 100 000 m |
| Insulation | Insulation layer on/off | — | No / Yes; enables the next two fields |
| Insulation Material | Insulation product | — | From the *Insulation* library; its density sets the insulation weight |
| Insulation Thickness | Thickness of the insulation layer | mm | Up to 500 mm; only the thicknesses allowed by the material (see below). Changing the material keeps the value: if the new material does not allow it, the field turns red |
| Finishing | Finishing layer on/off | — | No / Yes; enables the next field |
| Finishing Material | Finishing product | — | From the *Finishing* library; its thickness and its weight per unit area come from the library |

Units can be changed: see [Units](#units).

### Available materials

The lists below are those of the libraries supplied with MECHA. You can use your own libraries (see [Practical tips](#practical-tips)).

**Duct materials** (*Material duct* library): each material has thickness brackets by duct size. The bracket is chosen with the largest dimension (the larger of Dim A and Dim B for rectangular ducts, Dim A for circular ducts).

| Material | Sheet metal thickness | Weight | Size range |
|---|---|---|---|
| Galvanized sheet steel | 0.5 – 1.5 mm | 3.93 – 11.78 kg/m² | 0 – 2500 mm |
| Spiral galvanized sheet steel | 0.5 – 1.5 mm | 3.93 – 11.78 kg/m² | 0 – 2000 mm |
| Stainless steel | 0.5 – 1.5 mm | 3.93 – 11.78 kg/m² | 0 – 2000 mm |
| Aluminum | 0.6 – 1.5 mm | 1.62 – 4.05 kg/m² | 0 – 2000 mm |
| Fiberglass | 25 – 38 mm | 1.5 – 2.5 kg/m² | 0 – 1500 mm |

**Insulation materials** (*Insulation* library): each material has a density and the list of the thicknesses it allows.

| Material | Density | Allowed thicknesses | Temperature range |
|---|---|---|---|
| Rock wool | 80 kg/m³ | 10, 20, 30, 40, 50 mm | −50 °C to +250 °C |
| Expanded elastomer (NBR/EPDM) | 60 kg/m³ | 6, 10, 13, 19, 25, 32, 40, 50 mm | −40 °C to +110 °C |

**Finishing materials** (*Finishing* library): each material has a thickness and a weight per unit area.

| Material | Thickness | Weight |
|---|---|---|
| Embossed aluminum foil | 0.17 mm | 0.45 kg/m² |
| Aluminized glass cloth | 0.5 mm | 0.3 kg/m² |

---

## Outputs

All result columns are read-only and recalculated automatically. A column stays empty when the data it needs is missing (for example a duct size beyond the last bracket of the material, or insulation switched off): MECHA never shows 0 in place of a missing result.

| Result | Description | Default unit |
|---|---|---|
| Surface | Lateral surface of the bare duct: perimeter × length | m² |
| Sheet Metal Thickness | Thickness of the duct wall, from the bracket of the material library | mm |
| Weight | Mass per unit area of the duct sheet, from the same bracket | kg/m² |
| Total Insulation | Outer surface of the insulation: each side (or the diameter) increased by twice the insulation thickness, × length | m² |
| Total Finishing | Outer surface of the finishing: each side (or the diameter) increased by twice the sum of the insulation thickness (if present) and the finishing thickness, × length | m² |
| Insulation Weight | Weight of the insulation layer around the duct, from the density of the *Insulation* library | kg |
| Finishing Weight | Weight of the finishing: Total Finishing × weight per unit area of the *Finishing* library | kg |
| Total Weight | Weight of the whole row = duct sheet (Surface × Weight) + Insulation Weight + Finishing Weight | kg |

Insulation Weight is empty when **Insulation** is **No**, when the thickness is not allowed or when the library has no density for the material. Finishing Weight is empty when **Finishing** is **No** or when the library has no weight per unit area for the material.

**Total Weight** adds up the parts that are known. If the weight of the duct sheet is not known (material not in the library, or size beyond the last bracket), the total of the row contains only the insulation and the finishing, and the [Total report](#total-report) warns you. If the insulation thickness is not allowed, Total Weight stays empty.

---

## Summary bar

Below the table a summary bar shows the running totals. Each label appears only when its sum is greater than zero:

| Label | Description |
|---|---|
| **Ducts: …** | Sum of the **Surface** column |
| **Insulation: …** | Sum of the **Total Insulation** column |
| **Total weight: …** | Sum of the **Total Weight** column (sheet, insulation and finishing) |

When you select cells of a single column, a partial sum of the selection appears too. It works on six columns: **Selected surface** (Surface), **Selected insulation** (Total Insulation), **Selected finishing** (Total Finishing), **Selected insulation weight** (Insulation Weight), **Selected finishing weight** (Finishing Weight) and **Selected weight** (Total Weight).

The summary bar has no total for the finishing or for the weights of insulation and finishing: you find them in the [Total report](#total-report).

---

## Total report

Clicking **Total** opens the **Bill of Quantities** side panel (if it is closed) with the report **HVAC BoQ - Totals**:

- **SUMMARY** — **Duct surface area**, **Total duct weight** (duct sheet only) and **Overall total weight** (sheet, insulation and finishing) of all the rows.
- **DUCTS** — segments grouped by type (Rectangular first, then Circular), then by material and by dimensions; each group shows surface area, total length, weight of the sheet and weight per unit area.
- **INSULATION** — the overall **Total** (surface area, length and weight), then the rows with insulation grouped by type, material, thickness and dimensions; each group shows surface area and total length.
- **FINISHING** — the overall **Total** (surface area, length and weight), then the rows with finishing grouped by type, material and dimensions; each group shows surface area and total length.

The **Name** of the rows appears in brackets after the dimensions, so that each group can be traced back to the table. Empty rows are left out.

If a total cannot be complete, a red line under SUMMARY tells you how many rows are involved:

- *Incomplete total: rows without sheet metal weight (material or size outside the library): N.*
- *Incomplete total: rows with insulation or finishing without weight (data missing from the library or zero thickness): N.*

If you change a unit while the panel shows a report, the report is generated again in the new units.

![Total report in the Bill of Quantities panel](images/Bundles-HVAC-BillOfQuantities-4.png)

*The Total report opened in the Bill of Quantities panel after clicking Total: SUMMARY gives a duct surface area of 27.11 m², a total duct weight of 154.08 kg and an overall total weight of 234.34 kg, DUCTS groups the rows by type and material (Rectangular 22.40 m² and 131.88 kg), INSULATION totals 26.20 m², 13.50 m and 72.88 kg and FINISHING 16.41 m², 10.00 m and 7.39 kg.*

---

## Units

The unit of each column is shown in its header. Click the header (or right-click it) to open the unit menu:

- the list of the available units — click one to use it for the column;
- **Use as the default for "…"** — make the unit permanent for that quantity;
- **Restore default** — go back to the default unit.

The change applies to this window, and it is saved in the project together with the table. The summary bar and the Total report follow the units you choose.

Default units: Dim A, Dim B, Sheet Metal Thickness and Insulation Thickness in mm; Length in m; Surface, Total Insulation and Total Finishing in m²; Weight in kg/m²; Insulation Weight, Finishing Weight and Total Weight in kg.

<!-- ![Unit menu on a column header](images/Bundles-HVAC-BillOfQuantities-3.png) -->

---

## Saving in the project

1. Choose **Menu → Save to Project** to store the table (rows, units and language) in the project file. MECHA confirms with *HVAC estimate saved to the project.* See [Projects](Concepts-Projects).
2. The window title shows when the table has changes not yet saved.
3. If you close the window with unsaved changes, MECHA asks *The estimate has unsaved changes. Save it to the project?* (**Save**, **Discard**, **Cancel**).
4. When you open a project with a saved bill of quantities, the rows are loaded back. If a material is no longer in the library, the row takes the first material of the list.

---

## Exporting a report

**Menu → Export...** opens the usual **Export report** window: see [Reports](Concepts-Reports) for all its options. In this window:

- **Whole module** exports the list of all the rows (*Bill of quantities items*, with the weight columns too) followed by a *Totals* table with the sums of Length, Surface, Total Insulation, Total Finishing, Insulation Weight, Finishing Weight and Total Weight.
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

- **Sheet metal thickness is automatic**: MECHA picks the bracket of the library from the largest dimension. If the dimension is larger than the last bracket of the material, MECHA uses the last bracket available: check the thickness for very large ducts.
- **Name your rows**: a short label (for example "Supply main", "Branch 3") makes the Total report much easier to read.
- **Insulation thickness**: pick it from the list of the material (click the field, or use the arrows). If you switch to a material that does not allow the thickness already in the field, the field turns red and the results of the row stay empty until you choose an allowed one.
- **Thickness as a range**: in your own *Insulation* library a material can list its thicknesses as a continuous range (minimum–maximum) instead of a list. In that case you type any thickness inside the range, and an out-of-range value is flagged with the message *Thickness not allowed by the material: from … to …*.
- **Finishing on top of insulation**: with both layers on, the finishing surface is calculated outside the insulation, so it is slightly larger than the insulation surface.
- **Weights and rounding**: the sums in the summary bar and in the Total report are made on the unrounded values, so the sum of the rounded weights shown in the rows can differ by a few hundredths of a kilogram.
- **Libraries**: duct materials, insulation and finishing come from the *Material duct*, *Insulation* and *Finishing* libraries. To use different files, open **Edit → Settings → Libraries**, click **Open** next to the library, choose the file and click **Save** (see [First launch](Getting-Started-First-Launch)). The *Insulation* and *Finishing* libraries are shared with the hydronic Bill of Quantities, which has the same insulation and finishing weight columns: see [Bill of Quantities — Hydronics](Bundles-Hydronics-BillOfQuantities). The libraries are read when the window opens: close and reopen **Bill of Quantities** to see the change.
- **Check the results.** MECHA is a calculation aid: always verify the results before professional use.

---

*[← Back to Home](Home)*
