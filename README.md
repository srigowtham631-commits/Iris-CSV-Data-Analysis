# Iris CSV Data Analysis Using Python

## Project Overview
This project performs data analysis on the Iris dataset using Python. The dataset is loaded from a CSV file and analyzed using Pandas, NumPy, Matplotlib, and Seaborn.

## Dataset Source
- **Dataset:** Iris Dataset
- **Source:** UCI Machine Learning Repository
- **Link:** https://archive.ics.uci.edu/dataset/53/iris
- **Total Records:** 150
- **Total Columns:** 5

## Column Descriptions
1. **sepal_length** – Length of the flower sepal.
2. **sepal_width** – Width of the flower sepal.
3. **petal_length** – Length of the flower petal.
4. **petal_width** – Width of the flower petal.
5. **species** – Flower species name.

## Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Data Cleaning
- Loaded the CSV file using `pd.read_csv()`.
- Specified UTF-8 encoding.
- Added column names to the dataset.
- Saved the cleaned dataset as `iris_cleaned.csv`.

## Data Visualization
Created two charts:
1. Average Petal Length by Flower Species.
2. Number of Flowers by Species.

## What I Found
1. The dataset contains 150 flower records.
2. It contains three different flower species.
3. Each species has 50 flower records.
4. Iris virginica has the highest average petal length.
5. Petal length helps distinguish different flower species.

## How to Run
1. Download the notebook and CSV file.
2. Open the notebook in Google Colab.
3. Upload `iris.csv` when required.
4. Run all cells from top to bottom.

## Project Files
- `Iris_CSV_Analysis.ipynb` – Python analysis notebook.
- `iris_cleaned.csv` – Cleaned dataset.

## Conclusion
This project demonstrates how Python can be used to load, clean, analyze, and visualize CSV data.
