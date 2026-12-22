# Level 1 - Task 3 - Data Cleaning & Quality Report

## Overview
This project is part of my Data Analytics Internship at Oasis Infobyte (OIBSIP).
In this task, I cleaned the Titanic dataset (`tested.csv`) and created a Before vs After quality report.

## Dataset
- File: tested.csv
- Columns: PassengerId, Survived, Pclass, Name, Sex, Age, SibSp, Parch, Ticket, Fare, Cabin, Embarked

## Tools Used
- Python, Google Colab
- Pandas, NumPy

## Steps Done

### 1. Before Cleaning Check
- Checked shape, missing values, duplicate rows, info and describe.
- Missing values before cleaning:
- Age - 86
- Cabin - 327
- Embarked - 2
- Fare - 1
- Duplicate rows - 0

### 2. Duplicates Removal
- Used `drop_duplicates()` to remove duplicate rows.

### 3. Drop Sparse Column
- Dropped `Cabin` column because it had 327 missing values.
- After this, columns became 12
