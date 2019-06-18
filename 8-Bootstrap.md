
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
    k = 2.050000 ;
    nObs = 1000000.000000 ;
--------------------------------------------------------------------------------
Analysis of Simulated Pareto Distribution:
    mean = 1.959579 ;
    median = 1.402287 ;
    var = 63.157837 ;
    ub = 1.975155 ;
    lb = 1.944003 ;
--------------------------------------------------------------------------------
Boostrap:
    nSet = 100 ;
    timeElapsed = 3.496298 ;
Analysis of vecMean:
    mean = 1.959206 ;
    variance = 0.000066 ;
    ub = 1.960822 ;
    lb = 1.957591 ;
Analysis of vecMedian:
    mean = 1.402165 ;
    variance = 0.000000 ;
    ub = 1.402293 ;
    lb = 1.402036 ;
Analysis of vecVar:
    mean = 64.122443 ;
    variance = 2920.658019 ;
    ub = 74.845769 ;
    lb = 53.399117 ;
--------------------------------------------------------------------------------
Theoretically:
    mean = 1.952381 ;
    median = 1.402310 ;
    var = 37.188209 ;
--------------------------------------------------------------------------------
```

## Notes

- A technique for estimating the variance (etc) of an estimator
- Based on sampling from the empirical distribution.
- Non-parametric technique

we don't want want to assume anything specific about F
