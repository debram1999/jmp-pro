<h1 align="center">JMP Pro - Statistical Discovery and Predictive Modeling for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2ea44f?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><i>JMP Pro - design of experiments, predictive modeling, statistical analysis, data visualization</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="JMP Pro on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Open the Setup Guide</h2>

<p align="center">
  <a href="https://debram1999.github.io/jmp-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About JMP Pro

JMP Pro is statistical discovery software from JMP, a SAS company. It covers data analysis, visualization, custom design of experiments, and predictive modeling on Windows desktops, aimed at engineers, scientists, and analysts working with structured experimental and observational data.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 capable | Dedicated GPU, 2 GB VRAM |
| Storage | 3 GB free disk space | 10 GB free on SSD |
| Product-specific | JMP license and SAS profile | JMP Pro license with JSL scripting enabled |

## Recipes

### Recipe 1: Import a CSV and set column modeling types

Load a flat file and tell JMP which columns are continuous, nominal, or ordinal before analysis.

1. Choose File > Open, select the CSV, and click Open.
2. In the import wizard, confirm delimiter and header row, then click Next.
3. On the column settings page, set each column's Data Type and Modeling Type from the dropdowns.
4. Click Import to load the table into a data table window.

**Gotcha:** Modeling types set during import persist only for that session unless you save the table as a JMP file.

### Recipe 2: Build a custom DOE design
​
Create an optimal experimental design for multiple factors with constraints on the factor space.

1. Select DOE > Custom Design.
2. Add factors, set their ranges and types (continuous or categorical), then click Continue.
3. Add model terms and any factor constraints, then click Continue.
4. Set the number of runs, click Make Design, then Make Table.

**Gotcha:** Changing the random seed after Make Design regenerates a different run set, so lock the seed before collecting data.
​
### Recipe 3: Fit a predictive model with JMP Pro validation

Train and validate a model using a holdout or k-fold split rather than fitting on all rows.

1. Open the data table and choose Analyze > Predictive Modeling > Model Screening.
2. Select the Y response and the X predictors.
3. Set the validation method to Holdback or K Fold and pick the proportion.
4. Run the screening, then review the model comparison report and select the best performer.

**Gotcha:** With very small tables, k-fold validation can leave too few rows per fold, so use holdback instead.

### Recipe 4: Run a control chart on process data

Monitor a measurement over time against control limits.

1. Choose Analyze > Quality and Process > Control Chart > XBar.
2. Assign the process column to Process and the subgroup or time column to Sample Label.
3. Click OK and inspect the chart for out-of-control points.
4. Right-click the chart and choose Save Limits to store them in the table.

**Gotcha:** Saved limits apply to future data only if the column names match exactly when you rerun the chart.

### Recipe 5: Profile a fitted model with the Prediction Profiler

Explore how each predictor moves the predicted response across its range.

1. After fitting a model, open the red triangle menu and select Profiler.
2. Drag the vertical red lines on each predictor panel to change values.
3. Click the Desirability function to set target and limits per response.
4. Choose Maximize Desirability to find the best factor settings.

**Gotcha:** The profiler holds other predictors at their current values, so reset them to their means before comparing profiles.

### Recipe 6: Export a report to PowerPoint or PDF

Move finished analysis output into a presentation or document.

1. With the report window active, choose File > Save As.
2. Select PDF, RTF, or PowerPoint as the format.
3. Pick which report sections to include in the selection dialog.
4. Click Save and confirm the output opens correctly.

**Gotcha:** Interactive charts like the Profiler flatten to static images on export, so capture screenshots if you need the interactivity.

## FAQ

### How does JMP Pro differ from standard JMP?

JMP Pro adds advanced predictive modeling, model screening, additional DOE capabilities, and validation tooling on top of the standard JMP analysis and graphing features.

### Can I run JSL scripts from the command line on Windows?

Yes. Save the script as a .jsl file and pass it to the JMP executable with the /S flag, for example `jmp.exe /S "C:\scripts\run.jsl"`.

### What file formats can JMP Pro read and write?

JMP Pro reads CSV, Excel, SAS datasets, text, and its own .jmp table format, and writes .jmp, CSV, Excel, and PDF among others.

### Does JMP Pro support add-ins and custom menus?

Yes. Add-ins are packaged as .jmpaddin files and register custom menus, toolbars, and scripts when installed through the Add-In Manager.

## Notes

JMP and JMP Pro are registered trademarks of SAS Institute Inc. Windows is a trademark of Microsoft Corporation. Feature availability and menu layout can differ between JMP Pro releases.

<!-- m:a63fb550bf -->
