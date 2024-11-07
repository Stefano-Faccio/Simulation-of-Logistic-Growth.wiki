To perform the tuning and obtain reproducible results, open the **Focus on Single Simulation/Simulation/** project folder with Visual Studio, compile and run, after setting the input parameters accordingly.

### Program.cs
```
const int START_POPULATION = 51;
const double CROWDING_COEFFICIENT = 0.00001;
const double REPRODUCTION_PROBABILITY = 0.1;
const double DEATH_PROBABILITY = 0.05;
static int NSIMULATIONS = 1000;
static int ITERATIONS = 500;
```

The **header.txt** and **data.txt** files, containing respectively the parameters' setting and the corresponding data points, is the simulation output (that can be also found in the Focus on Single Simulation/Output Analysis/ directory), analyzed by the **Focus on Single Simulation/Output Analysis/outputAnalysis.m** main Matlab file, with the following ordered list of function calls:

1. compareExpGrowths.m
2. plotLogSForCurve.m
3. phasePlot.m
4. compareLogGrowths.m
5. plotLogSimulation.m
6. plotLogIteration.m
7. compareMeansModels.m
   * isInCI.m
   * plotBarCI.m
8. compareLogFittedGrowths.m
9. gillespie.m
   * Compute_Multiple_Simulations()
   * seed.m
   * Execute_Gillespie_Algorithm()
10. compareResiduals.m
11. compareGillespieResiduals.m


> [!NOTE]  
> The output test (**data.txt**) is too large and cannot be uploaded to Github: it was uploaded with Github LFS. This service has strict limitations on the number of times files can be downloaded per month, regardless of the number of users. It is therefore possible that you may encounter difficulties in downloading this file. 
> In any case, this file is the exact output of the corresponding simulation. So, it can also be produced by running the simulation and then moved to the corresponding Output Analysis folder.

### C. Single simulation output analysis

Supplementary table 2 and 3, referring to footnote 8:

> 95% confidence intervals for each $\mu(N_i)$ and $\sigma^2(N_i)$ are given in Supplementary Table 2 and 3, and they were computed with the Bootstrap method.

[SupplementaryTable2.csv](https://github.com/Stefano-Faccio/Simulation-of-Logistic-Growth/blob/main/Supplementary%20Tables/SupplementaryTable2.csv)

[SupplementaryTable3.csv](https://github.com/Stefano-Faccio/Simulation-of-Logistic-Growth/blob/main/Supplementary%20Tables/SupplementaryTable3.csv)

