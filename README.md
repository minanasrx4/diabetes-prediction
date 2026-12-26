# Diabetes Prediction from Health Indicators

![Diabetes Risk Prediction System poster](assets/project-poster.png)

This project compares three supervised classifiers for predicting the binary diabetes indicator in the 2015 BRFSS-derived dataset. The Colab notebook covers exploratory analysis, cleaning, model training, evaluation, feature importance, and model export.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/minanasrx4/diabetes-prediction/blob/main/notebooks/Diabetes_Prediction.ipynb)

## Problem statement

The survey contains health and demographic indicators alongside a binary diabetes label. The project examines how well these indicators distinguish the two classes. It is an educational modeling exercise and has not been validated for clinical use.

## Objectives

- Explore feature distributions and the imbalance in the target.
- Compare logistic regression, random forest, and histogram gradient boosting.
- Evaluate discrimination and classification performance, inspect permutation importance, and export the selected model.

## Dataset

The [Diabetes Health Indicators Dataset](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset) was published by **Alex Teboul (alexteboul)** on Kaggle and is listed under **CC0: Public Domain**. It derives from the CDC's 2015 BRFSS survey. The full binary CSV has 253,680 rows and 22 columns, including the target `Diabetes_binary` and 21 predictors. The saved notebook does not identify the exact Kaggle version used.

See [data/README.md](data/README.md) for download instructions. The dataset is excluded from the repository.

## Technologies and libraries

Python, Jupyter/Google Colab, NumPy, pandas, Matplotlib, Seaborn, scikit-learn, and joblib. The notebook also uses Colab's built-in file upload and download helpers.

## Methodology

### Exploratory data analysis

The notebook checks missing values and duplicates, summarizes the target, plots numeric and ordinal features, compares binary feature rates, and displays a correlation matrix.

### Data preprocessing

The notebook removes duplicate rows, clips BMI at the 1st and 99th percentiles, and converts values to integers. It makes a stratified 80/20 train/test split with random seed 42. Logistic regression uses a standard scaling pipeline. Class weighting is applied to all three models.

### Model development and evaluation

The notebook uses five-fold stratified cross-validation on the training set with ROC-AUC. It then fits each model and reports test ROC-AUC, average precision (labeled PR-AUC), recall, precision, and F1 at a threshold of 0.5. It selects the model by test PR-AUC and tunes the F1 threshold on the test set. Consequently, the tuned threshold and model selection do not have an independent final evaluation.

## Results and visualizations

Saved notebook results at threshold 0.5

| Model | ROC-AUC | PR-AUC | Recall | Precision | F1 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Logistic Regression | 0.8120 | 0.4268 | 0.7619 | 0.3191 | 0.4498 |
| Random Forest | 0.8120 | 0.4303 | 0.6240 | 0.3714 | 0.4657 |
| HistGradientBoosting | 0.8186 | 0.4450 | 0.7934 | 0.3165 | 0.4525 |

Histogram gradient boosting had the highest saved PR-AUC. Its tuned threshold was approximately 0.651, with F1 approximately 0.476 on the same test set.

![ROC and precision-recall curves](results/visualizations/roc-and-precision-recall.png)

Other saved plots are in [results/visualizations](results/visualizations/).

## Installation and running

1. Open the notebook using the Colab badge above, or open [notebooks/Diabetes_Prediction.ipynb](notebooks/Diabetes_Prediction.ipynb) from a repository copy in Colab.
2. Download the binary CSV from Kaggle as described in [data/README.md](data/README.md).
3. Connect a Colab runtime and run cells in order. Upload the CSV when prompted.
4. The final cell exports `diabetes_model.joblib` with the selected model, threshold, and feature names.

For a local Python environment, install the scientific dependencies with

```bash
python -m pip install -r requirements.txt
```

The original notebook uses `google.colab.files` for uploads and downloads, so its full workflow runs in Colab. Local execution would require adapting those file-handling cells. Exact package versions were not recorded in the notebook.

## Repository layout

```text
notebooks/Diabetes_Prediction.ipynb
data/README.md
results/visualizations/
requirements.txt
.gitignore
LICENSE
```

## Contributors

- Mina Nasr
- Noor Ahmed
- Mina Medhat
- Nabil Adel
- Nasser Mostafa

## Acknowledgements and references

- [Alex Teboul’s Kaggle dataset](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset)
- [CDC 2015 BRFSS](https://www.cdc.gov/brfss/annual_data/annual_2015.html)
- [scikit-learn documentation](https://scikit-learn.org/stable/)

## License

The project code is licensed under the [MIT License](LICENSE). The dataset is separately listed under CC0.
