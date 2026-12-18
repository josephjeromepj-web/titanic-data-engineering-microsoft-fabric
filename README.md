# Titanic Data Engineering Project Using Microsoft Fabric

## Project Overview

This project demonstrates an end-to-end data engineering workflow using Microsoft Fabric. The objective was to ingest, store, clean, validate and analyse Titanic passenger data, and automate the workflow using a data pipeline.

## Technologies Used

- Microsoft Fabric
- Lakehouse
- Data Pipeline
- Copy Data Activity
- Dataflow Gen2
- PySpark
- Python
- Pandas
- Matplotlib

## Project Architecture

```text
Titanic CSV Dataset
        |
        v
Microsoft Fabric Lakehouse
        |
        v
Copy Data Activity
        |
        v
Raw Table (raw_titanic)
        |
        v
Dataflow Gen2
        |
        v
Data Cleaning and Transformation
        |
        v
Cleaned Table (cleaned_titanic)
        |
        v
PySpark Notebook
        |
        v
Data Validation and Analysis
        |
        v
Python Visualizations
```

## Project Implementation

### 1. Data Ingestion

- Obtained the Titanic passenger dataset in CSV format.
- Created a Microsoft Fabric Lakehouse named `LH_Titanic_Analytics`.
- Uploaded the original CSV file into the Raw folder.
- Used the Copy Data activity to load the CSV data into a Lakehouse table named `raw_titanic`.

### 2. Data Cleaning and Transformation

Used Dataflow Gen2 to perform the following operations:

- Replaced missing Age values with the median value of 28.
- Replaced missing Embarked values with `S`.
- Replaced missing Cabin values with `Unknown`.
- Removed duplicate records.
- Trimmed unnecessary spaces from passenger names.

Saved the transformed dataset into the `cleaned_titanic` table.

### 3. Data Validation and Analysis

Created a Microsoft Fabric Notebook named `NB_Titanic_Analysis`.

Used PySpark to:

- Read the cleaned Lakehouse table.
- Display the dataset.
- Check the total number of records.
- Inspect column names.
- Check for remaining null values.

### 4. Data Visualization

Used Python, Pandas and Matplotlib to prepare visualisations for:

- Overall passenger survival.
- Survival rate by gender.
- Survival rate by passenger class.

### 5. Pipeline Orchestration

Created a pipeline named `PL_Titanic_Analytics`.

Configured and connected three activities using success dependencies:

1. Copy Data
2. Dataflow Gen2
3. Notebook

Executed the pipeline successfully, with all three activities completing successfully.

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Building a Lakehouse architecture.
- Ingesting CSV data into Microsoft Fabric.
- Cleaning and transforming data using Dataflow Gen2.
- Working with PySpark DataFrames.
- Performing data validation.
- Analysing data using Python and Pandas.
- Creating visualisations using Matplotlib.
- Automating workflows using Data Pipelines.

## Project Status

**Completed:** End-to-end data ingestion, transformation, validation, analysis workflow and pipeline orchestration.

## Author

Joseph Jerome P J

Aspiring Data Analyst | Data Engineering Enthusiast
