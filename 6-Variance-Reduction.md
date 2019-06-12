

- Estimate the integral by simulation (the crude Monte Carlo estimator). Use eg. an estimator based on 100 samples and present the result as the point estimator and a confidence interval.
- Estimate the integral using antithetic variables, with comparable computer resources.

## Calculate Integral using Variance-Reduction Techniques

|   Method    |  Result  |   Mean   | Variance | Elapsed Time |
|:-----------:|:--------:|:--------:|:--------:|:------------:|
| exponential |    -     | 1.715828 | 0.002817 |  0.079584 s  |
| antithetic  |    -     | 1.717498 | 0.000044 |  0.007825 s  |
|   control   |    -     | 1.718323 | 0.000038 |  0.005534 s  |
| stratified  | 1.719271 |    -     |    -     |  0.011602 s  |
| analytical  | 1.718281 |    -     |    -     |      -       |

## Use Control Variates in Exercise 4

|      Method       |   Mean   | Variance | Elapsed Time |
|:-----------------:|:--------:|:--------:|:------------:|
| exp distributions | 0.121580 | 0.000027 |   2.126267   | 
| analytical result | 0.121661 |    -     |      -       |
