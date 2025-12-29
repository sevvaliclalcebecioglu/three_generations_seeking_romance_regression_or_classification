# Three Generations Seeking Romance – Regression & Classification

## Project Overview
This project uses approximately 60,000 anonymized user profiles from the online dating platform **OKCupid** to predict users' ages and generations. The study focuses on two supervised learning tasks:

1. **Age Prediction (Regression):** Predict a user's age based on profile features and written essays.  
2. **Generation Classification (Classification):** Predict which generation a user belongs to (Millennial, Gen X, Boomer) without using age.

The goal is to demonstrate how both regression and classification models can extract meaningful patterns from user demographics, lifestyle, and textual data.

---

## Dataset Features

| Column | Description |
|--------|-------------|
| age | User's age |
| body_type | Physical build |
| diet | Dietary preferences (vegan, vegetarian, etc.) |
| drinks | Alcohol consumption |
| drugs | Drug use |
| education | Education level |
| essay0–essay9 | User-written text essays |
| ethnicity | Ethnicity |
| height | Height |
| income | Income |
| job | Profession |
| last_online | Last online timestamp |
| location | Location of the user |
| offspring | Whether the user has children |
| orientation | Sexual orientation |
| pets | Pet preferences |
| religion | Religion or belief |
| sex | Gender |
| sign | Zodiac sign |
| smokes | Smoking habits |
| speaks | Languages spoken |
| status | Relationship status |

**Selected Features for Modeling:**

- `age`, `height`, `income`, `sex`, `kid`, `generation`, `body_type`, `diet_group`, `drinks_group`, `drugs`, `smokes_group`, `education_group`, `job_group`, `status`, `religion_group`

---

## Regression: Age Prediction

**Model Performance Metrics**

| Model | R² | RMSE | MAE |
|-------|----|------|-----|
| Gradient Boosting | 0.8512 | 3.5439 | 2.9232 |
| KNeighborsRegressor | 0.8442 | 3.6264 | 3.0123 |
| MLPRegressor | 0.8380 | 3.6978 | 3.0194 |
| XGBRegressor | 0.8336 | 3.7486 | 3.0173 |
| Ridge | 0.8312 | 3.7750 | 3.0921 |
| Linear | 0.8311 | 3.7760 | 3.0938 |
| SVR | 0.8024 | 4.0841 | 3.1440 |
| Lasso | 0.7146 | 4.9085 | 3.6757 |
| Decision Tree | 0.6956 | 5.0693 | 3.9877 |

- Gradient Boosting achieved the highest predictive accuracy with **R² ≈ 0.85**.  
- Deep learning models such as MLP also provided strong performance (**R² ≈ 0.80**).  
- Simpler models like Lasso, Decision Tree, and ElasticNet had lower performance.

**Insight:** Both classical machine learning and deep learning approaches can effectively predict age from profile features.

---

## Classification: Generation Prediction

**Model Performance Metrics**

| Model | Accuracy | Precision | Recall | F1 |
|-------|---------|----------|--------|----|
| GradientBoostingClassifier | 0.6737 | 0.6737 | 0.6737 | 0.6737 |
| LogisticRegression | 0.6653 | 0.6653 | 0.6653 | 0.6653 |
| AdaBoostClassifier | 0.6600 | 0.6600 | 0.6600 | 0.6600 |
| BernoulliNB | 0.6537 | 0.6537 | 0.6537 | 0.6537 |
| RandomForestClassifier | 0.6437 | 0.6437 | 0.6437 | 0.6437 |
| KNeighborsClassifier | 0.6227 | 0.6227 | 0.6227 | 0.6227 |
| DecisionTreeClassifier | 0.5707 | 0.5707 | 0.5707 | 0.5707 |

- Age was intentionally excluded to prevent data leakage.  
- Gradient Boosting and Logistic Regression performed best (**≈67% accuracy**).  
- The results show that generational prediction is possible using lifestyle, demographic, and behavioral features, even without age.

---

## Methodology

1. **Data Preprocessing**
   - Handled missing values.
   - Feature engineering on numerical and categorical variables.
   - One-hot encoding for categorical features.

2. **Regression Modeling**
   - Split data into training and testing sets.
   - Trained multiple models: Gradient Boosting, XGBoost, KNN, Ridge, Linear, SVR, MLPRegressor.
   - Evaluated using R², RMSE, and MAE.

3. **Classification Modeling**
   - Removed `age` from features.
   - Trained multiple classifiers: Gradient Boosting, Logistic Regression, AdaBoost, BernoulliNB, RandomForest, KNN, Decision Tree.
   - Evaluated using accuracy, precision, recall, and F1 score.

---

## Conclusion
This project successfully applied both **regression** and **classification** techniques to OKCupid user profiles:

- Gradient Boosting emerged as the best-performing model for both age prediction and generation classification.  
- Deep learning models also achieved high accuracy in age prediction, but tree-based models slightly outperformed them.  
- The classification task demonstrated that generational prediction is feasible without age data, highlighting the potential of behavioral and demographic features.

**Key Takeaways:**  
- Proper feature selection and preprocessing are critical for high predictive performance.  
- Ensemble methods like Gradient Boosting provide consistent and robust results.  
- Age prediction is more straightforward than generational classification, which is inherently more ambiguous without direct age information.
