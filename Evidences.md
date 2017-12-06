Evidence items aim at storing relevant experimental information in a structured way to make them easily searchable and to test them automatically. This automated testing should assure the evolution of the model by being able to repetitively the reconstruction against all experimental data that has been used for the model building in the past.
In contrast to [test cases](https://github.com/JuBra/GEMEditor/wiki/Test-cases) evidence items store information about the connectivity and the presence of individual metabolites/reactions in the organism of interest.

Currently evidence items can be used for the representation of the following information:

* Presence or absence of a metabolite in a compartment or organism
* Presence or absence of a reaction in a compartment or organism
* Information that a certain gene product does/does not catalyze a specific reaction
* Localization of a gene product in a specific compartment
* Reversibility/Irreversibility of a specific reaction

A model evidence entry consists ot the following components:

1. Entity - The base item for the evidence
2. Assertion - The experimental information kept in this evidence e.g. present, localization
3. Target - The target item e.g. compartment in case of a localization assertion
4. Evidence code - An evidence code representing the experimental support of this evidence item
5. (Optional) Reference - The reference from where the evidence was taken


# Add or edit evidence
Single evidence items can be added to a model item in the corresponding edit dialog. 

## Single evidence
Go to the evidence tab of the edit dialog and click ![add button](https://github.com/JuBra/GEMEditor/blob/gh-pages/docs/img/button-add.png) to add an evidence item or ![delete button](https://github.com/JuBra/GEMEditor/blob/gh-pages/docs/img/button-delete.png) to remove an evidence item. Double-click on an entry to open the edit dialog.

![edit reaction dialog evidence](https://github.com/JuBra/GEMEditor/blob/gh-pages/docs/img/dialog-edit-reaction-evidences.png)

The edit evidence dialog lets you choose all the evidence components.

![edit evidence dialog](https://github.com/JuBra/GEMEditor/blob/gh-pages/docs/img/dialog-edit-evidence.png)


## Add batch evidence

As some methods usually produce evidences for multiple model items, evidence entries can be added in batch. Open the `Add batch` evidence dialog from the model menu:

![menu evidence](https://github.com/JuBra/GEMEditor/blob/gh-pages/docs/img/menu-evidences.png)

In the add batch evidence dialog you can set up the evidence entry as in the single mode, but enter a list of identifiers for which to add the evidence entry.

![batch evidence dialog](https://github.com/JuBra/GEMEditor/blob/gh-pages/docs/img/dialog-batch-evidences.png)


# Check evidences

To check the compliance of the model with all the evidence entries select the `Check evidences` from the `Model` menu.

![menu evidence](https://github.com/JuBra/GEMEditor/blob/gh-pages/docs/img/menu-evidences.png)

This will open a new dialog displaying the individual evidence items grouped into conflicting, failing and erroneous evidence entries. Failing evidence can be fixed by selecting `Right-click > Fix evidence`.

![dialog check evidences](https://github.com/JuBra/GEMEditor/blob/gh-pages/docs/img/dialog-check-evidences.png)