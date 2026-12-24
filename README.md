# Hospital Patient Data Analysis using Python

## Project Overview
This project focuses on analysing hospital patient records using Python. It demonstrates data cleaning, data manipulation, numerical analysis, statistical operations and data visualization using Pandas, NumPy, Matplotlib and Seaborn.

The project uses a synthetic hospital patient dataset containing 500 records and 13 columns.

## Objectives
- Understand and analyse hospital patient records.
- Identify and handle missing values.
- Perform data filtering, sorting and grouping.
- Calculate statistical measures using NumPy.
- Analyse department-wise patient admissions and hospital expenses.
- Visualize data through different graphs.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## Dataset Description
The dataset contains 500 synthetic patient records with information such as:

- Patient age and gender
- City and hospital department
- Admission type
- Hospital stay duration
- Daily hospital bill
- Number of tests conducted
- Medicine expenses
- Patient rating
- Discharge status

**Note:** The dataset is synthetically generated for educational purposes and does not contain actual patient records.

## Project Implementation

### 1. Data Loading and Exploration
- Imported CSV data using Pandas.
- Examined dataset structure and dimensions.
- Used `head()`, `info()` and `describe()`.

### 2. Data Cleaning
- Identified missing values using `isnull()`.
- Removed missing records using `dropna()`.
- Replaced missing numerical values using median.
- Replaced missing categorical values using mode.
- Checked and removed duplicate records.

### 3. Data Analysis
- Filtered patients based on age and admission type.
- Sorted patients by hospital stay duration.
- Analysed department-wise patient counts.
- Calculated average hospital bills and medicine expenses.
- Used grouping and pivot tables.

### 4. Numerical Analysis
Implemented NumPy functions:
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
- Age distribution histogram
- Department-wise patient count
- Gender distribution pie chart
- Average hospital bill bar chart
- Age vs medicine cost scatter plot
- Correlation heatmap

## Project Files

| File | Description |
|---|---|
| `Hospital_Patient_Data_Analysis.ipynb` | Complete Python implementation |
| `hospital_patient_records_uncleaned.csv` | Original dataset |
| `hospital_patient_records_cleaned.csv` | Cleaned dataset |
| `hospital_patient_records_cleaned.xlsx` | Cleaned Excel dataset |

## How to Run the Project
1. Download or clone this repository.
2. Open the Jupyter Notebook in Google Colab or Jupyter Notebook.
3. Upload the original CSV dataset.
4. Run the notebook cells sequentially.
5. Explore the analysis results and visualizations.

## Conclusion
This project demonstrates how Python libraries can be used to clean, process, analyse and visualize hospital patient data. It provides practical experience with Pandas, NumPy and data visualization techniques.

---

**Project Type:** Academic Mini Project  
**Domain:** Data Analysis  
**Language:** Python
