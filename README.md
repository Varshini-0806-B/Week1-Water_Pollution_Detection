
# Water Pollution Detection – Week 1 Project

This repository contains a baseline ML solution to predict **Potability** (0/1) from common water-quality indicators.

## Contents
- `data/water_quality.csv` – sample dataset (synthetic, Kaggle-like schema)
- `Water_Pollution_Detection_Week1.ipynb` – end-to-end notebook (EDA → modeling → export)
- `requirements.txt` – install dependencies
- `model_random_forest.joblib` – saved model (created after running the notebook)

## How to Run (Locally or Colab)
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Open and run the notebook:
   ```bash
   jupyter notebook Water_Pollution_Detection_Week1.ipynb
   ```
   or upload to Google Colab and run all cells.

3. (Optional) Replace `data/water_quality.csv` with your dataset having columns:
   `ph, Hardness, Solids, Chloramines, Sulfate, Conductivity, Organic_carbon, Trihalomethanes, Turbidity, Potability`

## What to Submit (Week 1)
- Push all files to a **public GitHub repo** named `Week1` (or any name).
- Paste the **GitHub repository link** in your **LMS → Week 1 Project Submission** field and click **Submit**.

## Notes
- This is a baseline model. You can improve with hyperparameter tuning, additional features, and model comparison in Week 2.

# 🚰 Water Pollution Detection – Week 2

## 📌 Project Overview
This is Week 2 of my Water Pollution Detection project as part of the Edunet Shell internship.  
In this milestone, I improved the Week 1 project by adding **data preprocessing, EDA, and a machine learning model** to classify water as potable or not.

---

## 🔧 Improvements Made in Week 2
✅ **Data Preprocessing** – handled missing values and scaled features.  
✅ **Exploratory Data Analysis (EDA)** – correlation heatmap, class distribution visualization.  
✅ **Model Training** – trained a Random Forest Classifier to predict potability.  
✅ **Evaluation** – calculated accuracy, classification report, confusion matrix.  
✅ **Feature Importance** – visualized most important parameters affecting water quality.

---


## ▶️ How to Run in VS Code

### 1️⃣ Install Python & VS Code
- Install [Python](https://www.python.org/)
- Install [VS Code](https://code.visualstudio.com/) and add **Python** & **Jupyter** extensions.

### 2️⃣ Install Required Libraries
Open VS Code terminal (**View → Terminal**) and run:
```bash
pip install notebook pandas numpy matplotlib seaborn scikit-learn


---

## 📄 **README.md for Week 3 (Final Submission)**

```markdown
# 🚰 Water Pollution Detection – Week 3 (Final Submission)

## 📌 Project Overview
This is the **final submission** of my Water Pollution Detection project for the Edunet Shell internship.  
In Week 3, I focused on **model optimization, validation, and deployment readiness**.

---

## 🔧 Improvements Made in Week 3
✅ **Hyperparameter tuning** using `GridSearchCV` to optimize Random Forest parameters.  
✅ **Cross-validation** to validate model stability and performance.  
✅ **Model Saving** – exported trained model and scaler as `.pkl` files.  
✅ **Detailed Evaluation** – confusion matrix, classification report, mean CV accuracy.  
✅ **Documentation & PPT** – added a professional README and created Final Project PPT.

---


---

## ▶️ How to Run in VS Code

### 1️⃣ Install Required Libraries
```bash
pip install notebook pandas numpy matplotlib seaborn scikit-learn joblib


---


