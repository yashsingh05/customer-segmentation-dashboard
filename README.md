# Customer-segmentation-dashboard

# Customer Segmentation Dashboard

## Overview
An end-to-end customer segmentation project using RFM analysis and K-Means clustering on 500K+ e-commerce transactions, visualized in an interactive Power BI dashboard.

## Business Problem
How do we identify and target different types of customers based on their purchasing behavior?

## Approach
- **Data:** UCI Online Retail Dataset (541,909 transactions, 4,338 customers)
- **Feature Engineering:** RFM (Recency, Frequency, Monetary) metrics per customer
- **Model:** K-Means Clustering (K=4, selected via Elbow + Silhouette methods)
- **Dashboard:** Interactive Power BI report with segment slicer and KPI cards

## Customer Segments
| Segment | Description |
|---------|-------------|
| Champions | High spenders who buy frequently and recently |
| Loyal Customers | Regular buyers with consistent spend |
| Recent Buyers | Bought recently but low frequency |
| At-Risk Customers | Haven't purchased in a long time |

## Key Results
- 4,338 customers segmented into 4 behavioral groups
- Total revenue: $8.91M across all segments
- At-Risk Customers make up the largest group (1,062 customers) — a key retention opportunity

## Tools Used
- Python (Pandas, Scikit-learn, Matplotlib, Seaborn)
- Jupyter Notebook
- Power BI Desktop

## Files
- `customer_segmentation.ipynb` — Full Python pipeline
- `customer_segments1.csv` — Cleaned RFM output
- `Customer_Segmentation_Dashboard.pbix` — Power BI dashboard
