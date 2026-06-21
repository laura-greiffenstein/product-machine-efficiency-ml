# Product-Machine Efficiency Prediction for Production Planning

This project develops a machine learning methodology to estimate the expected efficiency of product-machine combinations and transform that prediction into a recommended planning efficiency using a reliability adjustment coefficient.

The goal is to support production planning decisions by combining predictive modeling with operational reliability indicators.

## Business Context

In production planning environments, historical efficiencies are often used to define production schedules, estimate capacity, and assign products to machines. However, these efficiencies may not always reflect recent operational behavior.

A product-machine combination may show an acceptable historical efficiency, but still be unreliable for planning if it is associated with frequent stoppages, high reprogramming, low schedule adherence, excessive occupation, or maintenance-related instability.

Using outdated or unrealistic efficiency assumptions can lead to production deviations, frequent rescheduling, lower service levels, and inefficient capacity allocation.

This project simulates a production planning scenario where machine learning is used to estimate expected efficiency, and a reliability adjustment coefficient is applied to generate a more conservative and planning-oriented recommended efficiency.

## Objective

Estimate the expected monthly efficiency for each product-machine combination and adjust it using operational reliability indicators.

The final objective is not only to predict efficiency, but to build a recommended efficiency for planning that considers both:

* The efficiency estimated by the machine learning model
* The operational reliability of each product-machine combination

## Dataset

This project uses a synthetic dataset inspired by real production planning processes.

No confidential company data is used.

The dataset includes information related to:

* Product-machine combinations
* Monthly production behavior
* Planned and actual production
* Machine stoppages
* Maintenance time
* Schedule adherence
* Machine occupation
* Reprogramming frequency
* Historical efficiency

## Methodology

The project is divided into three main stages:

1. Exploratory Data Analysis
   Review of data structure, missing values, outliers, correlations, variable behavior, multicollinearity, and modeling considerations.

2. Machine Learning Modeling
   Comparison of supervised regression models to estimate the expected efficiency of each product-machine combination.

3. Reliability Adjustment and Planning Recommendation
   Construction of a reliability adjustment coefficient using operational indicators such as schedule adherence, reprogramming, machine occupation, maintenance, and stoppages.

The predicted efficiency from the selected model is adjusted through this coefficient to generate a recommended efficiency for production planning.

## Reliability Adjustment Coefficient

The reliability adjustment coefficient is a rule-based business component designed to penalize product-machine combinations with lower operational stability.

The coefficient incorporates variables related to:

* Schedule adherence
* Number of reprogramming events
* Machine occupation
* Maintenance time
* Machine failure stoppages
* Material shortage stoppages
* Packaging-related stoppages

This coefficient allows the model output to be translated into a more practical planning recommendation.

Instead of using the predicted efficiency directly, the project adjusts it according to the operational reliability of each product-machine combination.

## Models Evaluated

The following regression models were evaluated:

* Ridge Regression
* Random Forest Regressor
* XGBoost Regressor

The models were compared using regression metrics such as MAE, RMSE, and R².

The selected model is used as the predictive base for the final planning recommendation.

## Final Output

The final output is a recommended efficiency table by product-machine combination.

This table includes:

* Product identifier
* Machine
* Predicted efficiency
* Reliability indicators
* Reliability adjustment coefficient
* Recommended planning efficiency

This output is designed to support production planning and machine assignment decisions.

## Project Structure

## Project Structure


## Project Structure

```text
product-machine-efficiency-ml/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   ├── raw/
│   │   └── efficiency_planning_raw.xlsx
│   └── processed/
│       └── efficiency_planning_processed.csv
│
├── notebooks/
│   ├── 01_eda_efficiency_planning.ipynb
│   ├── 02_modeling_efficiency_prediction.ipynb
│   └── 03_recommended_efficiency_planning.ipynb
│
├── models/
│   └── random_forest_efficiency_model.pkl
│
├── outputs/
│   ├── metrics/
│   │   └── model_performance_metrics.csv
│   ├── predictions/
│   │   ├── test_predictions_random_forest.csv
│   │   └── final_predictions_random_forest.csv
│   └── final/
│       └── recommended_planning_efficiency.csv
│
└── reports/
    └── figures/
```





## Main Outputs

The project generates:

* Cleaned and processed datasets
* Exploratory data analysis
* Model performance comparison
* Predicted efficiency by product-machine combination
* Reliability adjustment coefficient
* Recommended planning efficiency table
* Final model artifact

## Technologies Used

* Python
* pandas
* NumPy
* matplotlib
* seaborn
* scikit-learn
* XGBoost
* joblib
* Jupyter Notebook

## Limitations

This project is based on synthetic data and is intended for analytical and portfolio purposes.

Some operational variables may not be available before production execution in a real environment. Therefore, the methodology should be adapted depending on whether the objective is prediction before planning or diagnosis after execution.

The reliability adjustment coefficient is rule-based and should be calibrated with business experts before being used in a real production planning process.

## Author

Laura Greiffenstein Moreno
Economist and Data Analytics Specialist
Focused on applied analytics for supply chain, production planning, and operational decision-making.
