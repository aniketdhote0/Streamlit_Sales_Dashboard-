# 📊 Automated EDA Dashboard

## 📌 Project Overview

The **Automated EDA Dashboard** is a Python-based web application developed using Streamlit. It helps users perform Exploratory Data Analysis (EDA) on CSV datasets through an interactive dashboard.

Users can upload their own CSV files and quickly explore dataset information, summary statistics, missing values, duplicate records, and numerical data visualizations without writing manual analysis code.

## 🎯 Project Objectives

- Simplify the process of Exploratory Data Analysis.
- Understand dataset structure and dimensions.
- Identify missing values and duplicate records.
- Generate descriptive statistical summaries.
- Visualize numerical data distributions.
- Allow users to download the uploaded dataset.

## 🚀 Features

### 1. CSV File Upload
- Upload datasets in CSV format.
- Read uploaded files using Pandas.

### 2. Dataset Overview
Displays important dataset information:
- Total Rows
- Total Columns
- Total Missing Values
- Total Duplicate Rows

### 3. Data Preview
- View the first few rows of the dataset.
- Select the number of rows to display.
- Check column data types.

### 4. Summary Statistics
- Generate descriptive statistics.
- Analyze numerical and categorical columns.

### 5. Missing Value Analysis
- Calculate missing values for each column.
- Calculate missing-value percentages.
- Display missing-value counts using a bar chart.

### 6. Data Visualization
- Select numerical columns.
- Generate histograms.
- Understand numerical data distributions.

### 7. Download Dataset
- Download the loaded dataset as a CSV file.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Streamlit | Interactive dashboard |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computing |
| Matplotlib | Data visualization |

## 📂 Project Structure

```text
Automated-EDA-Dashboard/
│
├── eda_app.py
├── requirements.txt
├── README.md
│
└── docs/
    └── Automated_EDA_Dashboard_Documentation.pdf
```

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to Project Directory

```bash
cd Automated-EDA-Dashboard
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Run the Application

```bash
streamlit run eda_app.py
```

The application will open in your web browser.

## 📊 Dashboard Screenshots
1. Data Preview
<img width="1858" height="918" alt="Screenshot 2026-12-22 162439" src="https://github.com/user-attachments/assets/7eae1681-2530-48d5-8cbd-d60d3e3bd45c" />
2. Summary Statistics
<img width="1852" height="892" alt="Screenshot 2026-12-22 162514" src="https://github.com/user-attachments/assets/28dab78a-3210-4708-809c-478f351ade2b" />
3. Data Visualization
<img width="1852" height="912" alt="Screenshot 2026-12-22 162659" src="https://github.com/user-attachments/assets/b423ddc9-0256-4deb-8a39-20a03e07d939" />




## 📄 Project Documentation

For detailed information about the project, installation, features, and implementation, see:

Automated_EDA_Dashboard_Documentation.pdf

## 🔮 Future Improvements

- Add data cleaning functionality.
- Add missing-value handling techniques.
- Implement duplicate record removal.
- Add outlier detection.
- Support Excel file uploads.
- Add more interactive charts and visualizations.
- Add data filtering options.

## 🌐 Live Demo

The Automated EDA Dashboard is deployed and available online.

🚀 **Try the Application:** [Click Here to Open Live Dashboard](https://automated-eda-dashboard.streamlit.app/)

You can upload your own CSV dataset and explore its summary statistics, missing values, duplicate records, and numerical visualizations directly through the web application.

## 👨‍💻 Author

**Aniket Dhote**

GitHub: https://github.com/aniketdhote0

---

⭐ If you find this project useful, consider giving it a star!
