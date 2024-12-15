Time: 13:30 - 14:30
Place: Online

Coordination:
Arnaud Poncet-Montanges (Technical Group Secretary) (APM)

Present: 
* Urs Kaufmann (Holinger Thun) (UK),  Stefan Burckhardt, Lukas Wiss (geowerkstatt), Sandro Gassmann (geopoint lütolf AG) (SG), Timothée Produit (Alpnetsystem SA (ig-group)) (TP), Jean-Pierre Dupuy (Morges) (JD)

Excused:
* Saeid Rezvani (Sutter Ingenieur- und Planungsbüro AG)(SR)

# Agenda - please add your topics

## Organisation

* List of small wins in 2024?
  - Possibility of INTERLIS Import
  - Efforts for the future on how to evolve - Projects 9A CI and 9B TMMT: first results December 18th, presentation mid January 15th (final results of conception phase for 9A and 9B)
  - New options of QGIS implemented in the project - constraints, [styles/colors](https://teksi.github.io/wastewater/user-guide/layerexplanations/twwproject.html#styles-project-colors), [map themes](https://teksi.github.io/wastewater/user-guide/layerexplanations/twwproject.html#map-themes), [project variables](https://teksi.github.io/wastewater/user-guide/layerexplanations/twwproject.html#variables)
![](https://teksi.github.io/wastewater/_images/properties_projectcolors.jpg)
![](https://teksi.github.io/wastewater/_images/mapthemes.jpg)
![](https://teksi.github.io/wastewater/_images/properties_variables.jpg)

  - [Geometry synchronization](https://teksi.github.io/wastewater/user-guide/digitizing/digitizingwastewaterstructures.html#geometry-synchronization) - If a cover level changes, the Z value of the cover’s geometry will be adjusted. When the geometry changes, the co_level attribut is adjusted as well. If both values change, the level takes precedence ...
  - Improved documentation for how to translate, re-implement translation system also to TEKSI District heating https://github.com/teksi/Home/wiki/TEKSI-Translation-Guide
  - QGIS enhancement proposals out of the work of TEKSI - blank spaces in relations (new there is a warning), [Add an option to copy and paste widget configuration settings](https://github.com/qgis/QGIS/issues/58971), [Show widget type](https://github.com/qgis/QGIS/issues/58973) [translation of project](https://github.com/qgis/QGIS/issues/59609), [Use of autocomplete / dropdown widget for layers lists in QGIS](https://github.com/qgis/QGIS/issues/54957)
  - [Protoype for TEKSI District Heating](https://github.com/teksi/district_heating)
  - POC that a new TEKSI module can be built on the same architecture principales and definitions in the Developers guide
  - Identification of harmonization needs - and starting to implement - also on qwat
  - Improved Development Guide https://github.com/teksi/Home/wiki/TEKSI-Developer-Guide
  - TEKSI Wastewater - all the pre-releases - variables in the project file
  - Check on production readyness of tww - check if prefix is set, check if Default values for metaattributes are set
![grafik](https://github.com/user-attachments/assets/2162e9ba-7f97-4cc3-a1c4-5d0563a17532)
![grafik](https://github.com/user-attachments/assets/bffe05cd-5bca-40e4-a7d3-5877e35a7499)

  - Default values for dataowner / provider
  - Update Symbology button
![grafik](https://github.com/user-attachments/assets/37c78196-d381-43f6-b45f-268274bf6aaa)
![grafik](https://github.com/user-attachments/assets/dc996f2b-c0a6-477f-bbdd-4aba5095d19b)

  - Disable / Enable Symbology Triggers on tww - should be backported to qgep also?
![grafik](https://github.com/user-attachments/assets/e47e999a-714c-41d3-8ac0-be9c65acd44a)

  - Improved INTERLIS import / export speed!
  - Improved selection options on export (not yet 100%)
  - [Advanced import options on INTERLIS Import](https://teksi.github.io/wastewater/admin-guide/interlis-io/index.html#interlis-import) - Update / append, selection / deselection of full classes and/or datasets
![grafik](https://github.com/user-attachments/assets/81a9c0d9-e5d0-4c7f-a51d-09728e9fc786)
![grafik](https://github.com/user-attachments/assets/2a4d05f4-f346-43b6-aacd-aab1f796305f)
![grafik](https://github.com/user-attachments/assets/b78ff0fc-1784-4b28-bff0-5f689001c7f6)

  - Description and offers for 9C TEKSI INTERLIS Tools (TIT)
  - [TWW Extension Guide](https://teksi.github.io/wastewater/extensions-guide/index.html)
  - [AG64/96 Extension](https://teksi.github.io/wastewater/extensions-guide/agxx/index.html)
  - ...

## Technical discussion
* TEKSI Wastewater pre-release 2020.0.4: missing issues for release 2020.1
  - QGIS translation process - some work needed there to be able to fully translate the new tww project
  - Adaption in project file: Bio_ecol_assesment - new class prefix out of datamodel change: 

* qgep missing issues for release 1.6.5
  - t_basket for VSA-KEK (Damiano) https://github.com/QGEP/qgepqwat2ili/pull/183 
  - fix ARA Bauwerk export (Stefan) https://github.com/QGEP/qgepqwat2ili/pull/178

* QGIS Switzerland enhancement proposal
  - dxf export special character  (Sorry, tried with the encoding ISO-8859-1 (works not), but with cp1250 or cp1252 it's ok for ‰ or for ä) - seems to be solved with this hint.
  - Multiedit https://github.com/qgis/QGIS/issues/51623, https://github.com/QGEP/QGEP/issues/739 - re-check and else write proposal (SB)

* Qt6 compatibility
  - see hints in https://github.com/orgs/teksi/discussions/105

* New member: Marion Nappez, geoconseils SA will join from January

Next meetings:
* continue to use 2nd Tuesday in the month
* AP sends invitations
* Exception January - 3rd Tuesday - 20.1.2025 instead of 13.1.

