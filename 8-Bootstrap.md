
- A technique for estimating the variance (etc) of an estimator
- Based on sampling from the empirical distribution.
- Non-parametric technique

we don't want want to assume anything specific about F

# Exercise 8

Write a subroutine that takes as input a “data” vector of observed values, and which outputs the median as well as the bootstrap estimate of the variance of the median, based on `r = 100` bootstrap replicates.

Test the method: Simulate `n = 200` Pareto distributed random variates with `beta = 1` and `k = 1.05`. Compute the mean, the median, and the bootstrap estimate of the variance of the sample median.

Compare the precision of the estimated median with the precision of the estimated mean.

```
#### 1, Generate Observations ##################################################
Simulation of Pareto Distribution, with beta = 1.000000, and k = 2.050000.
Expect = 1.924059, theoretically = 1.952381.
Variance = 10.999393, theoretically = 37.188209.
#### 2, Bootstrap Data Sets ####################################################
#### 3, Analyze the Result #####################################################
mean(vecMedian) = 1.398164, var(vecMedian) = 0.000057.
mean(vecExpect) = 1.926458, var(vecExpect) = 0.000387.
#### End #######################################################################
```
