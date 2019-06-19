
## 1,  Variance-Reduction Techniques


## 2,  Exercise 5: Calculate a Simple Integral using Variance-Reduction Techniques

Estimate the integral by simulation. Present the point estimator and confidence interval.

|   Method    | nSample |    Mean    | Variance | Lower Bound | Upper Bound | Elapsed Time |
|:-----------:|:-------:|:----------:|:--------:|:-----------:|:-----------:|:------------:|
|    crude    |  10000  |  1.722460  | 0.244188 |  1.712773   |  1.732146   |  0.011881 s  |
| antithetic  |  10000  |  1.718064  | 0.003885 |  1.716842   |  1.719286   |  0.005309 s  |
|   control   |  10000  |  1.717911  | 0.003901 |  1.716687   |  1.719136   |  0.007101 s  |
| stratified  |  10000  |  1.718110  | 0.000263 |  1.718428   |  1.717792   |  0.008605 s  |
| theoretical |    -    | (1.718282) | 0.242036 |      -      |      -      |      -       |

## 3,  Use Control Variates in Exercise 4

|        Method        |   Mean   | Variance | Lower Bound | Upper Bound | Elapsed Time |
|:--------------------:|:--------:|:--------:|:-----------:|:-----------:|:------------:|
|       exp/exp        | 0.121679 | 0.000040 |  0.121428   |  0.121930   | 23.269757 s  |
|  analytical result   | 0.121661 |    -     |      -      |      -      |      -       |
| e/e control variates | 0.121705 | 0.000025 |  0.121504   |  0.121905   |      -       |


importance sampling
