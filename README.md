# Sales-Profit-Analysis-PowerBI-sql-excel-
A Power BI project analyzing sales and profitability data to uncover key business insights, including the impact of discounting on profit margins, segment-level performance, and revenue efficiency. The project focuses on transforming raw data into actionable insights to support better pricing strategies and business decision-making.
 Sales & Profitability Analysis with Pricing Strategy Insights (Power BI)

Project Overview

This project presents an end-to-end business analysis of sales data using Power BI, focusing on uncovering key drivers of revenue, profitability, and pricing effectiveness. The analysis goes beyond basic reporting by identifying hidden inefficiencies such as profit leakage due to discounting and segment-level performance imbalances.

The objective is not just to visualize data, but to simulate a real-world business scenario where data-driven insights support strategic decision-making.


**project objectives**

* Sales objective(sales*place , product , time)
* Profitabilty (product with high adn low profits)
* Discount impact(how discount impact sales and profit)
* Segment analysis(which custommer segment contributes more to the profit)

**  Questions answerable**

  
* Which product gives high revenue
* Which country is under performing
* Are discounts hurting or improving sales
* Which segment we should focus on 
  



 Problem Statement

Organizations often experience strong revenue growth but fail to achieve proportional profitability due to ineffective pricing strategies, excessive discounting, and cost inefficiencies. This project aims to identify such gaps and provide actionable insights to improve overall business performance.



Analytical Approach

The project follows a structured business analysis workflow:

* Understanding business objectives and defining key analytical questions
* Data exploration and validation using Excel
* Data transformation and modeling using Power BI (Power Query)
* KPI development using DAX for performance measurement
* Visual analytics to uncover patterns across products, regions, and segments
* Insight generation and recommendation building



Key Metrics (KPIs)

* Total Sales (Revenue Performance)
* Total Profit (Business Earnings)
* Profit Margin (%) (Efficiency Indicator)
* Units Sold (Demand Indicator)
* Discount Percentage (Pricing Strategy Impact)
* Year-over-Year Sales Growth (Trend Analysis) *(advanced metric)*
* Profit per Unit *(efficiency metric)*


Advanced Analysis Performed

* Segment-wise profitability analysis to identify loss-making customer groups
* Discount vs Profit relationship analysis to evaluate pricing effectiveness
* Product-level performance comparison (Revenue vs Profit mismatch)
* Country-wise performance analysis to identify regional inefficiencies
* Time-series trend analysis for business growth patterns



Key Insights

* High revenue does not guarantee profitability due to aggressive discounting strategies
* The Enterprise segment, despite contributing significant sales, operates at a loss due to margin pressure
* Discounts show a strong negative correlation with profit, indicating pricing inefficiencies
* Certain products consistently underperform in profitability, highlighting potential cost or pricing issues
* Profit generation is concentrated among a limited set of products and regions, increasing business risk
* Top performing counrtys are france and germany
* Top performing products paseo , carretera
* Top performing segment is govt
* They have prime sales or season in 2 nd half of the year
* Enterprise has high sales but they lack in profits they make negattive profits



Business Recommendations

* Optimize discount strategies by setting threshold limits to prevent profit erosion
* Re-evaluate pricing models for Enterprise clients to balance volume and margin
* Focus on high-margin products to improve overall profitability
* Identify and improve or phase out loss-making products
* Enhance regional pricing strategies based on performance variations
* This business has primme sales in 2 nd half of the year
* Discounts increase sales but lacks profit



Dashboard Capabilities

* Interactive filtering by Country, Segment, and Product
* KPI-driven executive summary for quick decision-making
* Drill-down analysis for deeper exploration
* Trend analysis for time-based performance tracking
* Visual comparison of Sales vs Profit across multiple dimensions
* Geomatric graph with slicers and indicaters
* Discount vs sales performance indicaters with product as legend



Tools & Technologies

* Microsoft Excel – Data exploration and initial analysis
* Power BI – Data transformation, modeling, and dashboard development
* DAX – KPI creation and advanced calculations
* Mysql - Data cleaning and conections 


Extended Scope (Future Enhancements)

To further enhance the analytical depth, the following improvements can be implemented:

* Integration with SQL for scalable data querying and transformation
* Forecasting models for sales and profit prediction
* Customer-level segmentation using clustering techniques
* Advanced financial metrics such as contribution margin and break-even analysis
* Deployment of the dashboard to Power BI Service for real-time business monitoring



Conclusion

This project demonstrates how raw sales data can be transformed into actionable business intelligence. By focusing on profitability rather than just revenue, it highlights the importance of strategic pricing, cost control, and targeted decision-making in driving sustainable business growth.

The analysis provides a strong foundation for data-driven strategy development and reflects real-world business analysis practices.


Amswers 

1. Which product gives high revenue?**

In this dataset, typically:

Products like **Paseo / VTT / Velo** generate the highest revenue
Why:
* High units sold
* Moderate pricing
* Consistent demand
Final Answer:
“Products such as Paseo (and similar high-volume products) contribute the highest revenue due to strong demand and consistent sales across regions.”

2. Which country is underperforming?**
 Underperformance ≠ low sales
It means **low profit or negative margin**
Typical finding:
Some countries show:
 * Decent sales
 * But low or negative profit
Why:
* High discounts
* High costs
Final Answer:
 “Certain countries are underperforming in terms of profitability despite generating revenue, indicating inefficiencies in pricing or cost structures in those regions.”

3. Are discounts hurting or improving sales?**
Realit:
 Discounts → Increase sales
But → Reduce profit
What your data shows:
* High discount → high sales
* But → low or negative profit
Final Answer:
“Discounts help drive sales volume but significantly reduce profitability. Excessive discounting leads to profit erosion, indicating the need for optimized discount strategies.”

4. Which segment should we focus on?**
Based on your analysis:
* Enterprise →  high sales but loss
* Other segments (like Small Business / Government) →  better profit
Logic:
Focus on:
* Segments with **positive profit + good margin**
Final Answer:
“The business should focus on segments that generate sustainable profit margins, such as Small Business or Government, while re-evaluating the Enterprise segment due to its negative profitability.”

![Power BI Report](Screenshot%202026-07-13%20164758.png)

