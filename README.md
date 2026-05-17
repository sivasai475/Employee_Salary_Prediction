# Adult Income Prediction using Machine Learning

## Project Overview
This project predicts whether a person's income is greater than 50K or less than or equal to 50K using Machine Learning techniques.  
The model is trained on the Adult Income dataset and uses the Gradient Boosting Regressor algorithm for prediction.

## Features
- Data preprocessing and cleaning
- Handling missing values
- Label encoding for categorical data
- Feature scaling using MinMaxScaler
- Train-test split for model evaluation
- Model training using Gradient Boosting Regressor
- Accuracy evaluation
- Data visualization using Matplotlib

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Libraries Required
Install the required libraries using:

```bash
pip install numpy pandas matplotlib scikit-learn
```

## Dataset
The dataset used in this project is:
- Adult Income Dataset (`adult 3.csv`)

The dataset contains information such as:
- Age
- Workclass
- Education
- Marital Status
- Occupation
- Race
- Gender
- Native Country
- Income

## Project Workflow
1. Import required libraries
2. Load dataset using Pandas
3. Explore and clean the dataset
4. Handle missing values
5. Encode categorical variables
6. Normalize feature values
7. Split dataset into training and testing sets
8. Train the Gradient Boosting model
9. Predict income category
10. Evaluate model accuracy
11. Visualize prediction results

## Machine Learning Model
The project uses:

- Gradient Boosting Regressor

### Model Parameters
- `n_estimators = 100`
- `learning_rate = 0.1`
- `max_depth = 3`
- `random_state = 42`

## Output
The model predicts:
- `<=50K`
- `>50K`

## Visualization
The notebook includes a scatter plot showing:
- Predicted values
- Actual values

## How to Run
1. Download the project files
2. Place the dataset file (`adult 3.csv`) in the correct directory
3. Open the notebook in Jupyter Notebook or Google Colab
4. Run all cells sequentially

## Future Improvements
- Use classification algorithms instead of regression
- Improve model accuracy
- Add feature engineering
- Deploy the model as a web application
- Add GUI using Flask or Streamlit

## Author
Created as a Machine Learning project for income prediction using Python and Scikit-learn.
