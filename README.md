🧹 Data Cleaning Project
📌 Project Overview

This project focuses on cleaning real-world data to improve its accuracy, consistency, and reliability.
Data cleaning is a crucial step in data analytics because messy or incomplete data can lead to incorrect analysis and unreliable results.

This project is completed as part of a Data Analytics Internship.

🎯 Objectives

Understand the structure of a real-world dataset

Handle missing and inconsistent data

Remove duplicate records

Standardize data formats

Detect and handle outliers

Prepare a clean dataset for further analysis

📂 Dataset Information

Dataset Name: AB_NYC_2019.csv

Description:
This dataset contains Airbnb listing information for New York City, including price, location, room type, availability, and review data.

🛠 Tools & Technologies Used

Python

Jupyter Notebook

Pandas

NumPy

Matplotlib

Seaborn

🔍 Steps Performed
1️⃣ Data Collection

Loaded the dataset into Jupyter Notebook using Pandas.

Reviewed column names, data types, and dataset size.

2️⃣ Data Integrity Check

Verified dataset structure and consistency.

Identified incorrect or invalid values.

3️⃣ Missing Data Handling

Filled missing numerical values (reviews_per_month) with 0.

Removed rows with missing critical information such as listing name and host name.

4️⃣ Duplicate Removal

Identified and removed duplicate records to maintain data uniqueness.

5️⃣ Standardization

Converted categorical text columns to lowercase for consistency.

Removed invalid price values (zero or negative prices).

6️⃣ Outlier Detection

Used box plots to identify extreme price values.

Removed extreme outliers to prevent skewed analysis.

7️⃣ Cleaned Data Export

Saved the cleaned dataset as AB_NYC_2019_CLEANED.csv for future use.

📈 Outcome

Improved data quality and consistency

Reduced noise and invalid records

Prepared a reliable dataset suitable for accurate analysis and modeling

✅ Conclusion

This project demonstrates the importance of data cleaning in the data analytics process.
By handling missing values, duplicates, inconsistent formatting, and outliers, the dataset was transformed into a clean and reliable form suitable for further analysis.