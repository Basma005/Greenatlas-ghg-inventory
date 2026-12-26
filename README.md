# GreenAtlas | Corporate GHG Inventory (Scope 1 & 2)

From messy operational records to an emissions inventory and Power BI dashboard for a fictional Moroccan packaging manufacturer, reporting year 2025.

> **Simulated case study.** GreenAtlas is not a real company. The data is synthetic and AI-assisted, and the results are not a verified inventory.

![GreenAtlas dashboard](Green_atlas_dashboard.png) 

## Key results

| Total (Scope 1 + 2) | Scope 1 | Scope 2 (location-based) | Emissions based on estimates |
|---|---|---|---|
| **10,169 tCO₂e** | 942 tCO₂e (9%) | 9,227 tCO₂e (91%) | about 10% |

Market-based Scope 2 is also 9,227 tCO₂e, assuming no energy certificates or supplier contracts. No residual-mix factor was identified for Morocco.

- **Electricity drives the footprint** (91%), followed by natural gas (8%).
- **Kenitra is the priority site** with 58% of emissions, ahead of Fès (28%), Tangier (11%) and Mohammedia (3%).
- **Data checks matter:** one electricity reading was ten times too high. Correcting it avoided overstating total emissions by about 3,770 tCO₂e (37%).

## What I did

1. **Scoped the inventory:** operational-control boundary, emission sources and screening of all 15 Scope 3 categories.
2. **Cleaned the data** in Excel: duplicates, missing values, mixed units, outliers and out-of-period records.
3. **Documented every issue** in a data quality log, with the action taken and its impact.
4. **Calculated emissions:** activity data × emission factor.
5. **Built the dashboard:** combined the tables with Power Query and reported by scope, source, site, month and data status in Power BI.

**Tools:** Excel, Power Query, Power BI, DAX

**Emission factors:** UK Government conversion factors 2025 (fuels and refrigerants); Moroccan grid average 2024, 0.641 kgCO₂e/kWh (electricity).

## Limitations

- Casablanca head office electricity is not included (no metered data).
- Tangier and Mohammedia include electricity only; fuel and refrigerant data are not in the dataset.
- Data sources and owners in the scoping document are assumptions where the case brief did not name them.
- Scope 3 is screened but not quantified.
- Some records are still to be confirmed, notably the butane cylinder sizes in Fès.

## Recommended next steps

1. Obtain the missing invoices and site data to replace estimates.
2. Investigate electricity use at Kenitra to identify reduction opportunities.
3. Start Scope 3 with purchased goods and services.

## Files

| File | Content |
|---|---|
| [Scoping document](GreenAtlas_GHG_Inventory_Scoping_Document.docx) | Boundaries, sources and Scope 3 screening |
| [Excel workbook](Green_Atlas-data.xlsx) | Raw and clean data, quality log, emission factors |
| [Power BI report](Green_atlas_ghg.pbix) | Data model and dashboard |

**Author:** Basma, Master’s student in Biotechnology, Ecology and Plant Resource Valorisation, FSDM
