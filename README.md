
# Nexora Care – Patient Triage and Prioritisation

## Project Overview

Nexora Care is a healthcare analytics and machine learning project designed to support patient triage and prioritisation using patient-reported information and clinical assessment data.

The project applies data analytics and machine learning to identify patterns associated with patient urgency and support informed clinical decision-making.

## Project Objectives

- Integrate patient intake and clinical assessment data.
- Improve data quality through cleaning and validation.
- Identify factors associated with patient triage priority.
- Engineer clinically relevant physiological features.
- Develop and evaluate machine learning classification models.
- Support data-driven patient prioritisation and resource allocation.

## Project Methodology

### 1. Data Ingestion and Integration
Import and integrate patient intake and triage assessment datasets into a consolidated dataset for analysis.

### 2. Data Cleaning and Validation
Assess data quality, handle missing values, validate data types and check consistency across integrated datasets.

### 3. Exploratory Data Analysis
Investigate data distributions, relationships between variables and patterns associated with patient triage priority.

### 4. Feature Engineering
Develop clinically relevant physiological features, including:

- Mean Arterial Pressure (MAP)
- Pulse Pressure (PP)
- Shock Index (SI)
- Modified Shock Index (MSI)
- Age Shock Index (ASI)
- Symptom Duration in Hours

### 5. Machine Learning
Develop classification models to predict patient triage priority, incorporating appropriate preprocessing and measures to prevent data leakage.

### 6. Model Evaluation and Optimisation
Evaluate model performance using appropriate classification metrics and hyperparameter tuning to identify the most suitable predictive model.

## Technologies and Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code
- Git and GitHub


## Repository Structure

```text
Nexora-Care/
├── Datasets/
│   └── cleaned_data/
├── Notebooks/
│   ├── data_ingestion.ipynb
│   ├── data_validation.ipynb
│   ├── exploratory_data_analysis.ipynb
│   ├── Feature_engineering.ipynb
│   └── modelling.ipynb
├── .gitignore
└── README.md
```


## Expected Business Value

- Improved patient prioritisation.
- Support for healthcare resource allocation.
- Identification of clinically relevant risk factors.
- Data-driven support for triage decision-making.

## Clinical Limitations

This project is developed for educational and analytical purposes. It is not a clinically validated diagnostic or triage system and is not intended to replace professional clinical judgement.

## Acknowledgements

Developed as part of the 10Alytics/Amdari Full Stack Data Science Internship Program.

## Team

Data Analytics and Data Science

