<p align="center">
  <img src="https://efflexion.com/assets/img/efflexion-logo.png" width="220">
</p>

<p align="center">
Operational spreadsheet consulting for small businesses
</p>

# Spreadsheet Model Structure Guide

A practical guide for structuring spreadsheet models so they remain reliable, understandable, and maintainable over time.

Many operational spreadsheets begin as quick tools and gradually evolve into business-critical models.

Without clear structure, these files often become fragile and difficult to maintain.

This guide outlines simple principles for designing spreadsheet models that remain stable as complexity grows.

---

## Core principle

Separate spreadsheets into three logical layers:

• Inputs  
• Calculations  
• Outputs

This structure makes models easier to understand, audit, and maintain.

---

## 1. Input layer

All manual inputs should live in clearly defined input sheets.

Typical examples include:

• assumptions  
• parameters  
• imported source data  
• user inputs

Benefits:

• prevents accidental overwriting of formulas  
• makes assumptions visible  
• simplifies model review

---

## 2. Calculation layer

Calculation sheets perform the transformations and logic that power the model.

Best practices:

• avoid mixing calculations with inputs  
• break complex logic into steps  
• use consistent column structures  
• avoid deeply nested formulas where possible

A clear calculation layer improves transparency and debugging.

---

## 3. Output layer

Outputs present results in a format suitable for reporting or decision-making.

Examples include:

• summary tables  
• dashboards  
• reporting sheets  
• charts

Outputs should reference calculation sheets rather than performing heavy logic themselves.

---

## Additional structural principles

### Consistent layout

Use predictable row and column structures across sheets.

This makes formulas easier to read and maintain.

---

### Avoid hard-coded values in formulas

Hard-coded values reduce transparency.

Use input cells instead.

---

### Use clear sheet naming

Example:
Inputs_Assumptions
Calc_Revenue
Output_Summary

## Why structure matters

Poorly structured spreadsheet models often lead to:

• hidden logic errors  
• difficult handovers between team members  
• slow updates and maintenance  
• reduced confidence in results

Clear structure improves reliability and trust in the model.

---
