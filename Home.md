# GEMEditor documentation

Welcome to the documentation of GEMEditor. On this pages you can find the features implemented in the latest release of on [pypi](https://pypi.python.org/pypi/GEMEditor). 

# Installation
In order to use GEMEditor you need an installation of python version 3.5 upwards.
If you do not have python installed on your computer you can follow the [python guide](http://docs.python-guide.org/en/latest/starting/installation/) for setting it up. Python comes with a tool for managing packages called [pip](https://pip.pypa.io/en/stable/). You can use pip to download and install GEMEditor. We recommend using a [virtual environment](https://virtualenv.pypa.io/en/stable/) in order to keep your python installation clean and avoid package dependency conflicts between different packages you want to install. Having everything installed you can open a terminal and use the following commands for installing and updating GEMEditor:


Installation:

    pip install GEMEditor

Updating GEMEditor:

    pip install GEMEditor --upgrade


# Dependencies
GEMEditor is built using the following packages:

* COBRApy for simulation ([Github](https://github.com/opencobra/cobrapy))
* Escher for visualization ([Github](https://github.com/zakandrewking/escher))
* Lxml for reading/writing SBML files ([Github](https://github.com/lxml/lxml))
* NetworkX for layouting escher maps ([Github](https://github.com/networkx/networkx))
* PyQt5 for the GUI elements ([Sourceforge](http://pyqt.sourceforge.net/Docs/PyQt5/))
* Pytest for testing ([Github](https://github.com/pytest-dev/pytest))
* SQLAlchemy for database manipulations ([Website](http://www.sqlalchemy.org/))

These packages are installed automatically when GEMEditor is installed from [pypi](https://pypi.python.org/pypi/GEMEditor).