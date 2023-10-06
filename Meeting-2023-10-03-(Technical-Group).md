Time: 13:30 - 14:30
Place: Online

Coordination:
Arnaud Poncet-Montanges (Technical Group Secretary)

Present: Urs Kaufmann (Holinger Thun) (UK), Sandro Gassmann (geopoint lütolf AG) (PZ), Stefan Burckhardt, Jean-Pierre Dupuy (Morges) (JD)

Excused: Timothée Produit (Alpnetsystem SA (ig-group)) (TP), Saeid Rezvani (Sutter Ingenieur- und Planungsbüro AG)(SR)

# Protocol

## Projects review

### VSA-DSS 2020 Adaption:
 - [x] Project VSA 2020 is starting developpement phase! 👍 -> APM presents the new GitHub Module architecture (simplified and more accessible for everyone)

### Distance heating module:
 - [x] Distance heating : Project definition by JD has been handed in to the board
 - [x] Board request : Review points 1 Obtenir un guide de développement officiel pour un module TEKSI , 2 Analyser le modèle de données MDD TEKSI-CAD, 3 Ouvrir un espace de travail GITHUB pour le module TEKSI-CAD and 4 Déterminer le modèle de licence Open Source du module TEKSI-CAD of Distance heating project definition and give a feedback to JD. 
 - [x] Discussion about which classes from SIA405 model are minimum need: Ouvrages, Cable and Point de cable (Fernwirkkabel). Discussion about whether Trace is also needed. SG states, that this is also discussed in a technical group of the canton Lucerne (raumdatenpool), but no conclusion yet - keep in contact.
- [ ] Developers guide (point 1) see https://github.com/orgs/teksi/discussions/90 and https://github.com/orgs/teksi/discussions/93
- [ ] SB will make a proof of concept sql create for these classes -> 2. Groupe de travail should make analysis of difference using the object catalog from SIA405, Merkblatt 2015
- [ ] APM will work on 3

![diagramm_des_classes_CAD](https://github.com/teksi/Home/assets/1265865/78f76801-511e-4080-8648-14f594c3d3a1)


## Features review

### QGEP Release 1.6.1

Pull requests for a next 1.6.1 release are ready. Release is needed quickly as Import / Export for VSA-DSS is a long awaited overdue feature. Some additional improvements are also nice to have: 
   - [x] Datamodel see https://github.com/QGEP/datamodel/pulls, CM and SB have finished open points and cleared overlaps
   - [x] qgepqwat2ili see https://github.com/QGEP/qgepqwat2ili/pulls - Main new feature is the support of additional models (VSA-DSS) in INTERLIS import / export. There is a patch for qwat matching so that tests will also work - push first. And two small bugfix patches: https://github.com/QGEP/qgepqwat2ili/pull/130 and https://github.com/QGEP/qgepqwat2ili/pull/111 that should be taken along. https://github.com/QGEP/qgepqwat2ili/pull/94 needs a short coe review by opengis and then can also be taken along
   - [x] Plugin see https://github.com/QGEP/qgepplugin/pull/97/files: Release 1.6.1 has to be added to the list of available releases during integration process

## Sustainability review

 - [x] Developper's Guide : https://github.com/teksi/Home/wiki/TEKSI-Developer-Guide - first draft from APMhas been extend by SB. Short review and adding of additional topics. Should be continually extended during VSA-DSS 2020 adaption project. Relevant points for Distant heating module project are already there and can be referenced in project description.
 - [x] Modules renaming : https://github.com/orgs/teksi/discussions/90 - discussed an defined as binding for Developers guide.
 - [x] Contributor's Guide : https://github.com/teksi/Home/wiki/TEKSI-Contributor-Guide - short presentation and review. Dito.

## Diverse
 - [ ] Involve more contributions from Providers and TEKSI actors, especially on the knowledge of the TEKSI GitHub environment: Idea to make a short online workshop to show how to contribute issues and use github to contribute code (with Windows / Linux clients).

Next meetings:
[October 17th, 2023 13:30 - 14:30](https://github.com/teksi/Home/wiki/Meeting-2023-10-17-(Technical-Group))