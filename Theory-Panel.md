# Theory Panel

> ℹ️ This page has been updated to match MECHA version `0.2.4`.

> Section: **Core Concepts**

Every calculation module in MECHA includes a built-in Theory & Bibliography panel that documents the formulas, assumptions, and sources behind each result.

## Contents

- [Theory Panel](#theory-panel)
  - [Contents](#contents)
  - [The theory button](#the-theory-button)
  - [What the theory panel is for](#what-the-theory-panel-is-for)
  - [Available offline](#available-offline)
  - [Structure of a theory page](#structure-of-a-theory-page)
    - [Overview](#overview)
    - [Formulas](#formulas)
    - [Sources and bibliography](#sources-and-bibliography)
    - [Glossary](#glossary)

---

## The theory button

Every module that has a theory panel exposes a **green Theory button**.
The button is visually identical across all modules — same colour, same icon — so you can always easily find it regardless of which module you are using.

Clicking the button **toggles the theory panel open or closed**.

![Theory button](images/theory-button.svg)

---

## What the theory panel is for

The theory panel answers the question *"where does this result come from?"* without requiring you to leave the application or consult external documentation.

It is designed to serve two roles simultaneously:

**For the engineer doing the calculation**
- Verify that the formula being used matches the method required by the project specification or the applicable norm
- Check validity ranges and working assumptions before trusting a result
- Identify the bibliographic source for inclusion in a design report or calculation note

**For anyone reviewing the work**
- Understand exactly which model and which equation produced a given output
- Trace every result back to a published, citable reference

---

## Available offline

Theory panels are bundled inside the MECHA installation.
They do **not** require an internet connection — the full content is available offline, including mathematical equations and all bibliographic references.

---

## Structure of a theory page

Every theory page follows the same minimum structure:

### Overview
A short description of what the module calculates, what the inputs are, and what outputs it produces. Includes the list of calculated quantities and the two (or more) calculation directions if applicable.

### Formulas
The complete set of equations used by the module, presented in the same sequence as the calculation flow. Each formula is:
- numbered for traceability
- written in standard mathematical notation (rendered via KaTeX)
- accompanied by a legend that defines every symbol, unit of measure, and sign convention

### Sources and bibliography
A list of the bibliographic references cited in the formulas section: standards, handbooks, and peer-reviewed papers where applicable.

### Glossary
A summary table listing all the variables found in the theory panel and used directly in the calculation module, including units of measurement and a brief description.

> ℹ️ **Note**
> Not every module has a theory panel yet. Panels are added progressively as modules reach their stable implementation. 

---

*[← Back to Home](Home)*
