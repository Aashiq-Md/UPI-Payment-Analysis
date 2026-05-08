# UPI Payment Ecosystem — Data Analysis & Machine Learning Project

## Project Overview

This project analyzes India's **Unified Payments Interface (UPI)** ecosystem using real NPCI (National Payments Corporation of India) data spanning **April 2016 to August 2025** (113 months). The goal is to uncover growth trends, understand payment behavior, compare UPI with other payment systems, and build predictive machine learning models.

---

## Problem Statement

India's digital payment ecosystem has grown exponentially since UPI's launch in 2016. This project addresses the following real-world questions:

- How has UPI transaction volume and value grown over time?
- What is the relationship between the number of banks on UPI and transaction volume?
- Can we predict future UPI transaction volumes?
- Can we classify whether a given month will show positive or negative growth?
- How does UPI compare to other NPCI payment systems like IMPS?

---

## Dataset

### Primary Dataset
| File | Description |
|---|---|
| `UPI Data/upi_data.csv` | Monthly UPI statistics from April 2016 to August 2025 |

**Columns:**
- `Month` — Month and year of the record
- `No. of Banks live on UPI` — Number of banks participating in UPI
- `Volume (in Mn)` — Transaction volume in millions
- `Value (in Cr.)` — Transaction value in crores
- `Avg_Txn_Value_INR` — Average transaction value in INR
- `MoM_Growth_Volume_%` — Month-over-Month growth in volume
- `MoM_Growth_Value_%` — Month-over-Month growth in value

### Supplementary NPCI Datasets
Located in `NPCI Data/` folder:

| File | Payment System |
|---|---|
| `IMPS Monthly Product Statistics Trended.csv` | Immediate Payment Service |
| `NACH - Debit Monthly Product Statistics Trended.csv` | National Automated Clearing House (Debit) |
| `NACH - Credit Monthly Product Statistics Trended.csv` | National Automated Clearing House (Credit) |
| `NACH - APBS Monthly Product Statistics Trended.csv` | Aadhaar Payment Bridge System |
| `AePS - BHIM Aadhaar Pay Monthly Product Statistics Trended.csv` | Aadhaar-enabled Payment System |
| `AePS - Cash Withdrawal Monthly Product Statistics Trended.csv` | AePS Cash Withdrawal |
| `AePS - Funds Transfer Monthly Product Statistics Trended.csv` | AePS Funds Transfer |
| `CTS Monthly Product Statistics Trended.csv` | Cheque Truncation System |
| `NETC Monthly Product Statistics Trended.csv` | National Electronic Toll Collection |
| `NFS Monthly Product Statistics Trended.csv` | National Financial Switch |

---

## Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3.14 |
| Environment | Jupyter Notebook |
| Data Manipulation | Pandas |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Time Series Forecasting | Statsmodels (ARIMA) |

---

## Project Structure

```
UPI PROJECT/
│
├── analysis.ipynb          # Main analysis notebook
│
├── UPI Data/
│   └── upi_data.csv        # Primary UPI dataset
│
├── NPCI Data/              # Supplementary NPCI payment datasets
│   ├── IMPS Monthly Product Statistics Trended.csv
│   ├── NACH - Debit Monthly Product Statistics Trended.csv
│   └── ... (8 more CSV files)
│
└── README.md               # Project documentation
```

---

## Analysis Workflow

### 1. Data Loading & Preview
- Loaded `upi_data.csv` using Pandas
- Previewed first 5 rows to understand structure

### 2. Exploratory Data Analysis (EDA)
- `df.info()` — inspected data types and null counts
- `df.describe()` — statistical summary
- Identified 3 missing values in growth columns
- Detected `inf` values caused by Jul-2016 division by zero

### 3. Date Conversion & Sorting
- Converted `Month` column from string (`Aug-25`) to datetime
- Sorted DataFrame chronologically

### 4. Data Visualization
- Line chart: UPI Transaction Volume Growth (2016–2025)
- Line chart: UPI Transaction Value Growth
- Scatter plot: Number of Banks vs Transaction Volume
- Comparison chart: UPI vs IMPS Volume (2024)

### 5. Correlation Analysis
- Seaborn heatmap showing correlations between all numeric columns

### 6. Feature Engineering
- Extracted `Year` and `Month_num` from datetime column
- Created binary `Growth_Label` (1 = positive MoM growth, 0 = negative)

### 7. Machine Learning — Linear Regression
- **Features:** Number of Banks on UPI, Transaction Value
- **Target:** Transaction Volume
- **Result:** ~98% R² score on test set

### 8. Machine Learning — Decision Tree Classifier
- **Target:** Growth_Label (positive/negative monthly growth)
- Model trained using scikit-learn DecisionTreeClassifier

### 9. Time Series Forecasting — ARIMA
- Fitted ARIMA model on UPI volume time series
- Forecasted next 6 months of UPI transaction volume

### 10. UPI vs IMPS Comparison
- Loaded IMPS data from NPCI supplementary dataset
- Compared UPI and IMPS transaction volumes for 2024

---

## Key Insights

1. **Explosive Growth** — UPI grew from near-zero in 2016 to 20 billion monthly transactions by August 2025
2. **Bank Adoption** — Strong positive correlation between number of banks on UPI and transaction volume
3. **Declining Avg Transaction Value** — Average transaction value dropped from ₹4,857 (Oct-16) to ₹1,242 (Aug-25), indicating UPI is now used for small everyday purchases
4. **COVID Impact** — April 2020 saw a -19.8% volume drop, followed by strong recovery
5. **UPI vs IMPS** — UPI volume in 2024 is significantly higher than IMPS, showing UPI's dominance in retail payments
6. **Predictability** — Linear Regression achieves ~98% R² showing strong predictability of volume from value and bank count

---

## How to Run

1. Clone or download this repository
2. Install required libraries:
   ```
   pip install pandas matplotlib seaborn scikit-learn statsmodels
   ```
3. Open `analysis.ipynb` in Jupyter Notebook
4. Run **Kernel → Restart & Run All**

---

## Future Improvements

- Add model evaluation metrics (MAE, RMSE, confusion matrix, classification report)
- Add `random_state=42` to all train/test splits for reproducibility
- Fix `inf` values in MoM growth columns before modeling
- Incorporate all 10 NPCI supplementary datasets for broader comparison
- Build an interactive dashboard using Streamlit or Plotly Dash

---

## Author

**Internship Data Analysis Project**
Data Source: NPCI (National Payments Corporation of India) — Official Monthly Statistics
