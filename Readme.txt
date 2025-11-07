# README

This document outlines the **reproduction and execution steps** for the three core tasks of the perovskite solar cell data processing & modeling project. Ensure the environment and dependencies are configured correctly before running.


## #1 LLM_task: Literature Information Extraction
### Purpose
Automatically extract structured data (device structure, performance, etc.) from perovskite solar cell literatures (Markdown format) to generate standardized datasets for downstream modeling.

### 1.1 Dependencies
Install required packages first:
```bash
pip install pydantic litellm instructor pandas numpy
```

### 1.2 Data Preparation
- **Input Data**: Place Markdown-format literatures in a dedicated folder (e.g., `./07_work1/01-work1-markdown/`). Ensure each literature contains device-related tables/descriptions.
- **API Configuration**: Use the DeepSeek API for LLM calls. Set the API key in the script:
  ```python
  base_url = "https://api.deepseek.com/v1"
  api_key = "YOUR_DEEPSEEK_API_KEY"  # Replace with your actual API key
  ```

### 1.3 Execution Steps
1. **Single Literature Extraction**:
   - Run the `LLM_extract.py` script (or corresponding notebook cells):
     ```python
     # Load a single Markdown literature
     with open("./07_work1/01-work1-markdown/1-s2.0-S0038092X2500101X-main.md", "r", encoding="utf-8") as file:
         text = file.read()
     # Call LLM to extract structured data
     answer = client.chat.completions.create(
         model="deepseek-chat",
         response_model=List[PSC],  # PSC is the predefined data structure class
         temperature=0,
         messages=[{"role": "user", "content": f"Extract info from: {text}"}]
     )
     # Save results
     pd.DataFrame([item.model_dump() for item in answer]).to_csv("./output/single_lit_data.csv", index=False)
     ```

2. **Batch Literature Extraction**:
   - Modify the script to traverse the literature folder:
     ```python
     import os
     lit_folder = "./07_work1/01-work1-markdown/"
     output_folder = "./07_work1/01-work1-output/"
     os.makedirs(output_folder, exist_ok=True)
     
     for filename in os.listdir(lit_folder):
         if filename.endswith(".md"):
             lit_path = os.path.join(lit_folder, filename)
             # Extract data (same as single file logic)
             # Save to Excel/CSV with the same filename
             output_path = os.path.join(output_folder, filename.replace(".md", ".xlsx"))
             pd.DataFrame([item.model_dump() for item in answer]).to_excel(output_path, index=False)
     ```

### 1.4 Output
- Standardized datasets in `CSV/Excel/JSON` format, each row corresponding to an independent perovskite device.
- Extracted fields include literature references, device structure, performance indicators, and stability data.


## #2 PV_task: Photovoltaic Performance Modeling
### Purpose
Model and analyze key photovoltaic indicators (PCE, FF, Jsc, Voc) based on `PV-database.xlsx`, including classification, regression, and optimization.

### 2.1 Dependencies
```bash
pip install pandas numpy scikit-learn imblearn tpot matplotlib seaborn shap xgboost
```

### 2.2 Data Preparation
- Place `PV-database.xlsx` in the project root directory. The sheet `Sheet1` should contain:
  - Feature columns (e.g., `Cell_architecture`, `Perovskite_composition`; see `feature_input` list in the script).
  - Target columns (e.g., `JV_reverse_scan_PCE`, `JV_reverse_scan_FF`).

### 2.3 Execution Steps
#### Step 1: Data Preprocessing
Run the preprocessing script (`pv_data_prep.py`) to handle encoding and missing values:
```python
from sklearn.preprocessing import LabelEncoder
from sklearn.impute import SimpleImputer
import pandas as pd

data_ml1 = pd.read_excel("./PV-database.xlsx", sheet_name="Sheet1")
# Label encoding for categorical features
columns_to_process = ["Cell_architecture", "ETL_stack_sequence", ...]  # Full list in the script
data_encoded = data_ml1.copy()
encoding_maps = {}

for col in columns_to_process:
    le = LabelEncoder()
    data_encoded[col] = le.fit_transform(data_encoded[col].astype(str))
    encoding_maps[col] = dict(zip(le.classes_, le.transform(le.classes_)))

# Save encoding maps
with open("encoding_mappings-jv2.txt", "w") as f:
    for col, mappings in encoding_maps.items():
        f.write(f"=== {col} ===\n")
        for cat, code in mappings.items():
            f.write(f"{cat} -> {code}\n")

# Missing value imputation
impute_strategies = {"Cell_area_measured": "mean", "Perovskite_deposition_procedure": "most_frequent", ...}
data_filled = data_encoded.copy()
# Implement imputation (mean/mode/Random Forest) as per the script
```

