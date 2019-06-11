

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

---
## Exercise 4.1: Blocking System with Poisson Process

- Write a discrete event simulation program for a blocking system, i.e. a system with `nServer` service units (servers) and no waiting room.
- The arrival process is modeled as a Poisson process. `mu`
- Choose first the service time distribution as exponential. `lambda`
- Record the fraction of blocked customers `b`, which is the probability that a customer gets blocked (can't obtain service), and a confidence interval for this fraction.
- The program should take the offered traffic `offeredTraffic = lambda / mu` and `nServer` as input parameters `theta`.

The structure of the program:

```
setup.m
    | startSim.m
    | processPoisson.m
        | plotPdf.m
./images
```

### Prototype 1

mean service time = 8 time units, mean time between customers = 1 time unit (corresponding to an offered traffic of 8 erlang), 10 x 10.000 customers.

```matlab
nServer = 10;
nCustomer = 10000;
lambda = 1 / 8;
mu = 1;
seed = 1;
```



---
## Problems to be Solved

1. What is the meaning of N(t) in Poisson process?

The number of arrived customers?

The time of the next customer arrives is exponential distribution.

The event is the arrival of the next customer.

## Exercise 4.2: Block Problem with other Renewal Processes

In the above example substitute the arrival process with a renewal process with

1. Erlang distributed inter arrival times. The Erlang distribution should have a mean of 1.
2. Hyper exponential inter arrival times.

The parameters for the hyper exponential distribution should be:

```matlab
p1 = 0.8;
lambda1 = 0.8333;
p2 = 0.2;
lambda2 = 5.0;
```
