# Diabetes Prediction using Decision Tree Classifier

A machine learning project that predicts whether a patient is diabetic based on medical diagnostic measurements, using the PIMA Indians Diabetes Dataset.

---

## About the Project

This project builds a Decision Tree classifier to predict diabetes risk from 8 medical features. The focus is on building an interpretable model — `max_depth=3` keeps the tree readable while maintaining solid accuracy.

---

## Dataset

**PIMA Indians Diabetes Dataset**
- 768 patient records
- 8 input features: Pregnancies, Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction, Age
- Target: `Outcome` (0 = Non-Diabetic, 1 = Diabetic)

> Dataset source: [Kaggle – PIMA Indians Diabetes Database](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database)

---

## Project Structure

```
diabetes-prediction/
│
├── diabetes_prediction.ipynb   # Main notebook
├── diabetes.csv                # Dataset
├── diabetes_tree.png           # Decision tree visualization (generated)
├── requirements.txt
└── README.md
```

---

## What's Covered

- Exploratory Data Analysis (EDA) — class distribution, correlation heatmap, feature distributions
- Data Preprocessing — replacing medically implausible zero values with column medians
- Model Training — Decision Tree with entropy criterion
- Model Evaluation — accuracy score, classification report, confusion matrix
- Feature Importance analysis
- Decision Tree visualization

---

## Results

| Metric | Value |
|--------|-------|
| Accuracy | ~75–78% |
| Top Feature | Glucose |
| Train/Test Split | 70% / 30% |

---

## How to Run

1. Clone the repository
```bash
git clone https://github.com/your-username/diabetes-prediction.git
cd diabetes-prediction
```

2. Install dependencies
```bash
pip install -r requirements.txt
```

3. Open the notebook
```bash
jupyter notebook diabetes_prediction.ipynb
```

---

## Requirements

See `requirements.txt`. Main libraries:
- pandas, numpy
- scikit-learn
- matplotlib, seaborn
- pydotplus, graphviz

---

## Author

**Navya V M**  
MCA Student, CUSAT  
navyavm123@gmail.com
