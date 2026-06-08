# 📊 Term Deposit Subscription Prediction

## 📌 Project Overview
This project predicts whether a bank customer will subscribe to a term deposit using machine learning. It includes data preprocessing, exploratory data analysis (EDA), feature encoding, model training, and evaluation using a Logistic Regression classifier.

---

## 📂 Dataset
The dataset contains customer demographic and banking information such as age, job, marital status, education, balance, contact type, and campaign details.

---

## ⚙️ Workflow

### 1. Data Exploration
- Loaded and inspected dataset
- Checked missing values and data types
- Performed statistical summary (mean, median, std)

### 2. Data Preprocessing
- Handled categorical variables using One-Hot Encoding (`pd.get_dummies`)
- Separated features (X) and target variable (deposit)
- Standardized numerical features using `StandardScaler`

### 3. Model Building
- Split dataset into training and testing sets
- Trained **Logistic Regression** model

### 4. Model Evaluation
- Accuracy Score: ~0.81
- Confusion Matrix analysis
- Classification Report (Precision, Recall, F1-score)

---

## 🧠 Machine Learning Model
- Logistic Regression (Binary Classification)

---

## 📊 Evaluation Metrics
- Accuracy
- Confusion Matrix
- Precision, Recall, F1-Score

---

## 🛠️ Tech Stack
- Python 🐍
- Pandas
- NumPy
- Matplotlib & Seaborn
- Scikit-learn

---

## 🚀 How to Run
```bash
# Clone repository
git clone https://github.com/your-username/term-deposit-prediction.git

# Install dependencies
pip install -r requirements.txt

# Run notebook
jupyter notebook
