
- A technique for estimating the variance (etc) of an estimator
- Based on sampling from the empirical distribution.
- Non-parametric technique

we don't want want to assume anything specific about F

# Exercise 8

Write a subroutine that takes as input a “data” vector of observed values, and which outputs the median as well as the bootstrap estimate of the variance of the median, based on `r = 100` bootstrap replicates.

Test the method: Simulate `n = 200` Pareto distributed random variates with `beta = 1` and `k = 1.05`. Compute the mean, the median, and the bootstrap estimate of the variance of the sample median.

Compare the precision of the estimated median with the precision of the estimated mean.

```
#### 1, Set Parameters #########################################################
beta = 1.000000, k = 2.050000, nSet = 100.000000, nObs = 10000.000000.
#### 2, Generate Observations ##################################################
mean(vecXx) = 1.969880.
median(vecXx) = 1.386831.
var(vecXx) = 20.051294.
#### 3, Bootstrap Data Sets ####################################################
#### 4, Analyze the Result #####################################################
mean(vecMedian) = 1.387825, var(vecMedian) = 0.000032.
mean(vecMean) = 1.980325, var(vecMean) = 0.001982.
mean(vecVar) = 21.720823, var(vecVar) = 60.436345.
Theoretically, mean = 1.952381, var = 37.188209.
#### End #######################################################################
```
