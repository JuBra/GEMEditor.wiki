At the heart of GEMEditor is the idea of storing and sharing experimental data included in the model along with the model itself. One example of information that can be shared in this way is information about the topology/connectivity of the network (see Evidences). Another frequently used form of model validation is the simulation of growth on different carbon and nitrogen sources. Test cases are included in GEMEditor to enable storing this kind of information about the expected simulation capacities of the model.

Every test case consists of two types of information:

1.)  Test conditions 

Conditions is a list of settings for the model which are applied to the model before running the test. The model is prepared to run the individual cases by setting **_all boundary_** reactions to **_production only_**. Therefore all boundary reactions of all medium components need to be added as settings to the test cases. At the same time the **_objective coefficients_** of all reactions are **_set to 0_**. Therefore all reactions to optimize for need to be included in the settings. Besides those reaction conditions gene conditions can be specified i.e. the activity of specific genes. If a gene activity is set to inactive this resembles a functional gene knockout.

2.) Test outcomes

Outcomes are checks that a resulting solution of a test run needs to satisfy in order for the model to pass the test case. These outcomes consist of checks of the flux values of specific reactions. E.g. checking for a flux greater than zero of the biomass reaction equates to the test for the growth of the organism on the combination of substrates specified in the test conditions. Checking for a flux value smaller than a small value (e.g. 0.001 - to take solver inaccuracy into account) equates to the absence of growth on the conditions. Similarly absence/presence of prodution of certain metabolites under a given condition can be tested.

Test cases can be edited and added in the test tab:

![tab tests](https://github.com/JuBra/GEMEditor/blob/gh-pages/docs/img/tab-testcases.png)

# Edit test case
Open the edit test case dialog by double clicking on an existing test case or click the `Add Test` or `Edit Test` button respectively. 

![edit test case](https://github.com/JuBra/GEMEditor/blob/gh-pages/docs/img/dialog-edit-testcase.png)

Currently active boundary reactions as well as reactions currently optimized for can be added by to the settings by clicking the `Add current` button. Other reactions in the settings and outcomes can be added using the ![button add](https://github.com/JuBra/GEMEditor/blob/gh-pages/docs/img/button-add.png) button as well as deleted using the ![button delete](https://github.com/JuBra/GEMEditor/blob/gh-pages/docs/img/button-delete.png) button.


# Running test cases
Tests can be run by selecting the corresponding entries in the test tab and clicking `Run selected` or `Run all` from the right-click menu. The resulting status of the run cases is displayed in the entries of the test tab.

![test tab status](https://github.com/JuBra/GEMEditor/blob/gh-pages/docs/img/tab-testcase-status.png)

Double clicking on the status for **_Passing_** and **_Failing_** test cases will open the a solution dialog for further inspection.