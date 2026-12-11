---
title: "Massachusetts Schools Analysis"
date: 2023-01-06
description: "A Tableau report for a school board: which Massachusetts schools struggle most, which lead in math, and whether class size affects college attendance."
summary: "A Tableau report for a school board: which Massachusetts schools struggle most, which lead in math, and whether class size affects college attendance."
tags: ["Tableau", "Education", "Data Visualization"]
projectType: "Tableau"
showTableOfContents: true
---

{{< facts role="Data analyst" tools="Tableau Public" data="1,861 schools · 953,859 students" date="January 2023" >}}

![Tableau dashboard of Massachusetts school data](feature-dashboard.png)

## Problem

The task was to build a report showing a school board the state of the Massachusetts school system, answering three questions:

1. Which schools are struggling the most?
2. Which are the top math schools in the state?
3. How does class size affect college attendance?

This project was part of the [Data Analytics Accelerator bootcamp](https://www.datacareerjumpstart.com/) by Avery Smith.

## Data

Massachusetts education data for 1,861 schools and 953,859 students, loaded into [Tableau Public](https://public.tableau.com/app/discover) from CSV.

![The dataset connected in Tableau](data.png)

Tableau features used: bar, scatter, pie and line charts, colour, size, labels and tooltips, KPI numbers (BANs) and reference lines.

![The project in Tableau Public](tableau_public.png)

## Approach

### 1. Schools that are struggling most

A bar chart of graduation rates shows the 10 schools with the lowest rates.

![Bar chart of the 10 schools with the lowest graduation rates](bar_chart.png)

### 2. Top math schools

The board sees 4th-grade math as key to students' futures and wanted to find the districts above a 50% pass rate on the MCAS 4th Grade Math test, to invite their teachers to train others. Four passed the threshold:

- Community Day Charter Public School — R. Kingman Webster
- Community Day Charter Public School — Prospect
- Community Day Charter Public School — Gateway
- Orleans

![Chart of MCAS 4th grade math pass rates with a 50% threshold](math.png)

### 3. Class size and college attendance

The board was considering building more schools to lower average class size, hoping to raise the share of students attending college. A scatter plot of average class size against % attending college gives an R² of 0.19: class size explains only 19% of the variation in college attendance, too little to support the investment on its own.

![Scatter plot of average class size against percent attending college](scatter.png)

## Findings

{{< takeaway >}}Class size explains only **19%** of the variation in college attendance (R² = 0.19), so building schools to cut class size is unlikely, by itself, to raise attendance much.{{< /takeaway >}}

- Four schools passed the board's 50% threshold for 4th-grade math.
- The average class size is 18 students.

## Links

- **Notebook:** [Jupyter version](https://keltonsantos.github.io/dataanalysis/projects/tableau_project_html.html)
