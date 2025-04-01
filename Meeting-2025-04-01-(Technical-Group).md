Time: 13:30 - 15:00
Place: Online

Coordination:
Arnaud Poncet-Montanges (Technical Group Secretary) (APM)

Invited:
* Urs Kaufmann (Holinger Thun) (UK),  Stefan Burckhardt, Lukas Wiss (geowerkstatt), Sandro Gassmann (geopoint lütolf AG) (SG), Timothée Produit (Alpnetsystem SA (ig-group)) (TP), Jean-Pierre Dupuy (Morges) (JD), 

Excused: Marion Nappez (GeoConseils SA) (MN)

# Agenda

## Organisation
* Feedback from General Assembly in Morges on 25th of March
  * Mission from the community to TEKSI :
  * Find a way to ensure code quality, releases publications for all TEKSI modules without having someone mandated to take charge of it :
https://github.com/orgs/teksi/discussions/122

## Projects
* Update from Developments 9AB Phase 2 (TP)
  * Development of phase 2 should start shortly, we are awaiting milestone dates from OpenGis.
  * Development should take approx 2 months, early testing should be available en of May.

## Practical demonstration 
* Practical demo on TEKSI District Heating 
[Documentation](https://github.com/teksi/Home/wiki/TEKSI-Translation-Guide)

## Technical discussion
### INTERLIS Import / Export
* [status survey_year and other "new" missing after import #571](https://github.com/teksi/wastewater/issues/571) - tested by Tom Meppiel. How can we add tests to make sure all attributes are matched on import / export? (SB)
* [Documentation OID handling #549](https://github.com/teksi/wastewater/issues/549) - Suggested Pull request https://github.com/teksi/wastewater/pull/578 (AP)
* [INTERLIS Import - change of last_modification #572](https://github.com/teksi/wastewater/issues/572): Discuss wanted behavior as basis for enhancements (SB)

### GUI
* [Drainage chanel too wide #558](https://github.com/teksi/wastewater/issues/558) - second blue hint not in control of TEKSI code. Suggestion: leave as is for now. (UK)

### Project File
* [Update qgs project from @urskaufmann #559](https://github.com/teksi/wastewater/pull/559) (UK/AP)
* vw_tww_wastewater_structure.identifier ≠ wastewater_structure.identifier; Where does the view get's the identifier (ws.identifier)? We don't use the obj_id as identifier. We use our own manhole numbering and do not want to lose them. (SG)

## Plugin
* Latest release of tww in QGIS Plugin Repo? Download from zip is quite complicated as you have to unzip and the zip the subfolder to be able to install it. (SB)

## Translation
* Value Map widgets fix :  https://github.com/qgis/QGIS/pull/60744
_C'est dispo actuellement dans 3.42.1 et sera dispo dans 3.40.6 qui sort le 18 avril._

## Diverses
* https://hub.qgis.org/map-gallery/ - do we want to add a map from TEKSI? (SB)

Next meetings:
* [May 13th, 2025 13:30 - 15:00](https://github.com/teksi/Home/wiki/Meeting-2025-05-13-(Technical-Group))

Other dates:
* Mi 14. Mai : Gründungsversammlung AV-QGIS, Hotel Olten, Olten
* 2./3. Juni : QGIS User Conference, Norrköping Schweden
* Di 17. Juni : Anwendertreffen QGIS-CH, Universität Bern Tobler
* 14.-20. Juli: FOSS4G Europe 2025, Mostar, Bosnia-Herzegovina
* Do 13. Nov: Journée Romande de la Géoinformation, SwissTech Convention Center, ETH Lausanne 
* 17.-23. Nov.: FOSS4G 2025, Tāmaki Makaurau NZ
