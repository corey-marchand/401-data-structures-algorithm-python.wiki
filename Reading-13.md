# Linear Regression 

## Scikit Learn
* In this section I am going to fit a linear regression model and predict the Boston housing prices. I will use the least squares method as the way to estimate the coefficients.
* Y = boston housing price(also called “target” data in Python)

 and

* X = all the other features (or independent variables)
* First, I am going to import linear regression from sci-kit learn module. Then I am going to drop the price column as I want only the parameters as my X values. I am going to store linear regression object in a variable called lm.
* If you want to look inside the linear regression object, you can do so by typing LinearRegression. and the press <tab> key. This will give a list of functions available inside linear regression object.

## Fitting a Linear Model
* I am going to use all 13 parameters to fit a linear regression model. Two other parameters that you can pass to linear regression object are fit_intercept and normalize.
* In [20]: lm.fit(X, bos.PRICE)
* Out[20]: LinearRegression(copy_X=True, fit_intercept=True, normalize=False)
* I am going to print the intercept and number of coefficients.

