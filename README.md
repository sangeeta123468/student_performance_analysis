# Student Performance Analysis & Prediction

## 📌 Project Overview

This project presents an end-to-end analysis of student academic
performance using Python, exploratory data analysis (EDA), statistical
analysis, feature engineering, and machine learning.

The objective is to understand how academic, behavioral, and demographic
factors are associated with students' final scores and to build
regression models capable of predicting final academic performance.

> **Dataset Note:** The included dataset is synthetic and intended for
> educational, portfolio, and demonstration purposes. It should not be
> interpreted as real-world student research data.

------------------------------------------------------------------------

## 🎯 Objectives

-   Perform comprehensive data profiling and quality assessment.
-   Identify and handle missing values and duplicate records.
-   Explore distributions and relationships among student attributes.
-   Analyze academic and behavioral factors associated with final
    scores.
-   Detect potential numerical outliers.
-   Engineer meaningful features for analysis.
-   Categorize students according to their final performance.
-   Build and compare multiple regression models.
-   Evaluate models using MAE, RMSE, and R².
-   Identify influential predictive features using Random Forest feature
    importance.
-   Perform residual analysis to examine prediction errors.

------------------------------------------------------------------------

## 📊 Dataset

The dataset contains **500 student records** and the following
variables:

  Feature              Description
  -------------------- ---------------------------------------------
  `Student_ID`         Unique student identifier
  `Gender`             Student gender
  `Age`                Student age
  `Study_Hours`        Average study hours
  `Attendance`         Attendance percentage
  `Assignment_Score`   Assignment performance score
  `Previous_Score`     Previous academic score
  `Sleep_Hours`        Average sleep hours
  `Internet_Access`    Internet access availability
  `Extracurricular`    Participation in extracurricular activities
  `Parent_Education`   Parent educational background
  `Final_Score`        Final academic score and prediction target

------------------------------------------------------------------------

## 🔍 Data Profiling

The project performs systematic data profiling before modeling,
including:

-   Dataset dimensions
-   Column names and data types
-   Missing-value counts and percentages
-   Number of unique values
-   Duplicate-record analysis
-   Descriptive statistics
-   Categorical-value distributions

------------------------------------------------------------------------

## 🧹 Data Cleaning & Preprocessing

The preprocessing pipeline includes:

1.  Detecting missing values.
2.  Filling missing numerical values using median imputation.
3.  Filling missing categorical values using mode imputation.
4.  Removing duplicate records.
5.  Encoding categorical variables using one-hot encoding.
6.  Separating predictor variables from the target variable.

------------------------------------------------------------------------

## ⚙️ Feature Engineering

Two analytical features are derived from the existing variables.

### Score Improvement

``` text
Score_Improvement = Final_Score - Previous_Score
```

This measures whether a student's final score improved or declined
relative to their previous score.

### Performance Category

Students are categorized into:

-   **Excellent**: Final Score ≥ 80
-   **Good**: 60--79
-   **Average**: 40--59
-   **Needs Improvement**: \< 40

`Score_Improvement` is used for analysis but excluded from predictive
modeling because it directly contains `Final_Score` and would otherwise
introduce target leakage.

------------------------------------------------------------------------

## 📈 Exploratory Data Analysis

The project investigates:

-   Final score distribution
-   Study hours vs. final score
-   Attendance vs. final score
-   Assignment score vs. final score
-   Previous score vs. final score
-   Categorical variable distributions
-   Group-wise performance
-   Performance category distribution
-   Numerical correlations
-   Outlier patterns using boxplots and the IQR method

------------------------------------------------------------------------

## 🤖 Machine Learning

Three regression models are developed and compared:

### 1. Linear Regression

Used as a baseline model to capture linear relationships between the
predictors and final score.

### 2. Decision Tree Regressor

Used to model nonlinear relationships and decision-based patterns in
student performance.

### 3. Random Forest Regressor

An ensemble model that combines multiple decision trees and is also used
to estimate feature importance.

------------------------------------------------------------------------

## 📏 Model Evaluation

Models are evaluated using:

### MAE --- Mean Absolute Error

Measures the average absolute difference between actual and predicted
scores. Lower values indicate better performance.

### RMSE --- Root Mean Squared Error

Measures prediction error while penalizing larger errors more strongly.
Lower values are better.

### R² --- Coefficient of Determination

Measures the proportion of variance in the final score explained by the
model. Higher values indicate better explanatory performance.

The notebook automatically generates the model comparison table.

------------------------------------------------------------------------

