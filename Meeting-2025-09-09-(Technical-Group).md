Time: 13:30 - 15:00
Place: Online

Coordination:
Arnaud Poncet-Montanges (Technical Group Secretary) (APM)

Present:
* Urs Kaufmann (Holinger Thun) (UK),  Stefan Burckhardt, Lukas Wiss (geowerkstatt), Peter Zamudio (geopoint lütolf AG) (SG), Timothée Produit (Alpnetsystem SA (ig-group)) (TP), Jean-Pierre Dupuy (Morges) (JD), Marion Nappez (GeoConseils SA) (MN)

# Topics

## Organisation
* [Registration for the TEKSI User Day is now open.](https://www.teksi.ch/atelier-nationale-teksi-4-novembre-2025-inscrivez-vous-des-maintenant/)


## Technical discussion
* [TMMT is published](https://github.com/teksi/TMMT). [Learn how to install, test and improve documentation](https://github.com/orgs/teksi/discussions/125). Contributions welcomed to finish next phase quickly (APM)
* TEKSI User Day 2025 - topics for the user group part (APM) contributions from User group to Service provider group:
  - How to use github:
     + General short introduction (overview, how to get infos about issues, roles, ...)
     + How to respond to a discussion or issue
     + How to open an issue for bug report (documentation or plugin)? 
     + How to make a pull request where I already add the corection of e.g. the documentation (typo)
     + Advanced features
  - How to contribute to the translations? 
     + How to login to transifex
     + Of the documentation
     + Of the plugins
     + Of the project
     + Detailed introduction to the [TEKSI Translation Guide](https://github.com/teksi/Home/wiki/TEKSI-Translation-Guide)
  - Demo of latest project file (hopefully including translation)
     + Log cards
     + new view channel maintenance for VSA-KEK
     + Multi Symbol Layer Styles (how can they be adapted e.g. to display owner?)
     + ...

* Next Release 2025.0 or 2025.1 - how do we get there - open tasks? (APM / UK)
  [x] [latest version of project file](https://github.com/teksi/wastewater/pull/732)
  [ ] [Not all Views are created when deploying via oqtopus (COMMIT missing?) #697](https://github.com/teksi/wastewater/issues/697)
  [ ] [ilivalidator 1.4.7 bug](https://github.com/teksi/wastewater/issues/687) - how to proceed? Programming error was recognized by ce
  [ ] Add 1:250 scale for Export Leitungskataster - fix open
  [ ] [Tab File not configured](https://github.com/teksi/wastewater/issues/272)
  [ ] [Add description to value list fields in forms](https://github.com/teksi/wastewater/issues/716)
  [ ] other open issues?

* Suggestion for QGIS Improvements: Translation of labels: Currently forms, layers, ... [can be translated, but no labels](https://github.com/qgis/QGIS/issues/63134) and (https://github.com/qgis/QGIS/issues/60255) @ponceta - can you check with opengis how to progress?

* General question - how can we best maintain QGIS Project ? What are the current challenges? What should be standardized to maintain x similar projects?
  - [Configure editing form widgets using PyQGIS](https://gisunchained.wordpress.com/2019/09/30/configure-editing-form-widgets-using-pyqgis/) - a way to maintain our TEKSI Projects? (SB)
  - [QGIS 2025 - Dynamic layers : a single project to rule them all (Etienne Trimaille)](https://www.youtube.com/watch?v=UQOckkcZWvQ&list=PLi6mvse6ZEOx3REy1Dr0JFOWxVOxkqEY7&index=48) - [Plugin Dynamic Layer](https://plugins.qgis.org/plugins/dynamic_layers/#plugin-details) - maintain same project for different municipalities
  - Management of all layer definitions using QLR instead of QGS [QGIS docs](https://docs.qgis.org/latest/en/docs/user_manual/appendices/qgis_file_formats.html)

* Using QGIS for publishing online
  - [Georama Workshop (Opengis)](https://www.opengis.ch/de/2025/03/25/georama-workshop-pioneering-the-future-of-geodata-infrastructure/) and https://docs.georama.io/

* [Videos from all talks 2-3 June 2025, Norrköping, Sweden on Youtube](https://www.youtube.com/playlist?list=PLi6mvse6ZEOx3REy1Dr0JFOWxVOxkqEY7)

* New features QGIS 3.44:
![](https://qgis.org/project/visual-changelogs/visualchangelog344/images/projects/3807b5d1851cc87bda040f637e1f4024bc11c58a.png)
  + [Feature: Switch between field names and field aliases in forms ](https://qgis.org/project/visual-changelogs/visualchangelog344/#feature-switch-between-field-names-and-field-aliases-in-forms) ([Video](https://youtu.be/5a02yaDKAiE?t=255)) including     
     - Orphan fields are highlighted in the Form Layout, emulating the UX of broken relations.
     - Improvements in **broken relations**: retain relation names when the relation is still available in the relation manager,
     - Feature: Add a search box to Atrributes Form Designer 
  + Bugfix: Project translation only happening for .qgs, not .qgz

Next meetings:
* [October 14th, 2025 13:30 - 15:00](https://github.com/teksi/Home/wiki/Meeting-2025-10-14-(Technical-Group))

