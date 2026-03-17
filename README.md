# CS5200 Project 3: Gender Equality & Female STEM Participation Analysis
**Jiaying Huang**

## Project Overview

This project investigates whether countries with higher gender equality tend to have higher female participation rates in STEM fields.

Our analysis is based on three datasets:
1. Gender Inequality Index (GII) — Our World in Data
2. Female STEM Participation (% of STEM graduates who are female) — World Bank Gender Statistics
3. Country Mapping Table — Kaggle country reference dataset

We perform the full analysis twice:
- Part I — SQLite-based pipeline
- Part II — MongoDB-based pipeline

Both workflows implement the same data cleaning, integration, analysis, and visualization procedures to verify that results are consistent across database systems.

---------------------------------------------------------------------------------------------

## How to Run the Notebook
**Requirements**
This project is implemented in Python inside a Jupyter/ Google Colab notebook.
Required Python packages and tools： 
- Python 3.x
- sqlite3
- ipython-sql
- pymongo
- csv
- re
- pandas
- numpy
- matplotlib
- seaborn

**Environment**
You may run this notebook in:
- Google Colab (recommended)
- Local Jupyter Notebook
- VS Code + Jupyter extension

MongoDB access requires an internet connection

**Dataset Setup**
Upload the following three CSV files to the notebook environment before running:
  - gender_inequality_index.csv
  - female_graduation_STEM.csv
  - country_code.csv


** Part I — Running the SQLite Analysis
1. SQL Database Creation
   The notebook automatically creates and uses the SQLite database: project3.db

2. Run sections in order.
   Execute the SQLite portion of the notebook from top to bottom.

** Part II — Running the MongoDB Analysis
1. MongoDB Atlas Connection
   Before running the MongoDB section, replace the placeholder connection string in the notebook:
   uri = "YOUR_MONGODB_ATLAS_URI"
   Make sure your IP whitelist allows access (0.0.0.0/0 or current IP).

2. Collections Created Automatically
  The notebook automatically creates the following collections in the project3 database:
  - female_stem_raw
  - gii_raw
  - country_ref
  - stem_gii
  - country_avg_stats

3. Run the MongoDB workflow in order.
   Execute the mongoDB section of the notebook from top to bottom.