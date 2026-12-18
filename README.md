# DataCo Supply Chain Analysis

An end-to-end data analysis project exploring **180,519 order line items** across **65,752 unique orders** and **20,652 customers** (Jan 2015 – Jan 2018). Includes Python data cleaning, exploratory data analysis (EDA), RFM customer segmentation, and an interactive **4-page Power BI dashboard**.

## Key Business Insights
- **Systemic Late Delivery Bottleneck:** **54.8%** of all shipments arrive late. *First Class* misses its 1-day SLA **95.3%** of the time, and *Second Class* misses its 2-day SLA **76.6%** of the time across all global markets.
- **Hidden Profit Leaks:** **18.71%** of line items lose money, totaling **-$3.88M** in cumulative losses—driven by negative base unit margins rather than excessive discounting (~10.22% avg discount on loss items vs. ~10.15% on profitable items).
- **Customer Revenue Concentration:** RFM segmentation shows **Loyal Customers** generate **77.22%** of net revenue (**$25.53M**), while **At Risk** customers (**$3.87M**) represent high-value win-back targets.
- **Fraud Risk:** **2.25%** of line items are flagged as `SUSPECTED_FRAUD`.

## Tools Used
- **Python:** Pandas, NumPy, Matplotlib, Seaborn (Jupyter Notebook)
- **BI & Visualization:** Power BI Desktop (DAX, Star Schema, Conditional Formatting)

## Dashboard Preview

### Executive Overview
![Executive Overview](https://github.com/shreyxs004/DataCo-Supply-Chain-Analysis/blob/main/power_bi/Executive_overview.png)

### Logistics SLA
![Logistics SLA](https://github.com/shreyxs004/DataCo-Supply-Chain-Analysis/blob/main/power_bi/Shipping%26Logistics.png)

### Products Profitability & Loss
![Product Profitability](https://github.com/shreyxs004/DataCo-Supply-Chain-Analysis/blob/main/power_bi/Profit%26Loss.png)

### RFM Customer Segment
![Customer RFM & Fraud](https://github.com/shreyxs004/DataCo-Supply-Chain-Analysis/blob/main/power_bi/Customer_Segemention_RFM.png)
