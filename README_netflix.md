# Netflix Batch Analysis with PySpark

A PySpark batch processing project that analyzes Netflix's content library using Spark SQL, batch processing, and data visualization for simulating real-world big data workflows.

---

## Project Overview

This project loads the Netflix titles dataset into PySpark, processes it in batches by content type (Movies vs TV Shows), runs SQL-based analytics, generates visualizations, and saves results.

```

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.10 | Core programming language |
| PySpark 4.1.1 | Distributed data processing |
| Spark SQL | SQL-based data analytics |
| Pandas | Data conversion for visualization |
| Matplotlib | Data visualization |
| Parquet | Industry-standard output format |
| Jupyter Notebook | Interactive development |

---

## Pipeline Steps

### Extract
- Loaded Netflix titles dataset (8,809 rows x 12 columns) using PySpark
- Inspected schema, column types, and data distribution

### Transform
- **Null handling:** Identified and filled missing values with "Unknown"
- **Data cleaning:** Removed completely null rows
- **Batch splitting:** Divided dataset into Movies (6,131) and TV Shows (2,676) batches
- **Spark SQL analytics:** Ran SQL queries directly on PySpark DataFrames

### Load
- Saved Movies batch to Parquet format
- Saved TV Shows batch to Parquet format
- Parquet enables efficient columnar storage for large-scale data pipelines

---

## Key Insights

- **Movies dominate** Netflix's library at ~70% of all content
- **Top 3 countries:** United States, India, United Kingdom
- **Egypt ranks in the Top 10** countries by Netflix content!!
- **TV-MA is the most common rating** across all content types
- **2018 was the peak year** for Netflix content additions

---

## Visualizations

The project includes 3 matplotlib visualizations:
- **Pie Chart**: Movies vs TV Shows distribution
- **Horizontal Bar Chart**: Top 10 countries by content volume
- **Bar Chart**: Content distribution by rating

---

## How to Run

### Prerequisites
- Python 3.8+
- Java 17
- PySpark 4.x
- Jupyter Notebook


---

## Dataset

**Source:** [Netflix Movies and TV Shows - Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)

| Property | Value |
|----------|-------|
| Rows | 8,809 |
| Columns | 12 |
| Domain | Netflix Content Library |
| Key Fields | Type, Title, Director, Country, Rating, Release Year |

---


## Author

**Basmala Raafat**
- GitHub: [github.com/basmalas](https://github.com/basmalas)
- LinkedIn: [linkedin.com/in/basmalaraafatt](https://linkedin.com/in/basmalaraafatt)
