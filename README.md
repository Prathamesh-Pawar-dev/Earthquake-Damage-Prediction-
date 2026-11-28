# Earthquake Damage Prediction

## 1. Project Overview

**Project ID:** PRCP-1015  
**Project Name:** Earthquake Damage Prediction  
**Domain:** Disaster Management  
**Project Type:** Supervised Machine Learning – Multi-Class Classification

This project aims to predict the damage level of buildings after an earthquake using building characteristics and geographical information.

The dataset is based on the 2015 Gorkha earthquake in Nepal.

## 2. Project Objective

The main objective is to develop a Machine Learning model that classifies building damage into three categories:

- **Grade 1:** Low damage
- **Grade 2:** Medium damage
- **Grade 3:** Almost complete destruction

The project also compares different machine learning algorithms and identifies the best-performing model.

## 3. Dataset Information

- Training records: 260,601
- Features: Building characteristics and geographical information
- Target variable: `damage_grade`
- Problem type: Multi-class classification

**Note:** Dataset files are not included in this repository because of their size.

## 4. Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

## 5. Project Workflow

1. Problem Understanding
2. Dataset Loading
3. Data Understanding
4. Data Cleaning
5. Exploratory Data Analysis (EDA)
6. Data Preprocessing
7. Train-Validation Split
8. Baseline Model Development
9. XGBoost Model Development
10. Model Comparison
11. Feature Importance Analysis
12. Hyperparameter Tuning
13. Final Model Evaluation
14. Challenges and Solutions
15. Suggestions for Seismologists
16. Limitations and Future Scope
17. Conclusion

## 6. Model Performance

| Model | Accuracy | Macro F1 Score |
|---|---:|---:|
| Logistic Regression | 74.50% | 69.10% |
| Random Forest | 73.10% | 67.80% |
| XGBoost | 72.82% | 66.63% |
| Extra Trees | 71.40% | 66.30% |
| Decision Tree | 67.80% | 63.10% |

## 7. Final Model

**Selected Model:** Logistic Regression

Performance:

- Accuracy: 74.53%
- Macro F1 Score: 69.07%
- Weighted F1 Score: 74.08%
- Quadratic Weighted Kappa: 0.6132

Logistic Regression achieved the best overall validation performance among the compared models.

## 8. Key Findings

- Geographical features were important predictors of building damage.
- Building materials and foundation types influenced model predictions.
- The target variable was imbalanced.
- Logistic Regression performed best among the evaluated models.

## 9. How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Download the dataset and place the CSV files in the `Data` folder.
4. Open the Jupyter Notebook.
5. Run the notebook cells in sequence.

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter scipy
```

## 10. Project Limitations

- The dataset represents a specific earthquake event in Nepal.
- The model may not generalize to every geographical region.
- Some important seismic and soil-related information is unavailable.
- The model predicts building damage; it does not predict earthquakes.

## 11. Future Scope

- Test advanced machine learning algorithms.
- Include additional geological and seismic information.
- Improve prediction performance for underrepresented damage classes.
- Develop a user-friendly building damage prediction application.

---

*This project was developed as part of a Data Science Capstone Project.*
