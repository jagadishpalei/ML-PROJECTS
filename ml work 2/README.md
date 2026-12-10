# Least Square Method

This project demonstrates the least squares method for fitting a straight line to observed data. The method chooses the line whose predictions minimize the sum of the squared differences (residuals) between the observed and predicted values.

## Linear model

The fitted line is:

```text
y = a + bx
```

where `a` is the intercept and `b` is the slope. For `n` paired observations `(x, y)`, the coefficients are:

```text
b = (n * sum(xy) - sum(x) * sum(y)) / (n * sum(x^2) - sum(x)^2)
a = (sum(y) - b * sum(x)) / n
```

The slope describes the predicted change in `y` for a one-unit increase in `x`; the intercept is the predicted value when `x` is zero.

## Notebooks

- `leastsquare.ipynb` calculates the sums and coefficients for a small sample dataset, prints the best-fit line, and plots it with the observations.
- `leastsquare2.ipynb` fits a linear trend to yearly sales data using centered year values, then uses that trend to forecast 2024 sales.

## Run

Open either notebook in Jupyter and run its cell. The plots use Matplotlib. If it is not installed, install it with:

```bash
python -m pip install matplotlib
```
