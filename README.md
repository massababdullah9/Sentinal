# Sentinal
Sentinel is an AI-powered predictive maintenance system that combines machine learning, anomaly detection, and intelligent monitoring to identify potential industrial equipment failures and support data-driven maintenance decisions.
# 🛡️ Sentinel
### AI-Powered Predictive Maintenance System

**Predict. Prevent. Perform Better.**

Sentinel is an AI-powered predictive maintenance system designed to identify potential industrial equipment failures, detect abnormal machine behaviour, and support data-driven maintenance decisions through machine learning.

By combining predictive modelling, anomaly detection, and intelligent monitoring, Sentinel explores how artificial intelligence can help industries move from reactive maintenance towards proactive equipment management.

---

## 🎯 Project Overview

Traditional maintenance approaches often depend on scheduled inspections or responding after equipment failures occur.

Sentinel takes a data-driven approach by analysing industrial sensor measurements and applying machine learning techniques to identify potential failure patterns.

The project focuses on developing a complete backend and machine learning infrastructure for an intelligent predictive maintenance workflow.

## ✨ Core Features

- **Failure Prediction:** Machine learning-based identification of potential equipment failures.
- **Anomaly Detection:** Detection of unusual machine behaviour using Isolation Forest.
- **Explainable AI:** Supporting interpretation of model predictions.
- **Equipment Monitoring:** Analysis of industrial sensor measurements.
- **Intelligent Alerts:** Alert generation based on detected conditions.
- **Drift Monitoring:** Monitoring changes in data distributions that may affect model performance.
- **Backend Infrastructure:** Integrated backend components supporting the predictive maintenance workflow.

## 🧠 Machine Learning Models

Sentinel explores multiple machine learning algorithms for predictive maintenance.

| Algorithm | Application |
|---|---|
| Logistic Regression | Baseline classification |
| Random Forest | Failure classification |
| HistGradientBoosting | Predictive modelling |
| Isolation Forest | Unsupervised anomaly detection |
| Dummy Classifier | Baseline evaluation |

## 📊 Model Performance

One of the HistGradientBoosting experiments produced the following results:

| Evaluation Metric | Result |
|---|---:|
| Precision | 98.2% |
| Recall | 82.4% |
| F1-Score | 89.6% |
| Average Precision | 90.0% |

These figures represent experimental model evaluation results, not guaranteed real-world industrial performance.

## 📂 Dataset

The primary dataset used in the project:

**AI4I 2020 Predictive Maintenance Dataset**

Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset)

The dataset contains industrial sensor measurements, equipment information, and machine failure labels.

## ⚙️ Technology Stack

- **Programming Language:** Python
- **Machine Learning:** Scikit-learn
- **Data Processing:** Pandas, NumPy
- **Model Development:** Jupyter Notebook
- **Backend:** Python-based backend infrastructure
- **Database:** SQLite

## 🏗️ Project Architecture

Sentinel follows a machine-learning-driven backend workflow:

```text
Industrial Sensor Data
        |
        v
   Data Processing
        |
        v
 Feature Engineering
        |
        v
 Machine Learning Models
        |
        +------------------+
        |                  |
        v                  v
 Failure Prediction   Anomaly Detection
        |                  |
        +--------+---------+
                 |
                 v
       Intelligent Monitoring
                 |
                 v
       Alerts & Model Analysis
                 |
                 v
          Backend System
```

## 🚀 Installation

1. Get the project

On GitHub:

```bash
git clone https://github.com/massababdullah9/sentinal.git
cd sentinel
```

If you only have the zip, unzip it and open the `sentinel` folder:

```bash
cd sentinel
```

### 2. Create a virtual environment (Python 3.11 or newer)

```bash
python -m venv venv
```

Activate it:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the dataset

Download `ai4i2020.csv` from
https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset
and save it as `data/raw/ai4i2020.csv`. Check the dataset licence on that page.

### 5. Tell Python where the code is

**Linux / macOS:** `export PYTHONPATH=src`
**Windows (PowerShell):** `$env:PYTHONPATH="src"`
**Windows (cmd):** `set PYTHONPATH=src`

### 6. Run the project

Build the data, models and database (Linux / macOS, or Git Bash on Windows):

```bash
bash scripts/run_pipeline.sh
```

On Windows without Git Bash, run these one at a time:

```bash
python -m sentinel.data.prepare --config configs/default.yaml
python -m sentinel.models.train --config configs/default.yaml
python -m sentinel.anomaly.tabular --config configs/default.yaml
python -m sentinel.bootstrap --config configs/default.yaml
```

Then start the backend API and the dashboard (in separate terminals):

```bash
uvicorn "sentinel.api.app:create_app" --factory --host 127.0.0.1 --port 8000
streamlit run src/sentinel/dashboard/app.py
```

API docs open at http://127.0.0.1:8000/docs.

🔬 Development Approach

Sentinel was developed with a focus on more than just predictive accuracy.

The development process involved:

1. Exploring and preparing industrial sensor data.
2. Developing and comparing multiple machine learning models.
3. Evaluating model performance using classification metrics.
4. Implementing anomaly detection.
5. Developing backend components for predictive maintenance workflows.
6. Exploring explainability and monitoring capabilities.

🛠️ Project Status

Backend and machine learning development: Completed.

The backend and core machine learning components have been developed. Further development can extend the system into a complete end-to-end industrial monitoring application.

🔮 Future Scope

- Real-time industrial sensor integration.
- Live equipment health dashboards.
- Integration with industrial IoT devices.
- Advanced predictive maintenance models.
- Expanded bearing condition monitoring.
- Deployment for real-world industrial environments.

👨‍💻 Author

Massab Abdullah

Artificial Intelligence | Machine Learning | Python | Software Engineering

Sentinel
From Reactive Maintenance to Intelligent Prediction.

Building smarter systems for more reliable industries.
