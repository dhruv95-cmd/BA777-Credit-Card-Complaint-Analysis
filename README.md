# Credit Card Complaint Priorities

**Boston University | Questrom School of Business**  
MS in Business Analytics | BA777 – Data Warehousing  
Team B09 | Fall 2026

## Interactive Dashboard and Application

- [View Tableau Dashboard](https://us-east-1.online.tableau.com/#/site/msbafall2026/workbooks/6202353/views)
- [Launch Interactive Credit Card Complaint Explorer](https://jimwangwwr.github.io/BA777-B09-Credit-Card-Complaint-Explorer/)
- [View Front-End Source Code and Prompts](https://github.com/jimwangwwr/BA777-B09-Credit-Card-Complaint-Explorer)

## Project Overview

Analysis of 313,144 credit card complaints filed with the Consumer Financial Protection Bureau (CFPB) between 2020 and 2025.

The project examines customer complaints from the perspective of a credit card company's complaint management team.

| Project Metric | Value |
|---|---:|
| Complaints analyzed | 313,144 |
| Analysis period | 2020–2025 |
| Growth in complaints | 3.2x |
| Public data sources | 3 |
| Analytical questions | 12 |

## Business Objectives

- Identify recurring customer issues that companies should prioritize.
- Compare complaint handling and resolution across credit card companies.
- Evaluate potential early warning indicators for future complaints.
- Understand geographic differences in complaint rates.

## Dashboard 1: What Customers Complain About

[![Dashboard 1](dashboard-1.png)](https://us-east-1.online.tableau.com/#/site/msbafall2026/views/B09-Credit-Card-Complaint-Dashboard/1_Whatcustomerscomplainabout?:iid=1)

Analysis of complaint growth, changing complaint categories, purchase disputes, credit bureau complaints and population-adjusted geographic trends.

## Dashboard 2: How Companies Handle Complaints

[![Dashboard 2](dashboard-2.png)](https://us-east-1.online.tableau.com/#/site/msbafall2026/workbooks/6202353/views)

Comparison of company response rates, complaint closure methods, monetary relief and dispute resolution practices.

## Interactive Credit Card Complaint Explorer

[![Interactive Application](credit-card-complaint-explorer.png)](https://jimwangwwr.github.io/BA777-B09-Credit-Card-Complaint-Explorer/)

An interactive application that allows users to explore and compare complaints by company, state, issue and customer group.

[Launch the live application](https://jimwangwwr.github.io/BA777-B09-Credit-Card-Complaint-Explorer/)

## Data Sources

- [CFPB Consumer Complaint Database](https://www.consumerfinance.gov/data-research/consumer-complaints/)
- [Federal Reserve Economic Data (FRED)](https://fred.stlouisfed.org/)
- [U.S. Census Bureau](https://www.census.gov/)

## Tools and Technologies

- Google BigQuery
- SQL
- Python
- Jupyter Notebook
- Tableau
- GitHub Pages

## Methodology

- Integrated six years of consumer complaint records.
- Cleaned and standardized complaint categories, company names, dates and missing values.
- Designed relational tables in Google BigQuery.
- Analyzed complaint volumes and changes in percentage shares.
- Distinguished credit bureau complaints from other company complaints.
- Adjusted geographic complaint rates using annual population estimates.
- Evaluated the relationship between interest rates and complaint trends.
- Developed interactive dashboards and a front-end application.

## Key Findings

- Credit card complaints increased from 28,526 in 2020 to 89,978 in 2025.
- Purchase problems accounted for nearly one-quarter of all complaints.
- Approximately seven in ten purchase complaints involved unresolved disputes.
- Credit reporting and investigation problems gained a substantial share of complaints.
- Purchase complaints lost percentage share despite increasing in absolute volume.
- Monetary relief rates varied considerably across major credit card issuers.
- Interest rate changes were not a reliable predictor of future interest and fee complaints.

## Business Recommendations

- Prioritize recurring customer issues and improve dispute resolution processes.
- Benchmark monetary relief and complaint handling practices against competitors.
- Monitor absolute complaint volumes alongside percentage shares.
- Analyze credit bureau complaints separately from card issuer complaints.
- Review complaint handling for vulnerable customer groups.

The objective is to improve customer satisfaction, prevent further escalations and reduce regulatory risk.

## My Individual Contributions

- Analyzed changes in complaint categories and their relative shares over time.
- Examined complaint growth by separating credit bureaus from other companies.
- Contributed to SQL analysis, data interpretation and business recommendations.
- Presented Dashboard 1, covering complaint trends, priority issues, purchase disputes and geographic distribution.

## Project Files

- [Jupyter Notebook – SQL Analysis and Methodology](B09-Credit-Card-Complaint-Priorities.ipynb)
- [Final Project Presentation](B09-Presentation-.pptx)
- [Original Front-End Repository](https://github.com/jimwangwwr/BA777-B09-Credit-Card-Complaint-Explorer)

## Team Members

Jim, Dhruv, Daniel, Mia and Ricardo.

## Academic Context

Completed as part of BA777 – Data Warehousing at Boston University's Questrom School of Business.

Note: The live Tableau dashboards may require university authentication. Dashboard screenshots are provided above for public viewing.
