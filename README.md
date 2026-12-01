# Predicting Water Potability Using Machine Learning

This project uses physical and chemical water-quality measurements to predict whether water is potable or non-potable. The aim is to compare machine learning models and evaluate their classification performance.

## Dataset

The [original CSV](data/raw/water_potability.csv) contains 3,276 records and 10 columns. The models predict `Potability`, where `0` represents non-potable water and `1` represents potable water.

- Source: [Kaggle — Water Potability](https://www.kaggle.com/datasets/adityakadiwal/water-potability)
- Licence: [Creative Commons CC0](https://creativecommons.org/publicdomain/zero/1.0/)

## Results

The dataset was split into 2,620 training samples and 656 test samples. Five-fold cross-validation was used to evaluate and tune the models.

| **Model** | **Validation balanced accuracy** |
|---|---:|
| Dummy Classifier | 0.5000 |
| Logistic Regression | 0.5000 |
| Decision Tree | 0.5812 |
| Random Forest | 0.6140 |
| Tuned Random Forest | 0.6350 |
| Tuned SVM | 0.6492 |

Although SVM achieved the highest validation balanced accuracy, Random Forest was selected for final testing because it achieved better potable recall at approximately the same 10% false-positive rate.

The final Random Forest achieved **67.23% accuracy, 60.75% balanced accuracy and 0.6633 ROC-AUC** on the test set. Its limited classification performance makes it unsuitable for real-world drinking-water safety decisions.

## How to Run

From the project folder, install the dependencies:

`python -m pip install -r requirements.txt`

Open the notebooks in VS Code or Jupyter and run all cells in this order, with the working directory set to `notebooks`:

1. [Explore the data](notebooks/01_data_exploration.ipynb)
2. [Train and evaluate the models](notebooks/02_preprocessing.ipynb)

The notebooks save the [figures](report/figures/) and [results tables](report/tables/).