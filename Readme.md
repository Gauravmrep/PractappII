# Practical-Application 2---What Drives the price of a car
 
https://github.com/Gauravmrep/PractappII/blob/main/prompt_II.ipynb


## Overview
In this assigenment we are exploring a datta set on 426K used cars. The objective is to understand what factors make a car more or less expensive. Based on the outcome we should be able to determine what factors will help determine price of the car.

## How will this help the Dealership
The Car dealerships goal always is to keep selling the cars sitting on their lot with higher the price. THis model will help them understand that what cars sell at a bettetr price and eventtually we can evolve this model to more lileklhhood of selling cars with certain features. 

Using the past selling data we can determrine what sort of combinations in a car will drive thhe selling price.

## Cleaning the data
IT is always important to review teh raw data and make sure we have all relevant componenets available to analyze the data. Itis importtant to ask:
1. Is any data elemnt missing?
2. Do we have outliers that will incorrrectly drive the prediction?
3. Do we have elements that will not at all continute towards the model.
4. Is there coliniarity?

In the EDA process we ended up removing unwanted features such as ID, VIn number, model etc, that would not conttinute towards teh model. We eitgher drropped columns that had too many missing values or we filled them with uncategorized data. 

## Model and Insights
Post cleaning and setting up the data, An in depth analysis was conducted to answer the business question, what drives tthe price of the car ?
Notebook is available at : 

"" 
We tested:
1. Simple Linear regression
2. Lasso regression witth plynomial degree
3. Ridge regression witth polynomial degree

I orginially created a gridsearch with 5 fold cross validation, but my computer could not handle it. Also , i was nott able to figure out how to get coeffciants from each model extracted, so i simplified the model as above.

Ridge polynomial was the best model in terms of lowest RMSE.


