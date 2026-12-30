 Forecasting Realized Volatility from 5-Minute OHLC Data

Code and text of my Master's thesis in Economics (Quantitative Finance),
University of Pisa and Sant'Anna School of Advanced Studies.

**Full title:** Forecasting Realized Volatility from 5-Minute OHLC Data:
An Out-of-Sample Comparison of HAR-Type Models Across Range, Differenced,
and Wick-Based Estimators

## Overview

The thesis compares three volatility estimators built from 5-minute bars:
Realized Range (RR), Differenced Volatility (DV) and Realized Candlestick
Wicks (WV). They are used in HAR-type models, evaluated in sample and
out of sample.

## Contents

| File | Description |
|---|---|
| `SP500.ipynb` | S&P 500: data cleaning, RR, DV and WV estimators, estimator tests, in-sample and out-of-sample forecasts with HAR, log-HAR, HARQ, SHAR and LHAR, and tests comparing the models |
| `HAR-MKT-FINAL.ipynb` | Five large US stocks: same estimators, in-sample and out-of-sample forecasts with HAR, HAR-MKT and their variations, and tests |
| `HAR-MKT.ipynb` | Earlier version focused only on JPMorgan, with a more detailed analysis |
| `Tesi.Magistrale.Federico.Bella.pdf` | The thesis, with the theory and all results |

## Data

The analysis uses 5-minute OHLC CFD data from Dukascopy (2018–2023).
The data is not included in this repository. To run the notebooks,
download it from Dukascopy and update the file paths.

## Licence

The code is released under the MIT License. The thesis PDF is not covered
by it: © 2026 Federico Bella, all rights reserved.
