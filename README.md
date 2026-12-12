# Retail Supply Chain Sales EDA

Exploratory Data Analysis (EDA) on `Retail-Supply-Chain-Sales-Dataset.csv` using Python, Pandas, NumPy, Matplotlib, and Seaborn.

## Summary

The notebook inspects dataset schema, handles missing and duplicate records, computes summary statistics, and visualizes sales distributions, category performance, outliers, and feature correlations.

## Visualizations

![Correlation Heatmap](screenshots/correlation_heatmap.png)

![Profit vs Quantity by Region](screenshots/profit_vs_quantity.png)

## Project Structure

```text
Retail-Supply-Chain-Sales-EDA/
├── Retail-Supply-Chain-Sales-Dataset.ipynb   # Main EDA notebook
├── Retail-Supply-Chain-Sales-Dataset.csv     # Source dataset
├── screenshots/                              # Exported notebook plots
├── requirements.txt                          # Python dependencies
└── README.md
```

## Running Locally

```bash
git clone https://github.com/WardaAhad/Retail-Supply-Chain-Sales-EDA.git
cd Retail-Supply-Chain-Sales-EDA
pip install -r requirements.txt
jupyter notebook Retail-Supply-Chain-Sales-Dataset.ipynb
```
