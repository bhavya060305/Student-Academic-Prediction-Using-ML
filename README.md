# Student Performance Prediction System

A Machine Learning project built using **Python** and **Scikit-learn** to predict whether a student is likely to **Pass or Fail** based on study habits, attendance, sleep, and lifestyle-related factors.

---

## Features

- Data preprocessing and cleaning
- Label encoding for categorical features
- Feature scaling using StandardScaler
- Multiple ML models implemented:
  - Logistic Regression
  - Random Forest Classifier
  - Support Vector Machine (SVM)
- Model performance comparison
- Confusion matrix visualization
- ROC curve and AUC score analysis
- Real-time prediction using custom user input

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## Dataset Features Used

The model uses the following input features:

- Study hours per day
- Attendance percentage
- Sleep hours
- Social media usage
- Netflix usage
- Exercise frequency
- Mental health rating

Target variable:

- **Passed = 1**
- **Failed = 0**

based on exam score threshold:
```python
exam_score >= 50
```

---

## Machine Learning Models

This project compares the performance of:

1. Logistic Regression
2. Random Forest
3. Support Vector Machine (SVM)

Evaluation metrics used:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score

---

## Project Workflow

1. Load and inspect dataset
2. Handle missing values
3. Encode categorical columns
4. Select important features
5. Scale data
6. Train-test split
7. Train multiple models
8. Evaluate performance
9. Compare models
10. Predict for new user input

---

## How to Run

Clone the repository:

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

Install dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

Run the Python file:

```bash
python main.py
```

---

## Output Visualizations

The project includes:

- Confusion Matrix Heatmaps
- Feature Importance Graph
- ROC Curve Comparison
- Model Comparison Heatmap

---

## Future Improvements

- Hyperparameter tuning
- Cross-validation
- Web deployment using Flask / Streamlit
- Better feature engineering
- More advanced ensemble models

---

## Author

**Bhavya Chawda**
B.Tech Electronics and Communication
Bharati Vidyapeeth College of Engineering, Pune
