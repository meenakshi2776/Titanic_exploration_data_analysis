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

The repository includes `Titanic-Dataset.csv`, the Kaggle Titanic training dataset (891 passenger records and 12 columns). It contains passenger details and the `Survived` target column. The CSV is stored in the repository root, so the notebook can load it directly using `pd.read_csv("Titanic-Dataset.csv")`.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Run the Notebook

1. Clone or download this repository.
2. The `Titanic-Dataset.csv` file is already included in the repository root; keep it in the same folder as the notebook.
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
├── README.md
├── Titanic-Dataset.csv
└── Titanic_Exploratory_Data_Analysis.ipynb
```

## Note

This repository presents an exploratory analysis, not a trained prediction model. The observations describe patterns in the dataset and should not be interpreted as proof of causation.
