At the heart of GEMEditor is the idea of storing and sharing experimental data included in the model along with the model itself. One example of information that can be shared in this way is information about the topology/connectivity of the network (see Evidences). Another frequently used form of model validation is the simulation of growth on different carbon and nitrogen sources. Test cases are included in GEMEditor to enable storing this kind of information about the expected simulation capacities of the model.

Every test case consists of two types of information:

1.)  Test conditions 

Conditions is a list of settings for the model which are applied to the model before running the test. The model is prepared to run the individual cases by setting **_all boundary_** reactions to **_production only_**. Therefore all boundary reactions of all medium components need to be added as settings to the test cases. At the same time the **_objective coefficients_** of all reactions are **_set to 0_**. Therefore all reactions to optimize for need to be included in the settings. Besides those reaction conditions gene conditions can be specified i.e. the activity of specific genes. If a gene activity is set to inactive this resembles a functional gene knockout.

2.) Test outcomes

Outcomes are checks that a resulting solution of a test run needs to satisfy in order for the model to pass the test case. These outcomes consist of checks of the flux values of specific reactions.