# Fraud Data Cleaning & Analysis

## 📌 Project Overview
This project focuses on cleaning, preprocessing, and exploring a real-world styled fraud transaction dataset using **Python** and **Pandas**.

The main objective of this project is to transform messy transactional data into a clean and reliable dataset suitable for analysis, reporting, and fraud detection workflows.

This project demonstrates practical data cleaning techniques commonly used by data analysts in finance, fintech, and fraud monitoring environments.

---

# 📊 Dataset Information

The dataset contains simulated transaction records with fields such as:

- Customer information
- Transaction amounts
- Transaction types
- Locations
- Fraud indicators
- Transaction status
- Data quality flags

## Key Columns

| Column | Description |
|---|---|
| `customer_name` | Name of customer |
| `gender` | Customer gender |
| `age` | Customer age |
| `transaction_date` | Date of transaction |
| `transaction_amount` | Amount involved in transaction |
| `location` | Transaction location |
| `transaction_type` | Type of transaction |
| `fraud_flag` | Fraud status |
| `transaction_status` | Successful or failed transaction |
| `date_missing` | Missing date indicator |
| `account_number_flag` | Flagged account indicator |

---

# 🧹 Data Cleaning Tasks Performed

The following preprocessing and cleaning operations were carried out:

- Handling missing values
- Standardizing inconsistent labels
- Cleaning categorical variables
- Formatting transaction dates
- Detecting duplicates
- Identifying data quality issues
- Handling inconsistent fraud labels
- Exploratory Data Analysis (EDA)
- Basic anomaly investigation

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Jupyter Notebook

---

# 📈 Key Learning Outcomes

Through this project, I practiced:

- Real-world data cleaning workflows
- Data preprocessing techniques
- Data quality assessment
- Fraud-related exploratory analysis
- Building reusable cleaning functions
- Analytical thinking using transactional datasets

---

# 🚀 Future Improvements

Planned future improvements include:

- Interactive dashboards using Power BI
- Advanced fraud analysis
- Visualization with Matplotlib/Seaborn
- Statistical anomaly detection
- Machine learning fraud prediction models

---

# 📂 Project Structure

```text
fraud-data-cleaning-analysis/
│
├── data/
│   └── fraud_dataset.csv
│
├── notebook/
│   └── fraud_cleaning_analysis.ipynb
│
├── cleaned_data/
│   └── cleaned_fraud_dataset.csv
│
└── README.md
