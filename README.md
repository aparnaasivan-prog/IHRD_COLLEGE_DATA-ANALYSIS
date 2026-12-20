# IHRD_COLLEGE_DATA-ANALYSIS
<img width="754" height="551" alt="ihrd brand logo" src="https://github.com/user-attachments/assets/ade3f37d-1f39-4499-9a1b-4bc25cdcea10" />

# 🎓 IHRD College Data Analysis Using Python

### Student Academic Performance and Institutional Data Analysis

## 📌 Project Overview

This project focuses on analyzing student academic and institutional data from IHRD colleges using Python. The main objective is to explore student demographics, academic performance, attendance, fee collection, internship status, and placement outcomes.

The project involves data cleaning, data preprocessing, statistical analysis, Exploratory Data Analysis (EDA), and data visualization to identify meaningful patterns and insights from the dataset.

## 🎯 Project Objectives

- Analyze student demographic information.
- Examine academic performance and attendance patterns.
- Identify and handle missing values and duplicate records.
- Detect and correct inconsistent data entries.
- Analyze course and department distribution.
- Examine student fee collection and pending payments.
- Explore internship and placement outcomes.
- Generate meaningful insights using data visualization.

## 🛠️ Tools and Technologies

- **Python** – Programming language
- **Pandas** – Data manipulation and data cleaning
- **NumPy** – Numerical computations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Jupyter Notebook** – Development environment

## 📂 Dataset Information

The original dataset contains:

- **Total Records:** 10,000
- **Total Columns:** 18
- **File Format:** CSV

### Dataset Attributes

| Category | Columns |
|---|---|
| Student Information | Student_ID, Student_Name, Gender, Age, District |
| Academic Information | Course, Department, Semester, Attendance_Percentage |
| Examination Details | Internal_Marks, Exam_Marks, Total_Percentage, Grade |
| Fee Information | Total_Fees_INR, Fees_Paid_INR, Fees_Pending_INR |
| Career Information | Internship_Status, Placement_Status |

## 🧹 Project Workflow

### Phase 1: Project Introduction and Data Understanding
- Project objectives and scope
- Dataset loading
- Understanding dataset structure
- Identifying available attributes

### Phase 2: Data Exploration and Quality Assessment
- Dataset dimensions
- Data type inspection
- Missing value identification
- Duplicate record analysis
- Unique and inconsistent value identification
- Invalid numerical value detection
- Initial outlier identification

### Phase 3: Data Cleaning and Preprocessing
- Handling missing values
- Removing duplicate records
- Standardizing categorical values
- Correcting invalid numerical entries
- Cleaning student IDs
- Fee validation and recalculation
- Final data validation

### Phase 4: Statistical Analysis
- Mean, median and mode
- Standard deviation
- Minimum and maximum values
- Quartile analysis
- Correlation analysis

### Phase 5: Exploratory Data Analysis (EDA)
- Student distribution by gender
- Course and department analysis
- District-wise student distribution
- Academic performance analysis
- Attendance analysis
- Fee collection analysis
- Internship and placement analysis

### Phase 6: Data Visualization
- Histograms
- Count plots
- Bar charts
- Boxplots
- Scatter plots
- Correlation heatmaps
- Pie charts

## 📊 Key Analysis Areas

1. Student demographic analysis
2. Course-wise student distribution
3. Academic performance and grade distribution
4. Attendance and examination performance
5. Department-wise academic analysis
6. Fee collection and pending fee analysis
7. Internship status distribution
8. Placement status analysis
9. Outlier detection
10. Correlation between numerical variables

## 📈 Key Findings

The exploratory analysis identified several patterns:

- BCA has the highest student count in the cleaned dataset.
- B+ is the most frequently occurring grade.
- Exam marks have a strong positive correlation with total percentage.
- Internal marks also show a positive relationship with total percentage.
- Attendance has a relatively weak positive correlation with total percentage.
- Placement and higher studies are important career outcome categories.

## 📁 Project Structure

```text
IHRD-College-Data-Analysis/
│
├── Dataset/
│   ├── IHRD_College_Dataset_With_Data_Quality_Issues.csv
│   └── IHRD_College_Dataset_Cleaned.csv
│
├── Notebooks/
│   └── IHRD_College_Data_Analysis.ipynb
│
├── Visualizations/
│
└── README.md
```

## 🚀 How to Run the Project

**Step 1:** Clone the repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2:** Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**Step 3:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 4:** Open the project notebook and run the cells sequentially.

## 💡 Conclusion

This project demonstrates the application of Python-based data analysis techniques to educational data. Through data cleaning, statistical analysis, exploratory data analysis and visualization, the project transforms an inconsistent dataset into a structured dataset suitable for further analysis.

The findings provide an overview of student academic performance, attendance, financial information and career outcomes.

## 👩‍💻 Author

**Aparna Shivan**

MSc Computer Science Graduate

**Skills:** Python | Pandas | NumPy | Matplotlib | Seaborn | Data Analysis

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.
