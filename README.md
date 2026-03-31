🍽️ Zomato Restaurant Analysis — Delhi NCR
> Analyzing dining trends, pricing patterns, and delivery experience across 1,965 restaurants in Delhi NCR using Python and Power BI.

---

## 📊 Dashboard Preview

[Dashboard Overview](visuals/Analysis2.png)
[Filtered View — Khan Market](Analysis.png)

---

## 🗂️ Project Overview

This project performs end-to-end data analysis on Zomato restaurants data for Delhi NCR. 
Starting from raw data with 15 columns, the pipeline cleans, transforms, and visualizes 
restaurant patterns across localities, price segments, and cuisine categories.

---

## 🔍 Key Insights

1. 📍 **Popularity ≠ Quality**: Connaught Place has the highest restaurant density (69 restaurants) 
   yet ranks below Cyber Hub Gurgaon in average dining rating (4.33), showing that the 
   most visited area is not the highest rated.

2. 🛵 **Delivery degrades experience**: Across all localities, dining ratings (avg 4.14) 
   consistently outperform delivery ratings (avg 3.96) — a systematic 0.18-point gap 
   indicating the delivery experience lowers perceived quality.

3. 💸 **Premium pricing doesn't guarantee better ratings**: The scatter of price vs dining 
   rating shows no strong correlation — expensive restaurants are not meaningfully better 
   rated than mid-range ones in NCR.

4. 🍛 **North Indian dominates**: 25% of all restaurants list North Indian as their primary 
   cuisine — the single largest category across NCR.

5. 💰 **Price distribution**: 1,965 restaurants split into Budget (₹0–500): 705 restaurants, 
   Mid-range (₹500–1,500): 806 restaurants, Premium (₹1,500+): 454 restaurants — 
   thresholds set based on quartile distribution of the data.

---

## 🧹 Data Decisions

- 📦 **402 null Delivery Ratings retained as NaN** — not filled with 0, because 0 would 
  misrepresent dine-only restaurants as poorly rated. Nulls are excluded from delivery 
  analysis automatically.
- 🗑️ **5 columns dropped**: Website, Address, Phone_No, Known_For2, Known_For22 — 
  no analytical value.
- 📐 **Price segment thresholds** based on quartile distribution (Q1=₹500, Q3=₹1,500) 
  rather than arbitrary fixed values.
- ⭐ **Best Restaurant measure** uses a minimum 100-review threshold to ensure statistical 
  reliability — a restaurant with 4.9 rating from 2 reviews is excluded.

---

## 🖥️ Dashboard Features

- 🏆 Dynamic **Best Rated Restaurant** card (updates on locality filter, min 100 reviews)
- 📍 **Locality slicer** — filter all visuals by area
- 💲 **Price Segment slicer** — Budget / Mid-range / Premium
- 🛵 Dining vs Delivery rating comparison by locality
- 📊 Top localities by restaurant count
- 🍽️ Cuisine category donut chart

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| 🐍 Python (pandas) | Data cleaning, EDA, feature engineering |
| 📉 Matplotlib / Seaborn | Exploratory visualizations |
| 📊 Power BI (Fabric) | Interactive dashboard |
| 📓 Jupyter Notebook | Analysis environment |
| 🐙 GitHub | Version control and portfolio |

---

## 📁 Dataset

**Source**: [Kaggle — Zomato Restaurants in Delhi NCR](https://www.kaggle.com/datasets/aestheteaman01/zomato-restaurants-in-delhi-ncr)  
**Raw rows**: 1,965 | **Columns after cleaning**: 11  
**Price range**: ₹100 – ₹8,000 for two people

---

## ▶️ How to Run
```bash
git clone https://github.com/YOUR_USERNAME/zomato-ncr-restaurant-analysis
cd zomato-ncr-restaurant-analysis
pip install pandas matplotlib seaborn
# Open notebooks/zomato_ncr_analysis.ipynb in Jupyter
```

---

## 👩‍💻 Author

Aaliya Gupta  
[LinkedIn]((https://www.linkedin.com/in/aaliya-gupta/)) | [GitHub]((https://github.com/aaliyaagupta))
