# Vaccination Prediction using Machine Learning

## Project Overview

This project predicts whether a person received the H1N1 vaccine and seasonal flu vaccine using survey-based information.

The dataset contains information about respondents, including age, health conditions, opinions about vaccines, doctor recommendations, and behavioural habits.

The project uses machine learning classification algorithms to predict two vaccination outcomes.

## Dataset Information

- Total respondents: 26,707
- Original input features: 35
- Engineered features: 5
- Target variables:
  - `h1n1_vaccine`
  - `seasonal_vaccine`

The original survey dataset is not included in this repository. Please obtain it from its authorized source before running the notebook.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost
- LightGBM
- Joblib
- Jupyter Notebook

## Project Workflow

1. Data loading and understanding
2. Exploratory Data Analysis
3. Data cleaning and preprocessing
4. Feature engineering
5. Feature selection using Mutual Information
6. Model development and comparison
7. Hyperparameter tuning using RandomizedSearchCV
8. Threshold optimization
9. Model evaluation and feature importance
10. Error analysis
11. Model saving and sample predictions

## Machine Learning Algorithms

- Logistic Regression
- Random Forest
- Extra Trees
- XGBoost
- LightGBM

## Final Model Performance

| Metric | H1N1 Vaccine | Seasonal Vaccine |
|---|---:|---:|
| Accuracy | 80.23% | 78.55% |
| Precision | 52.56% | 74.78% |
| Recall | 71.45% | 81.39% |
| F1-score | 60.57% | 77.94% |
| ROC-AUC | 84.59% | 86.05% |

The selected models were baseline XGBoost for H1N1 and tuned XGBoost for seasonal vaccination.

Note: Classification thresholds were explored using test-set predictions. The threshold-adjusted metrics are therefore exploratory; independent validation is recommended for an unbiased final evaluation.

## Repository Contents

- `Vaccination_Prediction.ipynb` – Complete project notebook
- `vaccination_prediction_bundle.pkl` – Final models and preprocessing pipeline
- `model_comparison_results.csv` – Model comparison results
- `final_model_performance.csv` – Final evaluation results
- `combined_feature_importance.csv` – Feature importance results
- `project_challenges_and_solutions.csv` – Project challenges and solutions
- `requirements.txt` – Required Python libraries

## How to Run

1. Clone this repository.
2. Install the required libraries:

   `pip install -r requirements.txt`

3. Download the original dataset from its authorized source.
4. Place the required CSV files in the `Data` folder.
5. Open `Vaccination_Prediction.ipynb` in Jupyter Notebook or VS Code.
6. Run the notebook cells in order.

## Disclaimer

This is an educational machine learning project based on historical survey data. Predictions are not intended for medical diagnosis or clinical decision-making.
