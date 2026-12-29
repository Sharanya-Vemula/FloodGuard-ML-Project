# 🌊 FloodGuard – Intelligent Flood Risk Classification System

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Gradio-F97316?style=for-the-badge&logo=gradio&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white"/>
  <img src="https://img.shields.io/badge/Joblib-3776AB?style=for-the-badge"/>
</p>

**FloodGuard** is an end-to-end Machine Learning project that predicts flood occurrence using environmental, geographical and hydrological parameters. It combines data analysis, classification algorithms, model optimization and an interactive Gradio application to provide data-driven flood classification.

## 🎯 Project Objectives

- Analyze historical flood-related environmental data.
- Perform Exploratory Data Analysis (EDA).
- Identify patterns and relationships between input features.
- Build and compare multiple classification models.
- Optimize model performance using cross-validation and GridSearchCV.
- Develop an interactive flood prediction application using Gradio.

## 📊 Dataset Overview

| Description | Details |
|---|---|
| Dataset | Flood Risk Dataset India |
| Total Records | 50,000 |
| Total Columns | 14 |
| Input Features | 13 |
| Target Variable | `Flood Occurred` |
| ML Type | Supervised Learning |
| ML Task | Binary Classification |

**Target Classes:**
- `0` – No Flood
- `1` – Flood

**Input Features:** Latitude, Longitude, Rainfall, Temperature, Humidity, River Discharge, Water Level, Elevation, Land Cover, Soil Type, Population Density, Infrastructure and Historical Floods.

## ⚙️ Machine Learning Workflow

1. Problem Understanding
2. Data Collection
3. Exploratory Data Analysis (EDA)
4. Data Cleaning and Feature Engineering
5. Feature and Target Separation
6. Train-Test Split (80:20)
7. Data Preprocessing
8. Model Building and Comparison
9. Stratified 5-Fold Cross-Validation
10. Hyperparameter Tuning using GridSearchCV
11. Final Model Evaluation
12. Model Saving using Joblib
13. Interactive Application Development using Gradio

## 🤖 Models Implemented

The following classification algorithms were trained and evaluated:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- K-Nearest Neighbors (KNN)
- Gradient Boosting Classifier
- Dummy Classifier (Baseline)

**Selected Model:** Optimized Logistic Regression

Logistic Regression was selected based on its cross-validation performance and further optimized using GridSearchCV.

## 📈 Model Performance

Final evaluation results on the held-out test dataset:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 95.97% |
| Precision | 95.53% |
| Recall | 93.62% |
| F1-Score | 94.57% |
| ROC-AUC | 99.45% |

**Cross-Validation F1-Score:** 94.74%

## 🖥️ Interactive Application – Gradio

FloodGuard includes an interactive Gradio application that allows users to enter environmental and geographical parameters and obtain model predictions.

**Application Features:**
- 13 input features for flood assessment.
- Interactive numerical inputs and dropdown selections.
- Flood / No Flood classification.
- Model-estimated flood probability.
- Structured input summary.
- Custom-designed user interface.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Preprocessing | StandardScaler, OneHotEncoder, SimpleImputer |
| Model Optimization | GridSearchCV |
| Model Persistence | Joblib |
| Application | Gradio |
| Environment | Jupyter Notebook |

## 📂 Repository Structure

```text
FloodGuard-ML/
│
├── Final-Project-ML.ipynb
├── flood_risk_dataset_india.csv
├── floodguard_model.pkl
└── README.md
```

## 🚀 Installation and Execution

**1. Clone the repository**

```bash
git clone https://github.com/Sharanya-Vemula/FloodGuard-ML.git
```

**2. Navigate to the project directory**

```bash
cd FloodGuard-ML
```

**3. Install dependencies**

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib gradio jupyter
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**5. Run the project**

Open `Final-Project-ML.ipynb` and execute the cells sequentially. Ensure the dataset is available in the project directory.

The notebook trains and evaluates the models, saves the final pipeline and launches the Gradio application.

## 🔮 Future Enhancements

- Integration with real-time weather and rainfall data.
- Incorporation of geographical and time-series information.
- Model interpretability using SHAP.
- Cloud deployment for wider accessibility.
- Evaluation using independent geographical datasets.

## ⚠️ Disclaimer

FloodGuard is an educational Machine Learning project. Its predictions are model-based estimates and are not official flood warnings or substitutes for verified meteorological information.

## 👩‍💻 Author

**Sharanya Vemula**

[![GitHub](https://img.shields.io/badge/GitHub-Sharanya--Vemula-181717?style=for-the-badge&logo=github)](https://github.com/Sharanya-Vemula)

**Domain:** Machine Learning | Environmental Analytics | Predictive Modeling
