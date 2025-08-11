# 🫀 Heart Disease Prediction

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--learn-orange?logo=scikit-learn)
![License](https://img.shields.io/badge/License-MIT-green)

A beginner-friendly machine learning project that predicts **heart disease** based on patient health data such as age, cholesterol, and blood pressure.  
Built using **Logistic Regression** in Python.

---

## 📌 Objective
- Explore patient health data.
- Train a **classification model** to predict heart disease.
- Evaluate the model's performance using accuracy.

---

## 📂 Dataset
The dataset contains **1190 rows** and **12 columns**.  
**Target:** `target` (0 = Normal, 1 = Heart Disease)

| Column Name             | Description |
|-------------------------|-------------|
| age                     | Age in years |
| sex                     | 0 = Female, 1 = Male |
| chest pain type         | 1–4 (Type of chest pain) |
| resting bp s            | Resting blood pressure (mm Hg) |
| cholesterol             | Serum cholesterol (mg/dl) |
| fasting blood sugar     | 0 = < 120 mg/dl, 1 = > 120 mg/dl |
| resting ecg             | Resting electrocardiogram result |
| max heart rate          | Maximum heart rate achieved |
| exercise angina         | 0 = No, 1 = Yes |
| oldpeak                 | ST depression |
| ST slope                | 1 = up, 2 = flat, 3 = down |
| target                  | 0 = Normal, 1 = Heart Disease |

---

## 🛠 Tech Stack
- **Python 3.x**
- **Pandas** – Data handling
- **Scikit-learn** – Machine learning
- **Logistic Regression** – Classification

---

## 🚀 How to Run
1. **Clone this repository**
   ```bash
   git clone https://github.com/yourusername/heart-disease-prediction.git
Navigate to project folder

bash
Copy
Edit
cd heart-disease-prediction
Install dependencies

bash
Copy
Edit
pip install pandas scikit-learn
Run the script or Jupyter Notebook

📊 Model Details
Algorithm: Logistic Regression

Train-Test Split: 80% training, 20% testing

Metric: Accuracy

📈 Results
Model Accuracy: X% (replace with your score)

Example Prediction:

makefile
Copy
Edit
Input: [52, 1, 3, 130, 250, 0, 1, 150, 0, 2.3, 2]
Output: Heart Disease
🔮 Future Improvements
Use Random Forest or XGBoost for higher accuracy.

Apply feature scaling and hyperparameter tuning.

Add more visualizations for data understanding.
