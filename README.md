
# Data Science & Machine Learning — Sales Forecasting

This repository contains practical experiments and projects focused on Data Science and Machine Learning, exploring sales forecasting with synthetic and real-world datasets.

## Dataset

This project uses the **Walmart Recruiting - Store Sales Forecasting** dataset.

**Source:** [Kaggle Competition](https://www.kaggle.com/competitions/walmart-recruiting-store-sales-forecasting/)

The original CSV files are not included in this repository because they are subject to Kaggle Competition Rules.

### Download Instructions

To reproduce the analysis:

1. Visit the Kaggle competition page.
2. Accept the competition rules.
3. Download the original datasets.
4. Place the CSV files inside `data/raw/`.

### Required Files

| Original File | Local Filename |
|---|---|
| `train.csv` | `historical_sales.csv` |
| `test.csv` | `sales_to_predict.csv` |
| `features.csv` | `features.csv` |
| `stores.csv` | `stores.csv` |

## Project Structure

```text
sales_forecasting/
├── data/
│   ├── raw/
│   └── processed/
├── models/
├── notebooks/
│   └── 02_walmart_sales_forecasting/
├── requirements.txt
└── README.md
```

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
