# 🍕 Real-World Data Project — Pizza Place Sales Analysis

An end-to-end data analysis project on a **real retail dataset** — a full year of pizza orders from a pizza restaurant.

## 📦 Dataset

**Pizza Place Sales** — sourced from [Kaggle](https://www.kaggle.com/datasets/mysarahmadbhat/pizza-place-sales)

- **49,574** pizza orders
- Covers the full year of **2015**
- Columns: order ID, date, time, pizza name, size, type, price

## 📁 Files

```
retail-project/
├── Pizza_Sales_Analysis.ipynb  ← Open this in Jupyter
├── pizza_sales.csv             ← The real dataset
├── requirements.txt            ← Libraries needed
└── README.md                   ← This file
```

## 🚀 How to Run

```bash
# 1. Install libraries
pip install -r requirements.txt

# 2. Launch Jupyter
jupyter notebook

# 3. Open Pizza_Sales_Analysis.ipynb and run all cells
```

## 📊 What's Inside the Notebook

| Step | What it does |
|------|-------------|
| 1 | Import libraries |
| 2 | Load and clean the dataset |
| 3 | Explore shape, types, missing values |
| 4 | Business insights (revenue, top pizzas, best day) |
| 5 | 6 visualizations (type, size, monthly trend, weekday, top 10, price distribution) |
| 6 | Predict daily revenue using Linear Regression |
| 7 | Conclusions and key findings |

## 🔍 Key Findings

- 💰 Total Revenue (2015): **~$817,860**
- 📦 Total Orders: **~21,350**
- 🏆 Best Category: **Classic pizzas**
- 📏 Best Size: **Large (L)**
- 📅 Busiest Day: **Friday**
- 🤖 Prediction R² Score: **~0.80+**

## 🛠️ Technologies

`Python` `pandas` `numpy` `matplotlib` `seaborn` `scikit-learn` `Jupyter`

---
*Dataset: [Pizza Place Sales on Kaggle](https://www.kaggle.com/datasets/mysarahmadbhat/pizza-place-sales)*
