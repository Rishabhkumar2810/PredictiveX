# PredictiveX – AI-Powered Predictive Maintenance System

**Predict machine failures before they happen.**

PredictiveX is an AI-powered predictive maintenance platform designed to estimate the Remaining Useful Life (RUL) of industrial machinery using sensor data and machine learning. It aims to identify abnormal machine behavior, predict potential failures, and support proactive maintenance decisions.

The project uses machine learning and deep learning techniques to analyze equipment degradation patterns and provide data-driven insights into machine health.

## 🎯 Project Objectives

- Predict the Remaining Useful Life (RUL) of industrial equipment.
- Identify abnormal patterns in sensor readings.
- Estimate potential equipment failure risk.
- Analyze machine degradation over time.
- Provide explainable predictions to support maintenance decisions.

## 🚀 Key Features

- **RUL Prediction:** Estimate the remaining operating life of machinery.
- **Failure Risk Assessment:** Categorize machine health and potential failure risk.
- **Anomaly Detection:** Identify unusual sensor behavior.
- **Deep Learning:** Explore LSTM/GRU models for sequential sensor analysis.
- **Explainable AI:** Use SHAP to understand the factors influencing predictions.
- **Interactive Dashboard:** Visualize machine health, sensor trends, and prediction results.

## 🧠 Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | NumPy, Pandas |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, XGBoost |
| Deep Learning | PyTorch |
| Explainable AI | SHAP |
| Backend | FastAPI |
| Frontend | React |
| Database | PostgreSQL |
| Deployment | Docker |

## 📊 Dataset

**NASA C-MAPSS Turbofan Engine Degradation Dataset**

The project initially focuses on the FD001 subset, which contains simulated turbofan engine sensor measurements collected over multiple operating cycles.

Dataset source: [NASA Prognostics Data Repository](https://data.nasa.gov/)

The dataset includes:
- Engine identifiers
- Operating settings
- Multiple sensor measurements
- Degradation patterns over time

## 🏗️ Project Architecture

```text
PredictiveX/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_preprocessing.ipynb
│   └── 03_rul_baseline.ipynb
│
├── src/
│   ├── preprocessing/
│   ├── features/
│   ├── models/
│   └── evaluation/
│
├── models/
├── backend/
├── frontend/
├── experiments/
├── requirements.txt
└── README.md
```

## 🔬 Machine Learning Workflow

1. Data collection and exploration
2. Data cleaning and preprocessing
3. Feature selection and engineering
4. Remaining Useful Life label generation
5. Machine learning model training
6. Deep learning model development
7. Model evaluation and comparison
8. Explainability and anomaly detection
9. Dashboard development and deployment

## 📈 Model Evaluation

Models will be evaluated using:

- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- NASA Prognostics Scoring Function

Model performance will be compared on validation data to select an appropriate predictive model.

## ⚙️ Installation and Setup

Clone the repository:

```bash
git clone https://github.com/Rishabhkumar2810/PredictiveX.git
cd PredictiveX
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

## 🛣️ Development Roadmap

- [x] Initial project setup
- [ ] NASA C-MAPSS dataset exploration
- [ ] Data preprocessing and feature engineering
- [ ] RUL prediction using traditional ML
- [ ] LSTM/GRU-based RUL prediction
- [ ] Anomaly detection
- [ ] Explainable AI integration using SHAP
- [ ] Maintenance risk assessment
- [ ] FastAPI backend
- [ ] React dashboard
- [ ] Deployment and documentation

## 🔮 Future Scope

- Real-time sensor data integration.
- Predictive maintenance for multiple industrial equipment types.
- Advanced time-series forecasting.
- Digital twin integration.
- Cloud-based industrial monitoring.
- Automated maintenance scheduling.

## 👨‍💻 Author

**Rishabh Kumar**

- GitHub: [@Rishabhkumar2810](https://github.com/Rishabhkumar2810)

---

⭐ If you find this project interesting, consider giving the repository a star!

**PredictiveX – From Sensor Data to Predictive Intelligence.**