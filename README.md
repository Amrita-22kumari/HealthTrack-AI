# HealthTrack-AI
HealthTrack AI is a machine learning-powered symptom analysis web application using Python, Random Forest and Streamlit. It suggests the top three potential health conditions with confidence scores based on 132 symptoms and 41 conditions. Features include input validation, error handling, model evaluation, automated testing and CSV export.

# project structure
HealthTrack-AI-Final/
│
├── app.py
├── train_model.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── data/
│   ├── Training.csv
│   └── Testing.csv
│
├── models/
│   └── health_model.joblib
│
├── src/
│   ├── __init__.py
│   ├── data_loader.py
│   ├── preprocessing.py
│   └── predictor.py
│
├── tests/
│   ├── test_preprocessing.py
│   ├── test_predictor.py
│   └── test_app.py
│
└── reports/
    ├── metrics.json
    ├── classification_report.txt
    ├── confusion_matrix.png
    ├── class_distribution.png
    ├── symptom_frequency.png
    └── feature_importance.png

## Project Objective

Allow users to select symptoms and receive
three potential health condition suggestions
with model-estimated confidence scores.

## Features

- Searchable symptom input form
- Empty input validation
- Random Forest classification
- Top three condition predictions
- Confidence score visualization
- CSV results download
- Prediction error handling
- Automated testing

## Technology Stack

Python, Pandas, NumPy, Scikit-learn,
Streamlit, Joblib, Matplotlib, Seaborn
and Pytest.

## Dataset

Disease Prediction Using Machine Learning
demonstration dataset supplied for this project.

- Original training records: 4920
- Supplied testing records: 42
- Unique training records: 304
- Symptom features: 132
- Health conditions: 41
- Target column: prognosis

Duplicate records and unnecessary columns
were removed during preprocessing.

The supplied testing dataset overlaps with
the training data, so a separate stratified
validation split was used.

The dataset is used for demonstration only.
Its clinical validity has not been established.

## Model Training

Algorithm: Random Forest Classifier

- Number of trees: 200
- Training split: 75%
- Validation split: 25%
- Random state: 42
- Class weights: balanced

Random Forest was selected because it supports
multiclass classification, binary features
and probability estimation.

## Model Evaluation

The following metrics are calculated:

- Accuracy
- Macro precision
- Macro recall
- Macro F1-score
- Top-3 accuracy

Actual results are available in:

reports/metrics.json

## Installation

Use a compatible Python environment.

```bash
pip install -r requirements.txt
```

## Run the Application

A trained model is included in the project.

```bash
streamlit run app.py
```

## Retrain the Model

Obtain the original dataset from its authorized
source and place Training.csv and Testing.csv
inside the data folder.

```bash
python train_model.py
```

Original CSV files are excluded until
redistribution rights are confirmed.

## Run Automated Tests

```bash
python -m pytest tests/ -v
```

## Example Input

- High fever
- Cough
- Fatigue

## Example Output

Three potential health conditions with their
model confidence scores.

Actual output depends on the trained model.

## Error Handling

Empty input:

Please enter at least one symptom

Prediction failure:

Unable to predict conditions at this time

## Project Architecture

- app.py: Streamlit user interface
- train_model.py: Model training and evaluation
- src/data_loader.py: Dataset cleaning
- src/preprocessing.py: Symptom encoding
- src/predictor.py: Prediction pipeline
- tests/: Automated tests
- models/: Saved machine learning model
- reports/: Evaluation metrics and graphs

## Key Design Decisions

- Random Forest for lightweight classification
- Streamlit for Python-based web development
- Modular code for maintainability
- Duplicate removal to reduce data leakage
- CSV export without persistent patient storage
- Portable file paths for reproducibility

## Limitations

- Limited unique training records
- No clinical validation
- Confidence scores are not calibrated
- Unselected symptoms are treated as absent
- Predictions are limited to known classes

- Project architecture
- Dataset preprocessing guidance
- Random Forest implementation
- Streamlit application development
- Automated test development
- Debugging and error handling
- README drafting

## Author

Amrita Kumari
