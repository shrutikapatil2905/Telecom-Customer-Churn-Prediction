# 📊 Telecom Customer Churn Prediction

![Customer Churn](output/customer%20churn.jpeg)

## 📌 Project Overview
Customer churn occurs when customers stop doing business with a company. In the highly competitive telecom industry, predicting which customers are likely to cancel their subscriptions is critical for business retention. This project uses Exploratory Data Analysis (EDA) and Machine Learning algorithms to identify key churn drivers and predict customer attrition.

---

## 📂 Repository Structure
```text
├── Scripts/
│   ├── Customer churn prediction.ipynb   # Main Jupyter Notebook with EDA & ML models
│   └── data.csv                          # Dataset copy used inside scripts
├── output/                               # Visualizations, EDA charts, and model evaluation plots
├── data.csv                              # Primary Telecom Customer Churn dataset
└── README.md                             # Project documentation
```

---

## 🔍 Exploratory Data Analysis (EDA)
Key factors analyzed in `Customer churn prediction.ipynb` include demographics, account information, and subscribed services:

* **Churn Distribution:** Overview of retained vs. churned customers.
  ![Churn Distribution](output/Churn%20Distribution.png)
* **Contract & Tenure:** Customers on month-to-month contracts and those with shorter tenure show significantly higher churn rates.
  ![Contract Distribution](output/Contract%20distribution.png)
* **Services & Billing:** Impact of Internet Services, Online Security, Tech Support, Payment Methods, and Monthly/Total Charges on customer retention.
  ![Correlation with Churn](output/correlation%20with%20churn.PNG)

---

## 🤖 Machine Learning Models Implemented
Multiple classification models were trained and evaluated to find the best predictor for customer churn:
1. **Logistic Regression (LR)**
2. **K-Nearest Neighbors (KNN)**
3. **Decision Trees**
4. **Random Forest**
5. **Naive Bayes**
6. **AdaBoost**
7. **Gradient Boosting**
8. **Voting Classifier**

---

## 📈 Model Evaluation & Results
Models were compared using **Accuracy Score**, **ROC-AUC Score**, and **Confusion Matrices**.

| Accuracy Comparison | ROC-AUC Comparison |
| :---: | :---: |
| ![Accuracy Comparison](output/Accuracy%20score%20comparison.PNG) | ![ROC AUC Comparison](output/ROC%20AUC%20comparison.PNG) |

![Model Evaluation](output/Model%20evaluation.PNG)

---

## 🛠️ Technologies Used
* **Language:** Python
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn
* **Environment:** Jupyter Notebook

---

## 🚀 How to Run This Project
1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```
2. **Navigate to the project folder:**
   ```bash
   cd Telecom-Customer-Churn-Prediction
   ```
3. **Install required dependencies:**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
4. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook "Scripts/Customer churn prediction.ipynb"
   ```
