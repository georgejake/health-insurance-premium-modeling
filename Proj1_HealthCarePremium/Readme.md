## Conda Packages
    - conda activate aiml-env
    - conda install conda-forge::openpyxl
## Stages in ML Project
    - Requirements [SOW,Stake holder discussion etc]
    - Data Collection [Data already provided by a 3rd party in excel format]
    - Data Preparation
    - EDA
    - Feature Engineering
    - Model selection & training
    - Model evaluation (Error Analysis - this is critical step)
    - Model fine tuning
    - Model deployment
    - Monitoring & Feedback
#### Data Preparation & EDA Part 1
    - Renaming column names to python standards
    - checked of null values in columns, as the count is very low ,we decided to drop null values
    - checked for duplicates. There were no duplicates ,but still we have code to drop the "duplicated" values
    - Quality of data is checked (first we go with numerical columns)
        - start with df.describe()
            - For e.g Age having a value of 356
            - Number of dependents as negative
#### Data Preparation & EDA Part 2
    - Histogram for all numeric columns (to get a feel of skewness of data)
    - Scatter plot for premium amount
    - Moving to categorical columns ,take unique values and cleanse data
    - Univariate analysis (single variable)
    - Bivariate analysis (comparison between 2 variables)
#### Feature Engineering
    - medical_history column has multiple diseases separated by & (analyzed and found that there is only 1 &)
    - we need to split it and assign right risk values as provided by the firm
    - normalize the values (min-max scalar)
    - To DO (completed)
        - insurance_plan,income_level[ordinal values]
        - one hot encoding for remaining columns
        - drop unwanted columns
        - correlation matirx/heat map and vif (variance inflation factor)
#### Model selection & training
    - train,test split
    - create linear regression model
        - score model (R score)
        - get intercept/coeff (model_lr.intercept_/model_lr.coeff_)
        - all other models give feature_importance. But for linear regression it is coeff_
        - convert this to a pandas data frame array with 
            - row index as column names 
            - columns name as 'Coefficients'
            - value of  coefficients under this column
            - sort by coefficients
            - plot a bar chart to visualize importance of each feature in derived model
    - Try Ridge/Lass and check R score
    - Try XGBoost
    - Concluded that XGBoost is best model
        - try gridsearchcv/randomizedsearchcv (TO DO)
        - try feature_importance for this model (it slightly differs and dificult to explain as in Linear Regression model ;because it is a tree model)
#### Model evaluation (Error Analysis)
    - It is a myth that just considering R2 score is not good enough to evaluate MODEL
    - Error Analysis (very important topic)
        - Calculate y_pred for all x_test
        - Calcuate residuals = y_pred-y_test
        - Calcuate residuals_pct = (residuals/y_test) * 100
        - create a data frame(results_df) with below columns
            - actual
            - y_pred
            - residual
            - residual_pct
        - create a histplot on above dataframe on the residual_pct
            - this will give count of residual_pct
            - maximum count will be between -10 to 10 but there is some count on residual_pct 80 ==> This implies the predicted value is off by 80%
        - Discussed with business and they told that the residual_pct cannot be greater than 10
        - take the count of values results_df where residual_pct > 10 [here we have to take abs value ,a prediction off by 10 or -10 is an error]
        - copy the values which are having residual_pct > 10 into separate df (extreme_results_df)
        - Look at the shape w.r.t to results_df and we can see around 30% values have a variance of 10%
        - Actual ERROR ANALYSIS starts
            - we need to find how this error creeped in OR what is causing the model to be off by more than 10% for some records
            - as a first step ,we need to find rows from original test data set corresponding to rows which are having residual_pct > 10[or off by 50]
            - use loc function for above (this datafram is called extreme_errors_df)
            - there is a challenge here ,the X_test/Y_test & X_train/Y_train are all scaled data sets; we may not be able to see actual values
            - We plot a histplot of both orignal and extreme_errors_df on say 1 column(feature) ,income_in_lakhs
                - if distribution of original v/s extreme_errors_df is same (i.e count of records over an income range) looks similar ,then we are not seeing issue with this feature. Will have to try new feature
                - plot this histplot of orignal v/s extreme_errors_df for all features (using loop)
                - with this you will find that extreme_errors_df are more in lower age group (age is the feature which is causing issue)
                - reverse scale and find the actual range of age where errors are more
#### Model Fine Tuning (Model Segmentation)
    - Based on error analysis we found that the model we developed is not performing well for age < 25 (lower age group)
    - What is the way forward
        - Approach 1(Model Segmentation)
            - one model for age < 25 and and another model for age > 25 ,but with this approach also we are not able to improve model's score for age < 25
        -Approach 2 (Request for more data)
            - Team requests for additional 3 features (but we get only one of the features ,Genetical Risk)
                - Genetical Factor
                - Lifestyle
                - Past Insurance Claims
                - Split the data set with age < 25 ,create just LR model and do the error analysis - it proved to be very good
                    - hence XG Boost model for all age > 25 and LR model with Genetical Factor for age < 25
#### Model deployment
    - joblib to export model and scaler
    - use streamlit to develop UI and deploy to streamlit cloud
            
        
