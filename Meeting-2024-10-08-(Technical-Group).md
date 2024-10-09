Time: 13:30 - 14:45
Place: Online

Coordination:
Arnaud Poncet-Montanges (Technical Group Secretary) (APM)

Present: 
* Stefan Burckhardt, Lukas Wiss (geowerkstatt), Sandro Gassmann (geopoint lütolf AG) (SG), Timothée Produit (Alpnetsystem SA (ig-group)) (TP)

Excused:
* Urs Kaufmann (Holinger Thun) (UK), Jean-Pierre Dupuy (Morges) (JD), Saeid Rezvani (Sutter Ingenieur- und Planungsbüro AG)(SR)

# Protocol

## Organisation
* Direct communication: AP presents a new way of information:
  - New Discord : https://discord.gg/bsBJ3XHUKq
  - Share new releases informations
  - Share bug discoveries
  - Share bug fixes
  - Share new features
Open to : any TEKSI user / contributor / developer
To join click on the link and register.
Easy way to share things on development and bugs. No github account needed. Let us know what you think about and if this helps you to keep track on what is going on.

## Technical discussion
Release 2024.0
* Translation of TEKSI wastewater project - status and if needed assigning tasks for finishing quickly
  - https://github.com/teksi/wastewater/issues/348#issuecomment-2389490812
  - https://github.com/teksi/wastewater/issues/398 (Arnaud)
   SB and AP have tested how to add lexica (glossary) files to Transifex. SB will create a full version with modelterms (classes, attributes, values) and real live writing (classes, attributes) so translation of project files will be easier, as there are suggestions from the Lexica tab in Transifex available.

* Overview of issues: https://github.com/teksi/wastewater/milestone/1 - define prios and timeline

  * Audit: https://github.com/teksi/wastewater/pull/249
* New [pre-releasae 2024.0.2](https://github.com/teksi/wastewater/releases/tag/2024.0.2) for testing available

qgep improvments
* Errors Export Interlis with QGEP 1.6.3 - **critical error** see https://github.com/QGEP/QGEP/issues/872: SB is working on a fix so that relations to wastewater_network elements that have fallen out will be in again. This was due to an adaption to support "Export on selections". Wait with export till this is fixed and a new release is published!

* INTERLIS Import / Export Testdata https://github.com/QGEP/QGEP/issues/871 
  - subclass error wastewater structure - this is not a bug, but a data error. 
  - SB has added new checks so that missing betreiberref / eigentuemerref will be checked and a summary is given before export starts really. This has to be corrected before an export is possible. Dito for datenherrref and datenlieferantref - here only as warning - but export will proceed. But needs to be adapted before importing VSA-DSS 2020 as there these two references are MANDATORY (see also updated documentation (pull request https://github.com/QGEP/docs/pull/228)

![](https://raw.githubusercontent.com/QGEP/docs/44c97b1d1a60ed4a78bbdbfaf70b88b4d19a1b44/en/admin-guide/interlis-io/images/export_check_fk_owner_null.png)

![](https://raw.githubusercontent.com/QGEP/docs/44c97b1d1a60ed4a78bbdbfaf70b88b4d19a1b44/en/admin-guide/interlis-io/images/export_check_fk_owner_null_details.png)

Planned Release 2024.1 - preparations
* Add Basket to data models https://github.com/teksi/wastewater/pull/327 (Cyril)
* Overview of issues: https://github.com/teksi/wastewater/milestone/5

Next meetings:
* [Technical Group Meeting November 12th, 2024, 13:30 - 15:00 online](https://github.com/teksi/Home/wiki/Meeting-2024-11-12-(Technical-Group))
