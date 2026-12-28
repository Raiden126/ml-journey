# Titanic Exploratory Data Analysis

## Project Overview

This project performs Exploratory Data Analysis (EDA) on the Titanic dataset to understand passenger characteristics and identify factors associated with survival.

The project demonstrates data cleaning, statistical analysis, feature engineering and data visualization using Python.

## Objectives

- Understand the structure and characteristics of the dataset.
- Identify and handle missing values.
- Detect duplicate records and potential outliers.
- Investigate factors associated with passenger survival.
- Create meaningful visualizations.
- Prepare a foundation for future machine learning models.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

Source: [Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic/data)

The standard training dataset contains 891 passenger records and 12 original features.

## Project Structure

```text
titanic-eda/
├── data/
├── notebooks/
│   └── titanic_eda.ipynb
├── images/
├── README.md
├── requirements.txt
└── .gitignore
```

## Data Cleaning

- Missing age values were handled using group-based median imputation.
- Missing embarkation values were handled using mode imputation.
- Cabin availability was preserved as a binary feature.
- Duplicate records and invalid values were investigated.
- Ticket fare outliers were analyzed rather than automatically removed.

## Feature Engineering

The following additional features were created:

- FamilySize
- IsAlone
- AgeGroup
- HasCabin
- LogFare

## Key Findings

- Overall passenger survival rate: 38.38%.
- Female passengers had higher observed survival rates.
- First-class passengers had higher survival rates than third-class passengers.
- Passengers travelling with family had higher overall survival rates than passengers travelling alone.
- Survivors generally paid higher ticket fares.

## Visualizations

### Survival Rate by Sex

![Survival by Sex](images/survival_by_sex.png)

## How to Run

Download the Titanic training dataset from Kaggle and place `train.csv` inside the `data` directory.

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Start Jupyter Notebook:

```bash
python -m notebook
```

Open `notebooks/titanic_eda.ipynb` and run the cells in order.

## Limitations

This project is exploratory and does not establish causal relationships. Missing data, imputation decisions and small subgroup sizes may affect the findings.

## Future Improvements

- Build a Logistic Regression classification model.
- Compare performance with Decision Trees and Random Forest.
- Implement preprocessing pipelines.
- Evaluate models using cross-validation.
- Develop an interactive dashboard using Streamlit.
:::