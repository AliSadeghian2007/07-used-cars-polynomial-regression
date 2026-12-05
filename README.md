# Used Cars Price: Polynomial Regression

Exercise 07 in my machine learning practice series. This project explores
when Polynomial Regression beats plain Linear Regression for predicting
used car prices, and how increasing the polynomial degree leads to overfitting.

## Dataset

[Used Cars Price Prediction](https://www.kaggle.com/datasets/avikasliwal/used-cars-price-prediction)
from Kaggle (`train-data.csv` only). Target: `Price` (in lakh).
Download the file and place it in `data/`.

## What I did

1. Cleaned the data (`Mileage`, `Engine`, `Power`) as in exercise 06.
2. Explored the relationship between `Power` and `Price`.
3. Built a Linear Regression baseline using `Power` only.
4. Compared polynomial degrees 2 to 6 on train and test sets.
5. Plotted fitted curves for degrees 1, 2, 4 and 6.
6. Built a multi-feature degree-2 pipeline (`Year`, `Kilometers_Driven`,
   `Power`, `Engine`) and compared it with exercise 06.

## Results

| Model | Train R² | Test R² | Test RMSE |
|-------|----------|---------|-----------|
| Linear (degree 1) | TODO | TODO | TODO |
| Polynomial degree 2 | TODO | TODO | TODO |
| Polynomial degree 3 | TODO | TODO | TODO |
| Polynomial degree 4 | TODO | TODO | TODO |
| Polynomial degree 5 | TODO | TODO | TODO |
| Polynomial degree 6 | TODO | TODO | TODO |
| Multi-feature, degree 2 | TODO | TODO | TODO |

## Conclusions

TODO: write 4-6 sentences about the best degree, where overfitting starts,
and whether the multi-feature model beat exercise 06.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook
```