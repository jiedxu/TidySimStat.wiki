
## 1,  Exercise 4.1: Blocking System with Poisson Process

Write a discrete event simulation program for a blocking system:

- a system with `nServer` service units (servers) and no waiting room.
- The arrival process is modeled as a Poisson process. `mu`
- Choose first the service time distribution as exponential. `lambda`
- Record the fraction of blocked customers `b`, which is the probability that a customer gets blocked (can't obtain service), and a confidence interval for this fraction.
- The program should take the offered traffic `offeredTraffic = lambda / mu` and `nServer` as input parameters `theta`.

The structure of the program:

```
setup.m
    | startSim.m
    | calErlangsFormula.m
test.m
./images
```

### 1.1,  Prototype 1

```matlab
nServer = 10;
nCustomer = 12000;
nSim = 100;
nStable = 2000;
clockSimZero = 0;
lambda = 8;
mu = 1;
```

|      Method       |   Mean   | Variance | Lower Bound | Upper Bound | Elapsed Time |
|:-----------------:|:--------:|:--------:|:-----------:|:-----------:|:------------:|
|     exp / exp     | 0.121679 | 0.000040 |  0.121428   |  0.121930   | 23.269757 s  |
| analytical result | 0.121661 |    -     |      -      |      -      |      -       |


## 2,  Exercise 4.2: Block Problem with other Renewal Processes

In the above example substitute the arrival process with a renewal process with

### 2.1,  Erlang distributed inter-arrival times.

The Erlang distribution should have a mean of 1.



### 2.2,  Hyper Exponential Inter-arrival times.

The parameters for the hyper exponential distribution should be:

```matlab
p1 = 0.8;
lambda1 = 0.8333;
p2 = 0.2;
lambda2 = 5.0;
```
###

Finally experiment with different service time distributions. Suggestions are constant service timeand Pareto distributed service times,for Pareto will k = 1.05 and k = 2.05 be interesting choices. It is recommended that the service time distribution has the same mean (8).

## 3,  Note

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
