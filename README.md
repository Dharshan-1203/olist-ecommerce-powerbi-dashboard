# Olist E-commerce Performance Dashboard

An end-to-end analysis of 100K+ Brazilian e-commerce orders using Excel and Power BI, from data cleaning to an interactive dashboard.

![Dashboard](olist-ecommerce-powerbi-dashboard/Dashboard
/Dashboard.png
)

## Business questions
- How has revenue grown over time, and when did it peak?
- Which product categories and states drive revenue?
- How do late deliveries affect customer satisfaction?
- How many customers come back to buy again?

## Tools used
Excel (cleaning, summary tables, charts) | Power Query | Power BI | DAX

## Dataset
Olist Brazilian E-Commerce Public Dataset: 9 related tables, Sep 2016 to Oct 2018, about 99K orders.
Source: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

## What I did
1. **Cleaned the data** in Excel and Power Query: set correct data types, mapped category names to English, handled missing delivery dates, and averaged review scores per order.
2. **Added helper columns:** delivery days, late delivery flag, and delivery status.
3. **Built a data model** in Power BI with a Calendar table and a period slicer table (All time, 2017, 2018).
4. **Wrote DAX measures:** Revenue, Delivered Orders, Avg Order Value, Avg Delivery Days, Late %, Avg Review, and year-on-year comparisons.
5. **Designed an interactive dashboard** with KPI cards, a revenue trend, a delivery impact panel, top categories, top states, and a payment mix chart.

## Key findings
- Revenue reached about R$13.2M from 96,478 delivered orders, and monthly revenue grew about 7.5x from Jan 2017 to Aug 2018, with a Black Friday peak in Nov 2017.
- Late deliveries cut average review scores by about 1.7 stars (4.29 on time vs 2.57 late).
- The late delivery rate rose from 6.6% in 2017 to 9.4% in 2018.
- Only about 3.1% of customers ordered more than once.
- Sao Paulo alone accounts for about 38% of revenue.
- Credit cards make up about 78% of payment value.

## Recommendations
- Improve delivery reliability, especially in high-volume states, since late orders hurt reviews the most.
- Launch a repeat-purchase campaign after the first delivery to lift the 3.1% repeat rate.
- Grow beyond Sao Paulo through targeted marketing in other states.
- Offer installment options, since most customers pay by credit card.

## Repository contents
- `dashboard/`: the Power BI file and a screenshot of the dashboard
- `excel/`: the Excel analysis with summary tables, charts, and a cleaning log
- `theme/`: the Power BI theme file used for the dashboard styling

## Author
**Dharshan M**
LinkedIn: https://www.linkedin.com/in/dharshanmoorthy
GitHub: https://github.com/Dharshan-1203
