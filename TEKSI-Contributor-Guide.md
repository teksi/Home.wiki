# General

TEKSI modules are open source and are open to any contribution. For example you can contribute :
* To the association by [joining us](https://www.teksi.ch/contact/?concerne=membre)
* Financially with support of features or bugfixes
* Raising issues and discuss with the community
* Contributing to the documentation of modules [Documentation Guide](https://github.com/teksi/Home/wiki/TEKSI-Documentation-Guide)
* Contributing to the development [Developer Guide](https://github.com/teksi/Home/wiki/TEKSI-Developer-Guide)
* Contributing to the [translation of modules and documentation](https://github.com/teksi/Home/wiki/TEKSI-Translation-Guide)

## Join the TEKSI association

Get in touch with us and join the association by [clicking here](https://www.teksi.ch/contact/?concerne=membre)

## Financial Support

TODO

## Documentation support

We provide an extensive documentation for each of our modules:
* [TEKSI Wastewater](https://github.com/teksi/wastewater/tree/main/docs#readme)
* TEKSI Drinking Water (qwat)

If you find a bug or could think of an enhancement of the documentation please open an issue and / or provide a pull request on GitHub.

We know that things can still be improved after having read: https://spatialists.ch/posts/2025/04/16-writing-good-tutorials/

## Translation support

You can find all necessary infos in our helpful [translation guide](https://github.com/teksi/Home/wiki/TEKSI-Translation-Guide). The actual translation tool used is Transifex.

## Bug report (Signal bugs and help fix theses)

TODO

## Development support

You can help us with development task on :

### QGIS .qgs project (QGIS user Skills)

Each TEKSI module is proposed with a base QGIS .qgs project configured to respond to the module functionalities. For this you need only some QGIS knowledge on how to configure layers, forms, attributes, symbology and composers. 

### Python QGIS plugin (python-QGIS Skills)

Each TEKSI module can have one to many plugins.

### Python QGIS TEKSI Module Management Tool plugin and associated python librairies (PUM, Pyrogue, ...) (python-QGIS Skills)

To ease deployment of TEKSI modules, a [TEKSI Module Management Tool](https://github.com/teksi/tmmt) (QGIS python plugin) is implemented to deploy and configure TEKSI modules.

[Postgres Upgrade Manager (PUM)](https://github.com/opengisch/pum) and [pirogue](https://github.com/opengisch/pirogue) are two python libraries funded by the TEKSI community that help to maintain the postgres database and its views and triggers.

### QGIS Core developments (C++/QT/Python Skills)

As a basis, every generic functionnality is implemented directly in QGIS if possible to avoid any copy paste developments around the QGIS 

### PostgreSQL / postgis database (PostgreSQL / postgis Skills / python-SQL)

Base datamodel are built with SQL statements and extended with python-SQL.

## Contribute to the code 

The open source code of all TEKSI modules is store under https://github.com/teksi

It is versionized with the git language.

### Getting started 

The easy way to start contribute to TEKSI code is :
* Create a GitHub account and use one of the three options :
1. Use GitHub web editor ( '.' key on the keyboard)
2. Use [Github Desktop](https://desktop.github.com/)
3. Use [git commandline](https://git-scm.com/)

