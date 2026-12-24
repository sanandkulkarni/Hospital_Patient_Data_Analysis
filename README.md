# Hospital Patient Data Analysis using Python

## Project Overview

This project focuses on analysing hospital patient records using Python. It demonstrates data cleaning, data preprocessing, numerical analysis, statistical operations and data visualization using Pandas, NumPy, Matplotlib and Seaborn.

The project uses a synthetic hospital patient dataset containing **500 records and 13 columns**.

## Objectives

- Understand and analyse hospital patient records.
- Identify and handle missing values.
- Perform data cleaning and preprocessing.
- Apply filtering, sorting and grouping operations.
- Calculate statistical measures using NumPy.
- Analyse department-wise patient admissions and hospital expenses.
- Visualize patient data through different graphs.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## Dataset Description

The dataset contains 500 synthetic hospital patient records with 13 attributes, including:

| Attribute | Description |
|---|---|
| Patient_ID | Unique patient identification |
| Age | Patient's age |
| Gender | Male/Female |
| City | Patient's city |
| Department | Hospital department |
| Admission_Type | Emergency, Regular or Referral |
| Stay_Days | Number of hospital stay days |
| Daily_Bill_INR | Daily hospital bill |
| Tests_Conducted | Number of medical tests |
| Medicine_Cost_INR | Medicine expenses |
| Follow_Up_Required | Follow-up requirement |
| Patient_Rating | Patient rating from 1 to 5 |
| Discharge_Status | Patient discharge status |

**Note:** This is a synthetically generated dataset created for educational and analytical purposes. It does not contain actual patient records.

## Project Implementation

### 1. Data Loading and Exploration
- Imported CSV data using Pandas.
- Examined dataset structure and dimensions.
- Used `head()`, `info()` and `describe()`.
- Identified missing values and duplicate records.

### 2. Data Cleaning and Preprocessing
- Identified missing values using `isnull()`.
- Removed incomplete records using `dropna()`.
- Replaced missing numerical values using median.
- Replaced missing categorical values using mode.
- Checked and removed duplicate records.
- Exported the cleaned dataset into CSV format.

### 3. Data Analysis using Pandas
- Filtered patients based on age and admission type.
- Sorted patients by hospital stay duration.
- Analysed department-wise patient counts.
- Calculated average hospital bills and medicine expenses.
- Applied `groupby()`, `value_counts()` and `pivot_table()`.
- Combined DataFrames using `merge()`.

### 4. Numerical Analysis using NumPy

Implemented the following NumPy functions:

- `np.array()`
- `np.mean()`
- `np.median()`
- `np.std()`
- `np.max()`
- `np.min()`
- `np.reshape()`
- `np.sum()`
- `np.corrcoef()`

### 5. Data Visualization

Created visualizations using Matplotlib and Seaborn:

- Age Distribution Histogram
- Department-wise Patient Count
- Gender Distribution Pie Chart
- Average Hospital Bill Bar Chart
- Age vs Medicine Cost Scatter Plot
- Correlation Heatmap

## Repository Structure

```text
Hospital-Patient-Data-Analysis/
│
├── Hospital_Patient_Data_Analysis.ipynb
│
├── hospital_patient_records_uncleaned.csv
│
├── hospital_patient_records_cleaned.csv
│
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Open the Jupyter Notebook in Google Colab or Jupyter Notebook.
3. Upload the original CSV dataset.
4. Execute the notebook cells sequentially.
5. Explore the data analysis results and visualizations.
6. Generate and download the cleaned dataset.

## Key Learning Outcomes

- Practical understanding of Python libraries for data analysis.
- Handling missing values and data preprocessing.
- Performing statistical and numerical calculations.
- Working with Pandas DataFrames and NumPy arrays.
- Creating meaningful data visualizations.
- Understanding relationships between different patient attributes.

## Conclusion

This project demonstrates how Python can be used to clean, process, analyse and visualize hospital patient data. It provides practical experience with Pandas, NumPy and data visualization techniques while developing fundamental data analysis skills.

---

**Project Type:** Academic Mini Project  
**Domain:** Data Analysis  
**Programming Language:** Python
