# Time-Series Modeling with Deep Neural Networks

### From Residual Forecasting Models to Attention-Based Representations

## Overview

This project investigates the application of modern deep learning architectures to time-series forecasting and financial modeling. The work begins with the reproduction and validation of state-of-the-art forecasting models such as N-BEATS and N-BEATSx and extends them across multiple domains including electricity markets, macroeconomics, transportation demand forecasting, and financial markets.

The project further explores the limitations of residual forecasting architectures in constrained financial settings and proposes finance-informed adaptations of N-BEATS and Temporal Attention Augmented Bilinear Networks (TABL) for yield curve forecasting and representation learning.

---

## Key Contributions

* Reproduced N-BEATS and N-BEATSx architectures from published research literature.
* Benchmarked forecasting models across multiple real-world domains.
* Extended N-BEATSx to GDP forecasting, transportation demand prediction, and financial market forecasting.
* Developed Finance-Informed N-BEATS (FI-N-BEATS) for yield curve forecasting.
* Implemented and evaluated Temporal Attention Augmented Bilinear Networks (TABL).
* Proposed Finance-Informed TABL (FI-TABL) for improved convergence and stability in financial modeling.
* Investigated attention-based feature extraction for learning interpretable financial representations.

---

## Datasets

### Electricity Markets

* Nord Pool (NP)
* PJM

### Macroeconomic Data

* India GDP
* China GDP

### Transportation

* Air Passenger Dataset

### Financial Markets

* NIFTY 50 Index
* US Treasury Yield Curve Data (FRED)

### Financial Classification

* FI-2010 Limit Order Book Dataset

---

## Models Implemented

### N-BEATS

Neural Basis Expansion Analysis for interpretable time-series forecasting using residual stacking.

### N-BEATSx

Extension of N-BEATS incorporating exogenous variables for improved forecasting performance.

### N-HiTS

Hierarchical interpolation architecture designed for long-horizon forecasting.

### LSTM

Long Short-Term Memory networks used as a deep learning baseline for financial forecasting.

### TABL

Temporal Attention Augmented Bilinear Network for financial classification tasks.

### Finance-Informed TABL (FI-TABL)

Custom extension incorporating domain-specific financial constraints and attention mechanisms.

---

## Research Workflow

1. Literature review and architecture study
2. Reproduction of N-BEATS and N-BEATSx
3. Validation on electricity market datasets
4. Extension to macroeconomic forecasting
5. Extension to transportation forecasting
6. Financial market forecasting experiments
7. Yield curve forecasting using finance-informed architectures
8. Attention-based representation learning with TABL
9. Feature extraction and interpretability analysis

---

## Experimental Domains

### Electricity Price Forecasting

Forecasted day-ahead electricity prices using historical prices, load information, and exogenous variables.

### GDP Forecasting

Applied deep learning models to forecast economic growth trends for India and China.

### Transportation Demand Forecasting

Predicted passenger demand using seasonal transportation data.

### Financial Time-Series Forecasting

Forecasted NIFTY 50 log returns and evaluated model robustness on highly volatile market data.

### Yield Curve Forecasting

Modeled US Treasury yield curves using finance-informed neural architectures incorporating Nelson-Siegel representations.

---

## Evaluation Metrics

Models were evaluated using:

* Relative Mean Absolute Error (rMAE)
* Root Mean Squared Error (RMSE)
* Symmetric Mean Absolute Percentage Error (sMAPE)
* Accuracy
* F1 Score
* ROC-AUC

---

## Technologies Used

### Programming

* Python

### Deep Learning

* PyTorch
* NeuralForecast

### Machine Learning

* Scikit-Learn

### Data Analysis

* NumPy
* Pandas

### Visualization

* Matplotlib
* Seaborn

### Financial Data Sources

* FRED
* NIFTY 50 Historical Data
* Nord Pool
* PJM

---

## Key Findings

* N-BEATSx consistently outperformed standard N-BEATS when informative exogenous variables were available.
* Model performance varied significantly across domains, highlighting the importance of dataset characteristics.
* Financial forecasting remained challenging due to high volatility and noise.
* Finance-informed modifications improved convergence stability in constrained financial environments.
* Attention-based bilinear architectures showed promise for representation learning and financial feature extraction.

---

## Future Work

* Probabilistic forecasting and uncertainty estimation
* Transformer-based time-series architectures
* Multi-task financial forecasting
* Explainable AI for financial decision-making
* Representation learning for quantitative trading applications

---

## Authors

* Jagrati Gupta
* Hardik Rangi
* Nishit Soni

## Supervisor

Dr. Puneet Pasricha
Department of Mathematics and Computing
Indian Institute of Technology Ropar
