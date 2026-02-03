# 📊 Big Data Analytics with Spark & Machine Learning

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-Big%20Data-orange)
![PySpark](https://img.shields.io/badge/PySpark-Distributed%20Computing-yellow)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Classification-green)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 📌 Project Overview
This project was developed as part of **Assignment 2 – Big Data Analytics Applications (CSIP5203)** and demonstrates the use of **Apache Spark** and **PySpark MLlib** for large-scale data analysis and machine learning.

The assignment consists of **two tasks**:
- **Task 1:** Distributed data analytics using Spark SQL on UK crime data  
- **Task 2:** Machine learning classification using PySpark on the Titanic dataset  

📓 **Code:** `BDA_project.ipynb`  
📝 **Report:** `BDA_Report.docx`

---

## 🔍 Task 1: UK Crime Data Analysis (Spark SQL)

### Dataset
- Source: UK Police Open Data (data.police.uk)
- Coverage: Multiple UK regions (e.g., London, Durham, Leicestershire, Surrey)
- Records: 550k+ crime reports (2023–2025)

### Key Analysis Performed
- Data loading and preprocessing using PySpark
- Feature extraction (year, month, city)
- Total crimes per year across cities
- City-wise and monthly crime trends
- Crime type distribution and prevalence analysis
- Visual analytics for trend identification

### Insights
- Violence and sexual offences were the most prevalent crime types
- Clear seasonal and regional variations in crime patterns
- Results support data-driven policing and policy planning

---

## 🤖 Task 2: Machine Learning on Titanic Dataset

### Objective
Predict passenger survival using supervised classification models in a big data environment.

### ML Workflow
- Data cleaning and handling missing values
- Feature engineering (Family Size, encoding categorical features)
- Train-test split (80:20)
- PySpark ML pipelines for scalable modelling

### Models Implemented
- Logistic Regression  
- Support Vector Machine (SVM)  
- Decision Tree  
- Random Forest  
- Ensemble (majority voting)

### Evaluation Metrics
- Accuracy  
- Precision  
- Recall  
- F1-score  

🏆 **Best Model:** Random Forest (Accuracy ≈ 0.82)

---

## 🛠️ Technologies Used
- Python  
- Apache Spark  
- PySpark (SQL & MLlib)  
- Pandas, NumPy  
- Matplotlib / Seaborn  

---

## 📂 Repository Structure
