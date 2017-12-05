# Run analysis

GEMEditor aims at implementing all model analyses methods currently implemented in [cobrapy](https://github.com/opencobra/cobrapy). The analyses can be run in the analysis tab of the loaded model.

In order to run a simulation you need to perform the following steps:

1. Select the analysis method you want to run
2. Select the solver to use
3. Click the run button

The solution opens automatically and is added to the list of solutions (4.) for future inspection.

![tab-analysis](https://github.com/JuBra/GEMEditor/blob/gh-pages/docs/img/tab-analysis.png)


## Available Analyses
The analyses currently supported are listed below.

### Flux Balance Analysis (FBA)
FBA is the standard analysis that can be run using a genome-scale model computing a solution optimizing for a given objective function.

### Parsimonious FBA
A derivative of FBA which additionally minimizes the sum of fluxes.

### Loopless FBA
A derivative of FBA which removes cycles in the solution

### Flux Variability Analysis (FVA)
As there are usually multiple optimal solutions, FVA is used to compute the min and max flux of each reaction that is feasible without the solution becoming suboptimal.

### Single Gene Deletion
Simulate the effect of knocking out all individual genes one at a time.

### Single Reaction Deletion
Simulate the effect of disabling all individual reactions one at a time.

# Solution dialog
A solution dialog displays the selected solution in a tabular format. Solutions from [FBA](https://github.com/JuBra/GEMEditor/wiki/Analyzing-the-model#flux-balance-analysis-fba), [pFBA](https://github.com/JuBra/GEMEditor/wiki/Analyzing-the-model#parsimonious-fba) and [loopless FBA](https://github.com/JuBra/GEMEditor/wiki/Analyzing-the-model#loopless-fba) are displayed in the standard solution dialog. The solution can easily be inspected by filtering for specific reactions types or searching for names/values of reactions of interest.

![solution dialog](https://github.com/JuBra/GEMEditor/blob/gh-pages/docs/img/dialog-solution.png)


