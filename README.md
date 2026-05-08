# Titanic Survival Prediction

A machine learning project that predicts whether a passenger survived the Titanic disaster using passenger-related features such as age, gender, ticket class, fare, and family information.

---

# Project Overview

This project follows a complete machine learning workflow:

1. Exploratory Data Analysis (EDA)
2. Data Cleaning and Preprocessing
3. Feature Engineering
4. Model Training
5. Model Evaluation
6. Hyperparameter Tuning
7. Cross Validation
8. Final Model Selection
9. Survival Prediction

The project was implemented using Python in Google Colab/Jupyter notebooks.

---

# Dataset

Dataset used:
- Titanic dataset

Main features:
- Pclass
- Sex
- Age
- SibSp
- Parch
- Fare
- Embarked

Target variable:
- Survived

---

# Project Structure

Titanic-Survival-Prediction/
│
├── Titanic_EDA_and_Data_Preparation.ipynb
├── Titanic_Modeling_and_Evaluation.ipynb
├── titanic.csv
├── cleaned_titanic.csv
├── final_titanic_model.pkl
└── README.md

---

# Exploratory Data Analysis (EDA)

Performed:
- Missing value analysis
- Distribution analysis
- Survival analysis
- Feature relationship analysis
- Correlation analysis

Key insights:
- Females had higher survival rates
- First-class passengers survived more frequently
- Fare had a positive relationship with survival
- Sex and Pclass were strong predictive features

---

# Data Preparation

Steps performed:

- Filled missing Age values using median
- Filled missing Embarked values using mode
- Dropped Cabin column due to excessive missing values
- Applied log transformation on Fare
- Created new features:
- FamilySize
- IsAlone
- Encoded categorical variables

---

# Models Used

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Tuned Random Forest (GridSearchCV)

---

# Evaluation Metrics

The models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Cross Validation

---

# Final Model

Selected Model:
- Tuned Random Forest Classifier

Reason:
- Better overall performance
- Stable cross-validation scores
- Strong handling of nonlinear relationships

---

# Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

---

# How to Run
1. Clone the repository
git clone https://github.com/NishantPawaskar/Titanic-Survival-Prediction.git

2. Install required libraries
pip install pandas numpy matplotlib seaborn scikit-learn joblib

3. Run the notebooks in order:
- Titanic_EDA_and_Data_Preparation.ipynb
- Titanic_Modeling_and_Evaluation.ipynb

---

# Example Prediction

The final model can predict survival for new passengers based on input features such as:
- Gender
- Passenger class
- Age
- Fare
- Family information

# Author
- Nishant Pawaskar