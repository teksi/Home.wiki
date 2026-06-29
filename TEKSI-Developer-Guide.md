# General

We want TEKSI modules to be technically as similar and simple as possible to avoid extra maintenance and high development costs. This Guide is meant to list mandatory elements and architecture choices for TEKSI modules.

## Development process
We rely on similar git based development process as QGIS, see [here](https://docs.qgis.org/latest/en/docs/developers_guide/git.html#) for more informations about how to contribute using git.


## Modules

* TEKSI wastewater & GWMP : Release is out and migration from QGEP to TWW is now fully supported
* TEKSI drinking water : waiting for TEKSI wastewater (actual state is QWAT project : )
* TEKSI distant heating : Pilot project

## Github organization : 
- [X] TEKSI

## Modules repositories and abbreviations:

- [x] wastewater / TWW
- [x] drinking_water / TDW
- [x] district_heating / TDH

## Databases names

- [x] wastewater
- [x] drinking_water
- [x] district_heating


## Datamodel

The datamodel :
* is based on an SQL implementation on recent versions of postgreSQL / postgis.
* uses **English** terms.
* uses lowercase and underscores as naming convention (as proposed [here](https://stackoverflow.com/questions/2878248/postgresql-naming-conventions))

Files used for the datamodel generation and upgrade are stored in the **datamodel/** folder.

Guidelines around datamodel choices are available here (TBD)

### Datamodel Generation

The datamodel is created with [PUM](https://github.com/opengisch/pum) via changelogs. The application schema is created as a post process. PUM also handles role creation.

### Schemas

TEKSI datamodels are organized with different schemas simplifying comprehension, rights management and development.

* txx_od : Ordinary data / Main objects of the concerned infrastructure
* txx_vl : Value lists / 
* txx_app : Application / necessary functions and mechanics
* txx_sys : System / Metadatas and technical tables for Sysadmins (database version, logs, ...)


Examples from the different modules:

- [x] tww_od, ww_vl, tww_app, tww_sys
- [x] tdw_od, tdw_vl, tdw_app, tdw_sys
- [x] tdh_od, tdh_vl, tdh_app, tdh_sys

(import, export, network or extensions views or application mechanics are now available in txx_app)

### Tables

The Tables display the relational version of the INTERLIS datamodel of the corresponding technical organisation (e.g. VSA, SVGW, ...) for this module

Attribute name are in **English**.

#### Primary key attribute: `obj_id` with DEFAULT to generate_oid function

TEKSI uses `STANDARDOID` with prefix (8 characters) and postfix (8 characters) as defined in [INTERLIS](https://www.interlis.ch).

The prefix is maintained in the `txx_sys.prefix` table

Definition: `obj_id character varying(16) COLLATE pg_catalog."default" NOT NULL DEFAULT txx_sys.generate_oid('table_name_prefix'::text, 'table_name'::text),`

table_name_prefix: e.g. '`txx_od`'

table_name: e.g `access_aid`

Example:
`obj_id character varying(16) COLLATE pg_catalog."default" NOT NULL DEFAULT txx_sys.generate_oid('tww_od'::text, 'access_aid'::text),`

#### Obj_ID in TWW

TWW creates Obj_ID's according to the following pattern:
* Positions 1-8: Prefix for all new records in the database, defined in tww_sys.oid_prefixes
* Positions 9, 10: Shortcut of the class, defined in tww_sys.dictionary_od_table.shortcut_en
* Positions 11-16: Sequence number, defined for each class in tww_od sequences

These sequences store the next available sequential number for each class.

What happens when new data is imported?
* If the new data uses the same OID prefix as the OID prefix in the database, then the sequences must be updated. TWW does this automatically after the data import. The user does not need to do anything.
* If the+ new data uses a different OID prefix than the selected OID prefix in the database, then the sequences do not need to be updated.

What happens if the OID prefix in `tww_sys.oid_prefixes` is changed and data already exists in the database?
* If the existing data already uses the new OID prefix, the sequences must be updated. TWW does this automatically after saving the new OID prefix.
* If the existing data does not use the new OID prefix, the sequences must be reset so that the counter starts at 0 again with the new prefix. TWW does not perform this reset automatically.

[To do: A function will be programmed to manually trigger the sequence reset.](https://github.com/teksi/wastewater/issues/1051)


#### Custom fields
Instead of adding fields to a '`txx_od`'table, a 1:1 relation is used. The only exception are db calculated fields.
The slave table has a uuid as a primary key.
_* how to name additional classes that are not the current release of VSA-DSS. E.g. class _aquifier that is still needed from the 2015 model? Should it be dss2015_aquifier instead?_

_TO DO: Integrate https://github.com/orgs/teksi/discussions/97_

#### DB calculated fields
* Fieldname starts with `_`: e.g. `_width`

#### Table constraints
* For obj_ids pkey_tww_od_*: `CONSTRAINT pkey_tww_od_access_aid_obj_id PRIMARY KEY (obj_id),`

* For value list relations fk_vl_*:
`CONSTRAINT fkey_vl_access_aid_kind FOREIGN KEY (kind)`

`        REFERENCES tww_vl.access_aid_kind (code) MATCH SIMPLE`

`        ON UPDATE RESTRICT`

`        ON DELETE RESTRICT,`

* For superclas relation oorel (if exists)
Example: superclass of access_aid is structure_part

`    CONSTRAINT oorel_od_access_aid_structure_part FOREIGN KEY (obj_id)`

`        REFERENCES tww_od.structure_part (obj_id) MATCH SIMPLE`

`        ON UPDATE CASCADE`

`        ON DELETE CASCADE`
* Define DEFERRABLE INITIALLY DEFERRED for all classes (to avoid especially with possible circle relations where related data could be imported not in order of the model hierarchy):
Example: wastewater_structure
`ALTER TABLE tww_od.wastewater_structure ADD CONSTRAINT rel_wastewater_structure_owner FOREIGN KEY (fk_owner) REFERENCES tww_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE set null DEFERRABLE INITIALLY DEFERRED;`

#### Subclass Table trigger `update_last_modified_*`

`CREATE TRIGGER update_last_modified_access_aid`

`    BEFORE INSERT OR UPDATE `

`    ON tww_od.access_aid`

`    FOR EACH ROW`

`    EXECUTE FUNCTION tww_sys.update_last_modified_parent('tww_od.structure_part');`


### Value list

A value list table is usually defined as :

* obj_id / primary key
* code / unique integer
* normcode / code for norm correspondance
* value_en / english value
* abbr_en / english short value
* description_en / description of the attribute value
* display_en / attribute value with better legibility
* value_\*, abbr_\*  description_\* and display_\* for additional languages
* active / a boolean (true or false) to activate / deactivate a value usage

Based on `tww_vl.value_list_base`

Naming convention for vl_tables: classname + _ + attributename e.g. manhole + _ + material -> `manhole_material`

TEKSI wastewater: These value lists are defined in the VSA-DSS datamodel. Do not change!

If an additional field is added to a value list for extended functionality (i.e. whether an attribute for `tww_vl.channel_function_hierarchic` is primary), a `tww_` prefix is used (`tww_is_primary`)

Value list extensions from official extensions are loaded for all users but set to `active = false` per default.

_**To discuss:**_
_vl_table-names with a prefix. In the old version, the prefix 'vl_' is manually defined in the project :-( -> vl_manhole_material._
_Because there are a lot of vl_tables in the project, you have to scroll a lot to the vw_* tables. Suggestion: use 'zvl_' as prefix for vl_tables. _

### Views

**ALL views are created in the `txx_app` schema.**
Scripts are store in the `datamodel/view` folder. The corresponding scripts should be named accordingly (`.sql`,`.yaml`,`.py`).

**Naming convention :**
- **subclass views** that integrate the superclass attributes are named **vw_subclass**. (example: `vw_maintenance`)
- **superclass views** (superclass views that integrate all subclass attributes with prefixes to the attributes of the subclass) should be named vw_txx_superclass (example: vw_tww_maintenance_event).
- dito big views that integrate other classes like the main views vw_tww_reach and vw_tww_wastewater_structure that JOIN together a series of related classes.
- other **class views** are named **vw_class** (if ever needed). 
- **Materialized views** are named **mvw_xyz**
- **Extension views** are prefixed with their extension name (example : `swmm_vw_conduits`)
- if there are abreviations used for classes in views they should use the **english prefix** defined in txx_sys.dictionary_od_table

![tww_sys.dictionary_od_table](https://github.com/user-attachments/assets/6f45d023-45ca-4b12-af74-f391dce03fa7)

**Warning :**
We strongly discourage users to create views **referencing other views** with the exception of references to materialized views. This can lead to overly complicated upgrades when dealing with datamodel alterations (postgreSQL locks).

All materialized views must have a unique index for concurrent updates.

### Functions and Triggers

Functions and triggers are stored in the `tww_app` schema.

They can be removed and recreated easily.

They include the business logic of the application and interact with the datamodel other schema to insert data at the expected place.


## Tests
To secure continous integration it is recommended to add tests to check if the data model is not broken
Samples in tww can be found here: https://github.com/teksi/wastewater/tree/main/datamodel/test

* [utils.py](https://github.com/teksi/wastewater/blob/main/datamodel/test/utils.py): Basic function for further test such as assercount, select, update, insert_check, update_check etc.
* [test_views.py](https://github.com/teksi/wastewater/blob/main/datamodel/test/test_views.py): Using some of these utils to check if a view is working as expected on insert and update.

Sample for tww plugin can be found here: https://github.com/teksi/wastewater/tree/main/plugin/teksi_wastewater/tests
* [test_interlis.py](https://github.com/teksi/wastewater/blob/main/plugin/teksi_wastewater/tests/test_interlis.py): Samples on how to run an interlis import and checking the data that was imported, samples of running an interlis export. Checking xtf data in the VSA datamodels: use def _get_xtf_object to check if an object with a specifc TID exist, use def _get_xtf_object_node_text to get the attribute value (as text) 

The community should define minimal tests for certain objects such as model classes, views, triggers, functions, INTERLIS Import and Export etc. 

## Delta files
To be able to updgrade adaptions to the data model each change needs to be accompied with a delta sql.

This has to integrate 
* the new parts of the data model
* It should support checking on the used SRID 
* UPDATE statements, if content of data has to be modified

Delta files have to be placed in the respective delta folder of each module:
* [tdh](https://github.com/teksi/district_heating/tree/main/datamodel/changelogs/) - no delta folder yet, 001 is the base line - needs adaption
* [tww](https://github.com/teksi/wastewater/tree/main/datamodel/changelogs) - see sample for delta 2025.0.2
* [qgep](https://github.com/QGEP/datamodel/tree/master/delta)
* [qwat](https://github.com/qwat/qwat-data-model/tree/master/update/delta)


### SRID in CREATE Statements

Use the following code as wrapper and add SQL statements with 

`DO $$`

`DECLARE`

`    srid_value INTEGER;`

`BEGIN`

    `-- Récupérer la valeur SRID depuis la table qwat_sys.settings`

    `SELECT value INTO srid_value FROM qwat_sys.settings WHERE name = 'srid';`

    `...`

`END $$;`

Instead of for example:

`ALTER TABLE qwat_od.sia405pt_protection_tube ADD COLUMN geometry3d_geometry geometry('COMPOUNDCURVEZ', :SRID);`

use:

`-- Construire et exécuter la commande ALTER TABLE avec la valeur SRID récupérée`

`EXECUTE format('ALTER TABLE qwat_od.sia405pt_protection_tube ADD COLUMN geometry3d_geometry geometry(''COMPOUNDCURVEZ'', %s)', srid_value);`



## QGIS project
**Note :**
Always use [Trackable QGIS Project Plugin](https://plugins.qgis.org/plugins/trackable_project_files/) to develope QGIS projects - so the file is human readable.

Project properties / datasources: 
* transaction mode: **automatic transaction groups** 
* set the option **Evaluate default values on provider side**

Add new layers with a connection-definition:
tww: service = `pg_tww` ,  ssl_mode = `prefer`. 
tdh: service = `pg_tdh` ,  ssl_mode = `prefer`. 

Like this there will be no entry "sslmode=*" in the project-file and therefore, if automatic transaction is enabled, all layers will toggle editing together.
For more information QGIS Docs [Creating a stored Connection](https://docs.qgis.org/3.34/en/docs/user_manual/managing_data_source/opening_data.html#creating-a-stored-connection) 

**Notes :**
See this background article about the [PostgresSQL Connection service (pgconf service)](https://www.opengis.ch/2024/05/28/the-postgresql-connection-service-file-and-why-we-love-it/).

And the new [QGIS plugin PG service parser](https://plugins.qgis.org/plugins/pg_service_parser/) that helps you define and manage PostgresSQL Connections easily.


The .qgs project and related files are stored in the **project/** folder.

The `.qgs` project is configured with recent functionalities developped and available with each release

**Translation:**

The TEKSI .qgs project should be edited in **English **and not translate any data model objects, layers, value lists etc. to another language.
This will be managed with a connected CI workflow that generates a ts file (background see https://www.opengis.ch/de/2018/09/11/qgis-speaks-a-lot-of-languages/), that then will be used to make the translation of the elements on transifex and then automatically create the language *_xx.qm (e.g. German *_de.qm) for the available languages.
* Example for setting up of transifex see [https://github.com/teksi/wastewater/tree/main/docs#translation-process](https://github.com/teksi/wastewater/tree/main/docs#translation-process)
* [Start Demo project with translation](https://teksi.github.io/wastewater/installation-guide/workstation.html#install-the-demo-project)

* Be aware: QGIS 3.34.10 has several restrictions concerning translations: 

**no translation** of map theme names, style names, labels of a symbology, field-alias just in one style (!!), layergroup name inside a layergroup, variables, value map descriptions


Guidelines around QGIS project choices are available here:

**Relations:**
* naming convention for qgis relations: names are optional. Use the referencing field/layer as name (normaly the fk_field). If there are two or more relations from the referencing field to different views, there can also the referenced layer be in the name

![20241206_projekteigenschaften_beziehungen](https://github.com/user-attachments/assets/ac97e579-e7dd-480a-a4c6-aae8b8ca7e4b)

* use relations only, if they are necessary (e.g. to create a connection to a record on the map). Otherwise use "Wertbeziehung", e.g. for vl-tables, attribut that are similar to valuelists like "owner", "dataowner", "pipe_profil".
* naming conventions for calculated fields (not defined, no calculated fields in the tww-project)
* naming conventions on views? Should be defined under 'views'?
* project variables `$variables`: naming convention: `tww_*`
* project colors: `c_tww_*`, for colors that are defined in the sia-Norm
* views for subclasses - type attribute
* Map templates
* QGIS calculated fields
* How to deal with custom symbologies
* See also [https://github.com/QGEP/QGEP/issues/772](https://github.com/QGEP/QGEP/issues/772)
* ...

Valuelists: attributes with valuelists are configured with **value relations**

![image](https://github.com/user-attachments/assets/9a849a9f-77a7-4de2-ae39-fd3f8865fb48)

FK-fields (foregin key) should also be configured as **value relations** if there is no need to add objects in the related table or to choose an object on the map. Advantage: no problem with multiedit. 

Example: all relations to organisation, pipe_profile for reach

![image](https://github.com/user-attachments/assets/78071d29-3531-485c-b15e-55194f647598)

![20241206_attributformular_beziehung_fk_operator](https://github.com/user-attachments/assets/f55500b1-7ddb-42d5-a4d6-9f28645c56f7)


FK-fields that refer to tables with many records (> 100?) **should not be configured as value relation** for performance reasons. Use then **relation reference** !

**Background maps:**

-> swiss locator maps
WMS / WMTS

Custom background maps
(-> orthophoto / city plans / cadastral data
Vector / WFS / WMS / WMTS)

It is so easy to define userspecific backgroundmaps as qlr-file and then just drag this qlr in the project. In the project is therefor just a simple WMS-layer. qlr-example externally.


## Module specific QGIS plugin

Files are stored in the **plugin/** folder.

Minimal requirements for python libraries should be stored in xxx (to be defined)


TWW:
Module plugin to add functionality for 
* Creating wastewater structures and reaches (Wizard)
* Network following
* Check production readyness
* INTERLIS Import / Export (planned to be moved to an extra plugin for all TEKSI modules (TEKSI INTERLIS Transfer (TIT) plugin, planned development)

TDH:
No module plugin. All functionalities use QGIS functions.

TIT:
Future plugin for all TEKSI modules to handle INTERLIS Import / Export including Protection tubes / Control cables 

TMT:
TEKSI Mangement Plugin (planned development)
 

Guidelines around QGIS plugin choices are available here (TBD)
* [Swiss locator plugin](https://plugins.qgis.org/plugins/swiss_locator/)
* [Trackable QGIS Project plugin](https://plugins.qgis.org/plugins/trackable_project_files/)
* [QGIS plugin PG service parser](https://plugins.qgis.org/plugins/pg_service_parser/)

## INTERLIS Import and Export
### Disclaimer
The INTERLIS Imports and Exports are planned to be handled in a centralized TEKSI INTERLIS Tool (TIT)

### Base concept
Imports and exports are funneled through an intermediate schema created by ili2pg. Semantic transformation is done between the intermediate schema and the live database.

### Export Integrity checks
Export Integrity checks are handled centrally in a Class`TWWIntegrityChecks` in the interlis utils. See https://github.com/teksi/wastewater/pull/764/ for an example. To add a check, add the check name and its function to the list of tuples and create the new function to run the check.

The goal of these checks is to prevent crashes due to missing relations, missing identifiers, too long text in attributes etc. and summarize the problems so that they can be dealt with at once and not one by one.


## Roles
The following roles are supported:

- [x] txx_viewer
- [x] txx_user
- [x] txx_manager
- [x] txx_admin

Roles definition see https://github.com/teksi/wastewater/blob/main/datamodel/12_1_roles.sql (outdated - needs correction)

## Releases and CI/CD

Any module used in production should have a tagged version (Release) which is identified by a release number. Numbering should be set in a similar way for all modules. As a matter of code quality assessment, a continuous integration (CI) process should conduct proper testing before getting into a continuous deployment (CD) process.

# Roadmap
Every **Major** Release is based on the Long Term Release (LTR) of any software used (QGIS, PostgreSQL, postgis, ...)

**Minor** Releases are built to ensure the new functionalities integration (from modules and used softwares mentionned here above)

[Check the detailled roadmap](https://github.com/teksi/Home/wiki/TEKSI-modules-releases-and-roadmap) for the release currently supported!
