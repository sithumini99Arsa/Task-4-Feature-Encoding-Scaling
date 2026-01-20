Task 4 – Feature Encoding & Scaling
📌 Objective

The objective of this task is to preprocess the Adult Income Dataset by applying feature encoding and feature scaling techniques to make the data suitable for machine learning models.

This task focuses on understanding:

Categorical vs Numerical features

Encoding techniques

Scaling techniques

Model readiness after preprocessing

📂 Dataset

Adult Income Dataset

The dataset contains demographic and employment-related information used to predict whether a person earns more than $50K per year.

🛠 Tools & Libraries Used

Python

Pandas

NumPy

Scikit-learn

Matplotlib

Seaborn

🔄 Steps Performed
1. Data Loading

Loaded the Adult Income dataset using Pandas.

Displayed the dataset to understand its structure and features.

2. Data Exploration

Checked data types and column information using df.info().

Identified categorical and numerical features.

3. Handling Missing Values

Replaced "?" values with NaN.

Removed rows containing missing values to ensure clean data.

4. Feature & Target Separation

Separated input features (X) and target variable (y).

Target variable: income.

5. Feature Identification

Categorical features: workclass, education, marital-status, occupation, relationship, race, gender, native-country

Numerical features: age, fnlwgt, educational-num, capital-gain, capital-loss, hours-per-week

6. Label Encoding

Applied Label Encoding to the target variable (income) since it is binary and ordered.

7. One-Hot Encoding

Applied One-Hot Encoding to categorical features using OneHotEncoder.

Used drop="first" to avoid the dummy variable trap.

8. Feature Scaling

Applied StandardScaler to numerical features to standardize them (mean = 0, standard deviation = 1).

9. ColumnTransformer

Used ColumnTransformer to apply encoding and scaling efficiently in a single pipeline.

10. Sparse to Dense Conversion

Converted the sparse matrix output into a dense array to create a Pandas DataFrame with proper column names.

11. Data Comparison

Compared numerical features before and after scaling using describe() to verify successful standardization.

📊 Results

All categorical variables converted into numerical format.

Numerical features standardized successfully.

Final dataset contains 96 features.

Dataset is fully numeric and ready for machine learning algorithms