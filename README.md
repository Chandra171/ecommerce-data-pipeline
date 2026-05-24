# 🛒 Ecommerce Data Pipeline

## 📌 Project Overview

This project is an end-to-end ETL (Extract, Transform, Load) pipeline for e-commerce data processing using Apache Airflow, PySpark, and MongoDB.

The pipeline automates the process of extracting raw e-commerce data, transforming the data into a clean and structured format, and loading it into MongoDB for analytics purposes.

---

# ⚙️ Technologies Used

- Python
- Apache Airflow
- PySpark
- Pandas
- MongoDB
- Great Expectations
- Jupyter Notebook
- KaggleHub
- Docker

---

# 🔄 ETL Pipeline Process

## 1️⃣ Extract

The dataset is downloaded from Kaggle using the `kagglehub` library, then stored inside the Airflow directory for the next pipeline process.

---

## 2️⃣ Transform

The dataset is processed using PySpark with several transformation steps such as:

- Data cleaning
- Data type conversion
- Handling missing values
- Feature engineering
- Data formatting

The transformed data is then saved again in CSV format.

---

## 3️⃣ Load

The transformed dataset is read again using PySpark and inserted into MongoDB.

MongoDB credentials are securely stored inside the `.env` file to avoid exposing sensitive information to GitHub.

---

# 🔁 DAG (Airflow Automation)

All ETL processes are automated using Apache Airflow DAG with the following workflow:

```text
extract_task
      ↓
transform_task
      ↓
load_task
```

### DAG Configuration

- Schedule: Every Saturday
- Retry: 1 retry
- Retry Delay: 60 minutes

---

# 📊 EDA & Great Expectations

Before automating the pipeline, the project includes:

- Exploratory Data Analysis (EDA)
- Data cleaning
- Data preprocessing using Pandas

Data validation is then performed using Great Expectations to ensure data quality before entering the pipeline.

---
