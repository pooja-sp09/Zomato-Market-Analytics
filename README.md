<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=Zomato%20Market%20Intelligence&fontSize=42&fontColor=fff&animation=twinkling&fontAlignY=38&desc=India%20Restaurant%20Analysis%20%7C%20Data%20Analyst%20Portfolio&descAlignY=58&descSize=16" width="100%"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=E23744&center=true&vCenter=true&width=700&lines=6%2C513+Indian+Restaurants+Analysed+%F0%9F%8D%BD%EF%B8%8F;End-to-End+Data+Analysis+%F0%9F%93%8A;Feature+Engineering+%2B+Business+Insights+%F0%9F%92%A1;Python+%7C+Pandas+%7C+Seaborn+%7C+Matplotlib)](https://git.io/typing-svg)

</div>

---

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

</div>

---

## 📌 Project Overview

This project performs an **end-to-end market intelligence analysis** on **6,513 Indian restaurants** listed on Zomato across 20+ cities. The goal was to go beyond basic EDA and answer real business questions — which cities should Zomato expand into, which cuisines drive the most revenue, and what features separate high-performing restaurants from low ones.

The analysis delivers **3 actionable business recommendations** backed by data, documented in a formal Business Report.

---

## 📦 Dataset

| Property | Details |
|---|---|
| Source | Kaggle — Zomato Restaurant Dataset |
| Scope | India Only (filtered from global data) |
| Restaurants | 6,513 after cleaning |
| Features | 12 analytical columns |
| Key Columns | City, Cuisines, Aggregate Rating, Votes, Average Cost for Two, Online Delivery, Table Booking |

---

## ❓ Business Questions Answered

| # | Question |
|---|---|
| 1 | Which city should Zomato focus on for expansion? |
| 2 | Which cuisines are most commercially successful? |
| 3 | What do high-performing restaurants have in common? |
| 4 | What is the optimal pricing tier for customer satisfaction? |
| 5 | Does Online Delivery impact restaurant performance? |

---

## 📊 Key Insights

> **1. Bangalore is India's top performing Zomato market**
> Bangalore leads with an average Revenue Score of **40.82**, followed by Kolkata (37.12)
> and Hyderabad (34.14). It also ranks 2nd in average rating at **4.38/5**.

> **2. Faridabad, Ghaziabad & Noida are severely underserved**
> These NCR cities score just **14.02, 14.60, and 15.20** respectively —
> nearly 3× lower than Bangalore. Large urban populations, low competition
> = high expansion opportunity for Zomato.

> **3. North Indian cuisine dominates revenue**
> North Indian cuisine generates a total Revenue Score of **6,601** —
> 24% higher than the next category (North Indian + Chinese at 5,322).

> **4. Online Delivery is a strong performance driver**
> High-performing restaurants are **45.6% more likely** to offer Online Delivery
> compared to low performers (41.53% vs 28.52%).

---

## 🗂️ Project Structure

```
Zomato-Market-Intelligence-India/
├── Data/
│   ├── zomato.csv                 ← Original Kaggle dataset
│   └── cleaned_data.csv           ← Cleaned & processed dataset
├── Notebooks/
│   ├── 01_Data_Cleaning.ipynb     ← Preprocessing, feature engineering, Revenue Score
│   ├── 02_EDA.ipynb               ← Exploratory Data Analysis & visualizations
│   └── 03_Business_Insights.ipynb ← City, cuisine, performance & pricing analysis
├── Dashboard/                     ← Tableau dashboard files
├── Business_Report.md             ← Full business report with recommendations
├── requirements.txt
└── README.md
```

---

## ⚙️ Feature Engineering — Revenue Score

Since transaction data was unavailable, a **Revenue Score (0–100)** was derived as a weighted composite of three demand-quality signals:

$$\text{Revenue Score} = (\text{Votes}_{norm} \times 0.5 + \text{Rating}_{norm} \times 0.3 + \text{Cost}_{norm} \times 0.2) \times 100$$

| Component | Weight | Rationale |
|---|---|---|
| Votes | 50% | Demand signal — footfall proxy |
| Aggregate Rating | 30% | Quality signal — repeat visits |
| Average Cost for Two | 20% | Price point — revenue per table |

> *All values normalized using Min-Max scaling before weighting.*

---

## 🛠️ Tools & Libraries

| Tool | Purpose |
|---|---|
| `pandas` | Data loading, cleaning, aggregation |
| `numpy` | Numerical operations |
| `matplotlib` | Base visualizations |
| `seaborn` | Statistical plots & heatmaps |
| `scikit-learn` | Min-Max normalization (Revenue Score) |

---

## 📋 Business Recommendations Summary

| # | Recommendation | Based On |
|---|---|---|
| 1 | Expand into Faridabad, Ghaziabad & Noida | Revenue Score gap vs top cities |
| 2 | Prioritize North Indian cuisine onboarding in Tier-2 cities | Cuisine revenue dominance |
| 3 | Drive Online Delivery adoption in Low/Medium segment restaurants | 45.6% performance gap |

> 📄 Full analysis and recommendations → [Business_Report.md](./Business_Report.md)



## 📸 Sample Visualizations

> 📌 **Top Cities by Average Revenue Score**
> *(Replace with: `![City Revenue](Data/charts/city_revenue.png)`)*

> 📌 **Top Cuisines by Total Revenue Score**
> *(Replace with: `![Cuisine Revenue](Data/charts/cuisine_revenue.png)`)*

> 📌 **Online Delivery Adoption by Performance Segment**
> *(Replace with: `![Delivery Performance](Data/charts/performance_delivery.png)`)*

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer&animation=twinkling" width="100%"/>

