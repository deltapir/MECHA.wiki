# Duct Bill of Quantities — HVAC

> **Bundle:** 🌡️ HVAC

> ℹ️ This page has been updated to match MECHA version `0.2.5`.

Builds a structured duct takeoff table: each row represents a duct segment and MECHA automatically calculates surface area, sheet thickness, weight, insulation area, and finishing area. A grouped summary report is generated on demand.

---

## Contents

- [Duct Bill of Quantities — HVAC](#duct-bill-of-quantities--hvac)
  - [Contents](#contents)
  - [Purpose](#purpose)
  - [When to use it](#when-to-use-it)
  - [Workflow](#workflow)
  - [Inputs](#inputs)
    - [Available materials](#available-materials)
  - [Outputs](#outputs)
  - [Summary bar](#summary-bar)
  - [Total report](#total-report)
  - [Practical tips](#practical-tips)

---

## Purpose

The **Duct Bill of Quantities** module builds a row-by-row takeoff of all duct segments in a project. For each segment the user enters the material, cross-section type and dimensions, and length; MECHA calculates lateral surface area, sheet thickness, and weight automatically from the built-in material library.

Optional insulation and finishing layers can be activated per row. When insulation is enabled, MECHA computes the outer surface of the insulation wrapping around the duct (including the extra thickness); when finishing is enabled it adds the finishing layer on top.

Clicking **Total** produces a grouped HTML report that aggregates surfaces and weights by duct type, material, and dimensions — ready to copy into a project document or tender bill.

---

## When to use it

- When preparing the bill of materials for a ductwork tender or as-built document
- To estimate the total sheet weight for a duct network at the end of hydraulic sizing
- To compute insulation quantities (m²) for a contractor supply order
- When verifying that the estimated material quantities match the site survey

---

## Workflow

1. Open MECHA and click **Bill of Quantities** on the splash screen.
2. The module opens with one empty row already populated.
3. For each duct segment, fill in the row fields from left to right:
   - Enter an optional **Name** to identify the segment.
   - Select the **Material** from the dropdown (Materials can be personalized using the [Libraries](Getting-Started-First-Launch)).
   - Choose the duct **Type**: Rectangular or Circular.
   - Enter **Dim A** (width for rectangular, diameter for circular).
   - Enter **Dim B** (height for rectangular; the field is disabled for circular).
   - Enter the **Length** in metres.
4. To add insulation to a row, set **Insulation** to **Yes**, then select the **Insulation material** and enter the **Insulation thickness** (mm).
5. To add a finishing layer to a row, set **Finishing** to **Yes**, then select the **Finishing material**.
6. Surface area, sheet thickness, weight, and layer areas are recalculated immediately on every change.
7. Click **Add** to append a new empty row. Repeat steps 3–6 for each segment. 
   Alternatively, use the **Tab** key to move between columns.
8. To delete a row, select it and click **Remove**. If only one row remains it is cleared rather than deleted.
9.  Monitor the running totals in the **summary bar** at the bottom of the table.
10. Click **Total** to generate the detailed grouped report, which opens in the side panel.

---

## Inputs

| Field | Description | Unit | Notes |
|---|---|---|---|
| Name | Label for the duct segment | — | Optional; used in the report to identify rows |
| Material | Duct sheet material | — | From `duct.json` library; see list below |
| Type | Cross-section shape | — | Rectangular or Circular |
| Dim A | Width (rectangular) or diameter (circular) | mm | Determines the sheet thickness bracket |
| Dim B | Height (rectangular only) | mm | Disabled and zeroed when Type = Circular |
| Length | Length of the duct segment | m | |
| Insulation | Enable insulation layer | — | Yes / No; enables the next two fields |
| Insulation material | Insulation product | — | From `insulation.json` library; enabled when Insulation = Yes |
| Insulation thickness | Thickness of the insulation layer | mm | Enabled when Insulation = Yes |
| Finishing | Enable external finishing layer | — | Yes / No; enables the next field |
| Finishing material | Finishing product | — | From `finishing.json` library; enabled when Finishing = Yes |

### Available materials

**Duct materials** included by default in MECHA (from `duct.json`):

| Material | Notes |
|---|---|
| Galvanized steel sheet | Standard rectangular ducts; thickness based on max dimension |
| Spiral galvanized steel | Circular ducts; thickness brackets differ from flat sheet |
| Stainless steel | Higher corrosion resistance |
| Aluminum | Lightweight; different weight-per-area values |
| Glass fiber | Pre-insulated panels; fixed thickness per dimension range |

**Insulation materials** included by default in MECHA (from `insulation.json`):

| Material | Notes |
|---|---|
| Rock wool | Versatile; temperature range −50 °C to +250 °C |
| Expanded elastomer (NBR/EPDM) | Flexible; suitable for cold circuits down to −40 °C |

**Finishing materials** included by default in MECHA (from `finishing.json`):

| Material | Notes |
|---|---|
| Embossed aluminum jacket | Standard protective cladding over insulation |
| Aluminized glass fabric | Lighter alternative; flexible wrapping |

> All three libraries are user-editable. See [First Launch and Libraries](Getting-Started-First-Launch) for details.

---

## Outputs

All output columns are read-only and recalculated automatically.

| Result | Description | Unit |
|---|---|---|
| Surface area | Lateral surface area of the bare duct segment | m² |
| Sheet thickness | Duct wall thickness, selected from the material library based on the maximum dimension | mm |
| Weight density | Mass per unit area of the duct sheet (kg/m²), from the library | kg/m² |
| Insulation surface | Outer surface of the insulation layer (accounting for the added thickness on all sides) | m² |
| Finishing surface | Outer surface of the finishing layer (over insulation if present, otherwise over the bare duct) | m² |
| Total weight | Weight of the bare duct segment = Surface area × Weight density | kg |

---

## Summary bar

A live summary bar appears at the bottom of the table as soon as at least one row contains valid data:

| Label | Description |
|---|---|
| **Ducts: X.XX m²** | Sum of all duct surface areas in the table |
| **Insulation: X.XX m²** | Sum of all insulation surfaces for rows where Insulation = Yes |
| **Total weight: X.XX kg** | Sum of all duct total weights |
| **Selection: X.XX** | Partial sum of the selected cells; visible only when a single numeric column is selected across one or more rows |

---

## Total report

Clicking **Total** opens a side panel with a structured HTML report:

- **Summary** — total duct surface (m²) and total duct weight (kg) across all rows.
- **Ducts** — segments grouped by Type (Rectangular first, then Circular) → Material → Dimensions; each group shows surface (m²), total length (m), unit weight (kg/m²), and total weight (kg).
- **Insulation** — rows with insulation enabled, grouped by Type → Material → Thickness → Dimensions; each group shows surface (m²) and total length (m).
- **Finishing** — rows with finishing enabled, grouped by Type → Material → Dimensions; each group shows surface (m²) and total length (m).

Segment names entered in the **Name** column appear in each group to trace individual rows back to the takeoff list.

---

## Practical tips

- **Sheet thickness is automatic** — MECHA picks the correct thickness bracket from the library based on the largest dimension (Dim A vs Dim B for rectangular, or Dim A for circular). You do not need to look it up manually.
- **Name your rows** — even a short label (e.g., "Supply main", "Branch 3") makes the Total report much easier to read when the table has many rows.
- **Insulation surface is the outer surface** — it is calculated on the outside of the duct plus the insulation thickness on all sides, so it already accounts for the overlap at corners of rectangular ducts.
- **Finishing stacks on top of insulation** — if both Insulation and Finishing are enabled, MECHA adds the finishing thickness on top of the insulation layer, so the finishing surface is slightly larger than the insulation surface.
- **Editing the libraries** — sheet weight values, insulation products, and finishing materials can all be customised in the respective JSON library files. Changes take effect the next time you open the module.
- **The report is not exported automatically** — to save the report, copy the text from the side panel or use your operating system's print/save function on the window.

---

> 🔍 **Theory panel not yet implemented for this module.**

---

*[← Back to Home](Home)*
