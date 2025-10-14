Time: 13:30 - 15:00
Place: Online

Coordination:
* Arnaud Poncet-Montanges (Technical Group Secretary) (APM)

Invited:
* Urs Kaufmann (Holinger Thun) (UK),  
* Stefan Burckhardt, 
* Sandro Gassmann (geopoint lütolf AG) (SG),
* Jean-Pierre Dupuy (Morges) (JD),
* Cyril Meder (Waldburger Ingenieure AG) (CM)

Excused:
* Timothée Produit (Alpnetsystem SA (ig-group)) (TP)
* Marion Nappez (GeoConseils SA) (MN)
* Lukas Wiss (geowerkstatt)

# Agenda - please add your topics

## Organisation

## QGEP and TWW Releases
* Additional qgep release 1.6.7 could be a new version with integrate latest improvements of export checks that help support migration 2015 -> 2020 for all members
* end of support of QGEP end of 2025
* end of life of QGEP end of 2026
* TEKSI Wastewater - next release 2025.0.2: Currently 2024.0.5 is available - how to proceed?

## Update on TMMT developments
* Bugfixing phase 2 till end of October
* New release will included following fixes :
  - [ ] Correct database initialization [#83](https://github.com/opengisch/oqtopus/issues/83)
  - [ ] Adequate right management initialization [#20](https://github.com/opengisch/oqtopus/issues/20)
  - [ ] Basic documentation [#53](https://github.com/opengisch/oqtopus/issues/53)

## Technical discussion
* [How to link wastewater structures without reaches #766](https://github.com/teksi/wastewater/discussions/766) (APM)
* New visualisations in project file (UK): 
  - Examination-Maintenance (no testdata yet?)
  - Log-cards (show how to add a new logcard) - idea of Stammkarten Tool
  - Rural
  - How to copy and adapt new styles - eg. for another attribute
* Integration of files: Does the integration of files work now? If no - what are the bottle necks? (SB)
  - https://github.com/teksi/wastewater/issues/272
  - https://github.com/teksi/wastewater/issues/305
* TWW Support for VGEP / PGEEi (Cyril)
* Additional DSS CHECKS e.g. on geometry: https://github.com/teksi/wastewater/issues/717#issuecomment-3291871432 (SB)
* reach (vw_tww_reach) is stored as 3D geometry, even if the base model is 2D. vw_tww_wastewater_structure (point), on the other hand, is stored as 2D geometry. Why is this the case? (SG)




Next meetings:
* [November 11th, 2025 13:30 - 15:00](https://github.com/teksi/Home/wiki/Meeting-2025-11-11-(Technical-Group))

