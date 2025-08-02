# Insurance Forecast - Linear Regression Project

This project predicts insurance charges using linear regression based on demographic and health-related features. The workflow includes data exploration, preprocessing, model training, evaluation, and saving the trained model.

## Project Steps

1. **Data Loading & Exploration**

   - Load the insurance dataset.
   - Explore data using pandas, seaborn, and matplotlib.
   - Visualize distributions and relationships between features.

2. **Data Preprocessing**

   - Encode categorical variables (`sex`, `smoker`, `region`).
   - Handle missing values if present.

3. **Model Building**

   - Use `LinearRegression` from scikit-learn.
   - Split data into training and testing sets.

4. **Model Evaluation**

   - Evaluate using Mean Squared Error (MSE) and R² score.
   - Visualize results.

5. **Model Saving**
   - Save the trained model using `joblib` for future use.

## Requirements

- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- joblib

## Usage

1. Clone the repository.
2. Download `insurance.csv` from [Kaggle Insurance Dataset](https://www.kaggle.com/datasets/mirichoi0218/insurance/data) and place it in the project directory.
3. Run the notebook `InsuranceForecast .ipynb` step by step.

## Author

ISMAIL YAHYA
