# Agenda Tuesday Ocotber 11th, 2022

Focus: Technical Group Meeting 

Time: 13:30 - 15:00
Place: Online

Coordination:
Arnaud Poncet-Montanges (Technical Group Secretary)

Present:
Urs Kaufmann (Holinger Thun) (UK),  Timothée Produit (Alpnetsystem SA (ig-group)) (TP), Peter Zamudio (geopoint lütolf AG) (PZ),  
Saeid Rezvani (Sutter Ingenieur- und Planungsbüro AG)(SR), Kevin André (SIGE) (KA), Noemi Romano (Lausanne) (NR), Jean-Pierre Dupuy (Morges) (JD), Olivier Dalang (OD)

Excused: Stefan Burckhardt (SB)

Topics (please add your topics):
* Update on SWMM enhancements -TP
* Update on INTERLIS Text Label export - SB did some testing and added some comments for OD to look at and fix: https://github.com/QGEP/QGEP/issues/552#issuecomment-1272220658
* [**Logs in xtf folder #77**](https://github.com/QGEP/qgepqwat2ili/issues/77): Please review comments and decide until when this should be implemented.
* Roadmap Work in progress : https://github.com/orgs/teksi/projects/2
* [Identify critical bug fixes](https://github.com/QGEP/QGEP/issues?q=is%3Aissue+is%3Aopen+label%3ACritical)

Check on status and prepared release with some / all of these bugfixes asap (end of October?)
 - [QGEP 1.5.5 and 1.5.6 datamodel releases #747](https://github.com/QGEP/QGEP/issues/747) (closed)
 - ['nan' values on reaches makes the layers export fail #737](https://github.com/QGEP/QGEP/issues/737) -> QGIS issue opened [QGIS #50507] (https://github.com/qgis/QGIS/pull/50507) (Discussion and Work in progress)
 - [Multiedit works not with QGEP #739](https://github.com/QGEP/QGEP/issues/739) -> [QGIS issue opened pull #50507](https://github.com/qgis/QGIS/pull/50507) (To be tested after 2022-11-18 QGIS 3.28.1)

New:
- [vw_qgep_reach is not dropped when updating #751](https://github.com/QGEP/QGEP/issues/751) (solved)
- [vw_qgep_reach not drawing the start and end line segments of a polygon. Problem caused by NAN #752](https://github.com/QGEP/QGEP/issues/752) - discuss roadmap in QGIS - new issue opened [QGIS #50510](https://github.com/qgis/QGIS/issues/50510) (confirmed and worked on)

- Open pull requests in https://github.com/QGEP/datamodel/pulls


Next meeting: [November 8th, 2022](https://github.com/teksi/Home/wiki/Meeting-2022-11-08-(Technical-Group))