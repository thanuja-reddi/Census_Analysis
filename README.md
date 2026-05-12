# India Census 2011 Data Analysis using Python

## Project Overview

This project focuses on analyzing the **India Census 2011 Dataset** using Python and Pandas. The analysis is performed in a Jupyter Notebook and demonstrates basic to intermediate data analysis operations on real-world census data.

The dataset contains district-wise census information related to:

* Population
* Demography
* Literacy
* Religion
* Workers
* Education
* Age Distribution

The project is useful for beginners who want to practice:

* Data Cleaning
* Data Exploration
* Data Analysis using Pandas
* GroupBy Operations
* Filtering and Indexing
* Working with Real-Time Datasets

---

## Dataset Information

**Dataset Name:** India Census 2011 Dataset
**File Format:** CSV
**Notebook File:** `Census.ipynb`

The dataset includes district-level census information from the 2011 Census of India.

---

## Technologies Used

* Python
* Pandas
* Jupyter Notebook

---

## Project Tasks Performed

The notebook includes the following analysis tasks:

### 1. Hide DataFrame Indexes

Used Pandas styling functions to hide indexes from the displayed dataframe.

### 2. Add Caption to DataFrame

Added custom captions/headings to dataframe outputs.

### 3. Filter Specific District Records

Retrieved records for districts such as:

* New Delhi
* Lucknow
* Jaipur

### 4. State-wise Population Analysis

Performed state-level aggregation to calculate:

* Total population
* Religion-wise population distribution

Religions analyzed include:

* Hindus
* Muslims
* Christians
* Sikhs
* Buddhists
* Jains

### 5. Worker Analysis

Calculated the total number of male workers in Maharashtra.

### 6. Set Column as Index

Used district code as dataframe index for better data handling.

### 7. Add Prefix and Suffix to Columns

Modified dataframe column names using:

* Prefix addition
* Suffix addition

---

## Sample Operations Used

```python
# Read Dataset
import pandas as pd

data = pd.read_csv('6. India Census 2011.csv')

# GroupBy Example
state_population = data.groupby('State_name').Population.sum()

# Filter Example
filtered_data = data[data['District_name'].isin(['New Delhi','Lucknow','Jaipur'])]
```

---

## Learning Outcomes

By completing this project, you will understand:

* How to work with CSV datasets in Python
* DataFrame operations in Pandas
* GroupBy and aggregation techniques
* Data filtering and indexing
* Real-world census data analysis

---

## Project Structure

```bash
├── Census.ipynb
├── 6. India Census 2011.csv
└── README.md
```

## Conclusion

This project demonstrates how Python and Pandas can be used to analyze real-world census data efficiently. It provides hands-on practice with data manipulation, aggregation, filtering, and dataframe operations using a real dataset from the India Census 2011.
