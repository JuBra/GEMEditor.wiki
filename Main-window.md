The main window of GEMEditor displayes the currently loaded model. The different model items are displayed in separate tabs. The first tab contains information about the model e.g. name and compartments present. Additionally basic stats about the GEMEditor specific items i.e. evidence, testcases and references are displayed. Users can choose `Edit Model` to remove or add compartmens as well as updating the id of the model.

![main window](https://github.com/JuBra/GEMEditor/blob/gh-pages/docs/img/window-main.png)

# Menus

## File

`> New model` Open an empty model

`> Open model` Open existing model in SBML format

`> Load test model` Load the _E. coli_ iJO1366 model as test model

`> Save model` Write model to file in SBML format

`> Close model` Close model without saving changes

`> Close Editor` Exit GEMEditor


## Edit

`> Settings` Change GEMEditor settings

## Model

`> Maps` Open maps dialog

`> Quality control > Find duplicate metabolites` Show duplicated metabolites

`> Quality control > Find duplicated reactions` Show duplicated reactions

`> Quality control > Update formulas` Fill in missing metabolite formulas

`> Quality control > Simplify gene trees` Simplify gene reaction associations

`> Evidences > Add batch` Add multiple evidence items from table

`> Evidences > Check evidences` Check for all evidences if the current model satisfies the assertions

`> References > Browse pubmed` Open PubmedBrowser allowing the user to add references directly from pubmed

`> Statistics` Run detailed model statistics

## MetaNetX

`> Add metabolite` Add metabolite from the MetaNetX database

`> Add reaction` Add reaction from the MetaNetX database

`> Mapping > Load from file` Load mapping between model and database from file

`> Mapping > Save to file` Save mapping between model items and database to file

`> Mapping > Auto annotate` Retrieve annotations from the MetaNetX database

`> Mapping > Check consistency` Check existing annotations against the MetaNetX database

`> Update mapping` Update the model database mapping


## Help

`> About` Show the about dialog