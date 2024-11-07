To perform the tuning and obtain reproducible results, open the **Parameter space exploration/Simulation/** project folder with Visual Studio, compile and run, after setting the input parameters accordingly.

### Program.cs

Initial population $N_0$ range setting:

```
const int START_START_POPULATION = 1;
const int END_START_POPULATION = 51;
const int STEP_START_POPULATION = 2;
```

Crowding coefficient $c$ range setting:
```
const decimal START_CROWDING_COEFFICIENT = 0.00001M;
const decimal END_CROWDING_COEFFICIENT = 0.0001M;
const decimal STEP_CROWDING_COEFFICIENT = 0.00001M;
```
Reproduction probability $R$ (and Death probability $D$) range setting:
```
const decimal START_REPRODUCTION_PROBABILITY = 0.05M;
const decimal END_REPRODUCTION_PROBABILITY = 1M;
const decimal STEP_REPRODUCTION_PROBABILITY = 0.05M;
```
General settings, including discrete growth rate ($r$) equal to $R-D$:
```
static int NSIMULATIONS = 100;  
static int ITERATIONS = 500;
static decimal R_D = 0.05M;
```

A **data.txt** file, containing the parameters' setting on the first 9 rows and the corresponding data points (4 parameters + 500 iteration means) for each setting (row) in the following rows, is the tuning output (that can be also found in the **Parameter space exploration/Output Analysis/** directory). The tuning output is analyzed by the **Parameter space exploration/Output Analysis/tuning.m** main Matlab file, with the following ordered list of function calls:

1. getTuningOutput.m
2. miniBootstrap.m
3. getParamPlots.m


> [!NOTE]  
> The output test (**data.txt**) is too large and cannot be uploaded to Github: it was uploaded with Github LFS. This service has strict limitations on the number of times files can be downloaded per month, regardless of the number of users. It is therefore possible that you may encounter difficulties in downloading this file. 
> In any case, this file is the exact output of the corresponding simulation. So, it can also be produced by running the simulation and then moved to the corresponding Output Analysis folder.


### A. Parameter space exploration

Supplementary table 1, referring to footnote 6:

> 95% confidence intervals (computed with the Bootstrap method) of 5200 observed L (iteration grand mean) values, for each setting, are given in Supplementary Table 1.

[SupplementaryTable1.csv](https://github.com/Stefano-Faccio/Simulation-of-Logistic-Growth/blob/main/Supplementary%20Tables/SupplementaryTable1.csv)

