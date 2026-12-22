# KNN-Diabates_dataset
Predict whether or not, based on their medical records, a patient will have an onset of diabates within the next 5 years. Elaborated on the Pima Indians Diabetes dataset using K-Nearest Neighbors (KNN).

# Pima Indians Diabetes Classification (KNN)

A supervised machine learning project that predicts whether a patient will experience the onset of diabetes within five years based on diagnostic medical measurements, using the **K-Nearest Neighbors (KNN)** algorithm.

## Dataset

This project uses the **Pima Indians Diabetes Dataset** originally from the National Institute of Diabetes and Digestive and Kidney Diseases (`pima-indians-diabetes.csv`).

* **Samples:** 768 patients
* **Features:** 8 numerical diagnostic measurements
* **Target (`Outcome`):** Binary classification — `0` (No Diabetes, ~65%) and `1` (Diabetes Onset, ~35%)
* **Data Quality Note:** Several physiological measurements (such as `Plasma_Glucose`, `Blood_Pressure`, `Skin_Thickness`, `Insulin`, and `BMI`) use `0` to represent missing entries.

| Feature | Type | Description |
|---|---|---|
| `Pregnancies` | `int64` | Number of times pregnant |
| `Plasma_Glucose` | `int64` | Plasma glucose concentration (2-hour oral glucose tolerance test) |
| `Blood_Pressure` | `int64` | Diastolic blood pressure (mm Hg) |
| `Skin_Thickness` | `int64` | Triceps skin fold thickness (mm) |
| `Insulin` | `int64` | 2-hour serum insulin (mu U/ml) |
| `BMI` | `float64` | Body mass index (weight in kg / height in m²) |
| `Diabetes_Pedigree_Function` | `float64` | Diabetes pedigree function |
| `Age` | `int64` | Age (years) |

## Workflow

1. **Problem Definition & Data Loading:** Load the headerless CSV with explicit column names.
2. **Exploratory Data Analysis (EDA):** Inspect summary statistics, class balance (~65/35 split), feature distributions (histograms), and class separability (seaborn pairplots).
3. **Preprocessing:** Handle missing values encoded as `0`, split data into train/test sets, and scale numerical features (essential for distance-based models like KNN).
4. **Model Training & Evaluation:** Train a `KNeighborsClassifier`, tune the number of neighbors (`k`), and evaluate classification performance.

## Results

| Metric | Score |
|---|---|
| Best `k` | `[Insert best k]` |
| Test Accuracy | `[Insert accuracy %]` |
| Precision / Recall / F1 | `[Insert metrics]` |

## Run the analysis

### Option 1: Run in Google Colab
Click the **Open in Colab** badge at the top of `pima_diabetes_knn.ipynb` and upload `pima-indians-diabetes.csv` to the Colab session files.

### Option 2: Run Locally
```bash
git clone [https://github.com/](https://github.com/)<your-username>/pima-diabetes-knn.git
cd pima-diabetes-knn
pip install -r requirements.txt
jupyter notebook pima_diabetes_knn.ipynb
