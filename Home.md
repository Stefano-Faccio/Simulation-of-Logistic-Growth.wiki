Welcome to the Simulation-of-Logistic-Growth wiki!

## Summary

We have implemented a reproducible pipeline of work, consisting in the time-driven simulation of discrete logistic growth based on the corresponding master equation, focusing on demographic variation under a carrying capacity limit. The mathematical modelling that led to the stochastic implementation is presented in a step-by-step fashion to statistically ground the designed simulation in the attached paper, titled *Mathematical Modelling and Simulation of Logistic Growth: Theory Versus Experiment*, that also describes the complete pipeline of work, to which this wiki is related. Tuning of the main parameters was performed to choose an accurate single simulation scenario. On the latter, output analysis and benchmarking with the state-of-the-art Gillespie algorithm was perform to assess statistical significance of the proposed simulation and discrepancies between the continuous and discrete logistic growth models.

[Mathematical Modelling and Simulation of Logistic Growth: Theory Versus Experiment](https://github.com/spam-thunder-with-sun/SimulationPerformanceEvaluationFinalProject/blob/1e73a3676ba50368806e4d604a4c3b0193358362/SPE_Final_Project_Report.pdf)

## Download and Re-use

The code of **Mersenne-Twister Test**, **Parameter Tuning** and **Single Simulation** was developed using Microsoft Visual Studio 2022 (.NET6 framework and C# programming language) on Windows 11 operating system. The code of the corresponding output analysis, was developed using Matlab R2024a Update 2(24.1.0.2578822) on macOS Sonoma 14.5 operating system. 

The following Matlab add-ons are required:
* [Econometrics Toolbox v24.1](https://www.mathworks.com/help/releases/R2024a/econ/index.html) (Install Date: 9 May 2024)
* Fit Logistic Curve to a Data Set v1.1.0.0 (Install Date: 6 August 2023)
* New Desktop for MATLAB (Beta) for Mac users (Install Date: 9 May 2024)
* [Optimization Toolbox v24.1](https://www.mathworks.com/help/releases/R2024a/optim/index.html) (Install Date: 9 May 2024)
* [Parallel Computing Toolbox v24.1](https://www.mathworks.com/help/releases/R2024a/parallel-computing/index.html) (Install Date: 23 May 2024)
* [Statistics and Machine Learning Toolbox v24.1](https://www.mathworks.com/help/releases/R2024a/stats/index.html) (Install Date: 9 May 2024)
* [Symbolic Math Toolbox v24.1](https://www.mathworks.com/help/releases/R2024a/symbolic/index.html) (Install Date: 9 May 2024)
* [System Identification Toolbox v24.1](https://www.mathworks.com/help/releases/R2024a/ident/index.html) (Install Date: 29 May 2024)
