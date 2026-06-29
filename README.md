# 🔥 Algerian Forest Fires - Machine Learning Project

## 📌 Project Overview

This project focuses on predicting the Fire Weather Index (FWI) using the Algerian Forest Fires Dataset. The project covers the complete Machine Learning workflow starting from data preprocessing to model evaluation using various regularization techniques.

The notebook demonstrates industry-standard practices including Exploratory Data Analysis (EDA), Feature Engineering, Feature Selection, Model Training, Hyperparameter Tuning, and Cross Validation.

---

## 📂 Project Structure

```
├── Algerian_forest_fires_dataset_UPDATE.csv      # Raw Dataset
├── Algerian_forest_fires_cleaned_dataset.csv     # Cleaned Dataset
├── algerian_cleaned_dt.csv                       # Final Processed Dataset
├── algerian_forest_fires_dataset.ipynb           # EDA & Data Preprocessing
├── ModelTraining.ipynb                           # Model Building
└── README.md
```

---

## 📊 Dataset Information

The dataset contains weather observations collected from two regions of Algeria.

### Features

- Temperature
- Relative Humidity (RH)
- Wind Speed (Ws)
- Rain
- Fine Fuel Moisture Code (FFMC)
- Duff Moisture Code (DMC)
- Drought Code (DC)
- Initial Spread Index (ISI)
- Buildup Index (BUI)
- Fire Weather Index (FWI)
- Region
- Month
- Day
- Year
- Classes (Fire / Not Fire)

### Target Variable

- **FWI (Fire Weather Index)**

---

# 🚀 Project Workflow

## 1. Exploratory Data Analysis (EDA)

Performed detailed exploratory data analysis including:

- Understanding dataset structure
- Handling missing values
- Duplicate value detection
- Statistical summary
- Distribution analysis
- Correlation analysis
- Feature relationships
- Count plots
- Histograms
- Box plots
- Heatmaps

---

## 2. Data Cleaning

- Removed null values
- Corrected data types
- Removed unnecessary columns
- Fixed inconsistent class labels
- Encoded categorical variables

---

## 3. Feature Engineering

Feature engineering steps include:

- Label Encoding
- Data Type Conversion
- Region-wise data separation
- Feature transformation
- Target variable preparation

---

## 4. Feature Selection

Selected important features using:

- Correlation Analysis
- Multicollinearity Check
- Heatmap Visualization

---

## 5. Data Preprocessing

- Train-Test Split
- Standardization using StandardScaler

---

# 🤖 Machine Learning Models

The following regression algorithms were implemented:

### ✔ Linear Regression

- Model Training
- Performance Evaluation

---

### ✔ Ridge Regression

- Ridge Model
- Hyperparameter Tuning
- Cross Validation

---

### ✔ Lasso Regression

- Lasso Model
- Hyperparameter Tuning
- Cross Validation

---

### ✔ Elastic Net Regression

- ElasticNet Model
- Hyperparameter Tuning
- Cross Validation

---

# 📈 Model Evaluation Metrics

Models were evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score
- Adjusted R² Score

---

# 🛠 Libraries Used

```python
numpy
pandas
matplotlib
seaborn
scikit-learn
pickle
```

---

# 📚 Concepts Covered

- Exploratory Data Analysis
- Data Cleaning
- Feature Engineering
- Feature Selection
- Data Visualization
- Correlation Analysis
- Linear Regression
- Ridge Regression
- Lasso Regression
- Elastic Net Regression
- Cross Validation
- Hyperparameter Tuning
- Model Evaluation
- Regularization Techniques

---

# 📌 Results

- Built multiple regression models.
- Compared the performance of Linear, Ridge, Lasso, and ElasticNet Regression.
- Applied Cross Validation for robust model evaluation.
- Identified the best-performing regression model for predicting Fire Weather Index.

---

# 🎯 Learning Outcomes

This project demonstrates practical implementation of:

- End-to-End Machine Learning Pipeline
- Data Preprocessing
- Feature Engineering
- Feature Selection
- Regression Algorithms
- Regularization Techniques
- Model Evaluation
- Cross Validation

---

## 👨‍💻 Author

**Dipesh Vishnu Bante**

Aspiring Data Scientist | Machine Learning Enthusiast

---

## ⭐ If you found this project helpful

Please consider giving this repository a ⭐ on GitHub.
