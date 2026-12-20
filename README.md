# Wine Prediction Demo — DVC Data Versioning Starter

This repository is currently a minimal starter for demonstrating DVC-managed data. It contains DVC configuration and a DVC pointer for `data/wine_sample.csv`; the dataset contents are stored outside Git and are not present in this repository snapshot.

## Current contents

- `.dvc/config`: local DVC configuration
- `data/wine_sample.csv.dvc`: metadata pointer for the sample CSV

There is not yet a training pipeline, model, prediction API, evaluation report, or CI workflow in this repository. This README describes the current state so a reviewer can distinguish the data-versioning setup from a complete MLOps application.

## Reproduce the data checkout

Install DVC in a Python environment, then run:

```bash
python -m pip install dvc
dvc pull data/wine_sample.csv.dvc
```

The remote storage configured for the DVC project must be available and accessible for `dvc pull` to retrieve the data. The pointer alone does not contain the CSV.

## Next steps

To turn this starter into an end-to-end portfolio example:

1. Document the dataset source, license, schema, and target.
2. Add a versioned training script and DVC pipeline stages.
3. Record reproducible evaluation metrics and model artifacts.
4. Add tests and CI for data validation, training, and inference.
5. Document how to run the prediction workflow from a clean checkout.
