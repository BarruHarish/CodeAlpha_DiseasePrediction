# 🩺 Disease Prediction using Machine Learning

## 📌 Project Description

This project is a Machine Learning-based system designed to predict whether a person is likely to have diabetes using medical data.

The model is trained on a real-world dataset and uses various health parameters such as glucose level, BMI, blood pressure, and age to make predictions.

This project demonstrates the complete Machine Learning pipeline including:

* Data preprocessing
* Handling missing values
* Model training
* Model evaluation

---

## 🎯 Objective

The objective of this project is to:

* Predict diabetes using patient health data
* Understand real-world dataset handling
* Apply classification algorithms effectively
* Evaluate model performance using multiple metrics

---

## 📊 Dataset Used

This project uses the **Pima Indians Diabetes Dataset**, a popular dataset for binary classification problems.

### 📁 Features:

* Pregnancies
* Glucose
* BloodPressure
* SkinThickness
* Insulin
* BMI
* DiabetesPedigreeFunction
* Age

### 🎯 Target:

* **Outcome**

  * `0` → No Diabetes
  * `1` → Diabetes

---

## 🧹 Data Preprocessing

Real-world medical datasets often contain missing or invalid values.

### 🔧 Steps performed:

* Replaced invalid zero values in specific feature columns:

  * Glucose
  * BloodPressure
  * SkinThickness
  * Insulin
  * BMI

* Converted these values into `NaN`

* Filled missing values using column mean

⚠️ Important:
The **target column (Outcome)** was not modified to preserve correct labels.

---

## 🔀 Data Splitting

The dataset was split into training and testing sets:

* 80% Training Data
* 20% Testing Data

To ensure balanced distribution of classes, **stratified sampling** was used:

```
stratify = y
```

This ensures both classes (0 and 1) appear in both training and testing datasets.

---

## 🤖 Model Used

### 🌲 Random Forest Classifier

Random Forest is an ensemble learning method that builds multiple decision trees and combines their predictions.

### ✅ Advantages:

* Handles non-linear relationships
* Reduces overfitting
* Works well with structured data
* Provides reliable accuracy

---

## ⚙️ Model Training

The model was trained using the training dataset where:

* Input → Health-related features
* Output → Diabetes prediction (0 or 1)

---

## 📈 Model Evaluation

The model performance was evaluated using:

### 🔹 Accuracy Score

Measures the overall correctness of the model.

### 🔹 Classification Report

Includes:

* Precision
* Recall
* F1-Score

### 🔹 Confusion Matrix

Shows the number of:

* True Positives
* True Negatives
* False Positives
* False Negatives

---

## 📊 Results

* Achieved an accuracy of approximately **75%–85%**
* Model successfully predicts both diabetic and non-diabetic cases
* Balanced performance across classes

---

## 📷 Visualization

The project includes:

* Target distribution graph
* Confusion matrix heatmap

These visualizations help in understanding data distribution and model performance.

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 🚀 How to Run the Project

1. Clone the repository
2. Install required libraries:

```
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Run the Python file:

```
python disease_prediction.py
```

---

## 📁 Project Structure

```
CodeAlpha_DiseasePrediction/
│
├── disease_prediction.py
├── diabetes.csv
├── README.md
```

---

## 💡 Key Learnings

* Importance of data preprocessing
* Handling missing and invalid data
* Avoiding data leakage
* Using stratified sampling
* Evaluating classification models

---

## 🔮 Future Improvements

* Try advanced models like XGBoost
* Perform hyperparameter tuning
* Add feature importance visualization
* Build a web app for predictions
* Use larger healthcare datasets

---

## 👨‍💻 Author

**Harish**
Machine Learning Intern — CodeAlpha

---

## 📌 Conclusion

This project shows how Machine Learning can be applied to healthcare data to make meaningful predictions. With proper preprocessing and model selection, we can build reliable systems for disease prediction.

---
