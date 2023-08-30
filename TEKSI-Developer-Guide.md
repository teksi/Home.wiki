# General

We want TEKSI modules to be technically as similar and simple as possible to avoid extra maintenance and high development costs. This Guide is meant to list mandatory elements and architecture choices for TEKSI modules.

## Development process
We rely on similar git based development process as QGIS, see https://docs.qgis.org/latest/en/docs/developers_guide/git.html# for more informations about how to contribute using git.

## Modules

* TEKSI wastewater : under development (actual state is QGEP project : )
* TEKSI drinking water : waiting for TEKSI wastewater (actual state is QWAT project : )

## Datamodel

The datamodel is based on SQL implementation on recent versions of postgreSQL / postgis.

Files are stored in the **datamodel/** folder.

Guidelines around datamodel choices are available here (TBD)

## QGIS project

The .qgs project and related files are stored in the **project/** folder.

The .qgs project is configured with recent functionnalities developped and available on 

Guidelines around QGIS project choices are available here (TBD)

## Module specific QGIS plugin

Files are stored in the **plugin/** folder.

Guidelines around QGIS plugin choices are available here (TBD)