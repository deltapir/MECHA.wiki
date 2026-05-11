# Piping Bill of Quantities — Fluids

> **Bundle:** 💧 Fluids

> ℹ️ This page has been updated to match MECHA version `0.2.5`.

Builds a structured piping takeoff table: each row represents a pipe segment and MECHA automatically calculates water weight, pipe weight, insulation surface, and finishing surface. A grouped summary report is generated on demand.

---

## Contents

- [Piping Bill of Quantities — Fluids](#piping-bill-of-quantities--fluids)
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

The **Piping Bill of Quantities** module builds a row-by-row takeoff of all pipe segments in a project. For each segment the user selects the pipe material and nominal diameter (DN) and enters the length; MECHA automatically reads the inner diameter, outer diameter, and linear mass from the built-in piping library and computes water fill weight and pipe weight.

Optional insulation and finishing layers can be activated per row. When insulation is enabled, MECHA computes the outer surface of the insulation wrapping around the pipe (including the added thickness on both sides); when finishing is enabled, the same surface is propagated to the finishing layer.

Clicking **Total** produces a grouped HTML report that aggregates weights and surfaces by material and DN — ready to review or copy into a project document.

---

## When to use it

- When preparing the bill of materials for a piping tender or as-built document
- To calculate the water volume in a piping network in order to calculate the volume of the expansion vessels
- To estimate the total pipe weight and water fill for a hydraulic network
- To compute insulation quantities (m²) for a contractor supply order
- To verify that estimated material quantities are consistent with the hydraulic sizing performed in the Fluid Piping module

---

## Workflow

1. Open MECHA and click **Bill of Quantities** on the splash screen under the **Fluids** group.
2. The module opens with one empty row already set up.
3. For each pipe segment, fill in the row fields from left to right:
   - Enter an optional **Name** to identify the segment.
   - Select the **Piping Material** from the dropdown (customizable — see [Libraries](Getting-Started-First-Launch)).
   - Select the **DN** from the dropdown; the list updates automatically based on the chosen material.
   - **Inner Diameter** and **Outer Diameter** are filled automatically (read-only).
   - Enter the **Length Tub.** in metres.
4. To add insulation to a row, set **Insulation** to **Yes**, then select the **Insulation Material** and enter the **Insulation Thickness** (mm). The **Total Insulation** surface and **Total Diameter** are recalculated immediately.
5. To add a finishing layer to a row, set **Finishing** to **Yes**, then select the **Material Finishing**. The **Total Finishing** surface mirrors the insulation surface.
6. **Water Weight**, **Piping Weight**, and **Total Weight** are recalculated automatically on every change.
7. Click **Add** to append a new empty row. You can also press **Tab** at the last editable column of the last row to add a new row automatically.
8. To delete one or more rows, select them and click **Remove**. If only one row remains it is cleared rather than deleted.
9. Monitor the running totals in the **summary bar** at the bottom of the table.
10. Click **Total** to generate the detailed grouped report, which opens in the side panel.

---

## Inputs

| Field | Description | Unit | Notes |
|---|---|---|---|
| Name | Label for the pipe segment | — | Optional; appears in the Total report to trace each row |
| Piping Material | Pipe material and series | — | From `piping.json` library; see list below |
| DN | Nominal diameter | — | Dropdown updated based on selected material |
| Inner Diameter | Internal pipe diameter | mm | Read-only; from `piping.json` |
| Outer Diameter | External pipe diameter | mm | Read-only; from `piping.json` |
| Length Tub. | Length of the pipe segment | m | |
| Insulation | Enable insulation layer | — | Yes / No; enables the next two fields |
| Insulation Material | Insulation product | — | From `insulation.json` library; enabled when Insulation = Yes |
| Insulation Thickness | Thickness of the insulation layer | mm | Enabled when Insulation = Yes |
| Finishing | Enable external finishing layer | — | Yes / No; enables the next field |
| Material Finishing | Finishing product | — | From `finishing.json` library; enabled when Finishing = Yes |

### Available materials

**Pipe materials** included by default in MECHA (from `piping.json`):

| Material | Notes |
|---|---|
| Steel UNI EN 10255, light series | Black welded steel, thin wall; DN10–DN100 |
| Steel UNI EN 10255, medium series | Black welded steel, standard wall; DN10–DN100 |
| Steel UNI EN 10255, heavy series | Black welded steel, thick wall; DN10–DN100 |
| Galvanized steel EN 10255 | Hot-dip galvanized welded steel; DN10–DN100 |
| Copper | Soft copper tube; DN15–DN20 |

**Insulation materials** included by default in MECHA (from `insulation.json`):

| Material | Notes |
|---|---|
| Rock wool | Temperature range −50 °C to +250 °C |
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
| Inner Diameter | Internal bore of the selected pipe, from library | mm |
| Outer Diameter | External diameter of the selected pipe, from library | mm |
| Total Diameter | Outer diameter including the insulation layer (if active) | mm |
| Total Insulation | Lateral surface of the insulation layer around the pipe | m² |
| Total Finishing | Lateral surface of the finishing layer (equals insulation surface) | m² |
| Water Weight | Weight of water filling the pipe bore over the given length | kg |
| Piping Weight | Weight of the bare pipe segment = linear mass (kg/m) × length | kg |
| Total Weight | Sum of Water Weight and Piping Weight | kg |

---

## Summary bar

A live summary bar appears at the bottom of the table as soon as at least one row contains valid data:

| Label | Description |
|---|---|
| **Water: X.XX kg** | Sum of all water weights in the table |
| **Pipes: X.XX kg** | Sum of all pipe weights in the table |
| **Total: X.XX kg** | Sum of all Total Weight values in the table |
| **Selection: X.XX** | Partial sum of the currently selected cells; visible only when a single numeric column (Water Weight, Piping Weight, Total Weight, Total Insulation, or Total Finishing) is selected across one or more rows |

---

## Total report

Clicking **Total** opens a side panel with a structured HTML report:

- **Summary** — water volume (m³), total water weight (kg), and overall total weight (pipes + water) across all rows.
- **Piping** — pipe weight (kg) and total weight (pipes + water) per material; each material is further broken down by DN, showing pipe weight (kg), total weight (kg), and total length (m). Segment names entered in the **Name** column appear next to the DN to trace individual rows.
- **Insulation** — rows with insulation enabled, grouped by material → thickness → DN; each entry shows surface (m²) and total length (m).
- **Finishing** — rows with finishing enabled, grouped by material → DN; each entry shows surface (m²) and total length (m).

---

## Practical tips

- **Inner and outer diameters are automatic** — selecting a material and DN instantly fills the diameter cells from the library. You do not need to look up cross-section data manually.
- **Name your rows** — even a short label (e.g., "Supply main", "Return branch 2") makes the Total report much easier to read when the table has many rows.
- **Insulation surface uses the outer surface** — it is calculated on the outside of the pipe plus the insulation thickness on both sides, so the surface is larger than the bare pipe lateral area.
- **Finishing surface equals insulation surface** — when both Insulation and Finishing are active, MECHA copies the insulation surface to the finishing column. If you need a different finishing geometry, adjust the insulation thickness accordingly.
- **Tab key shortcuts** — pressing Tab moves between editable columns within a row. Pressing Tab on the last editable column of the last row automatically appends a new row.
- **Editing the libraries** — pipe dimensions, insulation products, and finishing materials can all be customised in the respective JSON library files. Changes take effect the next time you open the module.
- **The report is not exported automatically** — to save the report, copy the HTML content from the side panel or use your operating system's print/save function on the window.

---

> 🔍 **Theory panel not yet implemented for this module.**

---

*[← Back to Home](Home)*
