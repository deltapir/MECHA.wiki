# Projects — Core Concepts

> Section: **Core Concepts**

> ℹ️ This page has been updated to match MECHA version `0.5.0`.

MECHA keeps all the calculations of a job in a single project file (`.mecha`). This page explains how projects are created, saved and reopened, and how to use the **Project Management** window to review and edit what a project contains.

---

## Contents

- [Projects — Core Concepts](#projects--core-concepts)
  - [Contents](#contents)
  - [Purpose](#purpose)
  - [When to use it](#when-to-use-it)
  - [Workflow](#workflow)
    - [Starting a new job](#starting-a-new-job)
    - [Reopening a job](#reopening-a-job)
    - [Filling in the project information](#filling-in-the-project-information)
  - [Project menu](#project-menu)
  - [Saving calculations to the project](#saving-calculations-to-the-project)
  - [Project Management window](#project-management-window)
    - [File and Project Information](#file-and-project-information)
    - [Used Modules](#used-modules)
    - [Details](#details)
  - [Automatic save, lock and integrity check](#automatic-save-lock-and-integrity-check)
  - [Projects created with a newer MECHA version](#projects-created-with-a-newer-mecha-version)
  - [Messages you may see](#messages-you-may-see)
  - [Practical tips](#practical-tips)

---

## Purpose

A project collects, in one `.mecha` file:

- the calculations saved from each calculation window;
- the project information (client, order, designer, phase, notes) and the client logo;
- the report data: document code, prepared / checked / approved by, revision — see [Reports](Concepts-Reports);
- the table columns you have chosen.

The data of your design firm are **not** in the project: they are set once in **Edit → Settings → Design firm** and apply to every project.

The current file format is **1.2**: it adds the client VAT number and e-mail and the document revision. Projects saved with older versions open normally.

---

## When to use it

- At the start of each job, to keep all its calculations together.
- Before exporting a report, so that client data, order data and document fields are printed in the header.
- To check, months later, which calculations a job contains and when they were last saved.

---

## Workflow

### Starting a new job

1. When MECHA starts, a project is already open: it is a **temporary project**, kept in memory until you save it. The calculation windows can save into it straight away.
2. Work in the calculation windows and use **Save to Project** in their menu.
3. The first time you save, MECHA asks where to create the file (**Save Project As**, *MECHA Projects (\*.mecha)*). After that it saves directly into the same file.
4. To start another job, use **Menu → New Project** (Ctrl+N).

### Reopening a job

1. Use **Menu → Open Project** and choose the `.mecha` file, or pick it from **Menu → Recent Files** (the last 10 projects).
2. If calculation windows are open, each of them first asks whether to save its unsaved calculations; then MECHA asks about the unsaved changes of the current project. Choosing *Cancel* leaves everything as it was.
3. The open windows reload with the data of the new project.

### Filling in the project information

1. Open **Menu → Project Manager**: the **Project Management** window opens on the current project.
2. Fill in the fields of **File and Project Information** (client, VAT number, e-mail, address, order name and number, designer, phase, notes) and, if you want, load the client logo.
3. Click **Save Project Data** and confirm: the information is written to the project file at once. If the project has not been saved yet, MECHA asks where to save it (**Save Project As**). You can also fill in the fields before the project has a file: until it is saved, **File name** shows *(not yet saved)*.

![Project Management window](images/Concepts-Projects-1.png)

*Project Management window on the example project Office-Building.mecha: project information filled in, the two modules used (piping and ductwork) in Used Modules, and the elements of the selected module in Details.*

---

## Project menu

The project commands are in the **Menu** of the main window:

| Command | What it does |
|---|---|
| Open Project | Opens a `.mecha` file (Ctrl+O) |
| New Project | Starts a new temporary project (Ctrl+N) |
| Save | Saves the project; the first time it asks where (Save Project As) (Ctrl+S) |
| Save As | Saves the project in a new file, which becomes the active one (Ctrl+Shift+S) |
| Project Manager | Opens the Project Management window |
| Recent Files | The last projects opened; *(no recent projects)* if the list is empty |
| Close Project | Closes the project; a new temporary project is opened at once |

The title of the windows shows the project name; a `*` means there are unsaved changes.

![Project menu in the main window](images/Concepts-Projects-2.png)

*The project commands in the Menu of the main window.*

---

## Saving calculations to the project

Each calculation window has **Save to Project** in its menu. It stores the calculations of that window in the project; if the project has no file yet, MECHA asks where to save it.

When you close a calculation window with unsaved results, MECHA asks whether to save them to the project. The same happens for every open window when you close MECHA or choose New Project, Open Project, a recent file or Close Project.

---

## Project Management window

At the top: **Open the .mecha file...** opens a project, **Reload** rereads the file from disk, and the path field shows the open file (*No files open* if none). **Info → Online Wiki** opens this page in your browser.

Before **Open the .mecha file...** and **Reload** do anything, MECHA asks, in this order:

1. about the unsaved project information of this window, if any (see [File and Project Information](#file-and-project-information));
2. about the calculation windows that are open: each one asks whether to save its unsaved calculations to the project;
3. for **Open the .mecha file...**: whether to save the unsaved changes of the project (Save / Discard / Cancel). For **Reload**: only if the project has unsaved changes, a confirmation that they will be lost.

Choosing *Cancel* (or answering *No* to the confirmation) at any step stops the operation and leaves everything as it was. **Reload** is available only when the project already has a file; a temporary project that has never been saved cannot be reloaded.

### File and Project Information

| Field | Description | Notes |
|---|---|---|
| Project Name | Name of the project. If the project has no name of its own, once it is saved MECHA shows the file name without `.mecha` | Read only |
| File name | Name of the `.mecha` file | Read only. Shows *(not yet saved)* while the project has no file |
| File format version | Version of the file format | Read only (1.2 for files saved by this version) |
| MECHA version | Version of MECHA that saved the file | Read only |
| Created on | Date and time of creation, including time zone | Read only |
| Last saved | Date and time of the last save, including time zone | Read only |
| Client | Client name | Printed in the report header |
| Client VAT no. | Client VAT number, shown in the report header | New in file format 1.2 |
| Client e-mail | Client e-mail address, shown in the report header | New in file format 1.2 |
| Address | Address | Printed under the client in the report header |
| Order Name | Name of the job | Printed in the report as *Project name* |
| Order Number | Code of the job | Printed in the report as *Project code* |
| Designer | Designer | Stays only in the project file: not printed in the report |
| Project phase | Phase of the project | *Not specified* by default. The available stages can be customized in the settings (**Settings → Project Phases**). Stays only in the project file |
| Client logo | Loads a PNG, JPG or SVG image, up to 2 MB | **Load...** / **Remove** |
| Notes | Free notes | Stays only in the project file |

Buttons: **Discard Changes** discards the unsaved changes to the project data; **Save Project Data** saves them to the file (confirmation required). The data are written to the file immediately; if the project has no file yet, MECHA asks where to save it. If the project has other unsaved changes (for example calculations saved to the project but not yet written to the file), MECHA tells you in the confirmation that they will be saved too.

If you have edited the project information and you close the window, or use **Open the .mecha file...** or **Reload**, the **Unsaved changes** message asks what to do with it:

| Button | What it does |
|---|---|
| Save | Writes the information to the project file (asking where, if the project has no file yet) and then continues with what you were doing. If the data are not valid or the save is cancelled or fails, what you were doing is cancelled too |
| Discard Changes | Throws away your edits, restores the saved values and continues |
| Continue editing | Cancels what you were doing and goes back to the window with your edits still in place |

### Used Modules

The left part lists what the project contains, as a tree **Module / Element / Calculation**, with the **Last Save** date of each entry.

- Type in **Search for a module, element, or calculation...** to filter the list.
- The line under the tree counts modules, elements and calculations.
- Module names in the tree are the names of the calculation windows (for example *Psychrometrics*, *Air Handling Unit*, *Fluid Piping*, *Steam Tables*), followed by the number of elements in brackets. Under each module are its saved elements, and under each element its calculations.
- **Delete Selection** deletes the selected module, element or calculation from the file, after confirmation (the default answer is *No*). The deletion is written to the file immediately: if the project has no file yet MECHA asks where to save it, and any other unsaved changes of the project are saved at the same time (the confirmation says so). If the window of that module is open it will refresh, and the calculations not saved to the project will be lost. Deleting the last calculation of an element also deletes the element. If the project cannot be written, a message in the status bar tells you to save from the main window.

> ⚠️ **Delete Selection** deletes data from the file and cannot be undone.

### Details

The right part shows the selected entry:

- a **module**: saved items, first creation and last save, and the table of its elements (**Element**, **Created on**, **Last Save**);
- an **element** or a **calculation**: name, creation and last save dates, and the **Saved data** tab with every value saved in the file (input data and results), as **Field / Value**. A calculation is shown with the name stored in its data, if any, otherwise it is numbered.

**Double-click** a row of the table of a module to select that element in the tree on the left and show its details. It does **not** open the calculation window of that module.

---

## Automatic save, lock and integrity check

- **Automatic save** — every 5 minutes, if there are unsaved changes, MECHA writes a copy next to the project file (`<file>.mecha.autosave`); a temporary project not yet saved is copied to a temporary folder. At start-up, if it finds an autosave more recent than the last project, it tells you (*Automatic recovery available*): open the project and check the content of the `.autosave` file.
- **Lock** — while a project is open, MECHA marks it as in use. If you open a project already open in another MECHA session, the *Project locked* message shows who is using it and asks whether to force the unlock and open it anyway.
- **Integrity Check** — every file contains a checksum. If it does not match (the file was edited outside MECHA or is damaged), MECHA warns you and asks whether to open it anyway.

---

## Projects created with a newer MECHA version

If you open a file created by a newer version of MECHA, you can view it, but MECHA does not overwrite the original file, so that no data are lost: use **Save As** to keep your changes in a copy.

> ⚠️ Do not open and re-save with MECHA 0.2.9 or older a project saved with MECHA 0.5.0: those versions do not know the new data and would drop logos, document fields and column choices. Keep a copy if you need to go back.

---

## Messages you may see

Messages are identified by their title.

| Message title | Meaning and what to do |
|---|---|
| Unsaved changes | Shown by the Project Management window when you have edited the project information (Save / Discard Changes / Continue editing, see above), or by **Open the .mecha file...** when the project has unsaved changes (Save / Discard / Cancel) |
| Save Project Information | Confirmation before the project information is written to the file. Answer *Yes* to save |
| Invalid data | One of the project information fields has a value that cannot be saved; correct it and try again |
| Reload | Asks you to confirm that the unsaved changes of the project will be lost when the file is reread |
| Save Project As | The file dialog that appears when the project has no file yet and something has to be written |
| Save failed | The project could not be written to the file; the message explains why |
| Integrity Check | The file checksum does not match: it was edited outside MECHA or is damaged. MECHA asks whether to open it anyway |
| Project locked | The project is open in another MECHA session; you can force the unlock and open it anyway |
| Failed to open | The file could not be opened; the message explains why |

The confirmation that appears before **Delete Selection** deletes a module, an element or a calculation is described in [Used Modules](#used-modules).

---

## Practical tips

- **Save early** — save the temporary project as soon as you start a job: from then on every *Save to Project* writes directly into the file.
- **One project per job** — keep all the calculations of a job in the same `.mecha` file, so that the reports share the same client and order data.
- **Fill in the client data before exporting** — client, VAT number, e-mail and logo go into the header of every report.
- **Use the Saved data tab** to check exactly which values a calculation stored, without opening its window.
- **Back up** — the `.mecha` file is a single file: copy it together with your other job documents.

---

*[← Back to Home](Home)*
