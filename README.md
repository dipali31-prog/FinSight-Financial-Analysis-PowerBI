# FinSight — Financial Transaction & Risk Analytics Dashboard (Power BI)
![Power BI](https://img.shields.io/badge/Visualization-Power%20BI-yellow)

## Project Objective
The goal of this project is to build an interactive, multi-page financial analytics solution in Power BI (FinSight) that tracks transaction volume, fee and tax leakage, customer segments, and operational risk across Indian states from *2023 to 2026*—enabling financial teams to compare Year-over-Year (YoY) performance, toggle metrics dynamically, and audit granular transaction records.

## Questions (KPIs)
- What are the headline financial KPIs (Total Amount, Total Transactions, Average Transaction Value, Total Fees, and Total Tax) and how do they compare Year-over-Year (YoY)?
- How do transaction values, fees, and taxes fluctuate across months and years (2023–2026)?
- Which Indian states and customer segments contribute the largest share of transaction volume?
- How do transactions break down across payment and banking types (Bill Payment, Card Payment, Deposit, Fee Charge, Interest Credit, Investment, Loan EMI, Refund, Transfer, Withdrawal)?
- What is the operational split across transaction statuses (Success, Failed, Pending) and customer demographics (Gender, Occupation)?
- How can stakeholders dynamically switch metrics (Total Amount, Total Fees, Total Tax, Total Transaction) and seamlessly drill down from high-level trends into individual transaction logs?

## Process
- *Data Modeling & Calendar Setup:* Structured multi-year transaction records (2023–2026) across customer demographics, occupations, states, transaction types, and statuses, linked to a Date table for Year-over-Year (YoY) time-intelligence calculations.
- *DAX & Dynamic Metric Switching:* Built YoY comparison measures alongside a Dynamic Metric parameter/measure (Total Amount, Total Fees, Total Tax, Total Transaction) that dynamically updates all charts and tables across the report with a single click.
- *Synchronized Slicers & Navigation:* Applied synced slicers (Year, Occupation, Category, Dynamic Metric) across both pages and added custom navigation buttons (Overview Analysis and Transactions) for an app-like user experience.
- *Two-Page Dashboard Architecture:*
  - *Page 1 (Overview Analysis):* Executive dashboard displaying YoY KPI cards, monthly area trend, state-wise bar chart, conditional-formatted Transaction Type matrix (Amount, Fees, Tax, Transactions), Transaction Status donut chart, Customer Segment breakdown, and Gender split.
  - *Page 2 (Transactions):* Granular audit table listing Transaction ID, Transaction Date, Customer Name, Status, Transaction Type, Gender, Customer Segment, State, Total Amount, Total Fees, and Total Tax for record-level verification.

## Dashboard Preview
- *Overview Analysis Page:* <img width="1345" height="697" alt="overview analysis dashboard" src="https://github.com/user-attachments/assets/35d8e261-75bf-4efd-b10e-cac118440ad1" />
- *Transactions Drill-Down Page:* <img width="1352" height="710" alt="Transaction dashboard" src="https://github.com/user-attachments/assets/a105355e-4444-42c9-8257-a309f2e1896d" />
- *Power BI File:* https://github.com/dipali31-prog/FinSight-Financial-Analysis-PowerBI/blob/main/Financial%20Analysis%20Dashboard.pbix

## Project Insights
- *Overall Performance (2025 View):* Processed *₹137.53M* in Total Amount (*+1.41% YoY) across **15K* Total Transactions (*-0.57% YoY), with an Average Transaction Value of *₹9.20K** (*+1.98% YoY), *₹216.94K** in Total Fees (*-0.17% YoY), and *₹39.04K** in Total Tax (*-0.26% YoY*).
- *2026 Snapshot Comparison:* Selecting 2026 dynamically filters the dashboard to *₹45.32M* in Total Amount (*-1.18% YoY) across **5K* transactions (*-0.40% YoY), with an Average Transaction Value of *₹9.08K** (*-1.57% YoY), *₹75.44K** in Total Fees, and *₹13.57K* in Total Tax.
- *Top Geographic Markets:* *Maharashtra* consistently led transaction volume (*₹27M* in 2025; *₹9.1M* in 2026), followed by *Karnataka* (*₹16M), **Gujarat* (*₹15M), **Tamil Nadu* (*₹14M), and **Uttar Pradesh* (*₹13M*).
- *Customer Segment & Gender Split:* *Retail* was the largest customer segment (*₹71M), followed by **Premium* (*₹29M), **SME* (*₹23M), **Corporate* (*₹9M), and **Wealth* (*₹6M). Volume remained balanced between **Male* (*53.77%) and **Female* (*47.23%*) customers.
- *Transaction Types & Operational Status:* High-value flows were led by *Card Payment, **Deposit, **Refund, **Transfer, and **Bill Payment, while status monitoring isolated **Failed* and *Pending* transactions alongside *Success* (68.45%) for operational follow-up.

GitHub: [https://github.com/dipali31-prog](https://github.com/dipali31-prog)
