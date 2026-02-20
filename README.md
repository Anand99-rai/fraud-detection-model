# 🚨 Fraud Detection System (Machine Learning)

A Machine Learning project that predicts fraudulent financial transactions using classification algorithms.  
This project demonstrates a complete ML workflow including data preprocessing, feature engineering, model training, evaluation, and threshold optimization.

---

## 📌 Project Overview

Fraud detection is a critical challenge in financial systems where early and accurate identification of suspicious transactions can prevent significant losses.

This project builds a supervised classification model that categorizes transactions as:

- ✅ Legitimate  
- ❌ Fraudulent  

The primary objective is to minimize false negatives (fraud predicted as legitimate) while maintaining strong precision and overall model performance.

---

## 🧠 Technologies Used

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Seaborn  
- Jupyter Notebook  

---

## 📂 Project Structure

```
fraud-detection-model/
│
├── fraud_detection.ipynb     # Model development notebook
├── README.md                 # Project documentation
├── requirements.txt          # Project dependencies
└── .gitignore                # Ignored files
```

> Note: Dataset files, virtual environment, and trained model files (.pkl) are excluded from version control.

---

## ⚙️ Installation

Clone the repository:

```
git clone https://github.com/Anand99-rai/fraud-detection-model.git
cd fraud-detection-model
```

Create a virtual environment:

```
python -m venv venv
venv\Scripts\activate
```

Install required dependencies:

```
pip install -r requirements.txt
```

---

## 🚀 How to Run

### Open the Notebook

```
jupyter notebook
```

Open:

```
fraud_detection.ipynb
```

Run all cells to:
- Load dataset  
- Perform preprocessing  
- Train the model  
- Evaluate performance  
- Generate predictions  

---

## 📊 Model Evaluation

The model is evaluated using:

- Accuracy Score  
- Precision  
- Recall  
- F1-Score  
- Confusion Matrix  
- ROC-AUC Score  

Special attention is given to Recall to ensure fraudulent transactions are not missed.

---

## 📈 Features Used

- Transaction amount  
- Account balance before transaction  
- Account balance after transaction  
- Transaction type  
- Engineered fraud-related indicators  

---

## 🔒 Future Improvements

- Hyperparameter tuning  
- Cross-validation  
- Deployment using Flask or FastAPI  
- Real-time fraud detection API  
- Implementation of advanced models like XGBoost or LightGBM  

---


## 👨‍💻 Author

Anand Rai  
GitHub: https://github.com/Anand99-rai


