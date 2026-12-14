# Homework 3: Survival Analysis and CLV

**Course:** DS 223 Marketing Analytics
**Author:** Natali Arzumanyan

## Overview
This homework studies churn of telecom subscribers (`telco.csv`, 1000 subscribers). I use survival analysis to understand which factors affect churn risk, calculate Customer Lifetime Value (CLV) per subscriber, find valuable segments, and estimate an annual retention budget.

## What is inside
- `HW03.ipynb`: full code, outputs, and the written report (last section)
- `Data/telco.csv`: dataset
- `requirements.txt`: Python packages needed to run the notebook

## What I did
1. Data preparation (dummy variables, baseline categories) and Kaplan-Meier curves
2. AFT models with Weibull, Log-Normal and Log-Logistic distributions, compared with AIC, BIC and concordance
3. One plot with all survival curves and Kaplan-Meier
4. Chose the final model (Log-Normal) and kept only significant features (p < 0.05)
5. CLV per customer based on the final model, explored by segments
6. Annual retention budget from CLV and 12-month survival probabilities

## Main results
- Final model: Log-Normal AFT with plan type, internet, marital status, voice, age and years at address
- Plan type, age and years at address increase lifetime; internet, voice and being unmarried shorten it
- CLV assumptions: margin 12 per month, 12% annual discount rate, 36-month horizon
- About 111 of 1000 subscribers are expected to churn within a year; 135 are at risk (at least 25% churn probability)

## How to run
```
pip install -r requirements.txt
jupyter notebook HW03.ipynb
```
Run the notebook from this folder so that `Data/telco.csv` is found.