#### Step 2: Model Training & Evaluation
Run `pv_modeling.py` to execute classification and regression tasks:
1. **PCE Classification (3 categories)**:
   ```python
   # Bin PCE into 3 categories
   bins = [0, 9, 18, 27]
   labels = ["Category1", "Category2", "Category3"]
   data_filled["Category_encoded"] = pd.cut(data_filled["JV_reverse_scan_PCE"], bins=bins, labels=labels)
   
   # Balance data with RandomOverSampler
   ros = RandomOverSampler(random_state=42)
   X_res, y_res = ros.fit_resample(data_filled[feature_input], data_filled["Category_encoded"])
   
   # Train with TPOTClassifier
   tpot_trainer = TPOTThreeClassTrainer(  # Predefined class in the script
       X_train=X_train, X_test=X_test, y_train=y_train, y_test=y_test,
       feature_names=feature_input, target_name="PCE_Category", class_labels=labels
   )
   tpot_trainer.run_full_workflow()  # Auto-train, evaluate, visualize
   ```

2. **Performance Regression (PCE/FF/Jsc/Voc)**:
   ```python
   # Example: PCE regression
   target = "JV_reverse_scan_PCE"
   X = data_filled[feature_input]
   y = data_filled[target]
   X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.1, random_state=734)
   
   # Train with TPOTRegressor
   reg_trainer = TPOTModelTrainer(  # Predefined regression class
       X_train=X_train, X_test=X_test, y_train=y_train, y_test=y_test,
       feature_input=feature_input, target=target
   )
   reg_trainer.run_full_training()  # Auto-train, evaluate, plot
   ```

### 2.4 Output
- Trained model code (e.g., `tpot_best_pce_classifier.py`, `tpot_best_model_PCE.py`).
- Evaluation metrics (accuracy/F1 for classification; R²/RMSE for regression) and visualizations (confusion matrix, ROC curve, feature importance).


## #3 Sta_task: Stability Modeling
### Purpose
Build a binary classification model to identify stable/unstable perovskite devices based on `Sta-database.xlsx`, and analyze stability-influencing factors.

### 3.1 Dependencies
Same as PV_task (add `scikit-optimize` if using reverse optimization):
```bash
pip install scikit-optimize
```

### 3.2 Data Preparation
- Place `Sta-database.xlsx` in the project root directory. The sheet `Sheet1` must include:
  - Stability-related features (e.g., `Stability_protocol`, `Stability_atmosphere`).
  - Target column (e.g., `sta`; 0 = stable, 1 = unstable, derived from PCE attenuation).

### 3.3 Execution Steps
#### Step 1: Data Preprocessing
Run `sta_data_prep.py` to encode and impute data:
```python
data_ml1 = pd.read_excel("./Sta-database.xlsx", sheet_name="Sheet1")
# Encode stability-related categorical features
columns_to_process = ["Stability_protocol", "Stability_light_source_type", ...]
data_encoded = data_ml1.copy()
# Label encoding (same as PV_task)
# Missing value imputation (focus on stability features like humidity, light intensity)
impute_strategies = {"Stability_relative_humidity_average_value": "mean", ...}
data_filled = data_encoded.copy()
```

#### Step 2: Binary Classification Modeling
Run `sta_modeling.py` to train and evaluate the model:
```python
# Define target (0 = stable, 1 = unstable)
y = (data_filled["sta"] > 0.02).astype(int)  # Adjust threshold as needed
X_valid = data_filled[feature_input][~y.isnull()]
y_valid = y[~y.isnull()]

# Standardize and split data
scaler = StandardScaler()
X_valid_scaled = scaler.fit_transform(X_valid)
X_train, X_test, y_train, y_test = train_test_split(
    X_valid_scaled, y_valid, test_size=0.2, random_state=42, stratify=y_valid
)

# Train with TPOTClassifier
tpot_sta = TPOTClassifier(
    generations=15, population_size=40, cv=5, scoring="accuracy",
    n_jobs=-1, random_state=42, early_stop=15, max_time_mins=60
)
tpot_sta.fit(X_train, y_train)
# Export model
tpot_sta.export("tpot_best_model_sta_classifier_optimized.py")

# Evaluate
y_test_pred = tpot_sta.predict(X_test)
print(f"Test Accuracy: {accuracy_score(y_test, y_test_pred):.4f}")
# Plot confusion matrix/label scatter (see script for visualization code)
```

### 3.4 Output
- Optimized stability classification model code (`tpot_best_model_sta_classifier_optimized.py`).
- Evaluation metrics (accuracy, precision, recall, F1) and visualizations (confusion matrix, predicted vs. actual labels).
- Stability-influencing factor analysis (e.g., feature importance of `Stability_atmosphere`, `Perovskite_trap_density`).