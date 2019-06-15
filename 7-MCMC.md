

The number of busy lines in a trunk group (Erlang system) is given by a truncated Poisson distribution

Generate values from this distribution by applying the Metropolis-Hastings algorithm, verify with a chi-square test. You can use the parameter values from exercise 4.

When do chi-square test, use counts instead of probabilities.

i: can be the number of customer 1
j: can be the number of customer 2

## Questions

1. when multiple state variables, how to choose the j
2. conditional probabilities


# 1,  Array the 2-D Irregular Sample Space for 8-Direction Random Walk

The algorithm is shared in [edxu96/RandomWalk2dim.m](https://gist.github.com/edxu96/a506b784d1a8864a188a8aa3ce49cc4d).

Get the sample space in to list:

```matlab
function [cellSampleSpace] = getCellSampleSpace2dim(vecData1, vecData2, n1, n2, funcLogic)
    cellSampleSpace = {};
    for i = 1:n1
        for j = 1:n2
            if funcLogic(vecData1(i), vecData2(j))
                cellSampleSpace{end + 1} = [vecData1(i), vecData2(j)];
            end
        end
    end
    cellSampleSpace = cellSampleSpace(randperm(length(cellSampleSpace)));
end
```

Array the sample space by `nRow`:

```matlab
function [cellArraySSpace] = arrangeSampleSpace2dim(cellSampleSpace, nRow)
    nCol = length(cellSampleSpace) / nRow;
    if mod(nCol, 1) ~= 0
        error("nRow is impossible!!!")
    end
    cellArraySSpace = {};
    k = 1;
    for i = 1:nRow
        for j = 1:nCol
            cellArraySSpace(i, j) = cellSampleSpace(k);
            k = k + 1;
        end
    end
end
```

8-Direction random walk on the originally irregular sample space

```matlab
function [vecCandidate] = loopRandWalk2Dim(cellArraySSpace, vecPre)
    [m, n] = size(cellArraySSpace);
    % Find where vecPre is
    where = 1;
    while ~isequal(cellArraySSpace{where}, vecPre)
        where = where + 1;
    end
    [x, y] = returnPosition(where, m, n);
    % disp(x)
    % disp(y)
    if cellArraySSpace{x, y} ~= cellArraySSpace{where}
        error("Error when trying to find where the x is.")
    end
    % Random Walk
    x = loopRandWalk(x, m, 1);
    y = loopRandWalk(y, n, 1);
    % disp(x)
    % disp(y)
    vecCandidate = [cellArraySSpace{x, y}];
end
```

```matlab
function [sState] = test()
    m = 10;
    nRow = 6;
    nSample = 100000;
    vecData1 = [0:1:m];
    vecData2 = [0:1:m];
    n1 = length(vecData1);
    n2 = length(vecData2);
    funcLogic = @(data1, data2) ((0 <= data1 + data2) & (data1 + data2 <= m));
    % Get `cellArraySSpace`
    cellSampleSpace = getCellSampleSpace2dim(vecData1, vecData2, n1, n2, funcLogic);
    cellArraySSpace = arrangeSampleSpace2dim(cellSampleSpace, nRow)
    % Simulation
    sState(1).x = cellArraySSpace{randi(length(cellArraySSpace))};
    for i = 2:nSample
        sState(i).x = loopRandWalk2Dim(cellArraySSpace, sState(i - 1).x);
    end
end
```
