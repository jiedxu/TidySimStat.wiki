
## 1,  Variance-Reduction Techniques

### 1.3,  The Use of Control Variate

### 1.4,  Stratified Sampling Estimator

```matlab
vecU = zeros(nSample);
matU = rand(nSample, 10);
for i = 1:length(matU(:, 1))
    w_i = 0;
    for j = 1:10
        w_i = w_i + exp((j - 1 + matU(i, j)) / 10);
    end
    vecU(i) = w_i / 10;
end
funcSim = @(w) w;
```

## 2,  Calculate a Simple Integral using Variance-Reduction Techniques

```matlab
nSample = 10000;
```

|   Method   |  Result  |   Mean   | Variance | Elapsed Time |
|:----------:|:--------:|:--------:|:--------:|:------------:|
|   crude    |    -     | 1.717601 | 0.241637 |  0.005231 s  |
| antithetic |    -     | 1.718359 | 0.003921 |  0.004482 s  |
|  control   |    -     | 1.716862 | 0.003966 |  0.163790 s  |
| stratified |    -     | 1.718170 | 0.000265 |  0.013355 s  |
| analytical | 1.718281 |    -     |    -     |      -       |

## 3,  Use Control Variates in Exercise 4

```matlab
nServer = 10;
nCustomer = 12000;
nSim = 100;
nStable = 2000;
clockSimZero = 0;
```

|           Method           |   Mean   | Variance | Lower Bound | Upper Bound | Elapsed Time |
|:--------------------------:|:--------:|:--------:|:-----------:|:-----------:|:------------:|
|          exp/exp           | 0.121679 | 0.000040 |  0.121930   |  0.121428   | 23.269757 s  |
|     analytical result      | 0.121661 |    -     |      -      |      -      |      -       |
| exp/exp + control variates | 0.121705 | 0.000025 |  0.121905   |  0.121504   |      -       |


importance sampling
