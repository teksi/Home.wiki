# General

We want TEKSI modules to be technically as similar and simple as possible to avoid extra maintenance and high development costs. This Guide is meant to list mandatory elements and architecture choices for TEKSI modules.

## Development process
We rely on similar git based development process as QGIS, see https://docs.qgis.org/latest/en/docs/developers_guide/git.html# for more informations about how to contribute using git.

## Modules

* TEKSI wastewater : under development (actual state is QGEP project : )
* TEKSI drinking water : waiting for TEKSI wastewater (actual state is QWAT project : )

## Datamodel

The datamodel is based on SQL implementation on recent versions of postgreSQL / postgis.

The datamodel structure uses English terms.

Files are stored in the **datamodel/** folder.

Guidelines around datamodel choices are available here (TBD)

### Datamodel Generation

How is the datamodel generated? (TBD)

### Schemas

TEKSI datamodels are organized with different schemas simplifying comprehension, rights management and development.

* txx_od : Ordinary data / Main objects of the concerned infrastructure
* txx_vl : Value lists / 
* txx_app : Application / necessary functions and mechanics
* txx_export : Export
* txx_sys : System / Metadatas and technical tables for Sysadmins (database version, logs, ...)
* txx_custom : custom being any extension name (ex. ww_swmm) of the actual datamodel for any extension need

### Value list

A value list table is usually defined as :

* id / primary key
* code / unique integer
* normcode / code for norm correspondance
* value_en / english value
* value_short_en / english short value
* description_en / description of the attribute value
* value_\*, value_short_\* and description_\* for additional languages
* active / a boolean (true or false) to activate / deactivate a value usage

Naming convention for vl_tables: classname + _ + attributename e.g. manhole + _ + material -> `manhole_material`

### Views

Edition views are stored in the xxm_app schema.
Export views are stored in the xxm_export schema.
Custom or extension specific views are stored in the xxm_custom/xxm_extension schema.

**Warning :**
We strongly discourage users to create views referencing other views. This can lead to overly complicated upgrades when dealing with datamodel alterations.

## QGIS project

The .qgs project and related files are stored in the **project/** folder.

The .qgs project is configured with recent functionnalities developped and available on 

Guidelines around QGIS project choices are available here (TBD)
* naming convention for qgis relations
* naming conventions for calculated fields
*...

## Module specific QGIS plugin

Files are stored in the **plugin/** folder.

Guidelines around QGIS plugin choices are available here (TBD)

## Releases and CI/CD

Any module used in production should have a tagged version (Release) which is identified by a release number. Numbering should be set in a similar way for all modules. As a matter of code quality assessment, a continuous integration (CI) process should conduct proper testing before getting into a continuous deployment (CD) process.
