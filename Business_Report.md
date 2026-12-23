# 📊 Zomato Market Intelligence — Business Report

**Prepared by:** Om Patil  
**Dataset:** Zomato India Restaurant Data (6,513 Restaurants across 20+ Cities)  
**Tools Used:** Python, Pandas, Matplotlib, Seaborn  

---

## Executive Summary

This report analyses 6,513 restaurants across India listed on Zomato to identify
high-performing markets, successful cuisine categories, and key features that
drive restaurant performance. The analysis reveals three clear opportunities for
Zomato's growth strategy in the Indian market.

---

## 1. City Level Analysis

### Top Performing Cities by Average Revenue Score

| Rank | City | Avg Revenue Score |
|------|------|-------------------|
| 1 | Bangalore | 40.82 |
| 2 | Kolkata | 37.12 |
| 3 | Hyderabad | 34.14 |

### Lowest Performing Cities by Average Revenue Score

| Rank | City | Avg Revenue Score |
|------|------|-------------------|
| 1 | Faridabad | 14.02 |
| 2 | Ghaziabad | 14.60 |
| 3 | Noida | 15.20 |

### Highest Rated Cities

| Rank | City | Avg Rating |
|------|------|------------|
| 1 | Secunderabad | 4.50 |
| 2 | Bangalore | 4.38 |
| 3 | Hyderabad | 4.34 |

### Key Finding
Bangalore leads in both Revenue Score (40.82) and average rating (4.38),
making it the strongest performing market on Zomato in India.
Faridabad, Ghaziabad, and Noida show the lowest Revenue Scores — these are
**underserved, high-potential markets** for expansion.

---

## 2.  Cuisine Analysis

### Top Cuisines by Total Revenue Score

| Rank | Cuisine | Total Revenue Score |
|------|---------|---------------------|
| 1 | North Indian | 6,601.97 |
| 2 | North Indian, Chinese | 5,322.65 |
| 3 | North Indian, Mughlai | 4,439.19 |

### Key Finding
North Indian cuisine dominates across all revenue metrics. The top 3
highest-revenue cuisine categories all feature North Indian as a primary
or combined offering — accounting for the majority of total platform revenue.
This signals strong, consistent demand for North Indian food across all
Indian cities on Zomato.

---

## 3.  Restaurant Performance Segmentation

Restaurants were segmented into three performance tiers based on Revenue Score:

| Segment | Count | % with Online Delivery |
|---------|-------|------------------------|
| High | 2,215 | 41.53% |
| Medium | 2,149 | 36.95% |
| Low | 2,149 | 28.52% |

### Key Finding
High-performing restaurants are **45.6% more likely** to offer Online Delivery
compared to Low-performing restaurants (41.53% vs 28.52%). This is a strong
signal that Online Delivery is a meaningful driver of restaurant performance
on the Zomato platform.

---

## 4.  Pricing Analysis

Restaurants in **Price Range 3** show the best balance of customer satisfaction
and Revenue Score — indicating that the mid-to-premium segment (₹600–₹1,200
for two) is the optimal pricing tier for performance on Zomato.

---

## 5.  Business Recommendations

### Recommendation 1 — Expand in Underserved NCR Cities
Faridabad (14.02), Ghaziabad (14.60), and Noida (15.20) show significantly
lower Revenue Scores compared to Bangalore (40.82) and Kolkata (37.12).
These NCR cities have large urban populations but low restaurant performance
on Zomato — representing a clear opportunity for targeted restaurant
onboarding and marketing campaigns.

### Recommendation 2 — Prioritize North Indian Cuisine Onboarding
North Indian cuisine generates the highest total Revenue Score (6,601) and
the most votes across all cuisine categories. Zomato should actively onboard
North Indian restaurants in Tier-2 cities where this cuisine is underrepresented
to capture unmet demand.

### Recommendation 3 — Drive Online Delivery Adoption
Only 28.52% of Low-performing restaurants offer Online Delivery, compared to
41.53% of High performers. Zomato should run a targeted campaign to onboard
Low and Medium segment restaurants onto its delivery platform — this single
feature change has the highest potential to improve their performance tier.

---

## 6. Limitations

> *Revenue Score is a demand-quality proxy derived from Votes (50%),
> Aggregate Rating (30%), and Average Cost for Two (20%) using Min-Max
> normalization. Actual transaction revenue was not available in this dataset.
> All revenue-related findings should be interpreted as relative performance
> indicators, not absolute financial figures.*

---

*This analysis was conducted as part of the Zomato Market Intelligence portfolio project.*  
*GitHub: [Zomato-Market-Intelligence-India](https://github.com/ompatilm4-web)*