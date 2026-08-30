# Linear Regression on the Iris Dataset

A compact notebook that uses the Iris dataset to practice exploratory analysis, feature selection, train/test splitting, linear regression, prediction, and regression metrics.

## Project file

- `Linear Regression.ipynb`: end-to-end experiment

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install jupyter pandas numpy matplotlib seaborn scikit-learn
jupyter lab
```

## What this project demonstrates

- Basic exploratory data analysis
- Scikit-learn estimator workflow
- Train/test separation
- Residual and metric interpretation

## Limitations

Iris is primarily a classification benchmark. Treating one measurement as a continuous regression target is useful for learning the API, but it is not a meaningful production use case. Results from this small dataset should not be generalized, and random splits should use a documented seed.

## License

[MIT](LICENSE)
