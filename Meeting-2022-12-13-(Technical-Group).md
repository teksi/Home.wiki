# Protocol Tuesday December 13th, 2022

Focus: Technical Group Meeting 

Time: 13:30 - 15:00
Place: Online

Coordination:
Arnaud Poncet-Montanges (Technical Group Secretary)

Present
Urs Kaufmann (Holinger Thun) (UK),  Timothée Produit (Alpnetsystem SA (ig-group)) (TP), Peter Zamudio / Sandro Gassmann (geopoint lütolf AG) (PZ),  Stefan Burckhardt, Olivier Dalang (OD), Jean-Pierre Dupuy (Morges) (JD)

Excused:
Saeid Rezvani (Sutter Ingenieur- und Planungsbüro AG)(SR), Kevin André (SIGE) (KA), Noemi Romano (Lausanne) (NR), 

Topics:
* Schedule Technical meetings 2023 - will be continued every 2nd Tuesday, AP will send invitation for 2023
* [Roadmap 2023 and beyond](https://github.com/teksi/Home/wiki/TEKSI-modules-releases-and-roadmap): **Prepare QGEP 2023 -> QGIS 3.28.1 will be the new LTR for next year / postgres 10+ (since 1.5.5) **: SB shows excel with detailed roadmap. General principle is to follow the QGIS Release cycle with a major release and two minor releases. TEKSI will then follow this cycle 5-6 weeks later. With that we build up on a stable QGIS version. Each season of the year has it's special focus.
* Minimal requirements are discussed. Define supported range e.g. Postgres 11- **14** -15 (bold version is recommended for new users. OD will make proposal of Minimal / maximal requirements for next meeting. More detailed roadpmap as excel [WIP]
[20221213_teksi_roadmap_2023_2024.zip](https://github.com/teksi/Home/files/10226311/20221213_teksi_roadmap_2023_2024.zip) 
* and create two polls (please fill out till 20.12.2022): 
  + [What postgres version do you use currently?](https://github.com/QGEP/QGEP/discussions/783)
  + [What postgis version do you use currently?](https://github.com/QGEP/QGEP/discussions/782)
* [Feature and bug roadmap list github](https://github.com/orgs/teksi/projects/2/views/7): To get an overview and be able to manage releases all new feature requests and bug fixes are added to a new github table. Various tabs allow the overview, time planning, issues per release etc. AP and SB added all idea features that are known and added the features developed this year. This table should be maintained from now on. 

It includes the status from the **New feature request process**:

![<img src="[220324-evolution-FR.png](https://www.teksi.ch/wp-content/uploads/220324-evolution-FR.png)" width="150"/>](https://www.teksi.ch/wp-content/uploads/220324-evolution-FR.png)


and the **bug fix process**:
![<img src="[220324-correction-FR.png](https://www.teksi.ch/wp-content/uploads/220324-correction-FR.png)" width="150"/>](https://www.teksi.ch/wp-content/uploads/220324-correction-FR.png)

* **Calculation slope per mille**: https://github.com/QGEP/QGEP/discussions/766 and https://github.com/QGEP/QGEP/issues/776 - put on [Bugfixes Roadmap](https://github.com/teksi/Home/issues/24) to be corrected and merged: https://github.com/QGEP/datamodel/pull/195
* qgepgwat2ili issues:
  + [Missing parameters ili2pg when password not set in pg_conf #76](https://github.com/QGEP/qgepqwat2ili/issues/76) -> ask for missing password -> put on Bugfixes Roadmap to be fixed by opengis, OD will think about good way of implementation
  + [2022 11 add sia405 to kek export #84](https://github.com/QGEP/qgepqwat2ili/pull/84) - needs fix for testdata [2022-12-fix-testdata changed reference #73](https://github.com/QGEP/qgepplugin/pull/73) and [ 2022-12-fix-testdata add ilival.logs / add dataset with errors #87 ](https://github.com/QGEP/qgepqwat2ili/pull/87) OD reviewed fix for testdata. Decision: SB takes out test with invalid testdata. Then put on Bugfixes Roadmap to be merged by opengis.
* [Identify critical bug fixes](https://github.com/QGEP/QGEP/issues?q=is%3Aissue+is%3Aopen+label%3ACritical): Two new critical bugs have been worked on and identified as QGIS Upstream issues that should be fixed with QGIS 3.28.2
  + Multiedit works not with QGEP #739 - Testing needed with QGIS 3.28.2 after 2022-12-16, did not make it into 3.28.1
  + ['nan' values on reaches makes the layers export fail #737](https://github.com/QGEP/QGEP/issues/737) - OK
  + new [Wrong orientation = 0 in label export #775](https://github.com/QGEP/QGEP/issues/775) - put on Bugfixes Roadmap QGIS 3.28.2 to be fixed by opengis
  + new [QGIS 3.28.1 Bug on inserting manually altitude to reach points #779](https://github.com/QGEP/QGEP/issues/779) - added by AP, critical, AP checks on reason of this issue, please support with testing on other systems - then add to bugfix roadmap and open issue on QGIS (AP).
* SWMM Enhancements - ready for testing. SB and OD reviewed and added some comments. [Defined schedule for releasing TEKSI 1.7.0 (maybe rename to 2022.2 final release of qgep)](https://github.com/teksi/Home/issues/6) , release number for delta 1.5.8 (TP)
  + Datamodel: https://github.com/QGEP/datamodel/pull/190
  + Plugin: https://github.com/QGEP/qgepplugin/pull/72 
  + Docs: https://github.com/QGEP/docs/pull/198
  + Follow up work: create testdataset and define, which cases of special structures from the VSA-Wiki list of Erfassungsbeispiele should be supported. (SB, TP)
* Additional views added to datamodel - need to be integrated also to the [new project file 2023](https://github.com/QGEP/QGEP/issues/772):
  + [Create vw_infiltration_installation and vw_wwtp_structure views #189 (RB)](https://github.com/QGEP/datamodel/pull/189)
  + [add views for VSA-DSS subsystem property drainage #191 (CM)](https://github.com/QGEP/datamodel/pull/191)
* Bugfix 
  + [Handle null data_media path for file url #194 (RB) ](https://github.com/QGEP/datamodel/pull/194)
* In testing the import of Wincan 2008 xtf KEK data, there were some issues with the import wizard (automatic matching of manhole / channel) 
  + [ User interface: reaches are not suggested using from_point_identifier and to_point_identifier #89 ](https://github.com/QGEP/qgepqwat2ili/issues/89) and [ User interface: user cannot assign a wastewater structure when importing data #88 ](https://github.com/QGEP/qgepqwat2ili/issues/89). SB could not confirm these errors on his QGIS installation. Maybe a language problem of the project file? Needs further research (SB).
* Thanks to everyone for all inputs, feedback, testing and bringing forward TEKSI this year. 

Next meeting: [January 10th, 2023 13:30 - 15:00](https://github.com/teksi/Home/wiki/Meeting-2023-01-10-(Technical-Group))