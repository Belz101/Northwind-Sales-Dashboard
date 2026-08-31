# Northwind Sales Dashboard

## Overview

This repository contains a one-page Power BI report built from the Northwind
sample data. The report focuses on revenue and quantity KPIs, time trends,
category performance, and product performance.

The repository includes the editable `Northwind_Sales_Dashboard.pbix` file and
all seven CSV files used for the Northwind tables. The CSVs contain row-level
sample data; they are not aggregated extracts.

Dataset reference: [Northwind Traders on Kaggle](https://www.kaggle.com/datasets/jeetahirwar/northwind-traders)

## Repository contents

The following tree is the complete tracked project inventory (Git's internal
`.git/` directory is intentionally omitted):

```text
.
├── Northwind_Sales_Dashboard.pbix
├── README.md
├── data
│   ├── categories.csv
│   ├── customers.csv
│   ├── employees.csv
│   ├── order_details.csv
│   ├── orders.csv
│   ├── products.csv
│   └── shippers.csv
├── dax_measures
│   └── dax_measures.txt
├── documentation
│   └── DOCUMENTATION.md
└── screenshots
    ├── category_chart.png
    ├── dashboard_full.png
    ├── kpis.png
    ├── top_chart.png
    └── trend_chart.png
```

CSV record counts (excluding the header row):

| File | Records |
|---|---:|
| `categories.csv` | 8 |
| `customers.csv` | 91 |
| `employees.csv` | 9 |
| `order_details.csv` | 2,155 |
| `orders.csv` | 830 |
| `products.csv` | 77 |
| `shippers.csv` | 3 |

## What is verifiable in the PBIX

The packaged report contains one 1280 × 720 page with:

- four cards: Quantity Sold, Total Revenue, MoM Revenue, and YoY Revenue;
- three slicers: order year, product category, and month;
- a Total Revenue by Time line chart;
- a revenue-by-category clustered column chart;
- a **Top 9 Products by Revenue** clustered bar chart; and
- a text box containing three narrative insights.

The model diagram stored in the PBIX lists the imported `categories`,
`customers`, `employees`, `order_details`, `orders`, `products`, and `shippers`
tables. It also lists calculated/helper tables named `Calendar`, `AllMeasures`,
`CategorySlicer`, and `YearSlicer`.

The intended imported-table relationships are:

| From | Key | To | Key |
|---|---|---|---|
| `orders` | `customerID` | `customers` | `customerID` |
| `orders` | `employeeID` | `employees` | `employeeID` |
| `orders` | `shipperID` | `shippers` | `shipperID` |
| `orders` | `orderID` | `order_details` | `orderID` |
| `order_details` | `productID` | `products` | `productID` |
| `products` | `categoryID` | `categories` | `categoryID` |

Open Model view in Power BI Desktop to inspect relationship cardinality, filter
direction, and the relationships involving calculated/helper tables. Those
details should be treated as properties of the PBIX rather than inferred from
the CSV files.

## Documentation audit notes

An August 2026 repository audit found several stale or inconsistent claims in
the earlier documentation:

- The PBIX and all seven referenced CSV data files are present.
- The report uses **Top 9 Products by Revenue**, not Top 10.
- The report's insights text box states that Beverages generate 35% of total
  revenue, December is the highest-revenue month, and the top three products
  contribute 20% of sales. These are static narrative statements in the report,
  not results independently recomputed by this repository audit.
- The former README additionally claimed 12% year-over-year revenue growth, but
  that statement is not present in the report's insights text box. It has been
  removed rather than presented as a verified result.
- `dax_measures/dax_measures.txt` is a reference list, not an exact export of the
  current semantic model. For example, it uses `Total Sales` while report
  visuals reference `Total Revenue`, and it does not include the report's MoM
  Revenue or YoY Revenue measures. Use the PBIX as the source of truth.
- `documentation/DOCUMENTATION.md` is supplementary project documentation and
  also contains older naming (such as `Order Details` and `ShipVia`). The CSVs
  and report currently use `order_details` and `shipperID` respectively.
- The previous privacy note said only aggregated or anonymised data was
  included. The repository actually includes the row-level Northwind sample
  CSVs, so that note was inaccurate.

No new figures have been inferred or added during this documentation update.

## Setup and use

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) on a
   supported Windows environment.
2. Clone or download the entire repository so the PBIX and `data/` directory
   remain together.
3. Open `Northwind_Sales_Dashboard.pbix` in Power BI Desktop. Opening the saved
   report does not require separately importing the CSV files.
4. Use the year, category, and month slicers, or hover over visuals for details.
5. If a refresh reports that a source path cannot be found, open **Transform
   data** → **Data source settings** and repoint each file source to the matching
   CSV under this repository's `data/` directory. Then apply changes and
   refresh. Do not substitute a differently shaped Northwind dataset without
   reviewing the queries and model relationships.

The local full-dashboard image is available at
[`screenshots/dashboard_full.png`](screenshots/dashboard_full.png); the other
files in `screenshots/` contain cropped views of individual visuals.

## DAX reference

See [`dax_measures/dax_measures.txt`](dax_measures/dax_measures.txt) for the
standalone reference formulas. Because that file is not synchronized with the
current report, inspect measures in Power BI Desktop before reusing or changing
them.

## Author

**Belaboh Gideon**

Portfolio: <https://github.com/Belz101>
