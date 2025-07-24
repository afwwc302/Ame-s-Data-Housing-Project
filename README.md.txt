1.Data set Description:
NAME: AmesHousing.txt
TYPE: Population
SIZE: 2930 observations, 82 variables
ARTICLE TITLE: Ames Iowa: Alternative to the Boston Housing
Data Set
DESCRIPTIVE ABSTRACT: Data set contains information from
the Ames Assessor’s Office used in computing assessed
values for individual residential properties sold in Ames,
IA from 2006 to 2010.
For more information on the Data look at the
Data.dictionary.


2.Data Dictionary:
Please look at the data Dictionary file for a brief
introduction to the data set.


3. Cleaning Data:
 Missing values:
 In Categorical columns: Null values are replaced by word
“none”.
 In Numeric columns: Null values are replaced by median of
that column.
 Dropped Columns:
 Pool QC', 'Misc Feature','Mas Vnr Type’ are dropped .
Because more than half of their entries are missed.
    
4. EDA:
- looked at distribution of all features through bar plot
- Correlation of all features are being observed through
correlation matrix and Heat map.
- looks at the distribution of Target Variable and
predicted Target Variable distributions


5. Modeling:
ridge_pipeline: ridge Model
 lasso_pipeline: Lasso Model
 linear_pipeline: Linear Regression
 Model Evaluation
 Best Estimator
 Best score
 Predicated Target column Distributions
 Scatter plots of target variable vs predicted target
variables
Acknowledgement: As a beginner in this area, I used many
resources such as books, lectures, labs and of course AI a
tools especially in coding part. But, Nothing was directly
copied from any of the resources. Without such resources
and the help of the instructor , I would not be able to do
the project.