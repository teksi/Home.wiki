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

Topics (please add your topics):
* Schedule Technical meetings 2023 - will be continued every 2nd Tuesday, AP will send invitation for 2023
* [Roadmap 2023 and beyond](https://github.com/teksi/Home/wiki/TEKSI-modules-releases-and-roadmap): **Prepare QGEP 2023 -> QGIS 3.28.1 will be the new LTR for next year / postgres 10+ (since 1.5.5) **: SB shows excel with detailed roadmap. General principle is to follow the QGIS Release cycle with a major release and two minor releases. TEKSI will then follow this cycle 5-6 weeks later. With that we build up on a stable QGIS version. Each season of the year has it's special focus.
* Minimal requirements are discussed. Define supported range e.g. Postgres 11- **14** -15 (bold version is recommended for new users. OD will make proposal of Minimal / maximal requirements for next meeting. SB will share excel.
* [Feature and bug roadmap list github](https://github.com/orgs/teksi/projects/2/views/7): To get an overview and be able to manage releases all new feature requests and bug fixes are added to a new github table. Various tabs allow the overview, time planning, issues per release etc. AP and SB added all idea features that are known and added the features developed this year. This table should be maintained from now on. 

It includes the status from the New feature request process:

![<img src="[220324-evolution-FR.png](https://www.teksi.ch/wp-content/uploads/220324-evolution-FR.png)" width="150"/>](https://www.teksi.ch/wp-content/uploads/220324-evolution-FR.png)


and the bug fix process:
[<img src="[image.png](https://www.teksi.ch/wp-content/uploads/220324-correction-FR.png)" width="50"/>](https://www.teksi.ch/wp-content/uploads/220324-correction-FR.png)

![<img src="[220324-correction-FR.png](https://www.teksi.ch/wp-content/uploads/220324-correction-FR.png)" width="150"/>](https://www.teksi.ch/wp-content/uploads/220324-correction-FR.png)

* **Calculation slope per mille**: https://github.com/QGEP/QGEP/discussions/766 and https://github.com/QGEP/QGEP/issues/776
* qgepgwat2ili issues:
  + [Missing parameters ili2pg when password not set in pg_conf #76](https://github.com/QGEP/qgepqwat2ili/issues/76) -> ask for missing password -> put on Bugfixes Roadmap to be fixed by opengis, OD will think about good way of implementation
  + [2022 11 add sia405 to kek export #84](https://github.com/QGEP/qgepqwat2ili/pull/84) - needs fix for testdata [2022-12-fix-testdata changed reference #73](https://github.com/QGEP/qgepplugin/pull/73) and [ 2022-12-fix-testdata add ilival.logs / add dataset with errors #87 ](https://github.com/QGEP/qgepqwat2ili/pull/87) please review fix for testdata OD. Decision: SB takes out test with invalid testdata. Then put on Bugfixes Roadmap to be merged.
* [Identify critical bug fixes](https://github.com/QGEP/QGEP/issues?q=is%3Aissue+is%3Aopen+label%3ACritical): One new critical bugs have been worked and identified as QGIS Upstream issues on and should be fixed with QGIS 3.28.2
  + Multiedit works not with QGEP #739 - Testing needed with QGIS 3.28.2 after 2022-12-16, did not make it into 3.28.1
  + ['nan' values on reaches makes the layers export fail #737](https://github.com/QGEP/QGEP/issues/737) - OK
  + [Wrong orientation = 0 in label export #775](https://github.com/QGEP/QGEP/issues/775) - put on Bugfixes Roadmap QGIS 3.28.2 to be fixed by opengis
* SWMM Enhancements - ready for testing. Define schedule for releasing, define release number for delta (TP)
  + Datamodel: https://github.com/QGEP/datamodel/pull/190
  + Plugin: https://github.com/QGEP/qgepplugin/pull/72 
  + Docs: https://github.com/QGEP/docs/pull/198
* Additional views added to datamodel:
  + [Create vw_infiltration_installation and vw_wwtp_structure views #189 (RB)](https://github.com/QGEP/datamodel/pull/189)
  + [Create vw_infiltration_installation and vw_wwtp_structure views #189 (RB)](https://github.com/QGEP/datamodel/pull/189)


Next meeting: January 10th, 2023