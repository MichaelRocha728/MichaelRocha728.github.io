---
layout: default
title: OM 621 Assignments
---

[View the repository on GitHub](https://github.com/MichaelRocha728/om621-assignments)


# OM 621: Forecasting U.S. Airline Departures

This is my OM 621 Visual Analytics final project at Cal State San Marcos. I worked with Mireya Cervantes and Catherine Phan.

## Executive Summary

Our question was how many flights airlines and airports should plan for next year. We used monthly U.S. departing flight data from the Bureau of Transportation Statistics (1987 to 2026). We cleaned the data and built a forecast in a Python notebook, then showed our findings in a Power BI dashboard and a 10 minute presentation.

**Main findings:**
- We forecast about **7.19 million flights** from August 2026 to July 2027, about **4% more** than the last 12 months.
- **July is the busiest month and February is the slowest**, and this pattern repeats every year.
- Our forecast method was off by only **1.4%** when we tested it on the last 12 months.

**Recommendation:** Airlines and airports should plan for about 4% more flights next year and staff up for July.

![Dashboard](https://raw.githubusercontent.com/MichaelRocha728/om621-assignments/main/plots/dashboard_1_big_picture.png)

## Assignments Overview

- **Assignment 1:** Picked our question and planned our 3-minute story with a storyboard.
- **Progress report:** Cleaned the data and tested our first forecast.
- **Final project:** Finished the forecast, built the Power BI dashboard, and presented our findings.

## 3-Minute Story

1. **The Big Picture:** Flights peaked in 2007 and dropped 37% during COVID-19.
2. **Patterns of Travel:** July is the busiest month and February is the slowest, every year.
3. **Differences:** Frontier and United grew the most since 2019, and the Mountain West grew while the East shrank.
4. **What Comes Next:** We forecast about 4% more flights next year, peaking in July 2027.


## Storyboard

We planned our dashboard as five pages, with each page telling one part of the story.

**Page 1, The Big Picture:** Sets the scene. Flights peaked in 2007, and COVID-19 was the biggest drop.

**Page 2, Patterns of Travel:** Shows the seasonal pattern. July is the busiest month and February is the slowest.

**Page 3, Differences:** Compares airlines and states. Frontier and United grew the most since 2019.

**Page 4, What Comes Next:** Gives the forecast. About 7.19 million flights next year, 4% more.

**Page 5, Data, Terms & Definitions:** Explains where the data came from and how we cleaned it.

![Patterns of Travel](https://raw.githubusercontent.com/MichaelRocha728/om621-assignments/main/plots/dashboard_2_patterns.png)
![Differences](https://raw.githubusercontent.com/MichaelRocha728/om621-assignments/main/plots/dashboard_3_differences.png)
![What Comes Next](https://raw.githubusercontent.com/MichaelRocha728/om621-assignments/main/plots/dashboard_4_forecast.png)

## Folders

- `data/` – the flight and population data
- `notebook/` – the Python notebook
- `plots/` – charts and dashboard screenshots
- `pbi/` – the Power BI dashboard file
- `final_presentation.mp4` – our presentation recording

## References

Bureau of Transportation Statistics. (2026). *Departures (Airline Performance)* [Data set]. Sage Data. https://data.sagepub.com

Anthropic. (2026). *Claude* [Large language model]. https://claude.ai

## AI Use

I used Claude to help organize this README. The analysis was done by our group.
