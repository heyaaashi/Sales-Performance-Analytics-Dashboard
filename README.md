# Sales-Performance-Analytics-Dashboard

## Project Background
XX Company, established in 2015, is a multi-category retailer that sells a diverse range of products including Technology, Furniture, and Office Supplies across four major regions.
The company has accumulated significant data on its sales performance, regional distribution, and product-level trends that has been previously underutilized. This project thoroughly analyzes and synthesizes this data from 2015 to 2018 in order to uncover critical insights that will improve XX Company’s commercial success and strategic growth.

### Insights and recommendations are provided on the following key areas:

- Sales Trends Analysis: Evaluation of historical sales patterns from 2015 to 2018, focusing on the lifetime Revenue, Order Volume, and fluctuations in Year-over-Year (YoY) Growth.
- Product Level Performance: An analysis of XX Company’s primary product lines, identifying top-tier revenue drivers.
- Regional Comparisons: An evaluation of sales and orders across the regions to identify geographic market strengths and expansion opportunities.
- Operational Efficiency: An assessment of the Average Sales per Order (AOV), to understand customer purchasing behavior and order value trends.

View the interactive dashboard [here](https://app.powerbi.com/view?r=eyJrIjoiYThhOWIyOTgtOTMxNy00N2ZmLTgyZTktYjQ4NWU1MTczYzI0IiwidCI6IjU2ZTk4MTVhLThjZmQtNGRlNy1iZjI4LWIzZjhkMGE1ZjY0MSIsImMiOjF9).

### Data Structure & Initial Checks
XX Company’s database as seen below consists of a table with a total row of 9,800 records.
Prior to the beginning of the analysis, a variety checks were conducted for quality control and familiarization with the dataset such as changing the date columns type, adding helper columns, creating a date table, creating additional measures using DAX, and clean up using Power Query.
Raw data can be found [here](https://github.com/heyaaashi/Sales-Performance-Analytics-Dashboard/blob/main/train.csv).

<img width="1099" height="790" alt="image" src="https://github.com/user-attachments/assets/5b367659-6e50-4df8-a230-127ac549b2e3" />


## Executive Overview: 2015–2018 Performance
Since XX Company was first established in 2015, XX Company has achieved a total lifetime revenue of $2.26M across 5K orders. The business has successfully established a multi-region footprint, with the West ($0.71M) and East ($0.67M) regions serving as the primary pillars of financial stability. By the end of 2018, the company proved its scalability by generating $722.05K in a single year, reflecting a healthy 20.30% YoY growth.

### The Sales Trend
The historical trend of XX Company is one of consistent expansion, but with distinct seasonal pulse at a very specific time.
- Growth Trajectory: The company closed 2018 with a strong performance, but the path was not linear. While total sales grew, the Average Sales per Order (AOV) saw a 6.21% decline in 2018 ($434.71) compared to the previous year. This suggests that the 2018 growth was driven by volume (more orders) rather than value (larger orders).
- The Q4 Phenomenon: A deep look at the 2018 monthly trend reveals a massive surge in November, where sales skyrocketed to over $100K. This indicates a heavy reliance on holiday-season demand or year-end corporate budget cycles, contrasted by a typically quiet February, which the slowest month.
  <img width="1506" height="850" alt="image" src="https://github.com/user-attachments/assets/202253a8-7f8e-4ae3-bd6a-a44e1fe26b57" />

  
### The Product Performance Trend
Diving deeper into what the customers are actually buying, the data reveals a clear preference for high-end utility.
- Technology Dominance: The Technology category is the dominance, contributing $0.83M (37%) of lifetime revenue. In 2018, it maintained as the highest among the three categories with $0.27M in sales, proving to be the most resilient segment of the business.
- Hero Products: The Canon imageCLASS 2200 Advanced Copier is the company's most valuable asset, generating $61,599.80 in lifetime sales. In 2018 alone, this single product drove $35,599.00 in revenue.
- The "Middle Class" Categories: While Furniture ($0.73M) and Office Supplies ($0.71M) maintain a steady contribution to total sales, the absence of high-margin 'anchor' products requires a higher volume of transactions to match the revenue efficiency of the Technology sector. This results in a highly distributed sales mix across these two categories.

  <img width="1539" height="852" alt="image" src="https://github.com/user-attachments/assets/d900af25-dd5b-488a-b333-3fab1fc6e80d" />

You can view the dashboard [here](https://app.powerbi.com/view?r=eyJrIjoiYThhOWIyOTgtOTMxNy00N2ZmLTgyZTktYjQ4NWU1MTczYzI0IiwidCI6IjU2ZTk4MTVhLThjZmQtNGRlNy1iZjI4LWIzZjhkMGE1ZjY0MSIsImMiOjF9).

### Recommendations
To ensure XX Company continues its growth while fixing the efficiency gaps identified in 2018, the following actions are recommended:
1.	Protect the AOV (Average Order Value): To mitigate the 6.21% drop in transaction value, implement a premium tier marketing initiative. Focus on upselling existing customers from basic Office Supplies to high-value Technology items like the Canon Copier or Hewlett Packard Laserjets.
2.	Optimize for the "November Peak": Since November is a historical outlier for success, the company should shift its supply chain and marketing spend to peak in October. This ensures a high level of market presence and stock optimization, allowing the company to capture demand before the competitive landscape intensifies in November.
3.	Regional Growth Strategy: The South region ($0.39M) is currently underperforming compared to the West. The company should evaluate the South region's underperformance by assessing personnel training requirements alongside a market-fit analysis of the current product portfolio to ensure regional offerings resonate with the target demographic
4.	Inventory Focus: Prioritize stock levels for the Top 5 Products (Copiers and Binding Systems) as these 5 items represent a disproportionately large slice of the total revenue.


