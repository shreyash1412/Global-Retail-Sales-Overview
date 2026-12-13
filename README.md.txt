# Online Retail Sales Dashboard (Power BI)

A two-page interactive Power BI report built on the UCI Online Retail dataset: 541,909 transactions from a UK-based online gift retailer, December 2010 to December 2011.

![Global Retail Sales Overview](page-1.png)

## Pages

**1. Global Retail Sales Overview**
- Top 10 customers by revenue
- Global customer footprint on a map
- Monthly revenue trend across 2011

**2. Country Performance**
- Revenue by country with the UK excluded, so the international markets are readable
- Units sold by country, to separate high-value markets from high-volume ones

![Country Performance](page-2.png)

## Key findings

- The UK dominates total revenue, so it is filtered out on page 2 to make the international picture visible.
- Netherlands leads international revenue (about 285K) and is also the largest in units sold, followed by EIRE, Germany, France and Australia.
- Revenue builds through the year and peaks in November. The December drop is partly because the dataset ends on 9 December 2011, so that month is incomplete.

## Dataset

[Online Retail, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail)

## Tools

Power BI Desktop: Power Query for data preparation, DAX measures, report view for the visuals.

## Files

- `Online_Retail_Dashboard.pbix` - the report file
- `page-1.png` - Global Retail Sales Overview
- `page-2.png` - Country Performance