## 🏆 Model Comparison

  -----------------------------------------------------------------------
  Model                         MAE               RMSE                 R²
  -------------- ------------------ ------------------ ------------------
  Linear               Generated in       Generated in       Generated in
  Regression               notebook           notebook           notebook

  Decision Tree        Generated in       Generated in       Generated in
                           notebook           notebook           notebook

  Random Forest        Generated in       Generated in       Generated in
                           notebook           notebook           notebook
  -----------------------------------------------------------------------

The best model is selected based on a combination of higher R² and lower
prediction errors.

------------------------------------------------------------------------

## ⭐ Feature Importance

Random Forest feature importance is calculated to determine which
variables contribute most to prediction.

This provides an interpretable view of the factors that the trained
model considers most useful for estimating final academic scores.

------------------------------------------------------------------------

## 📉 Residual Analysis

Residuals are calculated as:

``` text
Residual = Actual Score - Predicted Score
```

A residual plot is used to examine whether prediction errors are
randomly distributed or show systematic patterns.

------------------------------------------------------------------------

## 📁 Project Structure

``` text
student_performance_analysis/
│
├── dashboard/
│   └── POWER_BI_GUIDE.md
│
├── data/
│   └── student_performance.csv
│
├── images/
│   ├── assignment_vs_score.png
│   ├── attendance_vs_score.png
│   ├── correlation_heatmap.png
│   ├── previous_vs_final.png
│   ├── score_distribution.png
│   └── study_hours_vs_score.png
│
├── notebooks/
│   └── student_performance_analysis.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt
```

------------------------------------------------------------------------

## 🛠️ Technologies Used

-   **Python 3.10+**
-   **Pandas** --- data manipulation and analysis
-   **NumPy** --- numerical computing
-   **Matplotlib** --- visualization
-   **Scikit-learn** --- machine learning
-   **Jupyter Notebook** --- interactive analysis
-   **Anaconda / Conda** --- environment management
-   **Power BI** --- dashboard/reporting support

------------------------------------------------------------------------

## 🚀 Installation & Setup

### Option 1: Conda Environment

Create the project environment:

``` bash
conda create -n vatika python=3.11
```

Activate it:

``` bash
conda activate vatika
```

Install the required packages:

``` bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

``` bash
jupyter notebook
```

Then open:

``` text
notebooks/student_performance_analysis.ipynb
```

Run the notebook from top to bottom.

------------------------------------------------------------------------

## ▶️ Running the Project

1.  Clone the repository.
2.  Navigate to the project directory.
3.  Activate the Conda environment.
4.  Install dependencies.
5.  Launch Jupyter Notebook.
6.  Open the analysis notebook.
7.  Run all cells sequentially.

Example:

``` bash
git clone https://github.com/sangeeta123468/student_performance_analysis.git
cd student_performance_analysis
conda activate vatika
pip install -r requirements.txt
jupyter notebook
```

------------------------------------------------------------------------

## 💡 Key Analytical Questions

The project is designed to answer questions such as:

-   How are final scores distributed across students?
-   Is study time associated with final academic performance?
-   How does attendance relate to final scores?
-   What is the relationship between previous and final scores?
-   How do categorical factors differ across performance groups?
-   Which machine learning model provides the strongest predictions?
-   Which features are most important for predicting final scores?
-   Are model residuals reasonably distributed?

------------------------------------------------------------------------

## 📌 Project Workflow

``` text
Data Loading
     ↓
Data Profiling
     ↓
Data Quality Assessment
     ↓
Data Cleaning
     ↓
Feature Engineering
     ↓
Exploratory Data Analysis
     ↓
Correlation & Outlier Analysis
     ↓
Model Development
     ↓
Model Evaluation
     ↓
Model Comparison
     ↓
Feature Importance
     ↓
Residual Analysis
     ↓
Insights & Conclusion
```

------------------------------------------------------------------------

## 📚 Academic / Portfolio Value

This project demonstrates a complete data science workflow, from raw
data inspection and preprocessing to exploratory analysis, predictive
modeling, evaluation, and interpretation.

It can be used as a portfolio project to demonstrate practical skills
in:

-   Data Analysis
-   Data Visualization
-   Feature Engineering
-   Regression Modeling
-   Model Evaluation
-   Machine Learning
-   Data Interpretation

------------------------------------------------------------------------

## 👤 Author

**Sangeeta Kumari Mandal**  
**4th Year, Indian Institute of Technology Kharagpur (IIT Kharagpur)**

Student Performance Analysis & Prediction

GitHub: https://github.com/sangeeta123468

------------------------------------------------------------------------

## 📄 License

This project is intended for educational and portfolio purposes.
