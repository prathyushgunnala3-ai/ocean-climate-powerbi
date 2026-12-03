<div align="center">

# 🌊 Ocean & Climate Analytics Dashboard

**A Power BI report and companion CSV dataset for exploring ocean- and climate-related measures.**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![CSV](https://img.shields.io/badge/Data-CSV-2E7D32?style=flat-square)
![Climate Analytics](https://img.shields.io/badge/Domain-Climate%20Analytics-0F766E?style=flat-square)

</div>

---

## 📌 Project Overview

This repository contains a Power BI report (`finaloceanpowerbi.pbix`) and a companion CSV file (`realistic_ocean_climate_dataset.csv`). Together, these files provide the materials for exploring ocean- and climate-related measures through an interactive report.

The project demonstrates a basic analytics workflow: work with a tabular dataset, connect it to Power BI, inspect the report model, and communicate patterns through visualizations. The dataset's provenance, units, and measurement methodology should be verified before making scientific or environmental claims.

## 🎯 Project Objectives

- Work with the supplied ocean and climate CSV dataset.
- Connect tabular data to a Power BI report.
- Inspect data types, field definitions, and report relationships.
- Explore patterns represented in the dashboard visuals.
- Communicate data through interactive Power BI pages and filters.

## 🧰 Tools & Technologies

| Tool | Role |
|---|---|
| Microsoft Power BI Desktop | Data model, report visuals, filters, and interactions |
| CSV | Companion tabular dataset |
| `.pbix` | Power BI report format |

## 📂 Repository Contents

| File | Description |
|---|---|
| `finaloceanpowerbi.pbix` | Power BI report |
| `realistic_ocean_climate_dataset.csv` | Dataset supplied with the report |

## 🔄 Suggested Workflow

1. Inspect the CSV headers, data types, units, and date coverage.
2. Open the Power BI report in Power BI Desktop.
3. If prompted, reconnect the report to the included CSV file.
4. Review the data model, relationships, and transformations.
5. Inspect report pages, slicers, filters, and visual definitions.
6. Refresh the report and verify that the displayed values match the source data.

## 🚀 Getting Started

1. Clone or download this repository.
2. Keep the `.pbix` and `.csv` files together in the same folder.
3. Open `finaloceanpowerbi.pbix` in Microsoft Power BI Desktop.
4. If the source path is unavailable, open **Transform data → Data source settings** and select `realistic_ocean_climate_dataset.csv`.
5. Apply the updated source and select **Refresh**.
6. Check units and field meanings before interpreting the visuals.

## 💡 Skills Demonstrated

- Power BI report development and navigation
- CSV data connection and validation
- Data model inspection
- Data visualization and dashboard communication
- Translating tabular information into visual summaries

## ⚠️ Project Limitations

- The analysis is limited to the variables, geographic coverage, and time period represented in the supplied CSV dataset.
- The dataset's source and collection methodology are not documented in the supplied project files, so the accuracy and representativeness of its values cannot be independently established from this package.
- Missing observations, measurement differences, and uneven geographic or temporal coverage may affect comparisons.
- Visual correlations in the dashboard do not establish causal relationships between ocean conditions and climate patterns.
- The report is a visualization and analysis project, not a validated ocean-climate forecasting or scientific modelling system.

## 📄 License

No license file was included with the supplied project files. Add a `LICENSE` file if you want to specify reuse and distribution permissions.
