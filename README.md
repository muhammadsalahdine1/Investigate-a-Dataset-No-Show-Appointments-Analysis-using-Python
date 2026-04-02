# Investigate a Dataset: No-Show Appointments Analysis

## Project Overview

This project analyzes a dataset of medical appointments in Brazil to understand which factors influence whether a patient shows up for their scheduled appointment. The goal is to identify patterns and relationships between patient characteristics and appointment attendance.

## Dataset Description

The dataset contains **110,527 medical appointments** with 14 features:

| Column | Description |
|--------|-------------|
| PatientId | Unique identifier for each patient |
| AppointmentID | Unique identifier for each appointment |
| Gender | Patient's gender (F/M) |
| ScheduledDay | Date when appointment was scheduled |
| AppointmentDay | Date of the actual appointment |
| Age | Patient's age in years |
| Neighbourhood | Location of the hospital |
| Scholarship | Whether patient receives welfare (0/1) |
| Hipertension | Whether patient has hypertension (0/1) |
| Diabetes | Whether patient has diabetes (0/1) |
| Alcoholism | Whether patient has alcoholism (0/1) |
| Handcap | Disability level (0-4) |
| SMS_received | Whether patient received SMS reminder (0/1) |
| No-show | Target variable - "No" = showed up, "Yes" = missed appointment |

## Research Questions

1. **Do older patients have higher show rates?**
2. **Is gender associated with appointment attendance?**
3. **Does having a specific disease (hypertension, diabetes, or disability) affect show rates?**
4. **Does receiving a scholarship affect appointment attendance?**

## Key Findings

### 1. Age Impact on Show Rates
- **Older patients are more likely to attend appointments** than younger patients
- Average age of patients who showed up: **37.8 years**
- Average age of patients who missed appointments: **34.3 years**
- The age distribution is right-skewed, with most patients in younger age groups

### 2. Gender Analysis
- **Gender has no significant effect on appointment attendance**
- While there are more female patients overall, when analyzed proportionally, both genders show similar attendance patterns

### 3. Disease Impact
- **Patients with specific medical conditions show slightly higher attendance rates:**
  - Hypertension: Higher show rate compared to non-hypertensive patients
  - Diabetes: Higher show rate compared to non-diabetic patients
  - Disabilities: Higher show rate compared to patients without disabilities

### 4. Scholarship Impact
- **Patients receiving welfare/scholarships are less likely to attend** appointments compared to non-recipients

## Data Cleaning Performed

The following issues were addressed before analysis:

| Issue | Action Taken |
|-------|---------------|
| Column names with inconsistent formatting | Renamed all columns to lowercase with underscores (e.g., "No-show" → "no_show") |
| Handcap column had invalid values (2,3,4) | Replaced with mode value (0) |
| Wrong data types for binary columns | Converted scholarship, hipertension, diabetes, alcoholism, handcap, sms_received to string type |
| Age column had invalid values (-1, 0, 115) | Replaced with mode age value |

## Visualizations

The analysis includes several visualizations:
- Age distribution histograms
- Pie charts comparing show/no-show rates across different categories
- Bar charts comparing proportions between groups
- Stacked bar charts for multi-variable comparisons

## Conclusions

1. **Age matters** - Older patients show higher appointment adherence
2. **Gender is not a factor** - Male and female patients attend at similar rates
3. **Health conditions improve attendance** - Patients with chronic conditions are more reliable
4. **Scholarship recipients need attention** - This group shows lower attendance rates

### Important Note
These findings show **correlations, not causation**. The observed relationships may be influenced by other unmeasured factors.

## Limitations

1. **Data quality concerns** - Replacing invalid values with mode values may introduce bias
2. **Limited variables** - The available features explain only a small portion of attendance variation
3. **Missing potentially valuable features** such as:
   - Patient symptoms severity
   - Previous appointment attendance history
   - Distance to hospital
   - Waiting time between scheduling and appointment date

## Technologies Used

- Python 3
- Pandas for data manipulation
- NumPy for numerical operations
- Matplotlib and Seaborn for visualization
- Jupyter Notebook for analysis environment

## How to Run

1. Clone this repository
2. Ensure the dataset file (`no_show_app.csv`) is in the same directory
3. Run the Jupyter notebook or recreate the analysis using the provided code

