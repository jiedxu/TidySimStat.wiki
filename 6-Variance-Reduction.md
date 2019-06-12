

- Estimate the integral by simulation (the crude Monte Carlo estimator). Use eg. an estimator based on 100 samples and present the result as the point estimator and a confidence interval.
- Estimate the integral using antithetic variables, with comparable computer resources.

## Calculate Integral using Variance-Reduction Techniques

```matlab
nSample = 10000;
```

|   Method   |  Result  |   Mean   | Variance | Elapsed Time |
|:----------:|:--------:|:--------:|:--------:|:------------:|
|   crude    |    -     | 1.717601 | 0.241637 |  0.005231 s  |
| antithetic |    -     | 1.718359 | 0.003921 |  0.004482 s  |
|  control   |    -     | 1.716862 | 0.003966 |  0.163790 s  |
| stratified | 1.719271 |    -     |    -     |  0.011602 s  |
| analytical | 1.718281 |    -     |    -     |      -       |

## Use Control Variates in Exercise 4

```matlab
nServer = 10;
nCustomer = 10000;
numSim = 100;
clockSimZero = 0;
```

|           Method           |   Mean   | Variance | Lower Bound | Upper Bound | Elapsed Time |
|:--------------------------:|:--------:|:--------:|:-----------:|:-----------:|:------------:|
|          exp/exp           | 0.121129 | 0.000044 |  0.121129   |  0.121129   | 22.845484 s  |
|     analytical result      | 0.121661 |    -     |      -      |      -      |      -       |
| exp/exp + control variates | 0.120944 | 0.000025 |  0.120944   |  0.120944   |      -       |
