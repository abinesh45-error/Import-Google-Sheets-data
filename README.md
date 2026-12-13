# Task 16 – Google Sheets Integration with Python

## Project Overview

This project focuses on integrating Google Sheets with Python and performing data analysis using Pandas, NumPy, and Matplotlib.

The Iris Flower dataset is used to understand how data can be transferred from a public dataset to Google Sheets and then imported into Python for analysis and visualization.

## Dataset Source

- **Dataset Name:** Iris Flower Dataset
- **Source:** UCI Machine Learning Repository
- **Dataset Link:** https://archive.ics.uci.edu/dataset/53/iris
- **Total Records:** 150

### Dataset Columns

| Column Name | Description |
|---|---|
| Sepal Length | Length of the flower sepal |
| Sepal Width | Width of the flower sepal |
| Petal Length | Length of the flower petal |
| Petal Width | Width of the flower petal |
| Species | Type of Iris flower |

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Google Sheets
- Google Colab / Jupyter Notebook

## Tasks Performed

### 1. Dataset Collection

- Selected the Iris Flower dataset from the UCI Machine Learning Repository.
- Loaded the dataset using Pandas.
- Displayed the first five records using `df.head()`.
- Checked the dataset dimensions using `df.shape`.

### 2. Google Sheets Integration

- Created a Google Sheet using the Iris dataset.
- Transferred the dataset or a sample of the dataset into Google Sheets.
- Connected Google Sheets with Python.
- Imported Google Sheets data into a Pandas DataFrame.
- Verified the imported records.

### 3. Data Analysis

Performed basic data exploration using Pandas and NumPy.

Analyzed flower measurements and species information to understand the dataset.

### 4. Data Visualization

Created one or two charts using Matplotlib.

The visualizations include:

- Clear chart titles.
- X-axis labels.
- Y-axis labels.
- Proper data representation.

### 5. Key Findings

- The Iris dataset contains three different flower species.
- Each species has 50 records in the complete dataset.
- The dataset contains four numerical measurement columns.
- Google Sheets provides a convenient way to store and organize tabular data.
- Python makes it easier to import, analyze, and visualize Google Sheets data.

## How to Run the Project

1. Clone or download this GitHub repository.
2. Open the `.ipynb` notebook in Google Colab.
3. Install the required Python libraries.
4. Open the Google Sheet containing the dataset.
5. Connect Google Sheets to Python using a published CSV link or gspread.
6. Run all notebook cells from top to bottom.
7. View the analysis results and visualizations.

## Security Note

If using Google Sheets API with a service account, keep credentials and private keys outside the GitHub repository. Never upload secret credentials.

## Conclusion

This project demonstrates the integration of Google Sheets with Python for data analysis. By importing spreadsheet data into Pandas, analyzing flower measurements, and creating visualizations, I gained practical experience in spreadsheet integration and data analytics.

## Author

**Abinesh T S**

B.Tech – Artificial Intelligence and Data Science

**Project:** Data Science Internship – Task 16
