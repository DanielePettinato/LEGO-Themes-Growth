# LEGO Themes Growth & Complexity Analysis (1970–2022)

## Overview

This project analyzes the long-term evolution of LEGO theme groups from 1970 to 2022.  
The objective is to examine how LEGO’s portfolio evolved over time in terms of:

- Production volume (number of sets released)
- Product complexity (average number of pieces per set)

The analysis focuses on theme-level trends, highlighting structural shifts in LEGO’s strategy, the rise of licensed themes, and the expansion of advanced categories.

---

## Dataset

The analysis is based on the LEGO dataset found on the Maven Analytics Data Playground platform, available at: [Maven Analytics – LEGO Sets Dataset](https://mavenanalytics.io/data-playground/lego-sets), containing historical information about LEGO sets, including:

- Set name
- Year of release
- Theme group
- Number of pieces

The dataset spans from 1970 to 2022 and allows both volume-based and complexity-based analysis at theme level.

---

## Workflow

### Analysis (Pivot Tables)

Two main analytical approaches were developed:

#### 1. Average Pieces by Theme and Year
- Calculated the average number of pieces per theme group per year.
- Identified long-term complexity growth.
- Observed peaks driven by large, specialized sets.

#### 2. Count of Sets by Theme and Year
- Calculated the total number of sets released per theme group each year.
- Analyzed production expansion and diversification.
- Highlighted major growth areas such as Licensed themes.

Both analyses were combined to distinguish whether changes were driven by:
- Larger individual sets
- Portfolio expansion
- Strategic theme shifts

---

## Dashboard (Excel)

An interactive dashboard was built using:

- Pivot Charts
- Slicers (Theme Group, Year)
- Connected PivotTables

The dashboard allows dynamic filtering to explore:

- Growth of Licensed themes (introduced in 1999, expanding significantly by 2022)
- Increasing complexity in Technical and Model Making categories
- Decline or discontinuation of themes such as Girls, Historical, Junior, and Constraction

---

## Key Findings

- A strong overall increase in annual LEGO releases, from ~40–70 sets per year in the 1970s–1980s to ~800–900 sets per year in 2015–2022.
- Licensed themes, introduced in 1999, became one of the main drivers of portfolio expansion.
- Technical and Model Making themes show a clear upward trend in average piece count.
- Some legacy themes were phased out over time, reflecting strategic portfolio restructuring.

---

## Tools and Technologies Used

| Step | Tool |
|------|------|
| Data cleaning & analysis | Microsoft Excel |
| Pivot analysis | Excel PivotTables |
| Interactive dashboard | Excel PivotCharts & Slicers |

---

## 📁 Repository Structure

```text
LEGO-Themes-Growth-Analysis/
├── Avg_Pieces_Pivot_Screenshot.png   # Pivot: average pieces by theme/year
├── Count_Sets_Pivot_Screenshot.png   # Pivot: number of sets by theme/year
├── Dashboard_Screenshot.png          # Interactive dashboard preview
├── LEGO_Themes_Growth.xlsx           # Excel file with dataset, pivots, dashboard
└── README.md                         # Project documentation
```

## How to Reproduce

1. Download the LEGO dataset from the link above.
2. Open the Excel file included in this repository.
3. Review the PivotTables used for:
   - Average Pieces analysis
   - Count of Sets analysis
4. Navigate to the **Dashboard** sheet.
5. Use slicers to explore theme evolution dynamically by year and theme group.

---

## License

- Dataset usage follows the original terms provided by Maven Analytics.
- This project is developed for educational and portfolio purposes only.
