---
title: "NBA 2021/22 Season Analysis"
date: 2023-01-11
description: "A Tableau case study of 605 NBA players, framed as an entry-level data analyst interview with the Utah Jazz."
summary: "A Tableau case study of 605 NBA players, framed as an entry-level data analyst interview with the Utah Jazz."
tags: ["Tableau", "Sports Analytics", "Data Visualization"]
projectType: "Tableau"
showTableOfContents: true
---

{{< facts role="Data analyst" tools="Tableau" data="605 rows × 30 columns" date="January 2023" >}}

![NBA 2021/22 season Tableau story](feature-home.png)

## Problem

For this project I imagined I was interviewing with the Utah Jazz for an entry-level data analyst role, and answered four questions about the 2021/22 season:

1. How did players compare on total points, assists and rebounds?
2. Which position was the most efficient at 3-pointers for each team?
3. How many points did each team score?
4. Which players made more than 350 assists, by position?

This project was part of the [Data Analytics Accelerator bootcamp](https://www.datacareerjumpstart.com/) by Avery Smith.

## Data

[Basketball Reference — 2021/22 NBA player totals](https://www.basketball-reference.com/leagues/NBA_2022_totals.html), downloaded as CSV and loaded into Tableau.

- 605 rows: each row is one player's season statistics
- 30 columns, including Player, Position, Age, Team, Games, Field Goals, 3-Point Field Goals, Free Throws and Assists

Tableau features used: multiple data sources, scatter and bubble plots, area chart, heatmap, drill-down, tooltips and Tableau Stories.

## Approach

### 1. Points, assists and rebounds by player

![Bubble chart of total points, assists and rebounds by player](Bubble.png)

Trae Young had the most points (2,155) and assists (737) of the season, and Nikola Jokić the most rebounds (1,019). Chris Paul had the second-most assists (702) but fewer than half of Young's points. Among shooting guard/point guard (SG-PG) players, Tyrese Haliburton led on points (1,181), assists (628) and rebounds (311).

### 2. Most efficient 3-point position by team

A table of teams against positions shows the Sacramento Kings' power forwards had the best 3-point percentage (around 50%), followed by the LA Clippers' small forwards (around 47%). The Utah Jazz's centers had the lowest (around 0%).

![Table of 3-point percentage by team and position](table.png)

### 3. Total points by team

Minnesota scored the most points (9,507) and Oklahoma City the fewest (8,506).

![Bar chart of total points scored by each team](stacked_chart.png)

### 4. Players with more than 350 assists, by position

![Tree map of players with more than 350 assists by position](tree_map.png)

The players with the most assists in each position were James Harden (PG), Derrick White (SG), Giannis Antetokounmpo (PF), Nikola Jokić (C) and Khris Middleton (SF). Jokić was the only center, and Middleton the only small forward, to pass 350 assists.

## Findings

{{< takeaway >}}**Trae Young** led the league in both points (2,155) and assists (737), while **Nikola Jokić** led in rebounds (1,019).{{< /takeaway >}}

- The Sacramento Kings' power forwards were the most efficient 3-point shooters (around 50%).
- Minnesota scored the most points of any team (9,507).

## Links

- **Dashboard:** [Tableau Public](https://public.tableau.com/views/NBA_Analysis_16733865248050/Bubble?:language=en-US&:display_count=n&:origin=viz_share_link)
- **Notebook:** [Jupyter version](https://keltonsantos.github.io/dataanalysis/projects/nba_project_html.html)
- **Data:** [Basketball Reference](https://www.basketball-reference.com/leagues/NBA_2022_totals.html)
