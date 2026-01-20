# Bank Customer Churn Prediction 🚀

This repository contains an end-to-end MLOps project for predicting bank customer churn. The project includes a full machine learning pipeline from data preprocessing and training to model deployment, monitoring, and CI/CD integration.

## 📊 Overview

The goal of this project is to predict the likelihood of a customer leaving the bank (churning) based on various factors such as credit score, geography, gender, age, balance, etc.

### Key Features
- **Data Versioning**: Managed with **DVC** (Data Version Control).
- **Experiment Tracking**: Tracked using **MLflow**.
- **Automated Pipeline**: Integrated with **Jenkins** for CI/CD.
- **Backend**: **FastAPI** REST API for serving model predictions.
- **Frontend**: **Streamlit** dashboard for an interactive user interface.
- **Monitoring**: Performance and data monitoring system.
- **Robust Modeling**: Comparison between XGBoost, CatBoost, and LightGBM.

---

## 🏗️ Project Structure

```text
MLOps_Bank_Churn/
├── .dvc/               # DVC configuration and cache
├── backend/            # FastAPI implementation
│   ├── api.py          # Main API script
│   └── README.md       # Backend documentation
├── frontend/           # Streamlit dashboard
│   ├── app.py          # Streamlit application
│   └── README.md       # Frontend documentation
├── jenkins/            # CI/CD configuration
│   └── Jenkinsfile     # Jenkins pipeline definition
├── monitoring/         # Model monitoring scripts
├── notebooks/          # Exploratory Data Analysis & experiments
├── scripts/            # Pipeline scripts (Preprocess, Train, Deploy)
├── testing/            # Unit and integration tests
├── requirements.txt    # Project dependencies
└── pytest.ini          # Test configuration
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository
```bash
git clone <repository-url>
cd MLOps_Bank_Churn
```

### 2. Create a virtual environment
```bash
python -m venv venv
# On Windows
.\venv\Scripts\activate
# On Linux/macOS
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

---

## 📂 Data Setup

The dataset used for this project is hosted on Kaggle:
🔗 **[Bank Customer Churn Dataset](https://www.kaggle.com/datasets/sandiledesmondmfazi/bank-customer-churn/data)**

### Instructions:
1. Download the dataset from the link above.
2. Create a folder named `data` in the root of the repository.
3. Place the downloaded CSV file (e.g., `Churn_Modelling.csv`) into the `data/` folder.

```bash
mkdir data
# Move your downloaded csv to this folder
```

---

## 🚀 Usage

### 1. MLflow Tracking
Start the MLflow server to track experiments:
```bash
mlflow ui --port 5000
```

### 2. Run the Pipeline
Execute the main scripts to prepare data and train the model:
```bash
python scripts/split_dataset.py
python scripts/retrain_model.py
```

### 3. Start the Backend API
```bash
uvicorn backend.api:app --reload
```
The API will be available at `http://127.0.0.1:8000`. You can access the Swagger documentation at `http://127.0.0.1:8000/docs`.

### 4. Start the Frontend App
```bash
streamlit run frontend/app.py
```
Access the dashboard via `http://127.0.0.1:8501`.

---

## 🧪 Testing

Run tests using pytest:
```bash
pytest
```

---

## 🛠️ Built With

- **FastAPI** - Backend API
- **Streamlit** - Frontend UI
- **MLflow** - Model tracking
- **DVC** - Data versioning
- **Jenkins** - CI/CD
- **Scikit-learn / XGBoost / CatBoost / LightGBM** - Machine Learning
- **Pandas / Numpy** - Data manipulation

---

