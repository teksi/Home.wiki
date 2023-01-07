Time: 13:30 - 15:00
Place: Online

Coordination:
Arnaud Poncet-Montanges (Technical Group Secretary)

Invited:
Urs Kaufmann (Holinger Thun) (UK),  Timothée Produit (Alpnetsystem SA (ig-group)) (TP), Peter Zamudio (geopoint lütolf AG) (PZ),  Stefan Burckhardt,
Saeid Rezvani (Sutter Ingenieur- und Planungsbüro AG)(SR), Kevin André (SIGE) (KA), Noemi Romano (Lausanne) (NR), Jean-Pierre Dupuy (Morges) (JD), Denis Rouzaud (DR), Olivier Dalang (OD)

Topics (please add your topics):
* Minimal requirements for TEKSI (OD) - discuss and finalize proposed ranges
* Calculation slope per mille: https://github.com/QGEP/QGEP/discussions/766 and https://github.com/QGEP/QGEP/issues/776 - OK
* qgepgwat2ili issues:
  + [Missing parameters ili2pg when password not set in pg_conf #76](https://github.com/QGEP/qgepqwat2ili/issues/76) -> ask for missing password -> put on Bugfixes Roadmap to be fixed by opengis, OD will think about good way of implementation
  + [2022 11 add sia405 to kek export #84](https://github.com/QGEP/qgepqwat2ili/pull/84) - needs fix for testdata [2022-12-fix-testdata changed reference #73](https://github.com/QGEP/qgepplugin/pull/73) and [ 2022-12-fix-testdata add ilival.logs / add dataset with errors #87 ](https://github.com/QGEP/qgepqwat2ili/pull/87) OD reviewed fix for testdata. Decision: SB takes out test with invalid testdata. Then put on Bugfixes Roadmap to be merged by opengis.

* [Identify critical bug fixes](https://github.com/QGEP/QGEP/issues?q=is%3Aissue+is%3Aopen+label%3ACritical): Two new critical bugs have been worked on and identified as QGIS Upstream issues that should be fixed with QGIS 3.28.2
  + Multiedit works not with QGEP #739 - Testing needed with QGIS 3.28.2 after 2022-12-16, did not make it into 3.28.1
  + ['nan' values on reaches makes the layers export fail #737](https://github.com/QGEP/QGEP/issues/737) - OK
  + new [Wrong orientation = 0 in label export #775](https://github.com/QGEP/QGEP/issues/775) - UK found solution 
  + new [QGIS 3.28.1 Bug on inserting manually altitude to reach points #779](https://github.com/QGEP/QGEP/issues/779) - added by AP, critical, AP checks on reason of this issue, please support with testing on other systems - then add to bugfix roadmap and open issue on QGIS (AP).


* In applying the export of INTERLIS data, in wastewater_structures with e.g. overflow [the second wastewater_node is not exported when using a selection]( Additional wastwater_nodes not exported with Limit to selection #93 ) - SB developed together with Florian a fix for this: https://github.com/QGEP/qgepqwat2ili/pull/94

* In testing the import of Wincan 2008 xtf KEK data, there were some issues with the import wizard (automatic matching of manhole / channel) 
  + [ User interface: reaches are not suggested using from_point_identifier and to_point_identifier #89 ](https://github.com/QGEP/qgepqwat2ili/issues/89) - SB found reason - [matching was done on wastewater_node.identifier instead of wastewater_structure.identifier](https://github.com/QGEP/qgepqwat2ili/issues/95). Proposed change: https://github.com/QGEP/qgepqwat2ili/pull/96
  + [ User interface: user cannot assign a wastewater structure when importing data #88 ](https://github.com/QGEP/qgepqwat2ili/issues/89). SB could not confirm these errors on his QGIS installation. Maybe a language problem of the project file? Needs further research (SB).


* others - please add

Next meeting: [February 14th, 2023 13:30 - 15:00](https://github.com/teksi/Home/wiki/Meeting-2023-02-14-(Technical-Group))