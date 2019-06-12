

- Estimate the integral by simulation (the crude Monte Carlo estimator). Use eg. an estimator based on 100 samples and present the result as the point estimator and a confidence interval.
- Estimate the integral using antithetic variables, with comparable computer ressources.


##

```
Func for Length Arrival Interval: exp.
Func for Serve Time: exp.
Simulation: mean(prob that the customer gets blocked) = 0.121580.
Simulation: var(prob that the customer gets blocked) = 0.000027.
Analysis: prob that the customer gets blocked = 0.121661.
```

```
Func for Length Arrival Interval: control.
Func for Serve Time: control.
Simulation: mean(prob that the customer gets blocked) = 0.123530.
Simulation: var(prob that the customer gets blocked) = 0.000018.
Analysis: prob that the customer gets blocked = 0.121661.
```
