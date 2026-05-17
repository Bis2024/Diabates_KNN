# 🩺 Diabetes Prediction using K-Nearest Neighbors (KNN)

A beginner Machine Learning project that predicts whether a patient
has diabetes using the K-Nearest Neighbors (KNN) algorithm.


## 📁 Project Structure

```
diabetes-knn-project/
│
├── notebooks/
│   └── diabetes-knn.ipynb   
│
├── data/
│   └── diabetes.csv          
│
├── requirements.txt           
├── .gitignore                
└── README.md                 
```


## 📊 Dataset

**Pima Indians Diabetes Dataset**

- 768 patients
- 8 medical features
- Target: `Outcome` (0 = No Diabetes, 1 = Has Diabetes)

| Feature | Description |
|---------|-------------|
| Pregnancies | Number of pregnancies |
| Glucose | Blood sugar level |
| BloodPressure | Blood pressure (mm Hg) |
| SkinThickness | Skin fold thickness (mm) |
| Insulin | Insulin level |
| BMI | Body mass index |
| DiabetesPedigreeFunction | Family history score |
| Age | Age in years |


## 🔬 What This Project Does

```
Step 1  → Load and explore the dataset
Step 2  → Find and fix hidden zero values in medical columns
Step 3  → Visualize data (bar chart, histograms, heatmap)
Step 4  → Select features and split into train/test sets (70/30)
Step 5  → Scale features with StandardScaler
Step 6  → Find best K value automatically (loop K=1 to 25)
Step 7  → Train final KNN model with best K
Step 8  → Make predictions on test data
Step 9  → Evaluate with accuracy score, confusion matrix,
          and classification report
```


## 📈 Results

| Metric | Value |
|--------|-------|
| Algorithm | K-Nearest Neighbors |
| Best K | Found automatically by loop |
| Accuracy | 82.25% |



## 🛠️ Tech Stack

| Library | Used For |
|---------|----------|
| pandas | Loading and cleaning data |
| numpy | Numerical operations |
| matplotlib | Charts and plots |
| seaborn | Heatmap and styled charts |
| scikit-learn | KNN model, scaling, evaluation |
| jupyter | Running the notebook |



