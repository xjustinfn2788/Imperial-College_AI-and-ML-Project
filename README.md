# Imperial-College--Credit Card Fraud Detection

**1. Project overview**

This capstone project uses the Kaggle Playground Series — Season 6, Episode 11 dataset to predict whether a credit card transaction is fraudulent. The target is is_fraud, where 0 represents a legitimate transaction and 1 represents fraud. This README describes the planned workflow; analysis and model results are pending.

**2. Problem statement and objectives**

The objective is to identify fraudulent transactions while limiting false alarms affecting legitimate customers. The project will investigate transaction characteristics, prepare the data, apply techniques covered so far and evaluate performance on unseen observations. Success will depend on reproducible validation and a clear explanation of limitations, alongside predictive performance.

**3. Dataset**

The competition provides synthetic transaction data, with labelled training records for development and unlabelled test records for final predictions. The files are available on the competition Data page. Loading the files will confirm their dimensions, feature names, data types and fraud prevalence; identifiers will be preserved for matching predictions but excluded from the initial predictors.

**4. Exploratory data analysis**

I will inspect the data using pandas methods such as .head(), .info(), .describe() and .value_counts(). The analysis will examine fraud prevalence, missing values, duplicate records, numerical distributions and categorical frequencies. Charts and grouped summaries will explore associations between features and fraud without treating these associations as evidence of causation.

**5. Data cleaning and preprocessing**

I will investigate invalid values and duplicate records, impute missing numerical values using training-set medians and represent missing categorical values as an explicit category. Categorical variables will be encoded, and numerical scaling will be applied where appropriate. Extreme observations will be investigated rather than automatically removed, because unusual transactions may carry useful fraud signals.

**6. Feature engineerin**g

I will assess available transaction information, including amounts, frequency, merchant characteristics and security indicators where present. Candidate transformations include log-transformed non-negative amounts and interactions between transaction amount and frequency. Each new feature must be available at prediction time and demonstrate a validation benefit; features derived from future events or the fraud outcome will be excluded.

**7. Validation strategy**

I will reserve 20% of the labelled data as a stratified holdout set and use five-fold stratified cross-validation on the remaining 80% to compare approaches. Stratification will maintain approximately the same fraud proportion across splits, and mean scores with their standard deviations will describe performance and consistency. If meaningful timestamps or repeated customer identifiers are available, I will assess whether chronological or grouped splits are needed instead.

**8. Handling class imbalance**

I will measure the class distribution before deciding whether oversampling is needed. If fraud is underrepresented, I will compare the original training distribution with random oversampling of fraud cases, recognising that repeated observations can increase overfitting. Oversampling will occur only within training folds, while validation and holdout sets will retain their original distributions.

**9. Model approach**

To stay within the techniques covered so far, I will use linear regression as an educational baseline, treating is_fraud as a numerical outcome of 0 or 1. Its output will be treated as a prediction score rather than a calibrated probability, because values may fall outside the range from 0 to 1. I will compare performance with and without oversampling using stratified k-fold cross-validation, while acknowledging that a dedicated classification model would be a more appropriate future extension.

**10. Performance evaluation**

ROC-AUC will be the primary ranking metric, matching the competition's evaluation criterion; it can be calculated from continuous prediction scores. Precision, recall, F1-score and a confusion matrix will explain the effect of converting scores into fraud flags using a threshold selected on development data. Accuracy will be secondary because it can be misleading when fraud is rare, and the holdout set will be evaluated only after the approach and threshold are fixed.

**11. Preventing data leakage**

All learned preprocessing, including imputation, scaling and encoding, will be fitted using only the training portion of each fold. Oversampling and any feature-selection decisions will also remain within model development, and the holdout set will not guide model choices. This separation prevents validation information from influencing training and producing overly optimistic results.

**12. Interpretation and error analysis**

I will review linear regression coefficients with attention to feature scaling, encoding and correlations, and examine both missed fraud and incorrectly flagged legitimate transactions. This analysis will explain which patterns the baseline captures and where it struggles. Coefficients will be interpreted as model associations rather than causal effects or proof that a transaction is fraudulent.

**13. Results and deliverables**

Results are pending and will be added after the experiments, including cross-validation ROC-AUC and variability, final holdout metrics and the effect of oversampling. Planned deliverables are an analysis notebook, reproducible preprocessing and modelling code, evaluation figures and a saved fitted model. Any competition-format CSV will contain id and is_fraud; because linear regression does not guarantee valid probabilities, any clipping to the range from 0 to 1 will be documented and evaluated, without claiming that clipping calibrates probabilities.

**14. Tools and reproducibility**

The project will use Python, pandas and NumPy for data preparation, Matplotlib or seaborn for visualisation, scikit-learn for linear regression and validation, and imbalanced-learn for oversampling. Random seeds, package versions, preprocessing choices and experiment settings will be recorded so the work can be repeated. These are planned dependencies; executable project code has not yet been implemented.

**15. Limitations and future work**

Synthetic data may not reproduce real transaction behaviour, and random splits may not represent future fraud patterns. Linear regression also has important limitations for binary outcomes and valid probability estimation, so this project is an introductory baseline rather than a deployment-ready fraud system. Future work, once covered in the course, could introduce classification models, probability calibration, cost-sensitive evaluation and monitoring for changes in fraud patterns.
