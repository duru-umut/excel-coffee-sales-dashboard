# excel-coffee-sales-dashboard
Interactive Excel dashboard analyzing 1,000 coffee orders ($45.1K revenue, 2019–2022) across the US, Ireland, and UK using Pivot Tables, timelines, custom slicers, and sheet protection, paired with 7 prioritized business recommendations.

![Dashboard Overview](dashboard_overview.png)

## Project Overview

This project transforms raw relational sales data into an executive-ready, decision-support dashboard designed to help stakeholders monitor revenue performance and prioritize commercial actions. Built using **1,000 order records**, **1,000 customers**, and **48 products** totaling **$45,134.25 in revenue** (`3,551` units sold), the workbook separates raw data, Pivot Table calculations, interactive visuals, and strategic recommendations into protected, easy-to-navigate sheets.

### Key Metrics at a Glance
* **Total Revenue:** `$45,134.25` *(Jan 2019 – Aug 19, 2022)*
* **Revenue by Country:** United States `$35,638.88` (`79.0%`) | Ireland `$6,696.86` (`14.8%`) | United Kingdom `$2,798.51` (`6.2%`)
* **Revenue by Coffee Type:** Excelsa `$12,306.44` (`27.3%`) | Liberica `$12,054.07` (`26.7%`) | Arabica `$11,768.49` (`26.1%`) | Robusta `$9,005.24` (`20.0%`)
* **Top 5 Customers:** Allis Wilmore (`$317.07`), Brenn Dundredge (`$307.04`), Terri Farra (`$289.11`), Nealson Cuttler (`$281.68`), Don Flintiff (`$278.01`)

---

## Workbook Structure

* **`Dashboard`**: Interactive executive view with a monthly **Order Date Timeline**, slicers for **Roast Type Name**, **Loyalty Card**, and **Package Size (kg)**, plus charts for **Total Sales Over Time**, **Sales by Country**, and **Top 5 Customers**.
* **`Insights&Recommendations`**: Structured, prioritized summary translating key findings into 7 actionable business recommendations.
* **`TotalSales` / `CountryBarChart` / `Top5Customers`**: Supporting Pivot Table sheets powering the dashboard visuals.
* **`orders` / `customers` / `products`**: Cleaned source tables linked via lookup formulas.

*(Note: Sheet and workbook protection are enabled so reviewers can interactively filter slicers on the dashboard and inspect supporting Pivot Tables without accidentally altering formulas or layout.)*

---

## Skills & Tools Used

* **Data Preparation & Integration:** Data cleaning and cross-sheet lookups joining `orders`, `customers`, and `products`
* **Analysis:** Pivot Tables, multi-dimensional aggregations, country/product mix analysis, and seasonality review
* **Visualization & UX:** Pivot Charts, Timeline & Multi-Select Slicers, custom color-coded slicer styling, and distraction-free dashboard formatting (hidden gridlines, headers, and formula bar)
* **Governance:** Worksheet and workbook structure protection (`Protect Sheet` / `Protect Workbook`) with unlocked slicers for interactive use

---

## Business Insights & Recommendations

![Business Insights & Recommendations](Business_Insights.png)

| Number | Priority | Data Insight | Business Recommendation |
| :---: | :---: | :--- | :--- |
| **1** | **High** | Loyalty Card adoption is highest in **Ireland (53.3%)**, followed by the **United States (46%)**, while the **United Kingdom** trails behind at **31%**. | Launch first-purchase discounts or digital wallet integration for Loyalty Card sign-ups in the **UK** market to lift adoption toward the **Ireland benchmark (~50%)** and drive repeat sales. |
| **2** | **High** | **2.5 kg packages** alone generate **53% of revenue** in the **USA and Ireland** and **41%** in the **UK**; **Arabica** is the most preferred coffee type within the 2.5 kg segment. | Introduce bulk-buy/subscription pricing with unit-price advantages for **2.5 kg** packs in the **UK**; in the **USA and Ireland**, secure continuous **Arabica** inventory and bundle complementary coffee types alongside it. |
| **3** | **High** | Sales peak in **June, September, and November**, while showing recurring slowdowns during **July–August**. | Run mid-season promotions or bundle discounts targeted at **Loyalty Card holders** and **Top 5 customers** to smooth out the **July–August** dip. |
| **4** | **Medium** | **Excelsa** is the highest-revenue coffee type overall across **2019–2022**. | Position **Excelsa** as a priority product in marketing budgets and sourcing plans; leverage its high volume for supplier cost negotiations and pre-season stock planning. |
| **5** | **Medium** | **Autumn (September–November)** is the most consistently high-performing sales period across **2019–2021**. | Scale up raw material/packaging inventory and logistics capacity ahead of the **September–November** peak, and schedule the highest-margin campaigns during this window. |
| **6** | **Medium** | **Robusta** generates the lowest overall revenue among all coffee types. | Rather than pushing standalone sales, cross-sell **Robusta** in small tasting packs bundled with leading coffees (**Arabica / Excelsa**) and position it as an *"affordable everyday coffee"* for price-sensitive, non-loyalty customers. |
| **7** | **Medium** | While **February** generally performed well in **2019–2021**, sales dropped sharply in **February 2022** and shifted into **March**, indicating year-to-year timing volatility across the winter-to-spring transition (**Jan–Mar**). | Maintain February momentum with **Valentine’s Day** gift/duo-pack promotions, and attach a **March retention voucher** plus spring subscription incentives to balance demand smoothly from **Jan–Feb into March**. |

*(Data Quality Note: The 2022 dataset ends on August 19, 2022, so full-year seasonal comparisons rely primarily on 2019–2021.)*

---

## Acknowledgments & Next Steps

The base dashboard structure was inspired by **Mo Chen’s** YouTube tutorial (*"The Only Excel Portfolio Project You Need"*). On top of the foundational tutorial workflow, I independently added:
* Custom **Slicer** styling and workbook/sheet protection settings for safe interactive sharing
* A dedicated **`Insights&Recommendations`** sheet with 7 prioritized, data-backed business actions
* Documentation and GitHub portfolio packaging

**Next Project:** Building an end-to-end **Growth & Retention Analysis** project using **SQL, Python, and Power BI**.
