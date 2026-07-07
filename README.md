# 🎓 Student Management Data Cleaning using Pandas & NumPy

## 📌 Project Overview

This project demonstrates the complete **Data Cleaning** workflow using **Python, Pandas, and NumPy** on a **synthetically generated Student Management dataset**.

The dataset intentionally contains real-world data quality issues such as missing values, duplicate records, inconsistent formatting, invalid values, and logical inconsistencies. The objective is to clean and preprocess the dataset using Pandas before it can be used for analysis or machine learning.

---

## 🎯 Objectives

* Generate a realistic student management dataset.
* Simulate common real-world data quality problems.
* Perform data cleaning using Pandas and NumPy.
* Understand the complete preprocessing workflow followed by data analysts.

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Jupyter Notebook

---

## 📂 Dataset Description

The dataset contains approximately **1,000 engineering student records** with information such as:

* Student ID
* Gender
* Date of Birth
* Category
* State
* SSLC Pass Year
* SSLC Percentage
* PU Pass Year
* PU Percentage
* Entrance Exam Ranks (CET, COMEDK, JEE)
* Admission Year
* Admission Type
* Branch
* CGPA
* Attendance
* Scholarship Status
* Hostel Status
* Backlogs

---

## ⚠️ Intentional Data Quality Issues

The dataset was intentionally generated with the following issues for practice:

* Missing values (`NaN`, `NULL`, `N/A`, blank values)
* Duplicate rows
* Duplicate Student IDs
* Mixed uppercase and lowercase text
* Leading and trailing spaces
* Mixed date formats
* Invalid percentages
* Invalid CGPA values
* Invalid attendance values
* Inconsistent branch names
* Inconsistent admission types
* Logical inconsistencies in academic years
* Invalid categorical values

---

## 🧹 Data Cleaning Process

The following preprocessing steps were performed:

1. Loaded the dataset into a Pandas DataFrame.
2. Explored the dataset using:

   * `head()`
   * `tail()`
   * `sample()`
   * `info()`
   * `describe()`
3. Identified missing values.
4. Replaced inconsistent null representations with `NaN`.
5. Removed duplicate rows.
6. Removed duplicate Student IDs.
7. Trimmed extra whitespace.
8. Standardized categorical values.
9. Converted columns to appropriate data types.
10. Parsed date columns.
11. Filled missing numerical values using the median.
12. Filled missing categorical values using the mode.
13. Corrected invalid percentages.
14. Corrected invalid CGPA values.
15. Corrected invalid attendance values.
16. Fixed negative backlog values.
17. Corrected logical inconsistencies between SSLC, PU, and Admission years.
18. Validated the cleaned dataset.

---

## 📊 Skills Demonstrated

* Data Cleaning
* Data Preprocessing
* Missing Value Handling
* Duplicate Detection
* Data Type Conversion
* String Manipulation
* Outlier Handling
* Logical Data Validation
* Exploratory Data Analysis (EDA)
* Pandas Operations
* NumPy Operations

---

## 📁 Project Structure

```text
Student-Management-Data-Cleaning/
│
├── Student_Management_Data_Cleaning.ipynb
├── README.md
└── requirements.txt
```

---

## 🚀 How to Run

1. Clone the repository.

```bash
git clone https://github.com/your-username/student-management-data-cleaning.git
```

2. Navigate to the project directory.

```bash
cd student-management-data-cleaning
```

3. Install the required libraries.

```bash
pip install pandas numpy
```

4. Open the Jupyter Notebook.

```bash
jupyter notebook
```

5. Run all notebook cells sequentially.

---

## 📈 Learning Outcomes

By completing this project, you will learn how to:

* Handle messy datasets effectively.
* Clean and preprocess structured data.
* Prepare datasets for analysis and machine learning.
* Apply industry-standard Pandas operations for data cleaning.

---

## 👩‍💻 Author

**Kundavi S**

Data Science Student | Python | SQL | Pandas | NumPy | Power BI | Data Analytics

---

## ⭐ If you found this project useful, consider giving it a star!
