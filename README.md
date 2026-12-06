# Diabetes Health Risk Predictor

A beginner-level machine learning mini-project built with Python and Jupyter Notebook. It uses **Logistic Regression** to classify records in the Pima Indians Diabetes dataset.

> **Important:** This is an educational demonstration, not a medical tool. Its output must not be used to diagnose diabetes or make healthcare decisions.

## Project contents

- `Diabetes_Prediction.ipynb` — notebook covering data loading, exploration, cleaning, feature scaling, Logistic Regression training, evaluation, model saving, and a sample prediction.
- `requirements.txt` — Python libraries used by the notebook.
- `diabetes.csv` — **Required input dataset; add this file before running the notebook.** It was not included with the uploaded notebook, so it is not bundled here.
- `screenshots/` — optional folder for notebook output and evaluation screenshots.

## Dataset

The notebook expects a headerless CSV file named `diabetes.csv` with 768 records and these nine columns, in this exact order:

1. Pregnancies
2. Glucose
3. BloodPressure
4. SkinThickness
5. Insulin
6. BMI
7. DiabetesPedigreeFunction
8. Age
9. Outcome

The target column is `Outcome` (0 or 1). The notebook's report identifies the dataset as the Pima Indians Diabetes Dataset. Make sure you have permission to redistribute the dataset before committing it to a public repository. Otherwise, add instructions or a legitimate source link for obtaining it.

## Run the notebook

1. Clone or download this repository.
2. Put the dataset in the same folder as the notebook and name it `diabetes.csv`.
3. Install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Start Jupyter:

   ```bash
   jupyter notebook
   ```

5. Open `Diabetes_Prediction.ipynb` and run the cells from top to bottom.

## Workflow

1. Import Python libraries.
2. Load and explore the dataset.
3. Replace zero values treated as missing in Glucose, BloodPressure, SkinThickness, Insulin, and BMI with each column's median.
4. Split the data into training and testing sets (80:20, stratified, `random_state=42`).
5. Scale features with `StandardScaler`.
6. Train a Logistic Regression classifier.
7. Evaluate using accuracy, confusion matrix, precision, recall, and F1-score.
8. Save the trained model and scaler with Joblib.

## Reported notebook result

The saved notebook output reports **70.78% test accuracy** on its 154-record test split. The classification report shows diabetes-class precision of 0.60 and recall of 0.50. These are results from this particular dataset split, not evidence of clinical accuracy or suitability.

## Notes before publishing

- The notebook's final sample input contains unusually small values (for example, glucose `4` and BMI `1`). Treat it as a code demonstration only; replace it with a clearly labelled, plausible test example if you update the notebook.
- Re-run the notebook after adding the dataset and confirm all outputs before presenting the repository as fully reproducible.
- Do not upload identifiable patient information, private records, passwords, or API keys.
- The notebook saves `diabetes_model.pkl` and `scaler.pkl` when run. These generated files are not required to be committed; they can be recreated by running the notebook.

## Author

Sanchita Bhakuni
