# 📊 Global YouTube Statistics Dashboard | Power BI

## 📌 Project Overview

This project is an interactive **Global YouTube Statistics Dashboard** developed using Microsoft Power BI. It focuses on analyzing YouTube channel statistics and understanding channel performance through data visualization.

The dashboard provides insights into channel rankings, subscriber counts, video uploads, video views, channel categories, and channel types.

The main objective is to transform YouTube statistics into meaningful insights that help understand the performance and distribution of popular YouTube channels.

## 🎯 Project Objectives

- Analyze global YouTube channel statistics.
- Identify and understand channel rankings.
- Explore subscriber distribution across different channels.
- Analyze video uploads and viewing performance.
- Compare channel categories and channel types.
- Examine video views over the last 30 days.
- Build interactive visualizations to communicate insights effectively.

## 🛠️ Tools & Technologies Used

- Microsoft Power BI Desktop
- Power BI Service
- Power Query
- DAX (Data Analysis Expressions)
- Data Visualization
- GitHub

## 📂 Dataset Description

The project uses a dataset named **Global YouTube Statistics**.

The dataset contains information about YouTube channels and their performance.

### Important columns used in the analysis

| Column | Description |
|---|---|
| rank | Ranking of YouTube channels |
| subscribers | Number of channel subscribers |
| uploads | Total uploaded videos |
| video_views_rank | Ranking based on video views |
| video_views_for_the_last_30_days | Views received during the last 30 days |
| channel_type | Type of YouTube channel |
| channel_type_rank | Ranking within channel type |
| category | YouTube channel category |

## 📊 Dashboard Pages & Analysis

### 1. YouTube Statistics Overview

This page provides an overview of YouTube channel statistics.

Key analysis:
- Channel uploads
- Video views ranking
- Views during the last 30 days
- Upload trends and performance

Visualizations:
- KPI Cards
- Line Chart

### 2. Channel & Category Analysis

This page explores the distribution and performance of YouTube channels across different categories and channel types.

Key analysis:
- Channel type comparison
- Category-wise subscriber analysis
- Subscriber distribution
- Total uploads

Visualizations:
- Radar Chart
- Packed Bubble Chart
- Table
- KPI Card

### 3. Channel Ranking Analysis

This page provides a deeper exploration of YouTube channel rankings and categories.

Visualizations:
- Decomposition Tree

The decomposition tree helps explore channel ranking data by category and understand how the data can be broken down across different dimensions.

## 📐 DAX Calculation

The project includes a DAX calculation for average views over the last 30 days.

```dax
Average Views Last 30 Days =
CALCULATE(
    AVERAGE('YouTube'[Views]),
    DATESINPERIOD(
        'Calendar'[Date],
        TODAY(),
        -30,
        DAY
    )
)
```

Note: This is the DAX query stored in the project. Check the actual model table and column names before reusing it in another Power BI file.

## 📸 Dashboard Preview

### Page 1 – YouTube Statistics Overview

![YouTube Overview](Dashboard-Screenshots/Page-1.png)

### Page 2 – Channel & Category Analysis

![Channel Analysis](Dashboard-Screenshots/Page-2.png)

### Page 3 – Channel Ranking Analysis

![Ranking Analysis](Dashboard-Screenshots/Page-3.png)

## 💡 Key Skills Demonstrated

- Data Analysis
- Data Cleaning and Transformation
- Data Modeling
- DAX Calculations
- KPI Development
- Data Visualization
- Interactive Dashboard Design
- Business Intelligence

## 📁 Project Files

- `Power BI Capstone.pbix` – Complete Power BI project file.
- `Dataset/` – Dataset used in the analysis, if shared separately.
- `Dashboard-Screenshots/` – Dashboard screenshots.
- `README.md` – Project documentation.

## 🔗 Interactive Power BI Dashboard

[Click Here to View My Power BI Dashboard](YOUR_POWER_BI_REPORT_LINK)

## 👨‍💻 Author

**Your Name**

Data Analytics | Power BI | SQL | Excel | Data Visualization

---

⭐ If you find this project interesting, feel free to explore the repository!

