# Assignment 11 – Data Visualization with Matplotlib

This assignment explores the core plot types in **Matplotlib** using two Kaggle datasets. Each task is solved in the notebook `Assignment_11_Matplotlib.ipynb`.

## 📁 Project Structure

```
.
├── Assignment_11_Matplotlib.ipynb   # Solutions for Tasks 1–7
├── Chocolate Sales.csv              # Kaggle dataset (Tasks 1, 2, 3, 5, 6)
├── amazon_sales_dataset.csv         # Kaggle dataset (Tasks 4, 7)
└── README.md
```

## 📊 Datasets

| Dataset | Source | Key Columns Used |
|---|---|---|
| **Chocolate Sales** | Kaggle | `Month`, `Product`, `Amount`, `Boxes Shipped` |
| **Amazon Sales** | Kaggle | `order_date`, `total_revenue`, `customer_region`, `product_category`, `price` |

> Download both CSV files from Kaggle and place them in the same folder as the notebook.

## 🛠️ Requirements

- Python 3.8+
- numpy
- pandas
- matplotlib
- jupyter

```bash
pip install numpy pandas matplotlib jupyter
```

## ▶️ How to Run

```bash
jupyter notebook Assignment_11_Matplotlib.ipynb
```

Then run all cells in order (**Kernel → Restart & Run All**).

## ✅ Tasks Overview

| # | Task | Dataset | Description |
|---|------|---------|-------------|
| 1 | **Line Plot** (Sales Trend) | Chocolate Sales | Total sales per month (Jan–Aug) with markers, title, axis labels and grid. |
| 2 | **Scatter Plot** | Chocolate Sales | Relationship between `Boxes Shipped` and `Amount`, with title and axis labels. |
| 3 | **Bar Plot** | Chocolate Sales | Vertical (`plt.bar`) and horizontal (`plt.barh`) bar charts of monthly total sales. |
| 4 | **Multiple Bar Plot** | Amazon Sales | Side-by-side monthly revenue comparison for **2022 vs 2023**, with custom bar width/alignment and legend. |
| 5 | **Stacked Bar Chart** | Chocolate Sales | Monthly sales stacked by product: *Mint Chip Choco*, *Eclairs*, *Smooth Sliky Salty*. |
| 6 | **Histogram** | Chocolate Sales | Distribution of `Boxes Shipped` using 11 bins. |
| 7 | **Pie Chart** | Amazon Sales | Customer share by region (Asia, North America, Middle East, Europe) with percentage labels. |

## 🔍 Task Details

### Task 1 – Line Plot (Sales Trend)
Groups data by `Month`, sums `Amount`, and plots the trend with circular markers. Includes title, X/Y labels, a dashed grid, and rotated tick labels.

### Task 2 – Scatter Plot
Plots `Boxes Shipped` (x) against `Amount` (y) to show whether higher shipment volume relates to higher sales.

### Task 3 – Bar Plots
The same monthly sales data is shown as a vertical bar chart and a horizontal bar chart, each with titles and axis labels.

### Task 4 – Multiple Bar Plot
Orders are grouped by month and year, and the two years are drawn next to each other by offsetting bar positions by half the bar width (`0.40`). A legend titled *Year* identifies each series.

### Task 5 – Stacked Bar Chart
Each product's bars use the `bottom=` argument so they stack on top of one another per month. A legend and axis labels are included.

### Task 6 – Histogram
Shows how `Boxes Shipped` is distributed, using 11 bins for a readable level of detail.

### Task 7 – Pie Chart
Displays each region's share of customers using `autopct='%1.1f%%'`. The first slice is slightly exploded and a legend is placed beside the chart. Shares are nearly equal (~25% each).

## 🧰 Matplotlib Features Used

`plt.plot` · `plt.scatter` · `plt.bar` · `plt.barh` · `plt.hist` · `plt.pie` · `plt.title` · `plt.xlabel` · `plt.ylabel` · `plt.legend` · `plt.grid` · `plt.xticks` · `plt.figure(figsize=...)` · `plt.tight_layout`
