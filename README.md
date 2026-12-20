# SampleSuperstore-Tableau-Project
Interactive Tableau dashboard comparing sales performance between two selectable regions using the Sample Superstore dataset, built with parameters, calculated fields and a location hierarchy.
# Sales Comparison by Region: Tableau Dashboard

An interactive Tableau Public dashboard that compares sales performance between two regions chosen by the user, built on the Sample Superstore dataset.

**Live dashboard:** [add your Tableau Public link here]

## Problem Statement
The director of an organization wants to compare sales between two regions. Management needs a dashboard to understand how each region is performing and to identify improvements.

## Objective
Build a dashboard that visualizes the sales comparison between a Primary Region and a Secondary Region, both selectable from dropdowns.

## Dataset
Sample Superstore (Orders table): about 10,000 order lines, with Region, State/Province, Sub-Category, Order Date and Sales fields.

## Tableau Features Used
- **Folder:** grouped Customer Name and Order ID into a `Customer & Order` folder
- **Hierarchy:** `Location` hierarchy (Country/Region > State/Province > City)
- **Parameters:** `Primary Region` and `Secondary Region`, each listing all regions
- **Calculated fields:** `Is Primary Region`, `Is Secondary Region`, `First Order Date`, Avg Sales per Order, No. of Customers, No. of Orders, No. of Products in Sale
- **Dashboard:** two aligned halves (one per region) controlled by the parameter dropdowns

## Key Metrics Compared (per region)
| Metric | Calculation |
|---|---|
| First Order Date | `MIN([Order Date])` |
| Total Sales | `SUM([Sales])` |
| Average Sales per Order | `SUM([Sales]) / COUNTD([Order ID])` |
| No. of Customers | `COUNTD([Customer Name])` |
| No. of Orders | `COUNTD([Order ID])` |
| No. of Products in Sale | `COUNTD([Product Name])` |

## Dashboard Components (for each region)
- Filled map of the region's states
- KPI summary of the six metrics above
- Sub-Category table with Total, Minimum and Maximum Sales
- Line graph showing the monthly sales trend per Sub-Category
- Bar graph showing total sales per Sub-Category

## Sample Findings (Central vs East)
| Metric | Central | East |
|---|---|---|
| Total Sales | $503,171 | $691,828 |
| Avg Sales per Order | $427 | $469 |
| Customers | 629 | 681 |
| Orders | 1,179 | 1,475 |
| Products in Sale | 1,294 | 1,420 |

East leads on every measure. Its sales lead (about 37% higher) is larger than its customer lead (about 8% higher), which suggests East customers order more often and spend more per order.

## Suggested Improvements
- Promote Central's weaker sub-categories with targeted offers
- Run campaigns to raise order frequency and average order value in the lower-performing region
- Widen the product range where fewer products are sold

## How to Use
1. Open the dashboard link above.
2. Pick any two regions in the Primary and Secondary dropdowns.
3. Compare the KPIs, map, table and graphs side by side.

## Screenshots
![Dashboard](screenshots/dashboard.png)

## Tools
Tableau Public

## Author
Anamya Upadhyay
