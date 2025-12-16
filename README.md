# COMP6013 Explainable Approaches to Machine Learning

## Project Overview
This project focuses on applying explainable machine learning techniques to predict target pressure in a tank failure scenario. The notebook includes data loading, preprocessing, exploratory analysis, feature engineering, and preparation for model training.

## Dataset Description
Two datasets are used:
- **Training Data**: 10,050 samples with 25 features including tank dimensions, temperature, pressure, sensor positions, and target pressure.
- **Test Data**: 3,203 samples with 24 features (no target pressure).

Key features include:
- Tank dimensions (width, length, height)
- Temperature readings (vapour and liquid)
- Pressure values
- Sensor positions and IDs
- Liquid properties
- Obstacle characteristics

## Data Preprocessing Steps

### 1. **Data Loading**
- Data loaded directly from Google Drive using file IDs
- Training and testing datasets imported as pandas DataFrames

### 2. **Initial Exploration**
- Displayed first few rows of both datasets
- Checked data types and structure
- Generated descriptive statistics
- Identified missing values (train: ~10-29 missing values across columns, test: no missing values)

### 3. **Data Cleaning**
- Removed 50 duplicate rows from training data
- Dropped unnecessary "Unnamed: 0" column from both datasets
- Handled missing values using:
  - Mean imputation for normally distributed numerical features
  - Median imputation for skewed numerical features
  - Mode imputation for categorical features

### 4. **Feature Engineering**

#### Categorical Variable Processing:
- **Status Column**: Standardized values ("Subcooled", "Superheated") and removed 24 "Unknown" entries
- **Sensor Position Side**: Converted to integer type (values: 1-5)
- **Sensor ID**: Converted to integer type (values: 1-27)

#### Encoding Strategies:
- **One-Hot Encoding**: Applied to "Status" and "Sensor Position Side"
- **Mean Encoding**: Applied to "Sensor ID" using target pressure means from training data

### 5. **Target Variable Transformation**
- Applied log transformation to handle skewness in "Target Pressure (bar)"
- Training data reduced to 9,976 samples after preprocessing

## Technical Details

### Libraries Used
- pandas
- numpy
- warnings (suppressed)

### Google Colab Integration
- Data loaded via Google Drive integration
- Uses Google Colab's built-in display functions

### Preprocessing Functions
- `load_data_from_drive()`: Loads CSV files from Google Drive
- `handle_missing()`: Comprehensive missing value imputation
- `normalize_status()`: Standardizes categorical status values

## Project Structure
The notebook follows this workflow:
1. Setup and data loading
2. Exploratory data analysis
3. Data cleaning and preprocessing
4. Feature engineering and encoding
5. Target variable preparation
6. Data ready for machine learning modeling

## Key Findings from EDA
- Training data has minor missing values across multiple columns
- "Status" column had inconsistent values requiring standardization
- Sensor-related features treated as categorical despite numerical appearance
- Target pressure shows right skew requiring transformation

## Next Steps
The preprocessed data is now ready for:
1. Model selection and training
2. Feature importance analysis
3. Explainable AI techniques application
4. Model evaluation and interpretation

## Author
**Dipesh Shrestha**   
Kaggle: Dipesh Shrestha  
Course: COMP6013 Explainable Approaches to Machine Learning