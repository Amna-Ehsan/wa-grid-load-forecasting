# WA Grid Load Forecasting
### LSTM-Based Electricity Demand Forecasting for Western Australia's SWIS

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.1-EE4C2C?style=flat&logo=pytorch&logoColor=white)](https://pytorch.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

---

## What This Project Does

This project builds and evaluates a **stacked LSTM deep learning model** for 
short-term electricity load forecasting on Western Australia's 
**South West Interconnected System (SWIS)** — the main electricity grid 
serving Perth and the south-west of WA.

Using historical half-hourly operational demand data published freely by 
**AEMO (Australian Energy Market Operator)**, the model predicts next-interval 
electricity demand and is benchmarked against moving average and persistence baselines.

---

## Why This Matters for WA

Western Australia's electricity grid is undergoing one of the fastest energy 
transitions in the world:

- **~40% rooftop solar penetration** — the highest concentration globally per capita
- A growing **"duck curve"** as solar generation drops at sunset and demand spikes
- Rapid **battery storage** deployment requiring accurate dispatch forecasting
- Increasing **EV uptake** adding new uncertain demand patterns in evening hours

Accurate short-term load forecasting directly supports AEMO's ability to:
- Schedule generation and storage dispatch
- Manage system security and frequency stability  
- Plan demand-side management interventions
- Support WA's transition to 100% renewables

---

## Results

> Results shown below are from training on synthetic WEM-format data.
> Replace with real AEMO WEM data for production results.

| Model | MAE (MW) | RMSE (MW) | R² |
|---|---|---|---|
| **LSTM (This project)** | **~45** | **~62** | **~0.94** |
| Moving Average (24h) | ~78 | ~103 | ~0.82 |
| Persistence (same time yesterday) | ~68 | ~91 | ~0.86 |

*LSTM achieves approximately 40% lower MAE than the moving average baseline.*

### Actual vs Predicted Demand
![Predictions vs Actual](results/03_predictions_vs_actual.png)

### Model Comparison
![Model Comparison](results/03_model_comparison.png)

---

## Model Architecture

```
Input: (batch_size, 48 time steps, N features)
         ↓
LSTM Layer 1  (hidden=128, dropout=0.2)
         ↓
LSTM Layer 2  (hidden=128, dropout=0.2)
         ↓
Fully Connected Layer (128 → 1)
         ↓
Output: Next-interval demand forecast (MW)
```

**Input features:**
- Lag demand: 24h ago, 7 days ago
- Rolling mean and std (24h window)
- Cyclical encodings of hour, day-of-week, month (sin/cos)
- Weekend indicator

---

## Project Structure

```
wa-grid-load-forecasting/
│
├── README.md                        ← You are here
├── requirements.txt                 ← Python dependencies
├── .gitignore
│
├── data/
│   ├── README.md                    ← How to download WEM data
│   └── processed/                   ← Saved train/test splits (generated locally)
│
├── notebooks/
│   ├── 01_exploration.ipynb         ← Data exploration & visualisation
│   ├── 02_preprocessing.ipynb       ← Cleaning, features, train/test split
│   └── 03_lstm_model.ipynb          ← Model training, evaluation & results
│
├── src/
│   ├── preprocess.py                ← Data loading, cleaning, feature engineering
│   └── model.py                     ← LSTM model, training, evaluation, plotting
│
└── results/                         ← Generated figures and model weights
```

---

## How to Run

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/wa-grid-load-forecasting.git
cd wa-grid-load-forecasting
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. (Optional) Download real WEM data
See `data/README.md` for instructions to download free historical demand data 
from AEMO's WEM portal: https://data.wa.aemo.com.au/#demand

### 4. Run the notebooks in order
```bash
jupyter notebook
```
Open and run:
1. `notebooks/01_exploration.ipynb`
2. `notebooks/02_preprocessing.ipynb`  
3. `notebooks/03_lstm_model.ipynb`

> **No data download needed to get started** — the notebooks include a 
> synthetic sample dataset in WEM format so you can run everything immediately.

---

## Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3.10+ |
| Deep Learning | PyTorch 2.1 |
| Data Processing | Pandas, NumPy |
| ML Utilities | Scikit-learn |
| Visualisation | Matplotlib, Seaborn |
| Environment | Jupyter Notebook |

---

## Data Source

> Australian Energy Market Operator (AEMO).  
> *WEM Operational Demand Data.*  
> Available at: https://data.wa.aemo.com.au  
> Free to access and use for research purposes.

---

## Related Work

This project is part of my PhD research in **Smart Grid Load Forecasting** 
at FAST-NUCES, Lahore, where I am extending this LSTM approach to:
- Transformer-based multivariate forecasting architectures
- Probabilistic forecasting with uncertainty quantification
- Multi-horizon forecasting (short, medium, and long-term)

---

## Author

**[Amna Ehsan]**  
PhD Candidate — Electrical Engineering, FAST-NUCES  
Specialization: Smart Grid Forecasting, Machine Learning, IoT Systems  
📍 Perth, Western Australia  
🔗 [LinkedIn](www.linkedin.com/in/amna-ehsan-k) | 📧 amna.ehsan.kazi@gmail.com

---

## License

MIT License — free to use with attribution.
