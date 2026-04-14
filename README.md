#  Calories Burnt Prediction using Machine Learning

##  Project Overview
This project predicts the number of calories burned during physical activity using machine learning techniques. The model uses personal and exercise-related parameters to estimate calorie expenditure accurately.

This project is useful for fitness tracking systems, health monitoring apps, and personalized workout recommendations.

---

##  Dataset
The dataset contains physiological and activity-related features such as:

- Age  
- Gender  
- Height  
- Weight  
- Exercise Duration  
- Heart Rate  
- Body Temperature  

These features help in predicting calorie burn effectively, as factors like heart rate and duration have strong influence on energy expenditure :contentReference[oaicite:0]{index=0}  

---

## Technologies Used
- Python 🐍  
- Pandas & NumPy  
- Matplotlib & Seaborn  
- Scikit-learn  
- XGBoost  
- Jupyter Notebook  

---

##  Project Workflow

### 1. Data Collection
- Loaded dataset from CSV files  
- Merged datasets if required  

### 2. Data Preprocessing
- Handled missing values  
- Encoded categorical variables (Gender)  
- Feature scaling using StandardScaler  

### 3. Exploratory Data Analysis (EDA)
- Visualized relationships between features  
- Observed that exercise duration strongly affects calories burned :contentReference[oaicite:1]{index=1}  
- Used heatmaps and scatter plots  

### 4. Model Building
Implemented multiple regression models:
- Linear Regression  
- Random Forest Regressor  
- XGBoost Regressor  
- Support Vector Machine  

XGBoost and Random Forest generally give better accuracy due to handling non-linear relationships :contentReference[oaicite:2]{index=2}  

---

##  Model Evaluation
Models were evaluated using:

- Mean Absolute Error (MAE)  
- Mean Squared Error (MSE)  
- Root Mean Squared Error (RMSE)  
- R² Score  

---

##  Results
- Achieved good prediction accuracy  
- XGBoost / Random Forest performed best  
- Model successfully captured patterns between exercise and calorie burn  

---

##  Visualizations
- Calories burned vs Duration graphs  
- Feature correlation heatmaps  
- Actual vs Predicted plots  

---

##  Future Improvements
- Use Deep Learning models (ANN, LSTM)  
- Integrate with fitness apps or wearable devices  
- Deploy using Streamlit or Flask  

---

