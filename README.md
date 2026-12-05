# Diabetes Prediction Using K-Nearest Neighbors (KNN)

## Project Overview
This project implements a **K-Nearest Neighbors (KNN) classification algorithm** to predict whether an individual is diabetic or non-diabetic based on medical and diagnostic features. The model uses the Diabetes dataset and applies feature scaling, Euclidean distance calculation, and majority voting for classification.

## Dataset Description
The dataset contains medical information with the following input features:

- Pregnancies
- Glucose
- BloodPressure
- SkinThickness
- Insulin
- BMI
- DiabetesPedigreeFunction
- Age

**Target Variable:**
- `Outcome`: 0 = Non-diabetic, 1 = Diabetic.

## Technologies & Libraries
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Methodology
1. Data Loading: Imported the Diabetes dataset using Pandas.
2. Data Inspection: Examined dataset structure, data types, and missing values.
3. Feature Selection: Separated independent variables (X) and the target variable (y).
4. Feature Scaling: Applied StandardScaler to standardize numerical features.
5. Train-Test Split: Divided the dataset into 80% training and 20% testing data using stratified sampling.
6. Distance Calculation: Implemented Euclidean distance to measure similarity between observations.
7. Model Development: Built a custom KNN classifier with K = 7.
8. Prediction: Classified observations using majority voting among the seven nearest neighbors.
9. Model Evaluation: Evaluated performance using accuracy, precision, recall, F1-score, and a confusion matrix.

## Model Performance

The KNN model achieved the following results:
| Evaluation Metric | Score |
|---|---:|
| Accuracy | 74.68% |
| Precision (Non-diabetic) | 79% |
| Precision (Diabetic) | 66% |
| Recall (Non-diabetic) | 84% |
| Recall (Diabetic) | 57% |
| F1-score (Non-diabetic) | 81% |
| F1-score (Diabetic) | 61% |

### Confusion Matrix
| Actual / Predicted | Non-diabetic (0) | Diabetic (1) |
|---|---:|---:|
| Non-diabetic (0) | 84 | 16 |
| Diabetic (1) | 23 | 31 |

## Conclusion

The project demonstrates the application of the K-Nearest Neighbors algorithm for binary classification of diabetes outcomes. The model achieved reasonable predictive performance, with scope for improvement in identifying diabetic cases. It also provides practical experience in data preprocessing, feature scaling, custom algorithm implementation, and classification model evaluation.
