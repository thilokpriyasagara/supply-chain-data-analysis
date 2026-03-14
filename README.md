# 📦 Supply Chain Data Analysis

A comprehensive end-to-end exploratory data analysis (EDA) of a supply chain dataset, uncovering actionable insights around revenue drivers, supplier performance, logistics, and quality metrics.

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Key Analysis Areas](#key-analysis-areas)
- [Key Findings](#key-findings)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Visualizations](#visualizations)
- [Conclusions & Recommendations](#conclusions--recommendations)

---

## 🔍 Project Overview

This project performs an end-to-end analysis of a supply chain dataset covering product types, pricing, revenue, logistics, manufacturing, and quality metrics. The goal is to uncover actionable insights around:

- 📈 Revenue drivers and pricing patterns
- 🏭 Supplier and logistics performance
- 🔍 Quality and defect rate analysis
- 🚚 Shipping cost optimization opportunities

---

## 📊 Dataset

**File:** `supply_chain_data.csv`

| Property | Details |
|----------|---------|
| **Rows** | 100 |
| **Columns** | 24 |
| **Missing Values** | None |
| **Duplicates** | None |

### Feature Overview

| Column | Type | Description |
|--------|------|-------------|
| `Product type` | Categorical | Type of product (haircare, skincare, cosmetics) |
| `SKU` | Object | Unique product identifier |
| `Price` | Float | Product price |
| `Availability` | Integer | Stock availability count |
| `Number of products sold` | Integer | Units sold |
| `Revenue generated` | Float | Revenue from sales |
| `Customer demographics` | Categorical | Target customer group |
| `Stock levels` | Integer | Current inventory level |
| `Lead times` | Integer | Lead time in days |
| `Order quantities` | Integer | Quantity per order |
| `Shipping times` | Integer | Shipping duration in days |
| `Shipping carriers` | Categorical | Carrier used (A, B, C) |
| `Shipping costs` | Float | Cost of shipping |
| `Supplier name` | Categorical | Supplier identifier |
| `Location` | Categorical | Supplier/warehouse location |
| `Lead time` | Integer | Supplier lead time |
| `Production volumes` | Integer | Units produced |
| `Manufacturing lead time` | Integer | Manufacturing time in days |
| `Manufacturing costs` | Float | Cost of manufacturing |
| `Inspection results` | Categorical | Pass / Fail / Pending |
| `Defect rates` | Float | Percentage of defective items |
| `Transportation modes` | Categorical | Road / Rail / Air / Sea |
| `Routes` | Categorical | Route identifier (A, B, C) |
| `Costs` | Float | Total logistics costs |

---

## 📁 Project Structure

```
supply-chain-analysis/
│
├── Supply_Chain_Data_Analysis.ipynb   # Main analysis notebook
├── supply_chain_data.csv              # Dataset
└── README.md                          # Project documentation
```

---

## 🔬 Key Analysis Areas

### 1. Data Cleaning
- Verified no missing values or duplicates
- Standardized column names (lowercase with underscores)
- Converted appropriate columns to categorical and numeric types

### 2. Exploratory Data Analysis (EDA)

| Analysis | Description |
|----------|-------------|
| **Product Distribution** | Bar and pie charts showing product type breakdown |
| **Revenue by Product Type** | Comparison of revenue across product categories |
| **Revenue by Demographics** | Sales breakdown by customer demographics |
| **Shipping Cost by Carrier** | Average shipping costs per carrier |
| **Defect Rate by Supplier** | Quality performance comparison across suppliers |
| **Cost vs. Revenue** | Scatter plot exploring manufacturing cost-revenue relationship |
| **Inspection Results** | Pie chart of pass/fail/pending inspection outcomes |
| **Correlation Heatmap** | Correlation matrix of all numerical variables |
| **Revenue by Location** | Geographic revenue distribution |

---

## 💡 Key Findings

- **Skincare products** dominate both product volume and revenue generation
- **Customer demographic data** is incomplete — significant "Unknown" entries suggest data collection issues
- **Supplier defect rates** vary significantly; some suppliers consistently show higher defect percentages
- **Shipping costs** are relatively similar across carriers, indicating cost is not a major differentiator
- **Manufacturing costs** and product price alone do not strongly predict revenue — volume and availability matter more
- **Mumbai** is the top-performing location by revenue

---

## 🛠️ Technologies Used

- **Python 3.x**
- **Pandas** — data loading and manipulation
- **NumPy** — numerical operations
- **Matplotlib** — data visualization
- **Seaborn** — statistical plotting
- **Google Colab** — development environment

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn
```

### Run the Notebook

1. Clone this repository:
   ```bash
   git clone https://github.com/thilokpriyasagara/supply-chain-data-analysis.git
   cd supply-chain-data-analysis
   ```

2. Launch Jupyter Notebook:
   ```bash
   jupyter notebook Supply_Chain_Data_Analysis.ipynb
   ```

   Or open directly in **Google Colab** by uploading both files.

3. Ensure `supply_chain_data.csv` is in the same directory as the notebook.

---

## 📈 Visualizations

The notebook includes 9 visualizations:

1. **Product Type Distribution** — bar + pie chart
2. **Revenue by Product Type** — bar chart
3. **Revenue by Customer Demographics** — bar chart
4. **Average Shipping Cost by Carrier** — bar chart
5. **Average Defect Rate by Supplier** — bar chart
6. **Manufacturing Cost vs. Revenue** — scatter plot
7. **Inspection Results Distribution** — pie chart
8. **Correlation Heatmap** — heatmap of numerical features
9. **Revenue by Location** — bar chart

---

## ✅ Conclusions & Recommendations

| Area | Recommendation |
|------|---------------|
| **Product Strategy** | Focus on skincare, which drives the most revenue and volume |
| **Customer Data** | Improve data collection for customer demographics to enable targeted marketing |
| **Supplier Quality** | Implement stricter quality control for high-defect suppliers |
| **Logistics** | Carriers are cost-comparable; optimize for speed and reliability instead |
| **Inventory** | Align stock levels with high-performing SKUs and locations |

---

Feel free to connect or raise issues if you have questions or suggestions!
