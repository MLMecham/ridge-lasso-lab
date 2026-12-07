# Ridge & Lasso Lab

An interactive, single-page lab for ridge, lasso and elastic-net regularization (linear and logistic). Fit a polynomial to simulated points or a regression to a classic real dataset, move λ, and watch the fit, coefficient paths, test error and coefficients respond.

Everything runs in the browser: no build step, no dependencies. The solvers (Newton/IRLS for ridge, glmnet-style coordinate descent for lasso and elastic net) are in `index.html`.

## Run locally

The real datasets are loaded with `fetch`, so serve the folder rather than opening the file directly:

```
python -m http.server 8000
```

Then open http://localhost:8000.

## Files

- `index.html`: the whole app
- `data/*.json`: real datasets, first row is the header, first column is the response
  - `mtcars-mpg.json`, `mtcars-am.json`: Motor Trend road tests, 1974 (R `datasets::mtcars`)
  - `diabetes.json`: Efron et al. (2004), Least Angle Regression (R `lars::diabetes`)
  - `longley.json`: Longley (1967) (R `datasets::longley`)
  - `breast-cancer.json`: Wisconsin diagnostic breast cancer, UCI ML Repository
  - `pima.json`: Pima Indians diabetes (R `MASS::Pima.tr` + `Pima.te`)

Also published as a Claude artifact: https://claude.ai/artifact/JWgCU2Ue8MCj3h9U3di9nF
