# 👥 RFM Customer Segmentation Analysis
### Python Portfolio Project | Pandas | Matplotlib | Seaborn | Google Colab

---

## 📌 Project Overview

This project performs a full **RFM (Recency, Frequency, Monetary)** customer segmentation analysis on 1,000 customers to identify key customer groups and provide actionable marketing recommendations for each segment.

---

## 🔧 Tools & Libraries Used
- **Python** — core language
- **Pandas** — data manipulation and analysis
- **Numpy** — statistical calculations
- **Matplotlib** — data visualization
- **Seaborn** — advanced beautiful charts
- **Google Colab** — development environment

---

## 🧠 What is RFM Analysis?

RFM is the most widely used customer analysis framework in marketing:

| Letter | Metric | Question |
|--------|--------|----------|
| **R**ecency | Last purchase date | When did they last buy? |
| **F**requency | Total orders | How often do they buy? |
| **M**onetary | Total spend | How much do they spend? |

---

## 📊 Dataset

- **1,000 customers** with 9 features
- Columns: `customer_id`, `age`, `gender`, `country`, `total_orders`, `total_spend`, `last_purchase_days`, `preferred_category`, `loyalty_score`
- **Zero missing values** — clean dataset ready for analysis

---

## 🔍 Project Structure
```
Cell 1 → Load & explore data
Cell 2 → Exploratory Data Analysis (EDA)
Cell 3 → RFM Customer Segmentation
Cell 4 → Visualizations
Cell 5 → Business Insights & Recommendations
```

---

## 👥 Customer Segments Identified

| Segment | Customers | Avg Spend | Avg Orders | Days Since Purchase |
|---------|-----------|-----------|------------|---------------------|
| Champion | 196 | $6,770 | 35 orders | 15 days |
| Loyal | 192 | $2,242 | 15 orders | 36 days |
| At Risk | 191 | $994 | 7 orders | 91 days |
| Lost | 217 | $301 | 3 orders | 240 days |
| New | 204 | $184 | 2 orders | 17 days |

---

## 💡 Key Findings & Recommendations

**1. Champions (19.6%)** — highest value customers spending $6,770 on average.
→ Reward with VIP programs and early access to new products.

**2. Loyal Customers (19.2%)** — regular buyers with strong spend.
→ Upsell premium products and offer loyalty rewards to push them to Champion.

**3. At Risk (19.1%)** — going quiet after 91 days of inactivity.
→ Launch re-engagement campaigns with personalised discounts immediately.

**4. Lost Customers (21.7%)** — largest group, inactive for 240 days.
→ Win-back campaign with strong incentive — if no response, deprioritise budget.

**5. New Customers (20.4%)** — just joined, low spend.
→ Nurture with onboarding emails and first purchase discounts to build loyalty.

---

## 📈 Visualizations

- Customer Segment Distribution — bar chart
- Average Spend per Segment — horizontal bar chart
- More visualizations in notebook

---

## 🧠 Python Skills Demonstrated

| Skill | Where Used |
|-------|-----------|
| `Pandas` | Load, explore and transform data |
| `df.groupby()` | Aggregate data by segment |
| `df.apply()` | Apply segmentation rules to every row |
| `value_counts()` | Count customers per segment |
| `Matplotlib` | Build and customize charts |
| `Seaborn` | Beautiful styled visualizations |
| `enumerate()` | Add labels on top of chart bars |
| `f-strings` | Format numbers as currency |

---
