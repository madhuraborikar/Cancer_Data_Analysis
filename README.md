# Cancer Analysis Project

## Overview

This repository contains a small exploratory data analysis project on a cancer dataset. The notebooks clean the data, transform categorical values into numeric form, and generate charts that highlight patterns in diagnosis, smoking, BMI, gender, and cancer history.

The project is notebook-based, with supporting CSV files and saved visualizations in the `Images/` folder.

## Goals

- Explore the structure of the cancer dataset.
- Prepare a processed version of the raw data for analysis.
- Compare diagnosis patterns across gender, smoking status, BMI, and cancer history.
- Save the resulting charts for easy reporting and sharing.

## Dataset Files

- `The_Cancer_data_1500_V2.csv`: raw dataset used for analysis.
- `Processed_Data_Cancer.csv`: processed dataset with encoded categorical values.

Common fields include:

- `Age`
- `Gender`
- `BMI`
- `Smoking`
- `GeneticRisk`
- `PhysicalActivity`
- `AlcoholIntake`
- `CancerHistory`
- `Diagnosis`

## Notebooks

- `Analysis.ipynb`: data cleaning, preprocessing, and analysis.
- `visualization.ipynb`: chart creation and visual inspection of the results.

## Visual Outputs

Generated figures are stored in `Images/` and include:

- `BMI_Distribution.png`
- `cancer_diagnosis.png`
- `gender_wise_cancer_barchart.png`
- `no_of_patient_with_CancerHistory.png`
- `no_of_smokers.png`
- `smoking_effect_cancer_acc_gender.png`
- `smoking_effect_on_Cancer.png`

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib

## Project Structure

```text
Cancer-Analysis/
├── Analysis.ipynb
├── visualization.ipynb
├── The_Cancer_data_1500_V2.csv
├── Processed_Data_Cancer.csv
├── Images/
└── README.md
```

## How to Use

1. Open the project folder in VS Code or Jupyter Notebook.
2. Run `Analysis.ipynb` to inspect and preprocess the dataset.
3. Run `visualization.ipynb` to generate or review the charts.
4. Check the `Images/` folder for the saved figures.

If you are running the notebooks locally, install the required libraries first:

```bash
pip install pandas numpy matplotlib
```

## Expected Results

The analysis focuses on answering questions such as:

- How is the diagnosis distributed across the dataset?
- Does gender affect diagnosis patterns?
- What does BMI distribution look like in the patient set?
- How do smoking and cancer history relate to diagnosis?

##  Interactive Dashboard

View the interactive Looker Studio dashboard here:

https://datastudio.google.com/reporting/86a3ffa1-02f2-42c2-8f1b-66371ec5bdec


## Author

**Madhura Borikar**
B.Tech Computer Science & Engineering
Python • Data Analytics • Data Visualization • Looker Studio

---
 If you found this project helpful, don't forget to star the repository!
