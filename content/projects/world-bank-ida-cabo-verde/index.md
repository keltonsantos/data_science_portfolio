---
title: "World Bank IDA Loans to Cabo Verde"
date: 2023-01-07
description: "SQL and Tableau analysis of 1.12 million rows of IDA credits and grants: the biggest debtors, and what Cabo Verde has borrowed and repaid."
summary: "SQL and Tableau analysis of 1.12 million rows of IDA credits and grants: the biggest debtors, and what Cabo Verde has borrowed and repaid."
tags: ["SQL", "Tableau", "Development Finance", "Cabo Verde", "Data Visualization"]
projectType: "SQL · Tableau"
showTableOfContents: true
---

{{< facts role="Data analyst" tools="SQL, Tableau" data="1.12 million rows × 30 columns" date="January 2023" >}}

![Tableau dashboard of IDA credits and grants to Cabo Verde](feature-dashboard.png)

## Problem

The International Development Association (IDA) is the part of the World Bank Group that gives concessional credits, grants and guarantees to its member countries. Its Statement of Credits and Grants holds historical snapshots of every credit, in US dollars at historical rates.

I used it to answer four questions:

1. Who are IDA's top 10 debtors?
2. How much did Cabo Verde disburse from 2012 to 2022?
3. How much does Cabo Verde owe to IDA?
4. What are Cabo Verde's top 10 projects by amount disbursed?

This project was part of the [Data Analytics Accelerator bootcamp](https://www.datacareerjumpstart.com/) by Avery Smith.

## Data

[IDA Statement of Credits and Grants — Historical Data](https://finances.worldbank.org/Loans-and-Credits/IDA-Statement-Of-Credits-and-Grants-Historical-Dat/tdwh-3krx), from the World Bank.

- 1.12 million rows: each row is one credit or grant at a given month and year
- 30 columns; the main ones used were End of Period, Credit Number, Country, Credit Status, Project Name, **Disbursed Amount**, **Repaid to IDA** and **Due to IDA**

At over a million rows the file was too large for Excel, so I loaded it into a SQL database and used Tableau for the charts.

## Approach

### 1. Top 10 debtors of IDA

```sql
SELECT country, SUM("Due to IDA") AS "Total_Due"
FROM "IDA_Finance"
WHERE "End of Period" = '12/31/2021 12:00:00 AM'
GROUP BY "country"
ORDER BY "Total_Due" DESC
LIMIT 10;
```

![Bar chart of the top 10 countries by amount due to IDA](top_10.png)

India, Bangladesh and Pakistan are the top three debtors. All ten are in Asia or Africa:

![Map of the top 10 IDA debtor countries](map.png)

### 2. Disbursements to Cabo Verde, 2012–2022

The cumulative amount disbursed to Cabo Verde rises steadily:

![Cumulative amount disbursed to Cabo Verde by year](Stock_Disbursed.png)

Year by year, disbursements from 2019 to 2021 were much larger than before, which may reflect the response to the economic effects of Covid-19.

![Amount disbursed to Cabo Verde each year](disbursed_by_year.png)

### 3. What Cabo Verde owes to IDA

The data lists the country under both "Cabo Verde" and "Cape Verde", so I filtered on both names:

```sql
SELECT *
FROM "IDA_Finance"
WHERE "country" IN ('Cabo Verde', 'Cape Verde');
```

![Amount Cabo Verde owes to IDA over time](cv_debt.png)

Cabo Verde also repays IDA every year:

![Cumulative repayments from Cabo Verde to IDA](Stock_Repayment.png)

### 4. Top Cabo Verde projects by amount disbursed

![Bubble chart of Cabo Verde projects by amount disbursed](Projects.png)

The largest are the Transport Sector Reform, the Cabo Verde DPO and the Cabo Verde DPF FY22.

## Findings

{{< takeaway >}}As of November 2022, Cabo Verde owed about **458 million USD** to IDA and had repaid **96.6 million USD** in total.{{< /takeaway >}}

- The five countries with the most due to IDA are **India**, **Bangladesh**, **Pakistan**, **Nigeria** and **Vietnam**.
- Disbursements to Cabo Verde jumped from 2019 to 2021.

## Links

- **Dashboard:** [Tableau Public](https://public.tableau.com/authoring/IDA_Loasn_Global/Dashboard1#1)
- **Notebook:** [Jupyter version](https://keltonsantos.github.io/dataanalysis/projects/worldbank_project_html.html)
- **Data:** [World Bank Finances](https://finances.worldbank.org/Loans-and-Credits/IDA-Statement-Of-Credits-and-Grants-Historical-Dat/tdwh-3krx)
