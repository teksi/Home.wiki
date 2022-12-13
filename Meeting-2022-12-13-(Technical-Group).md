# Agenda Tuesday December 13th, 2022

Focus: Technical Group Meeting 

Time: 13:30 - 15:00
Place: Online

Coordination:
Arnaud Poncet-Montanges (Technical Group Secretary)

Invited
Urs Kaufmann (Holinger Thun) (UK),  Timothée Produit (Alpnetsystem SA (ig-group)) (TP), Peter Zamudio (geopoint lütolf AG) (PZ),  Stefan Burckhardt,
Saeid Rezvani (Sutter Ingenieur- und Planungsbüro AG)(SR), Kevin André (SIGE) (KA), Noemi Romano (Lausanne) (NR), Jean-Pierre Dupuy (Morges) (JD), Denis Rouzaud (DR), Olivier Dalang (OD)

Topics (please add your topics):
* Schedule Technical meetings 2023 (continue with 2nd Tuesday each month?)
* [Roadmap 2023 and beyond](https://github.com/teksi/Home/wiki/TEKSI-modules-releases-and-roadmap): **Prepare QGEP 2023 -> QGIS 3.28.1 will be the new LTR for next year / postgres 10+ (since 1.5.5) **
* Project list github
* **Calculation slope per mille**: https://github.com/QGEP/QGEP/discussions/766 and https://github.com/QGEP/QGEP/issues/776
* qgepgwat2ili issues:
  + [ Missing parameters ili2pg when password not set in pg_conf #76](https://github.com/QGEP/qgepqwat2ili/issues/76) -> ask for missing password
  + [2022 11 add sia405 to kek export #84](https://github.com/QGEP/qgepqwat2ili/pull/84) - needs fix for testdata [2022-12-fix-testdata changed reference #73](https://github.com/QGEP/qgepplugin/pull/73) and [ 2022-12-fix-testdata add ilival.logs / add dataset with errors #87 ](https://github.com/QGEP/qgepqwat2ili/pull/87) please review fix for testdata OD and merge if ok.
* [Identify critical bug fixes](https://github.com/QGEP/QGEP/issues?q=is%3Aissue+is%3Aopen+label%3ACritical)
  + [Wrong orientation = 0 in label export #775](https://github.com/QGEP/QGEP/issues/775)
* SWMM Enhancements - ready for testing. Define schedule for releasing, define release number for delta (TP)
  + Datamodel: https://github.com/QGEP/datamodel/pull/190
  + Plugin: https://github.com/QGEP/qgepplugin/pull/72 
  + Docs: https://github.com/QGEP/docs/pull/198
* Additional views Create vw_infiltration_installation and vw_wwtp_structure views #189 (RB)
  + Datamodel: https://github.com/QGEP/datamodel/pull/189


Next meeting: January 2023 - to be defined (suggestion January 10th, 2023)