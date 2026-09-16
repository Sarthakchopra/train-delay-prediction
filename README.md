# Train Delay Prediction Using Machine Learning

A machine learning project developed during my internship at the Centre for Railway Information Systems (CRIS) to predict train delays using historical railway data.

## Project Overview

Train delays can affect railway operations, passenger schedules, and resource management. This project uses machine learning to predict train delays based on historical operational data.

The objective is to develop a predictive model that can estimate train delays and support data-driven railway operations.

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* TensorFlow / Keras
* Matplotlib
* Seaborn

## Machine Learning Workflow

```text
Historical Railway Data
          |
          v
    Data Cleaning
          |
          v
   Feature Engineering
          |
          v
   Label Encoding
          |
          v
    StandardScaler
          |
          v
  Principal Component
       Analysis
          |
          v
   Model Training
          |
          v
  Model Evaluation
          |
          v
  Train Delay Prediction
```

## Dataset

The dataset contains historical railway operational information used to train and evaluate the prediction models.

The target variable is:

`NEXT_DELAY`

This represents the next train delay value that the model is trained to predict.

## Data Preprocessing

The following preprocessing steps were performed:

1. Removed irrelevant columns from the dataset.
2. Handled categorical variables using label encoding.
3. Applied StandardScaler to normalize the numerical features.
4. Used Principal Component Analysis (PCA) to reduce dimensionality while retaining 95% of the variance.
5. Split the dataset into training and testing sets.

## Machine Learning Models

The following models were trained and compared:

* Random Forest Regressor
* XGBoost Regressor
* Deep Neural Network
* Support Vector Regression (SVR)

The models were evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R² Score.

## Model Evaluation

The following are the evaluation results obtained after data cleaning and preprocessing.

| Model         |    MAE |   RMSE | R² Score |
| ------------- | -----: | -----: | -------: |
| Random Forest | 14.003 | 40.534 |    0.721 |
| XGBoost       | 13.217 | 38.066 |    0.754 |

The evaluation metrics demonstrate the performance of the regression models in predicting train delays. Additional models were also explored as part of the comparison.

## Key Features

* Predicts train delays using historical railway data.
* Compares multiple machine learning algorithms.
* Uses PCA for dimensionality reduction.
* Evaluates models using standard regression metrics.
* Demonstrates the application of machine learning in railway operations.

## Project Structure

```text
Train-Delay-Prediction/
│
├── dataset/
├── notebooks/
├── models/
├── train_delay_prediction.py
├── requirements.txt
└── README.md
```

*Update the structure to match your actual repository.*

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Project

```bash
python train_delay_prediction.py
```


## Future Improvements

* Integrate real-time railway data.
* Improve prediction accuracy through feature engineering.
* Experiment with advanced machine learning models.
* Develop a dashboard for visualizing predicted train delays.
* Deploy the model as an API for real-time predictions.

## Internship

This project was developed during my internship at the **Centre for Railway Information Systems (CRIS)**.

## Author

**Sarthak Chopra**

B.Tech Information Technology | AI & ML

