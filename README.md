# Turbofan Engine Remaining Useful Life (RUL) Prediction

## Overview

This project develops a machine learning pipeline for **Remaining Useful Life (RUL) prediction** of turbofan aircraft engines using multivariate sensor measurements. The objective is to estimate the number of operating cycles remaining before engine failure, enabling predictive maintenance and reducing unexpected downtime.

The project demonstrates a complete data science workflow including:

- Data preprocessing
- Exploratory Data Analysis (EDA)
- Sensor importance analysis
- Feature engineering
- Machine learning model development
- Model evaluation
- Prediction and interpretation

This project was completed as part of my work as a **Data Scientist at Condigitial Technologies PLC**.

---

## Problem Statement

Aircraft engines generate continuous sensor data during operation. Predicting the Remaining Useful Life (RUL) before failure allows maintenance teams to:

- Reduce maintenance costs
- Prevent unexpected failures
- Increase aircraft safety
- Improve fleet availability
- Support predictive maintenance strategies

---

## Dataset

The project uses the **NASA C-MAPSS Turbofan Engine Degradation Simulation Dataset**, which contains run-to-failure trajectories of aircraft engines.

Each engine contains:

- Operational settings
- Multiple sensor measurements
- Engine operating cycles

Target variable:

- Remaining Useful Life (RUL)

---

## Project Workflow

### 1. Data Loading

- Import training and testing datasets
- Merge datasets when necessary
- Initial inspection

### 2. Data Cleaning

- Handle missing values
- Remove unnecessary columns
- Verify data integrity

### 3. Exploratory Data Analysis (EDA)

- Sensor distributions
- Correlation analysis
- Engine degradation trends
- Sensor visualization

### 4. Feature Engineering

Examples include:

- Rolling mean
- Rolling standard deviation
- Sensor selection
- Statistical feature extraction

### 5. Feature Selection

Important sensors are identified using correlation analysis.

Weak or irrelevant sensors are removed to improve model performance.

### 6. Machine Learning Models

Implemented models include:

- Random Forest Regressor
- Linear Regression

### 7. Model Evaluation

Evaluation metrics include:

- Root Mean Squared Error (RMSE)
- Mean Squared Error (MSE)

### 8. Prediction

Estimate Remaining Useful Life (RUL) for unseen engine trajectories.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- KaggleHub
- Jupyter Notebook

---

## Project Structure

```
turbofan-engine-rul-prediction/
│
├── Turbofan Engine Degradation.ipynb
├── README.md
├── requirements.txt
```

---

## Installation

Clone the repository

```bash
git remote add origin https://github.com/Habtamariam/Turbofan-engine-rul-prediction.git
```

Move into the project directory

```bash
cd turbofan-engine-rul-prediction
```

Create a virtual environment (optional)

```bash
python -m venv venv
```

Activate the environment

Windows

```bash
venv\Scripts\activate
```

Linux/Mac

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## Running the Project

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
Turbofan Engine Degradation.ipynb
```

Run all cells sequentially.

---

## Results

The notebook demonstrates:

- Sensor importance analysis
- Feature engineering
- Machine learning model training
- RUL prediction
- Performance evaluation using RMSE and MSE

---

## Future Improvements

Potential enhancements include:

- XGBoost
- LightGBM
- CatBoost
- LSTM networks
- GRU models
- Transformer-based time-series models
- Hyperparameter optimization
- Cross-validation
- Explainable AI (SHAP)

---

## Applications

- Predictive maintenance
- Aircraft engine monitoring
- Industrial IoT
- Fleet management
- Manufacturing analytics
- Reliability engineering

---

## Author

**Habtamu Molla**

Data Scientist | Machine Learning Engineer | Software Engineer

Condigitial Technologies PLC

Ethiopian Public University, Lecturer
---

## License

This project is released under the MIT License.