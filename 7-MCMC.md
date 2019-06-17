

The number of busy lines in a trunk group (Erlang system) is given by a truncated Poisson distribution

Generate values from this distribution by applying the Metropolis-Hastings algorithm, verify with a chi-square test. You can use the parameter values from exercise 4.

When do chi-square test, use counts instead of probabilities.

i: can be the number of customer 1
j: can be the number of customer 2

## Questions

1. when multiple state variables, how to choose the j
2. conditional probabilities


## 1,  Array the 2-D Irregular Sample Space for 8-Direction Random Walk

The algorithm and analysis is shared in [edxu96/RandomWalk2dim.m](https://gist.github.com/edxu96/a506b784d1a8864a188a8aa3ce49cc4d).

## 2,  Parameters in Annealing Simulation

| series | startPosition | tempMax | nSample | coefDecay | costResult | timeElapse | ratioAccept | fig |
|:------:|:-------------:|:-------:|:-------:|:---------:|:----------:|:----------:|:-----------:|:---:|
|   1    |       1       |    1    | 100000  |    0.5    |    1585    |   2.6172   |  0.000140   |     |
|   2    |       1       |   100   | 100000  |    0.5    |    1505    |   2.6622   |  0.005970   |  2  | 
|   3    |       1       |   100   | 1000000 |    0.5    |    1226    |  25.4295   |  0.000609   |     |

![]()

### Questions

1. Should we remember the optimal value?
2. The decreasing rate annealing temperature should not be too fast.
