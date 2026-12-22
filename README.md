# Student Performance Analysis and Prediction

## Overview

This project explores student academic performance using Python, data analysis, and machine learning. It examines how factors such as study hours, attendance, gender, extracurricular activities, parental support, and previous grades relate to students' final grades.

The project is implemented in a Google Colab notebook. It includes exploratory data analysis, data preprocessing, visualizations, and a Linear Regression model to predict the `FinalGrade` column.

## Objectives

- Explore the student performance dataset and understand its features.
- Visualize the distribution of selected student characteristics.
- Examine relationships between study habits, attendance, and academic performance.
- Prepare the dataset for machine learning.
- Train a Linear Regression model to predict students' final grades.
- Evaluate model performance using regression metrics.

## Tools and Technologies

- **Python** — programming language
- **Pandas** — data loading and manipulation
- **NumPy** — numerical computing
- **Matplotlib** — data visualization
- **Seaborn** — statistical visualizations
- **Scikit-learn** — data preprocessing, model training, and evaluation
- **KaggleHub** — downloading the dataset
- **Google Colab** — notebook environment

## Dataset

The project uses the **Student Performance Predictions** dataset, downloaded through KaggleHub.

- Dataset page: https://www.kaggle.com/datasets/haseebindata/student-performance-predictions
- CSV file used: `student_performance_updated_1000.csv`

The notebook works with features including:

- `Gender`
- `StudyHoursPerWeek`
- `AttendanceRate`
- `PreviousGrade`
- `ExtracurricularActivities`
- `ParentalSupport`
- `FinalGrade`

The notebook also removes the identifying `StudentID` and `Name` columns before model training.

## Project Workflow

### 1. Data Loading

- Import the required Python libraries.
- Download the dataset using KaggleHub.
- Load the CSV file into a Pandas DataFrame.

### 2. Exploratory Data Analysis

The notebook uses visualizations to explore the dataset, including:

- Pie charts showing the distributions of gender, extracurricular activities, and parental support.
- Count plots comparing extracurricular activities and parental support across gender.
- Box plots comparing final grades across gender, extracurricular activities, and parental support.
- Scatter plots examining study hours, attendance, previous grades, and final grades.
- Correlation heatmaps to inspect relationships between numerical features.

### 3. Data Preprocessing

The notebook prepares the data for model training by:

- Removing `StudentID` and `Name`.
- Encoding `Gender` as numerical values.
- Encoding `ParentalSupport` as numerical values.
- Checking for missing values and filling numerical missing values with column means and categorical missing values with column modes.

### 4. Model Building

The target variable is `FinalGrade`, while the remaining columns are used as input features.

A Linear Regression model from Scikit-learn is trained using an 80/20 train-test split with `random_state=42`.

### 5. Model Evaluation

The notebook evaluates the model on both training and test data using:

- **R² Score** — measures how much of the variation in the target is explained by the model.
- **Mean Squared Error (MSE)** — measures the average squared prediction error.
- **Mean Absolute Error (MAE)** — measures the average absolute prediction error.

A residual distribution plot is also generated to inspect the prediction errors.

## Getting Started

### Option 1: Run in Google Colab

Open the notebook directly:

[Open Student Performance Analysis and Prediction in Google Colab](https://colab.research.google.com/drive/1wAsoTfF-_GivkaZRAYqLuPs7ssYhANTE)

Run the notebook cells in order. The notebook downloads the dataset using KaggleHub.

### Option 2: Run Locally

1. Clone this repository:

   ```bash
   git clone <your-repository-url>
   cd <your-repository-folder>
   ```

2. Install the required libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn kagglehub
   ```

3. Open `Student_Performance2.ipynb` in Jupyter Notebook or JupyterLab.

4. Run the notebook cells in order.

## Repository Structure

```text
.
├── Student_Performance2.ipynb
└── README.md
```

## Current Scope

This repository contains a notebook-based data analysis and regression project. It focuses on exploratory analysis and predicting `FinalGrade` with Linear Regression. It does not currently include a deployed application or a standalone prediction interface.

## Future Improvements

- Compare Linear Regression with other suitable regression algorithms.
- Add more detailed feature analysis and validation.
- Improve preprocessing by fitting transformations using training data only.
- Use cross-validation and additional evaluation methods.
- Document model results and findings with clear visualizations.

## Author

**Shreya Bhoi**

---

This project was created for learning and practicing data analysis, visualization, and introductory machine learning with Python.
