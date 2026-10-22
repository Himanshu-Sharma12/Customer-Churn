# 📞 Telecom Customer Churn Prediction

An end-to-end Machine Learning web application designed to forecast customer churn in telecommunications using a **Logistic Regression** classification model and a dynamic **Streamlit** user interface.

Anticipating customer attrition enables telecom operators to proactively identify high-risk subscribers, optimize pricing and contract tiers, and deliver targeted incentives to maintain revenue and retention.

---

## 📌 Badges

![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-1.x-FF4B4B.svg?logo=streamlit&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E.svg?logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458.svg?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

---

## 🎯 Key Highlights & Features

- **Interactive Streamlit Web Interface**: Comprehensive form controls spanning demographic, account subscription, service tier, and billing details.
- **Supervised Classification Model**: Employs a pre-trained Logistic Regression model (`logistic_model.pkl`) to accurately categorize churn vs. non-churn.
- **Intelligent Preprocessing Pipeline**:
  - Binary encoding for account options (`Partner`, `Dependents`, `PhoneService`, `PaperlessBilling`).
  - Standardized service mapping for bundled telco packages (`MultipleLines`, `OnlineSecurity`, `StreamingTV`, etc.).
  - One-hot encoding for multi-class contract types, internet technologies, and payment methods.
- **Multi-Feature Feature Standardization**: Distinct `StandardScaler` instances fit across `tenure`, `MonthlyCharges`, and `TotalCharges` from reference telecom data.
- **Real-Time Classification Alerts**:
  - ⚠️ **Customer is likely to churn**: Alerts retention teams to initiate proactive outreach.
  - 😊 **Customer is likely to stay**: Identifies satisfied, sticky subscribers.

---

## 🏗️ Architecture & ML Workflow

```
┌─────────────────────────────────┐
│     User Input (Streamlit)      │
│ Demographics, Services, Billing │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│      Feature Preprocessing      │
│  - Binary & Service Mapping     │
│  - One-Hot Categorical Encoding │
│  - 3x StandardScaler Transforms │
│    (tenure, monthly, total)     │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│   Logistic Regression Model     │
│       (logistic_model.pkl)      │
│       Binary Prediction         │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│       Streamlit Dashboard       │
│  ⚠️ Likely to Churn /           │
│  😊 Likely to Stay              │
└─────────────────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Frontend UI** | [Streamlit](https://streamlit.io/) | Interactive dashboard and real-time form inputs |
| **Machine Learning** | [Scikit-Learn](https://scikit-learn.org/) | Logistic Regression Classifier & StandardScaler |
| **Data Processing** | [Pandas](https://pandas.pydata.org/) | Data cleaning, type conversion, and feature engineering |
| **Data Visualization** | [Seaborn](https://seaborn.pydata.org/) | Data profiling and pattern analysis |
| **Language** | [Python 3.9+](https://www.python.org/) | Core development environment |

---

## 📊 Dataset & Attributes

The model is trained on the benchmark **Telco Customer Churn** dataset (`telecom_churn_data.csv`), evaluating features across 4 primary domains:

### 1. Customer Demographics
- `gender`: Female / Male
- `SeniorCitizen`: 0 (No) or 1 (Yes)
- `Partner`: Yes / No
- `Dependents`: Yes / No

### 2. Subscribed Services
- `PhoneService` & `MultipleLines`
- `InternetService`: DSL, Fiber optic, No
- `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`
- `StreamingTV`, `StreamingMovies`

### 3. Contract & Account Details
- `tenure`: Number of months the customer has stayed with the company
- `Contract`: Month-to-month, One year, Two year
- `PaperlessBilling`: Yes / No
- `PaymentMethod`: Electronic check, Mailed check, Bank transfer (automatic), Credit card (automatic)

### 4. Billing Metrics
- `MonthlyCharges`: Current monthly fee amount ($)
- `TotalCharges`: Cumulative spend across subscription lifecycle ($)

---

## 🚀 Getting Started

### Prerequisites

Ensure you have Python 3.9 or higher installed on your system.

```bash
python --version
```

### 1. Clone the Repository

```bash
git clone https://github.com/Himanshu-Sharma12/Customer-Churn.git
cd Customer-Churn
```

### 2. Set Up a Virtual Environment (Optional but Recommended)

```bash
# On macOS / Linux
python3 -m venv venv
source venv/bin/activate

# On Windows
python -m venv venv
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit Application

```bash
streamlit run app_logistic.py
```

Open `http://localhost:8501` in your browser.

---

## 📁 Repository Structure

```
Customer-Churn/
├── telecom_churn_data.csv  # Reference telco dataset for missing value handling & scaling
├── app_logistic.py         # Main Streamlit web application & prediction workflow
├── logistic_model.pkl      # Pre-trained Logistic Regression classification model
├── requirements.txt        # Python package dependencies
└── README.md               # Detailed project documentation
```

---

## 💡 How It Works

1. **Enter Subscriber Metrics**: Fill in demographic details, contract type, billing amounts, and active telecommunication services.
2. **Execute Prediction**: Click the **"Predict"** button. The application performs automated categorical mapping, imputes missing values against baseline data, and standardizes continuous numerical variables using `StandardScaler`.
3. **Interpret Churn Output**: The pre-trained model outputs whether the subscriber is at risk of churning or expected to stay.

---

## 👨‍💻 Author

**Himanshu Sharma**  
- **GitHub**: [@Himanshu-Sharma12](https://github.com/Himanshu-Sharma12)  
- **Repository**: [Customer-Churn](https://github.com/Himanshu-Sharma12/Customer-Churn)

---

## 📄 License

This repository is available for educational and portfolio demonstration purposes.
