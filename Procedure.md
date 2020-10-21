# Introduction
- dataset: CERN Higgs boson
We will test 6 different methods to try to classify higgs boson events from noise in data from the CERN. The train dataset contains one target (represented by a character factor column with either 's' or 'b') and 30 features that are either discrete integers or continuous floats.

We will try to optimise 6 differents methods (function names), namely:
- Linear regression using gradient descent (least_squares_GD())
- Linear regression using stochastic gradient descent (least_squares_SGD())
- Least squares regression using normal equations (least_squares())
- Ridge regression using normal equations (ridge_regression())
- Logistic regression using stochastic gradient descent (logistic_regression())
- Regularised logistic regression (reg_logistic_regression())

For this we will use the following steps to try to optimise these function:


# 1. Data loading and cleaning

- Replacing predictions s and b's by 0s and 1s
- Replacing -999 values corresponding to NAs by the mean of the column


# 2. Cross validation datasets

- We will generate seeds to create ten different train/test cross validations datasets from the train.csv file, with a CV ratio of 0.8 (resulting in a 200'000 data points training and 50'000 data points testing set). For all the subsequent optimisations, we will use these ten datasets iteratively to get an accurate value for the different metrics we will investigate. 


# 3. Grid search for parameters optimisation

- Many parameters could be optimised, we chose to only focus on step-sizes (gamma), penalisation factors (lambda) and inital weights (initial_w).
- For each parameter, we will generate a log-scale vector of values in order to search for an optimal value within this grid. For each combination of parameters, we will run the ten different CV datasets and average the prediction metrics.


# 4. Metrics to assess the performance of the models
- We will compute the loss of the model but also other binary classification problems standard metrics, namely: acccuracy, precision, recall and F1 score.
- To visualise how well our models performed in the optimisation grid, we will plot heatmaps of averaged values.


# 5. Models comparison
- As we used the exact same datasets, we will be able to compare the different methods and select the one yielding the best accuracy for the test.csv dataset.