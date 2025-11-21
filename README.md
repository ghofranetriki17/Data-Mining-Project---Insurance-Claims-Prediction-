# Insurance Risk Prediction Model

## Project Description
Development of a predictive model for insurance risk management that forecasts building accidents during insurance periods. This data mining project helps insurance companies better anticipate claims and optimize risk management strategies.

## Project Overview
- **Project**: Predictive Model for Insurance Risk Management
- **Academic Year**: 2024-2025
- **Team**: Ghofrane Triki, Med Amine Zaidi, Manar Zribi, Nadim Boussarsar
- **Field**: Data Mining

## Objective
Develop a predictive model capable of estimating whether a building is likely to suffer an accident during the insurance period, while identifying the determining factors behind these incidents.

## Technologies Used
- **Python** - Core programming language
- **Pandas** - Data manipulation and analysis
- **Scikit-learn** - Machine learning algorithms
- **Machine Learning** - Predictive modeling
- **Data Mining** - Pattern discovery and knowledge extraction

## Dataset
- **Size**: 4,970 rows and 16 columns
- **Key Features**: Customer information, building characteristics, insurance parameters
- **Target Variable**: Claim occurrence (Yes/No)

## Data Challenges & Solutions

### Challenges Identified
- **Missing Values**: Garden (4), Building Dimension & Geocode (>70 each)
- **Outliers**: Particularly in building dimensions
- **Data Type Issues**: Object types instead of numeric, inconsistent values
- **Duplicate Rows**: Data redundancy
- **Class Imbalance**: 77.6% "No Claim" vs 22.4% "Claim"

### Solutions Implemented
- **Missing Values**:
  - Categorical variables: Mode imputation
  - Continuous variables: K-Nearest Neighbors imputation
- **Outliers**: Boxplot identification and correction
- **Data Cleaning**: Replacement of inconsistent values with NaN
- **Transformations**:
  - Categorical to numerical conversion (0/1)
  - RobustScaler for asymmetric distributions
  - QuantileTransformer for multimodal distributions
  - Data discretization (equal-sized intervals)
- **Class Imbalance**: SMOTE (Synthetic Minority Oversampling Technique)

## Machine Learning Models
- **Decision Tree Classifier** - Interpretable baseline model
- **Random Forest Classifier** - Ensemble method for robustness
- **Grid Search CV** - Hyperparameter optimization
- **Randomized Search CV** - Efficient parameter tuning
- **Stacking Classifier** - Model ensemble combination
- **XGBoost** - Gradient boosting for high accuracy
- **Voting Classifier** - Majority voting ensemble

## Results
**Best Performing Model**: XGBoost
- **Training Accuracy**: 73%
- **Test Accuracy**: 82%

The XGBoost model demonstrated the best performance and was selected as the final predictive model for accident forecasting.

## Business Impact
- **Improved Risk Assessment**: Better prediction of building accidents
- **Optimized Insurance Contracts**: Data-driven policy management
- **Financial Loss Reduction**: Proactive claim prevention
- **Enhanced Decision Making**: Fact-based risk management strategies

## Future Perspectives
- Test additional machine learning algorithms
- Collect more data to improve prediction accuracy
- Integrate the model into a real-time decision system
- Expand to other types of insurance risks



This project demonstrates comprehensive data mining and machine learning skills applied to real-world insurance risk management challenges.
