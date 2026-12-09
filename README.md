# NovaGen Reearch Labs - Health-Risk-Classification
A supervised machine learning project that classifies individuals as healthy or unhealthy (high health risk), using clinical, physiological, and lifestyle data from 9,800 participants.

## Objective: 
Support NovaGen Research Labs in selecting eligible participants for clinical trials and grouping the population for risk-based outcome comparisons. 

##Dataset:
**Source File:** [24_novagen.csv](./24_novagen.csv)
**Scale:** 9,800 unique volunteer health records collected across observational studies (independent rows with no duplicates to avoid sampling bias)
**Features:** numerical and categorical health indicators covering physiological measurements, lifestyle factors, and medical history attributes.

## Models Evaluated:
- **Logistic Regression**(Linear Model)
- **K-Nearest-Neighbors**(Distance-Based)
- **Random Forest Classifier**(Bagging Ensemble)
- **Gradient Boosting Classifier**(Boosting Ensemble)
- **Voting Classifier**(Meta Ensemble)

## Result:
 **Gradient Boosting classifier** performed best with **90.7% recall**, making it the recommended model for risk screening.
 (Since, missing high-risk individuals carries serious clinical consequences. Hence, **Recall** was prioritized alongside **Accuracy**.) 
