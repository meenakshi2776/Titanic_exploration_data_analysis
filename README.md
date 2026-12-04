# Titanic Survival Analysis | Exploratory Data Analysis

## Project Overview

This project explores the Titanic passenger dataset using Python and Exploratory Data Analysis (EDA). It examines passenger information and visualizes patterns in survival across gender, passenger class, age, and ticket fare.

The analysis is provided as an interactive Jupyter Notebook.

## Notebook

Open **[Titanic_Exploratory_Data_Analysis.ipynb](Titanic_Exploratory_Data_Analysis.ipynb)** to view the complete analysis, including:

- Dataset inspection using Pandas
- Missing-value checks and basic data cleaning
- Duplicate-value inspection
- Outlier exploration using the IQR method
- Survival analysis by gender, age group, and passenger class
- Visualizations using Matplotlib and Seaborn
- A final data-storytelling summary

## Dataset

- **Dataset:** Titanic passenger dataset
- **Rows:** 891
- **Columns:** 12 (in the commonly used training dataset)
- **Target column:** `Survived` (0 = did not survive, 1 = survived)

The dataset is not included in this repository. Download the training CSV from the [Kaggle Titanic competition](https://www.kaggle.com/competitions/titanic/data) and place the file named **`Titanic-Dataset.csv`** in the same folder as the notebook.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Run the Notebook

1. Clone or download this repository.
2. Download `Titanic-Dataset.csv` from Kaggle and place it beside the notebook.
3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Titanic_Exploratory_Data_Analysis.ipynb` and run the cells in order.

## Key Areas Explored

- Overall survival distribution
- Survival rates by gender
- Survival rates across passenger classes
- Age-group survival patterns
- Ticket fare and survival patterns

## Repository Structure

```text
Titanic_exploration_data_analysis/
├── Titanic_Exploratory_Data_Analysis.ipynb
└── README.md
```

## Note

This repository presents an exploratory analysis, not a trained prediction model. The observations describe patterns in the dataset and should not be interpreted as proof of causation.
