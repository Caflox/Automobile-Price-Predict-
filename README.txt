# 🧠 Automobile Price Prediction – Linear Regression Project

A complete end-to-end Machine Learning regression project built in **Python / scikit-learn** to predict automobile prices based on technical and categorical attributes.  
The project demonstrates the full workflow — from data preprocessing to model interpretation.

---

## ⚙️ Workflow Overview
1️⃣ **Data Preprocessing**  
 • Cleaning, NaN replacement, duplicate removal  
 • Type conversion, text normalization, outlier clipping  

2️⃣ **Exploratory Data Analysis (EDA)**  
 • Visual distributions and correlations  
 • Feature–target relationships and top correlated variables  

3️⃣ **Model Pipeline & Validation**  
 • Automated preprocessing with `ColumnTransformer`  
 • Linear Regression model  
 • Cross-validation and GridSearchCV optimization  

4️⃣ **Model Evaluation & Results**  
 • **R²:** 0.938  
 • **MAE:** 1 257 €  
 • **MSE:** 3.23 × 10⁶  

5️⃣ **Model Interpretation**  
 • Top influential features visualized (positive = price increase, negative = price decrease)

---

## 📊 Key Insights
- Engine size, horsepower, curb weight, and vehicle width are the most influential numerical predictors.  
- Premium brands (BMW, Porsche, Mercedes) strongly increase predicted price.  
- Fuel type, body style, and certain manufacturers contribute to lower price values.  

---

## 🧩 Tools & Libraries
`Python` · `pandas` · `numpy` · `matplotlib` · `seaborn` · `scikit-learn`  

---

## 🧾 Notes
This notebook demonstrates a **clean and reproducible regression pipeline**, including feature preprocessing, model training, tuning, and interpretability.  
It can serve as a template for similar structured regression projects.
