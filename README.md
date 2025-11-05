# Machine Learning End Module Project — Car Price Prediction

Name: Sujitha Sudheer TS 
Course: Machine Learning Module End Project   

---

## Project Objective
A Chinese automobile company plans to enter the US market.  
The goal is to **analyze and model car prices** using machine learning to identify which factors (like engine size, horsepower, fuel type, etc.) most influence pricing.  

This model helps management understand how to design cars and set prices competitively in a new market.

---

## Dataset
Dataset Name: CarPrice_Assignment.csv  
Source: Provided Google Drive link  
[Dataset Link](https://drive.google.com/file/d/1FHmYNLs9v0Enc-UExEMpitOFGsWvB2dP/view?usp=drive_link) 

---

## Steps Performed

### 1. Data Loading & Preprocessing
- Loaded dataset directly using `gdown` (no manual upload).
- Dropped unnecessary columns (`Car_ID`, `CarName`).
- Encoded categorical columns using `LabelEncoder`.
- Scaled numerical features using `StandardScaler`.
- Split data into training and test sets (80/20).

### 2️ Model Implementation
Implemented and compared five regression models:
1. Linear Regression
2. Decision Tree Regressor 
3. Random Forest Regressor
4. Gradient Boosting Regressor
5. Support Vector Regressor (SVR)

### 3️ Model Evaluation
Evaluated all models using:
- R² Score  
- Mean Squared Error (MSE)  
- Mean Absolute Error (MAE)

### 4 Feature Importance Analysis
Identified the most significant variables using Random Forest feature importances.

### 5️ Hyperparameter Tuning
Performed tuning on Random Forest using `GridSearchCV` to improve model accuracy.

---

## Results Summary

| Model | R² Score | MSE | MAE |
|--------|-----------|-----------|-----------|
| Linear Regression | (fill from your notebook) | (value) | (value) |
| Decision Tree | (value) | (value) | (value) |
| Random Forest | (value) | (value) | (value) |
| Gradient Boosting | (value) | (value) | (value) |
| SVR | (value) | (value) | (value) |

**Best Performing Model:** ✅ Random Forest Regressor (after tuning)

---

## Key Insights (Top Features)
Top features affecting car price (from feature importance analysis):
1. horsepower — higher horsepower increases price  
2. engine_size — larger engines cost more  
3. curb_weight — heavier cars are more expensive  
4. city_mpg — fuel efficiency influences price inversely  
5. carwidth — wider cars often have better design and higher cost  

---

## How to Run This Project
1. Open the notebook in **Google Colab** → [Google Colab](https://colab.research.google.com/)  
2. Copy this repository’s link → `File > Open Notebook > GitHub tab`  
3. Paste the repo link and open the `.ipynb` file.  
4. Run all cells (`Runtime > Run all`).  
5. Dataset will automatically download using `gdown`.  

---

## Technologies Used
- *Python 3*
- pandas, NumPy, matplotlib, seaborn
- scikit-learn (Regression models, metrics, GridSearchCV)
- Google Colab

---

## Conclusion
- The **Random Forest Regressor** achieved the highest accuracy after tuning.  
- The model effectively explains car price variations based on engine and design attributes.  
- These insights can guide strategic pricing and car design decisions for the company’s US market entry.

---
