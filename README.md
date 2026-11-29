# SUPERMARKET-SALES-ANALYSIS-PROJECT-DATA-ANALYTICS-
Excel-based interactive dashboard analysing  sales, product categories, outlet performance, item visibility and outlet locations using PivotTables and slicers.

**Student:** Somika Kumari  |  **Tool used:** Excel

## 1. Project overview

This project focuses on analysing grocery sales data to understand product category performance, outlet sales, product visibility and location-wise sales distribution.
An interactive Excel dashboard was created using PivotTables, charts and slicers to help users explore sales performance across different outlet types, locations and product fat-content categories. The dashboard helps identify major sales contributors and areas that may need further business attention.

## 2. Dataset

The project uses the BlinkIT Grocery Data dataset.
Total Records: 8,523
Total Columns: 12
Unique Products: 1,559
Unique Outlets: 10
Outlet Establishment Years: 2011–2022

Key Dataset Fields
Item Fat Content
Item Identifier
Item Type
Outlet Establishment Year
Outlet Identifier
Outlet Location Type
Outlet Size
Outlet Type
Item Visibility
Item Weight
Sales
Rating

The dataset contains product-level and outlet-level information, including sales, item visibility, product categories and outlet characteristics.

## 3. Data preparation

The following checks and preparation steps were performed in Excel:

1.Checked the dataset for missing values and duplicate records.

2.Identified 1,463 missing values in the Item Weight column.

3.Checked column data types and ensured numerical fields were suitable for calculations.

4.Created an additional Outlier Flag column to identify unusually high or low sales values.

5.Used the Interquartile Range (IQR) method to check for sales outliers.

6.Reviewed different Item Fat Content labels, including "Low Fat", "low fat", "LF", "Regular" and "reg" and converted them in only two labels- Low Fat and Regular.

Outlier Detection

The IQR method was used:
Q1 = 92.51
Q3 = 188.82
IQR = Q3 − Q1 = 96.31
Lower Bound = Q1 − (1.5 × IQR) = -51.95
Upper Bound = Q3 + (1.5 × IQR) = 333.28
No sales records were flagged as statistical outliers using these bounds.

## 4. KPI definitions

Total Sales Revenue: Adds the sales values of all records.

Average Sales Value: Calculates the average sales amount per record.


Average Product Visibility: Calculates the average of the Item Visibility field and displays it as a percentage.

These are aggregate values from the full dataset. Dashboard slicers can change the figures when filters are applied.

## 5. Dashboard preview

<img width="1465" height="622" alt="Screenshot 2026-11-30 011131" src="https://github.com/user-attachments/assets/51339c49-0d07-4049-9a40-a5104b80b7e5" />

## 6. Key findings

1. Fruits and Vegetables and Snack Foods are the leading product categories.

Fruits and Vegetables generated $178,124.08 in sales, while Snack Foods generated $175,433.92. Together, they contributed approximately 29.42% of total sales.
This indicates that these two categories are important contributors to overall sales.

2. Supermarket Type1 contributes the largest share of sales.

Supermarket Type1 generated $787,549.89, accounting for approximately 65.54% of total sales.
This makes it the largest sales contributor among the four outlet types.

3. Tier 3 outlets generated the highest location-wise sales.

Tier 3 outlets contributed $472,133.03, approximately 39.29% of total sales. Tier 2 contributed 32.72%, while Tier 1 contributed 27.99%.
This suggests that Tier 3 locations represent an important sales segment in the dataset.

4. Product visibility and sales show almost no linear correlation.

The correlation between Item Visibility and Sales is approximately -0.0013.
This indicates almost no linear relationship between these two variables in the dataset. Product visibility alone should therefore not be treated as a reliable indicator of sales performance.

## 7. Recommendations

1.Focus on leading product categories: Monitor the availability and demand for Fruits and Vegetables and Snack Foods, as together they contribute around 29.42% of total sales.

2.Review Supermarket Type1 performance: Since this outlet type contributes approximately 65.54% of sales, its product assortment and operational practices can be studied to identify practices that may be useful for other outlet types.

3.Evaluate Tier 3 locations: Tier 3 outlets contribute the largest share of sales. Further analysis of their product mix and outlet characteristics may help identify opportunities for growth.

4.Analyse product visibility alongside other factors: Since visibility has almost no linear correlation with sales, decisions should also consider product category, outlet type, product availability and other business factors.

## 8. How to use the dashboard

The dashboard includes three interactive slicers:

Outlet Type: Filter sales by Grocery Store and different Supermarket types.
Outlet Location Type: Compare sales across Tier 1, Tier 2 and Tier 3 locations.
Item Fat Content: Explore sales based on product fat-content categories.

Select one or more slicer options to filter the dashboard. Use the clear-filter option to reset a selection.
The charts and KPI values update according to the selected filters.

## 9. Limitations

1.The dataset does not contain transaction dates, so monthly, quarterly and yearly sales trends cannot be analysed.

2.Profit and cost information are not available; therefore, profit margin and profitability cannot be calculated.

3.The relationship between product visibility and sales does not establish causation.




