
## 1,  Exercise 4: Discrete Event Simulation of Blocking System

|  Series  |   Inter-Arrival Time   |    Service Time    |   Mean   | Variance | Lower B  | Upper B  | Ela-Time |
|:--------:|:----------------------:|:------------------:|:--------:|:--------:|:--------:|:--------:|:--------:|
| Analysis |         exp(1)         |       exp(8)       | 0.121661 |    -     |    -     |    -     |    -     |
|    1     |         exp(1)         |       exp(8)       | 0.121679 | 0.000040 | 0.121428 | 0.121930 | 23.269 s |
|    2     |       Erlang(1)        |       exp(8)       | 1.000343 | 0.000020 | 1.000164 | 1.000523 | 39.241 s |
|    3     | he(0.8-0.833, 0.2-5.0) |       exp(8)       | 4.163967 | 0.002352 | 4.162038 | 4.165897 | 24.459 s |
|    4     |         exp(1)         |      cons(8)       | 0.999592 | 0.000081 | 0.999234 | 0.999951 | 16.072 s |
|    5     |         exp(1)         | Pareto(1.05, 0.38) | 1.001194 | 0.000071 | 1.000859 | 1.001529 | 17.601 s |
|    6     |         exp(1)         | Pareto(2.05, 4.10) | 0.998682 | 0.000109 | 0.998267 | 0.999098 | 19.684 s |

he: hyper-exponential distribution
Pareto: beta = 8 * (k - 1) / k

## 2,  Note

Renewal process is the sum of independent non-negative distribution, and Poisson process is the easiest renewal process.

Most of the time, Poisson distribution can do the job.

Alternative distributions for non-negative random variables:
- Hyper Exponential
- Erlang / Gamma
- Log Normal
- Pareto

Log normal and Pareto distribution is generally only treatable by simulation.

`thetaHat` estimator

If `mean(thetaHat) == theta`, `thetaHat` is central.

`lambda` arrival time

`mu` service time

offered traffic , and number of servers are the only two input parameters.

poisson process: sum of independently exponential distributed intervals.
