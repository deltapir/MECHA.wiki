# Reports — Core Concepts

> Section: **Core Concepts**

> ℹ️ This page has been updated to match MECHA version `0.3.0.1-beta`.

Every calculation window can export its results to a PDF calculation report, ready to be attached to a design document. This page explains how to export a report, what each option does and what the PDF contains.

---

## Contents

- [Reports — Core Concepts](#reports--core-concepts)
  - [Contents](#contents)
  - [Purpose](#purpose)
  - [When to use it](#when-to-use-it)
  - [Before you start: firm and client data](#before-you-start-firm-and-client-data)
  - [Workflow](#workflow)
    - [Exporting a single calculation](#exporting-a-single-calculation)
    - [Exporting the whole module](#exporting-the-whole-module)
  - [Export report window](#export-report-window)
    - [Content](#content)
    - [Document fields](#document-fields)
    - [Report title](#report-title)
    - [Advanced options](#advanced-options)
    - [Destination](#destination)
  - [What the PDF contains](#what-the-pdf-contains)
    - [Cover page](#cover-page)
    - [Page header and footer](#page-header-and-footer)
    - [Chapter 1 — Results](#chapter-1--results)
    - [Chapter 2 — Theory and calculation procedure](#chapter-2--theory-and-calculation-procedure)
  - [Report templates](#report-templates)
  - [Table columns](#table-columns)
  - [Beta and report levels](#beta-and-report-levels)
  - [Messages you may see](#messages-you-may-see)
  - [Practical tips](#practical-tips)

---

## Purpose

The report export turns the calculations of a window into an archival PDF file (PDF/A-1b), with a cover page, the results tables and, where available, the theory of the module. The header carries your design firm and your client, the cover carries the job data and the document fields (code, revision, prepared / checked / approved by).

The report is available in these windows, through **Menu → Export...**:

- 💧 Hydronics: [Fluid Piping](Bundles-Hydronics-Piping), [Hydronic Networks](Bundles-Hydronics-Networks), [Plant Equipment](Bundles-Hydronics-PlantEquipment), [Bill of Quantities](Bundles-Hydronics-BillOfQuantities)
- 🌡️ HVAC: [Ductwork](Bundles-HVAC-Ductworks), [Psychrometrics](Bundles-HVAC-Psychrometrics), [Carrier Diagram](Bundles-HVAC-CarrierDiagram), [Duct Bill of Quantities](Bundles-HVAC-BillOfQuantities)
- ♨️ Steam and Condensate: [Steam Piping](Bundles-Steam-Piping), [Condensate and Flash Steam Piping](Bundles-Steam-Condensate), [Steam Tables](Bundles-Steam-SteamTables)
- ⚡ Compressed Gases: [Compressed Gas Piping](Bundles-CompressedGases-Piping)

---

## When to use it

- To attach a calculation report to a design document, a permit file or a tender.
- To keep a dated, revisioned record of a calculation inside a job.
- To share results with a colleague or a client who does not use MECHA.

---

## Before you start: firm and client data

The report header is filled from two places. Set them once, before the first export:

| Data | Where | Notes |
|---|---|---|
| Firm name, address, VAT number, contacts, firm logo | **Edit → Settings**, page **Design firm** | These data apply to every report, in any project |
| Client, address, client VAT no., client e-mail, order name, order number, client logo | **Menu → Project Manager**, group **File and Project Information** | Saved in the project file — see [Projects](Concepts-Projects) |

<!-- ![Design firm page in Settings](images/Concepts-Reports-7.png) -->

The **Designer** and **Project phase** fields of the project are not printed in the report: they stay only in the project file.

---

## Workflow

### Exporting a single calculation

1. Run the calculation in the window (or select a row in its table of calculations).
2. Open **Menu → Export...**: the **Export report** window opens.
3. In **Scope** choose **Selected calculation**. The bottom of the window tells you what will be exported: *"The on-screen calculation will be exported."* or *"The table row will be exported: …"*.
4. Choose **Content** (**Results only** or **Results and theory**) and the **Results format** (**A4 landscape** or **A3 landscape**).
5. Fill in the **Document fields** (code, prepared / checked / approved by, revision, document date).
6. Check the **Folder** and the **File name**, choose what to do **When finished**, then click **Export**.

### Exporting the whole module

1. Make sure the table of calculations of the window contains all the rows you need.
2. Open **Menu → Export...** and choose **Scope → Whole module**: all the calculations of the table go into the report.
3. For the bills of quantities, *Whole module* exports the whole takeoff table with its totals; *Selected calculation* exports a single row.
4. Continue as in the previous scenario and click **Export**.

<!-- ![Export report window](images/Concepts-Reports-1.png) -->

---

## Export report window

The window is laid out in four groups, in this order.

### Content

| Field | Description | Notes |
|---|---|---|
| Format | File format to create | Only **PDF** for now |
| Scope | Calculations to include in the report | **Selected calculation** or **Whole module**. *Whole module* is available only when the table contains calculations |
| Content | Parts of the calculation to include in the report | **Results only** or **Results and theory**. *Results and theory* is disabled when the module has no theory page in the report language ("The theory of this module is not available yet.") |
| Results format | Page format of the results | **A4 landscape** or **A3 landscape**. Cover and theory are always A4 portrait; A3 gives more room to wide tables |

### Document fields

| Field | Description | Notes |
|---|---|---|
| Document code | Document code, following the firm's convention | Shown on the cover |
| Prepared by | Name of the person who prepared the document | Shown on the cover |
| Checked by | Name of the person who checked the document | Shown on the cover |
| Approved by | Name of the person who approved the document | Shown on the cover |
| Revision | Document revision, for example 00, 01, A | Shown on the cover and in the header of every page |
| Document date | Date shown on the cover and in the headers | Today's date is proposed each time; it is not remembered |

Document code, Prepared / Checked / Approved by and Revision are **saved in the project** when you export. If the project already has a file, MECHA writes it straight away; if the project has other unsaved changes, it first asks *"The project contains other unsaved changes: they will be saved too. Continue?"*.

Below the group, a note reminds you that firm data and logo are set in **Settings → Design firm** and the client logo in **Project Manager**.

### Report title

| Field | Description | Notes |
|---|---|---|
| Report title | Title shown in the report | If left empty, the module title is used |

### Advanced options

| Field | Description | Notes |
|---|---|---|
| Report language | Report language, independent of the interface language | **Italiano** or **English** |
| Report template | Template with the report settings to apply | **No template**, or one of your saved templates. **Manage templates...** opens the [Report templates](#report-templates) window |
| Table columns | Chooses which columns to show in the tables and in the report | **Choose...** opens the [Table columns](#table-columns) window. Shown only in windows with a customizable table |

### Destination

| Field | Description | Notes |
|---|---|---|
| Folder | Folder in which to create the file | **Browse...** to choose it; the last folder used is remembered |
| File name | Name of the file to create, without extension | `Report` by default; `.pdf` is added automatically |
| When finished | Action to perform when the export is finished | **Open the file**, **Open the folder** or **Do nothing** |

Click **Export** to create the file; the result (*"Report exported. File: …"*) appears at the bottom of the window and **Cancel** becomes **Close**. If the file already exists, MECHA asks whether to replace it.

---

## What the PDF contains

### Cover page

The cover is always **A4 portrait** and contains:

- the full header, with the **Design firm** on the left and the **Client** on the right (name, address, VAT, e-mail or contacts, logo);
- the kind of document (*Calculation report*) and the report title;
- a grid with the job data: **Project name**, **Project code**, **Client**, **Date**, **Revision**, **Prepared by**, **Checked by** and, if filled in, **Document code** and **Approved by**;
- the **Contents** of the report.

> ℹ️ In the report the order name and order number of [Project Manager](Concepts-Projects) are printed as *Project name* and *Project code*. If the order name is empty, the project name is used.

<!-- ![Report cover page](images/Concepts-Reports-2.png) -->

### Page header and footer

The inner pages have a compact header: firm and client (with their logos) at the sides, the project name in the centre and, below it, project code, revision and document date.

The footer of every page contains:

- **Notes and limitations.** *"The results are generated by MECHA as a calculation aid and must be checked by the professional who is responsible for them. Terms of use and limitations of liability are those of the End User License Agreement (EULA), §§ 1, 2 and 5."*
- **MECHA** version and **Module** name, with **Page N of M** on the right;
- **Exported on** date and time.

### Chapter 1 — Results

The results are printed in the chosen **Results format** (A4 or A3 landscape), one table per calculation or one table for the whole module.

In the [Ductwork](Bundles-HVAC-Ductworks) report the table has column groups (**Identification**, **Input data**, **Results**), input columns on a grey background, a numbered caption (*Table 1 – …*) and a **Symbols.** legend under the table. The other modules use a simpler table.

If a table does not fit the page width it is split, and MECHA warns you: *"A table does not fit the page width and has been split: try the A3 format."*

<!-- ![Results page in A3 landscape](images/Concepts-Reports-3.png) -->

### Chapter 2 — Theory and calculation procedure

With **Content → Results and theory** the report adds a chapter, always in **A4 portrait**, taken from the theory pages of the module:

| Section | Content |
|---|---|
| 2.1 Introduction and assumptions | Scope of the method and working assumptions |
| 2.2 Calculation procedure | The steps followed by the calculation |
| 2.3 Formulas | The formulas, in numbered boxes |
| 2.4 Glossary | The symbols, in two columns |
| 2.5 References | The bibliographic sources |

Today the theory is available for Plant Equipment, Compressed Gas Piping, Steam Piping, Condensate and Flash Steam Piping and Steam Tables. For the other modules *Results and theory* is disabled.

<!-- ![Theory chapter](images/Concepts-Reports-4.png) -->

---

## Report templates

A template stores the header and content choices you use most often, so you do not set them again at each export. Open it with **Manage templates...** in the Export report window.

| Field | Description | Notes |
|---|---|---|
| Template | Template to edit | — |
| Name | Template name | One line, limited length |
| Fields shown in the header | **Firm logo**, **Client logo**, **Firm data**, **Job data**, **Document code**, **Prepared by**, **Checked by**, **Approved by** | Clearing *Job data* also hides the client name, address, VAT and e-mail |
| Content | Parts of the calculation to include in the report | **Results only** or **Results and theory** |
| Report language | Report language, independent of the interface language | — |

Buttons: **Save**, **Delete**, **Import from file...**, **Export to file...**, **Close**. Templates are exchanged as `.mtr` files (*MECHA report template*), so you can share them with colleagues. You can save up to 50 templates.

If a template includes the theory but the module has none, MECHA tells you that the report will contain only the results.

<!-- ![Report templates window](images/Concepts-Reports-5.png) -->

---

## Table columns

In windows with a customizable table (for example [Ductwork](Bundles-HVAC-Ductworks)) you can choose which columns to show. Open the window from **Edit → Table columns...** or from **Table columns → Choose...** in Export report.

| Field | Description | Notes |
|---|---|---|
| Table | Table whose columns to choose | — |
| Column list | Tick the columns to show | The column that identifies the row always stays visible |

Buttons: **Restore defaults**, **Cancel**, **Apply**. The chosen columns apply to the on-screen table and to the report, and are saved in the project.

Every calculation table can also be copied: right click → **Copy table**, or **Ctrl+C** on the selected cells, then paste into Excel or Word.

<!-- ![Table columns window](images/Concepts-Reports-6.png) -->

---

## Beta and report levels

> ⚠️ Report export is a beta feature: every PDF carries a diagonal **MECHA BETA** watermark, whatever your license. See [License & Beta](Getting-Started-License).

In the current beta version all options are available, and the Export report window says so (*"Beta version: all options are available and the report carries the BETA watermark."*).

The options **Report language**, **Report template**, **Table columns** and the **Document fields** belong to the *advanced report level*. Without it these controls are disabled, the report uses the interface language, logos and document fields (revision included) are not printed.

---

## Messages you may see

| Message | What it means |
|---|---|
| No valid calculation to export. | The window has no valid result for the chosen scope: run the calculation, or select a row |
| Enter a full folder and a valid file name. | The Folder or File name field is empty or not valid |
| The file already exists. Do you want to replace it? | A file with the same name is already in the folder |
| A document field contains characters that are not allowed, such as a tab. | Remove the special character from the Document fields |
| The report was created, but it could not be opened. | The PDF is saved; open it from the folder |
| The theory of this module is not available yet. | *Results and theory* is disabled for this module or language |
| A table does not fit the page width and has been split: try the A3 format. | Switch **Results format** to **A3 landscape** or hide some columns |
| Some formulas could not be typeset and appear as plain text. | One or more formulas of the theory chapter are printed as text |

---

## Practical tips

- **Set the Design firm once** — firm data and logo are reused by every report of every project.
- **Save the project first** — document fields and revision are saved in the project file, so the next export proposes them again.
- **Change the revision, not the file** — when you reissue a calculation, increase **Revision** and keep the same Document code.
- **Check the date** — **Document date** always proposes today: change it if the document must carry another date.
- **Too many columns?** Use **A3 landscape**, or hide the columns you do not need with **Table columns**.
- **Same layout for the whole team** — save a template and share the `.mtr` file with your colleagues.
- **Always verify** — the report is a calculation aid: the professional who signs it remains responsible for the results (EULA §§ 1 and 5).

---

> 🔍 **For the underlying theory**
> The theory printed in Chapter 2 comes from the green **Theory** button of each calculation module.

---

*[← Back to Home](Home)*
