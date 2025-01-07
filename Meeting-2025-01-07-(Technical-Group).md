Time: 13:30 - 15:00
Place: Online

Coordination:
Arnaud Poncet-Montanges (Technical Group Secretary) (APM)

Present:
* Urs Kaufmann (Holinger Thun) (UK),  Stefan Burckhardt, Lukas Wiss (geowerkstatt), Sandro Gassmann (geopoint lütolf AG) (SG), Timothée Produit (Alpnetsystem SA (ig-group)) (TP), Jean-Pierre Dupuy (Morges) (JD), Marion Nappez (GeoConseils SA) (MN)
# Topics

## Organisation
* Welcome to Marion Nappez from Geoconseils SA
* Protocol of December meeting was illustrated with [images of results achieved in 2024.](https://github.com/teksi/Home/wiki/Meeting-2024-12-10-(Technical-Group)#organisation) and some of these are also posted on www.teksi.ch
* Newsletter was sent out with overview of results achieved in 2024

## GOALS FOR 2025
The technical group members share their goals for this year:

In 2025 we aim to ...

* Meet once every month to
    * Discuss and tackle technical issues regarding TEKSI Modules and QGIS
    * Exchange ideas and improvements for TEKSI Modules and QGIS
* [Data in water distribution](https://github.com/orgs/teksi/discussions/116) - SVGW / SSIG Technical day november 2023 - basis for TEKSI water developments - expected for 2025 / 2026
* qwat maintenance as end of life is delayed to end of 2026.
* Ease release process and code integration (CI) 9A project (AP)
* Migrate from qgep to tww (Pully, Holinger, geoconseils, ig group, geopoint lütolf)
* New datamodel tool (9B)
* New TEKSI INTERLIS Tools (TIT) - 9C
* Batch export INTERLIS from tww to geoportal (geopoint lütolf) - needs re-implementation of batch export (as was available in qgepqwat2ili)
* Integrate new data models Protection tube and Control cables in qwat, tww and tdh
* Use VSA-DSS and VSA-KEK classes and new features such as linear referencing
* First release of TEKSI District Heating (Morges)
* Export SIRE and History Viewer integration on qwat / tww (geoconseils)
* Migration Geonis to twww (Morges)
* Support construction permit process with QGIS and geocity application (Morges)
* Integrate qfield for communities with modules tww / qgep (ig group)

## Work in Progress

* 9A/B/C Project : Tools and processes for installing, managing and updating TEKSI modules - next presentations 8.1 and 16.1. (to steering commitee)

## QGIS new features
New LTR ahead: [3.40](https://qgis.org/resources/roadmap/)

These new features might be of interest for TEKSI modules
* [Feature: Add “Linear Referencing” symbol layer type](https://www.qgis.org/project/visual-changelogs/visualchangelog340/#feature-add-linear-referencing-symbol-layer-type) - interesting new feature to visualize channel damages from VSA-KEK import on reach (since ([3.40](https://www.qgis.org/project/visual-changelogs/visualchangelog340))
![ac3d8027aaa1dce55a600831bbe0a51d890f9206](https://github.com/user-attachments/assets/fe3bda0e-fbb9-4a94-b988-991de08cd6a0)
* [Feature: Introduce stacked diagrams ](https://www.qgis.org/project/visual-changelogs/visualchangelog340/#feature-introduce-stacked-diagrams) - e.g. to display public and private length of sewer system per community (since ([3.40](https://www.qgis.org/project/visual-changelogs/visualchangelog340))
![](https://www.qgis.org/project/visual-changelogs/visualchangelog340/images/entries/798c8f7ffe9acd928e7df5820212b39f22ef42fd.png)
* [Feature: Allow users to save expression functions in QGIS project file](https://www.qgis.org/project/visual-changelogs/visualchangelog340/#feature-allow-users-to-save-expression-functions-in-qgis-project-file) - to discuss if this would facilitate certain things. (since ([3.40](https://www.qgis.org/project/visual-changelogs/visualchangelog340))
![](https://www.qgis.org/project/visual-changelogs/visualchangelog340/images/entries/fb459ca9362a65771713ed9b571b12a265e0b45d)
* [Feature: Add circles intersection digitizing tool](https://www.qgis.org/project/visual-changelogs/visualchangelog340/#feature-add-circles-intersection-digitizing-tool) - supports now construction of points with two measure
![](https://www.qgis.org/project/visual-changelogs/visualchangelog340/images/entries/990ee4bd78f0d0732ca02562ce953bed4c9443a8.png)
* [Feature: Add maximum distance setting for point labels](https://www.qgis.org/project/visual-changelogs/visualchangelog338/#feature-add-maximum-distance-setting-for-point-labels) - might be used to improve placement of labels (since ([3.38](https://www.qgis.org/project/visual-changelogs/visualchangelog338))
![](https://www.qgis.org/project/visual-changelogs/visualchangelog338/images/entries/cf8223309d9bf77cf5634a7166706e3b9841bda9.png)
* [Feature: Add z range filter option for layout maps](https://www.qgis.org/project/visual-changelogs/visualchangelog338/#feature-add-z-range-filter-option-for-layout-maps) - could allow to easily find out if canalisation is in the groundwater or not (since ([3.38](https://www.qgis.org/project/visual-changelogs/visualchangelog338))
![](https://www.qgis.org/project/visual-changelogs/visualchangelog338/images/entries/c7f2cc35cfaf4a101ee2be654688142fb83ac055.gif)
* see also [Feature: Add @map_z_range variables reflecting the map’s z range values](https://www.qgis.org/project/visual-changelogs/visualchangelog338/#feature-add-map_z_range-variables-reflecting-the-maps-z-range-values)
![](https://www.qgis.org/project/visual-changelogs/visualchangelog338/images/entries/ab7a53d114337665cded7fd178658144222d1962.gif)
* [Feature: Duplicate policy on fields when duplicating features](https://www.qgis.org/project/visual-changelogs/visualchangelog338/#feature-duplicate-policy-on-fields-when-duplicating-features) - to better specify if an attribute should be copied or not when beeing duplicated (e.g. when cutting reaches - see [https://github.com/teksi/wastewater/issues/422](https://github.com/teksi/wastewater/issues/422)) (since ([3.38](https://www.qgis.org/project/visual-changelogs/visualchangelog338))
![](https://www.qgis.org/project/visual-changelogs/visualchangelog338/images/entries/76e7f27309a07b9bb7e61a074efa81c1340bfbed)
* [Feature: Allow users to override the layer names exported to DXF](https://www.qgis.org/project/visual-changelogs/visualchangelog338/#feature-allow-users-to-override-the-layer-names-exported-to-dxf) - sponsored by QGIS Switzerland (initiated by Urs(?))
![](https://www.qgis.org/project/visual-changelogs/visualchangelog338/images/entries/83f65d9f8afbd45ecc0fa6b2804a7981f6192e7e.png)
* [Feature: Add option ‘Use only selected features’ to DXF export [¶](https://www.qgis.org/project/visual-changelogs/visualchangelog338/#feature-add-option-use-only-selected-features-to-dxf-export)](https://www.qgis.org/project/visual-changelogs/visualchangelog338/#feature-add-option-use-only-selected-features-to-dxf-export) - now selection is also supported with dxf export!
![](https://www.qgis.org/project/visual-changelogs/visualchangelog338/images/entries/28e6ac14aac9b118efadc23167f795da2bc0c19c.png)
* [Feature: Import/ Export ‘DXF Export’ dialog settings](https://www.qgis.org/project/visual-changelogs/visualchangelog338/#feature-import-export-dxf-export-dialog-settings) - and saving Import / Export settings is now also implemented! All features sponsored by QGIS Switzerland
![](https://www.qgis.org/project/visual-changelogs/visualchangelog338/images/entries/7f343b6a090823e6a090f4a33423cdd52fb655a8)
* [Feature: Improved Export Layers to DXF algorithm](https://www.qgis.org/project/visual-changelogs/visualchangelog336/#feature-improved-export-layers-to-dxf-algorithm) - and more options (already since ([3.36](https://www.qgis.org/project/visual-changelogs/visualchangelog336))
* [Feature: Add elevation range to project properties](https://www.qgis.org/project/visual-changelogs/visualchangelog338/#feature-add-elevation-range-to-project-properties) - project definition of elevation range - easy way to secure that z values are within z range of community (since ([3.38](https://www.qgis.org/project/visual-changelogs/visualchangelog338))
![](https://www.qgis.org/project/visual-changelogs/visualchangelog338/images/entries/c9f0765306562047cdba7a675587d484d5a7ce51.png)
* [Feature: Python support in Qt6 builds](https://www.qgis.org/project/visual-changelogs/visualchangelog336/#feature-python-support-in-qt6-builds) - QGIS 3.36 brings support for running Python under Qt 6 builds, and enables use of the PyQGIS library within Qt 6. This is a significant milestone in our ongoing journey towards full support for Qt 6! - see [also end of life qt5 Discussion](https://github.com/orgs/teksi/discussions/105)
* [Order entries in value relation widget](https://wishlist.merginmaps.com/changelog/order-entries-in-value-relation-widget)
![](https://vault.featureos.app/uploads/attachment/upload/thumb-8c5ec8a5ba2248428064f88e443436bc.png)

## Technical discussion
* adding descriptions and an extra display value (that includes special characters and spaces) de, fr, en, it to value list tables and dictionary tables 
  - qwat: https://github.com/qwat/qwat-data-model/issues/389
  - tww: https://github.com/teksi/wastewater/issues/510
  - tdh: https://github.com/teksi/district_heating/issues/52

Next meetings:
* Q & A Migration 22.1. 9:00 -10:00  - SB will send out invitation with link to workshop slides from User Day 2024.
* [February 11th, 2025 13:30 - 15:00](https://github.com/teksi/Home/wiki/Meeting-2025-02-11-(Technical-Group))
* Q & A Migration 25.2 13:30 - 14:30
* Save the date: [Journée Romand de la geoinformation 13.11.2025](https://georomandie.com/) - TEKSI will be present in some forms (booth, maybe talk - see call for proposals)

