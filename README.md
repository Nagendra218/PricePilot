# PricePilot – House Price Prediction Using Machine Learning

## 1. Project Title and Description

**Project Title:** PricePilot – House Price Prediction Using Machine Learning

**Description:**  
PricePilot is a machine-learning-based house price prediction project that estimates residential property prices using property details such as total area, number of bedrooms (BHK), bathrooms, balcony count, and location in Bengaluru. The notebook cleans and explores the dataset, trains and compares six regression algorithms, saves the best-performing model, and uses it in a Flask-based web application. The application provides a dashboard, house-price prediction, dataset upload, prediction history, and a simple chatbot assistant.

The predicted price is converted from lakhs to Indian rupees for display.

## 2. Objectives

- Analyze the Bengaluru house-price dataset.
- Clean missing, inconsistent, and non-numeric values.
- Explore house-price patterns using charts and correlation analysis.
- Train multiple machine learning regression models.
- Compare model performance using MAE, MSE, RMSE, and R² score.
- Select and save the best-performing model.
- Predict house prices from user-provided property details.
- Provide a web interface using Flask, HTML, CSS, and JavaScript.
- Store prediction history in an SQLite database.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Dataset loading and data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical charts and heatmaps |
| Scikit-learn | Preprocessing, regression models, pipelines, and evaluation |
| XGBoost | Gradient-boosted regression model |
| Flask | Backend web application and API endpoints |
| Flask-CORS | Cross-origin request support |
| HTML | Web page structure |
| CSS | Web page styling |
| JavaScript | Frontend interactions and API communication |
| Chart.js | Dashboard charts |
| SQLite | Prediction-history database |
| Joblib | Saving and loading the trained model |
| Google Colab / Jupyter Notebook | Running the notebook |

### Machine Learning Algorithms

The notebook trains and compares these six regression algorithms:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Support Vector Regression (SVR)
5. Gradient Boosting Regressor
6. XGBoost Regressor

## 4. Software Requirements

- Python 3.x
- Google Colab or Jupyter Notebook
- A web browser
- Internet connection for installing packages and loading external frontend libraries
- Required Python packages:
  - pandas
  - numpy
  - matplotlib
  - seaborn
  - scikit-learn
  - xgboost
  - flask
  - flask-cors
  - joblib

## 5. Installation and Execution Instructions

### Option A: Run in Google Colab

1. Open Google Colab: https://colab.research.google.com/
2. Open `pricepilothome.ipynb` from this repository. You can download the notebook and upload it to Colab, or use Colab's GitHub notebook-opening option.
3. Upload `Bengaluru_House_Data.csv` when the notebook requests the dataset, or place it at the path expected by the notebook: `/content/Bengaluru_House_Data.csv`.
4. Run the notebook cells in order, from Step 1 to Step 14.
5. The notebook installs/imports the required packages, preprocesses the dataset, trains and evaluates the models, and saves:
   - `house_price_model.pkl`
   - `model_results.json`
6. The final notebook cell starts the Flask dashboard and prints a website URL. Open that URL to use the application.

### Option B: Install packages in a local Python environment

Run:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost flask flask-cors joblib
```

The notebook includes Google Colab-specific file upload and website-proxy code. For local execution, adapt those cells to use local file paths and run the Flask application with a local development server.

### Main project files

- `pricepilothome.ipynb` – complete notebook workflow.
- `pricepilothome.py` – Python source file.
- `Bengaluru_House_Data.csv` – source dataset.
- `house_price_model.pkl` – saved trained model.
- `model_results.json` – model evaluation results.
- `house_history.db` – SQLite database used for prediction history.

## 6. Dataset Details

**Dataset name:** Bengaluru House Data (`Bengaluru_House_Data.csv`)

The notebook reports the original dataset as containing **13,320 rows and 9 columns**. After preprocessing and selecting the required fields, the cleaned dataset contains **11,917 rows and 6 columns**.

### Fields used by the prediction model

| Field | Description |
|---|---|
| `location` | Property location in Bengaluru |
| `total_sqft` | Total property area in square feet |
| `bhk` | Number of bedrooms / BHK |
| `bath` | Number of bathrooms |
| `balcony` | Number of balconies |
| `price` | House price, represented in lakhs in the dataset |

### Preprocessing performed

- Extracts the numeric BHK value from the `size` field.
- Converts area ranges into numeric average values.
- Converts model input columns to numeric values where required.
- Removes rows with missing required values during cleaning.
- Uses median imputation and standard scaling for numeric model features.
- Uses most-frequent imputation and one-hot encoding for the location feature.
- Splits the cleaned data into 80% training data and 20% testing data using `random_state=42`.

The recorded split contains 9,533 training rows and 2,384 testing rows.

## 7. Expected Output

### Model comparison results

The following values are the recorded results from this notebook's train/test run. MAE, MSE, and RMSE are in the dataset's price units (lakhs); R² is a score.

| Model | MAE | MSE | RMSE | R² Score |
|---|---:|---:|---:|---:|
| Gradient Boosting | 32.803 | 4605.715 | 67.865 | 0.677 |
| XGBoost | 32.600 | 5104.597 | 71.446 | 0.643 |
| Random Forest | 29.936 | 5619.961 | 74.966 | 0.606 |
| Decision Tree | 35.306 | 8722.601 | 93.395 | 0.389 |
| Linear Regression | 37.885 | 8927.626 | 94.486 | 0.375 |
| SVR | 35.783 | 9642.797 | 98.198 | 0.325 |

**Best model selected by the notebook:** Gradient Boosting Regressor (highest recorded R² score: approximately 0.677).

### Prediction output

The notebook demonstrates a sample prediction using:

- Area: 1,500 square feet
- BHK: 3
- Bathrooms: 2
- Balconies: 1
- Location: Whitefield

The model returns an estimated price, which the notebook converts from lakhs into Indian rupees. The actual prediction value depends on the trained model and is generated when the notebook is executed.

### Application output

When the Flask dashboard is running, the application is designed to provide:

- A dashboard with model and dataset information.
- A prediction page for entering property details and viewing the estimated price.
- Dataset upload and summary information.
- Prediction history stored in SQLite.
- A chatbot that answers basic questions about the project and model metrics.

## 8. Project Repository Structure

```text
PricePilot/
├── README.md
├── pricepilothome.ipynb
├── pricepilothome.py
├── Bengaluru_House_Data.csv
├── house_price_model.pkl
├── model_results.json
└── house_history.db
```

## 9. Notes

- The reported metrics are from the notebook output and may change if the dataset, preprocessing, or train/test split changes.
- The sample input is provided to demonstrate prediction; the README does not assume a fixed predicted price.
- Do not commit API keys, access tokens, passwords, or other private credentials to the repository.
