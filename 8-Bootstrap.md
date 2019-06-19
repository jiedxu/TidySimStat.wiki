
## Exercise 8: Bootstrap to Analyze Pareto Simulation

Write a subroutine that takes as input a “data” vector of observed values, and which outputs the median as well as the bootstrap estimate of the variance of the median, based on `r = 100` bootstrap replicates.

Test the method: Simulate `n = 200` Pareto distributed random variates with `beta = 1` and `k = 1.05`. Compute the mean, the median, and the bootstrap estimate of the variance of the sample median.

Compare the precision of the estimated median with the precision of the estimated mean.

```
--------------------------------------------------------------------------------
Exercise 8: Bootstrap
--------------------------------------------------------------------------------
Set Parameters:
    beta = 1.000000 ;
    k = 1.050000 ;
    nObs = 200 ;
--------------------------------------------------------------------------------
Analysis of Simulated Pareto Distribution:
    mean = 5.096183 ;
    median = 1.862766 ;
    variance = 172.119351 ;
    ub of mean = 29.096227 ;
    lb of mean = -18.903861 ;
--------------------------------------------------------------------------------
Boostrap:
    nSet = 100 ;
    timeElapsed = 0.025411 ;
Analysis of vecMean from boostrap:
    mean = 5.182998 ;
    variance = 0.874796 ;
    ub of mean = 5.356576 ;
    lb of mean = 5.009419 ;
Analysis of vecMedian from boostrap:
    mean = 1.884051 ;
    variance = 0.016174 ;
    ub of mean = 1.887261 ;
    lb of mean = 1.880842 ;
Analysis of vecVar from boostrap:
    mean = 177.895556 ;
    variance = 9159.991066 ;
    ub of variance = 64682366.967646 ;
    lb of variance = 113229496.819251 ;
--------------------------------------------------------------------------------
Theoretically:
    mean = 21.000000 ;
    median = 1.935064 ;
    We cannot get theoretical value for variance ;
--------------------------------------------------------------------------------
```

## Notes

- A technique for estimating the variance (etc) of an estimator
- Based on sampling from the empirical distribution.
- Non-parametric technique

we don't want want to assume anything specific about F
