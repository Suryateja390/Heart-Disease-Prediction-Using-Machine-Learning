# Heart-Disease-Prediction-Using-Machine-Learning

## Project Overview
This project compares multiple machine learning algorithms and evaluates their performance using standard classification metrics to determine the most effective model for heart disease prediction.

## Dataset
**Dataset:** Heart Disease Prediction Dataset

The dataset contains patient health information, including:
* Age
* Sex
* Chest Pain Type
* Resting Blood Pressure
* Cholesterol Level
* Fasting Blood Sugar
* Maximum Heart Rate Achieved
* Exercise-Induced Angina
* ST Depression
* Other clinical features

**Target Variable:**
* 1 = Presence of Heart Disease
* 0 = No Heart Disease

## Objectives
* Load and preprocess healthcare data
* Perform exploratory data analysis
* Identify important features affecting heart disease prediction
* Train and compare multiple machine learning models
* Evaluate model performance using classification metrics
* Select the best-performing model
* Provide insights and conclusions based on results

## Technologies Used
* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook / Google Colab

## Data Preprocessing
The following preprocessing steps were performed:

* Checked for missing values
* Removed duplicate records
* Split dataset into training and testing sets (80:20)
* Standardized numerical features using StandardScaler
* Verified data quality before model training

## Feature Engineering
Feature importance and correlation analysis were used to identify the most influential variables for heart disease prediction.

Important features identified include:
* Chest Pain Type (cp)
* Maximum Heart Rate Achieved (thalach)
* Exercise-Induced Angina (exang)
* ST Depression (oldpeak)

## Machine Learning Models
The following classification algorithms were trained and evaluated:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Random Forest Classifier

## Model Evaluation
Models were evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score
A comparison table was created to identify the best-performing model.

## Best Model Analysis
The best model was selected based on overall performance across all evaluation metrics. A confusion matrix was generated to analyze prediction accuracy and classification errors.

## Results
The Random Forest Classifier achieved the highest overall performance and demonstrated strong predictive capability for heart disease classification. Its ability to capture complex relationships between clinical features resulted in improved accuracy compared to other models.

## Conclusion

* Successfully built and evaluated three machine learning models.
* Identified key health indicators associated with heart disease.
* Compared model performance using standard evaluation metrics.
* Selected the most effective model based on classification results.
* Demonstrated how machine learning can support healthcare decision-making and risk assessment.

## Future Improvements
* Hyperparameter tuning
* Cross-validation
* Ensemble learning techniques
* Deployment using Flask or Streamlit
* Real-time prediction interface

## Author
M.Surya Tejeswar Reddy
