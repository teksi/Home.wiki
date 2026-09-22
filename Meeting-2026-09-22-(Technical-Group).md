Time: 13:30 - 15:00
Place: Online

**Coordination:**
* Arnaud Poncet-Montanges (Technical Group Secretary) (APM)

**Invited:**
* Urs Kaufmann (Holinger Thun) (UK),
* Stefan Burckhardt (SB), 
* Lukas Wiss (geowerkstatt) (LW), 
* Sandro Gassmann (geopoint lütolf AG) (SG),
* Timothée Produit (Alpnetsystem SA (ig-group)) (TP), 
* Marion Nappez (GeoConseils SA) (MN)

**Excused :**
* Jean-Pierre Dupuy (Morges) (JD)

## 🤝 Organisation

### Defining clearer Missons for TEKSI specialized groups :
Cahier des charges du groupe technique :
https://docs.google.com/document/d/12Tro7mROEk7PzWu7FzESJCXJyVmiwtJAtVIZNX-iCJA/edit?usp=sharing

Pfilchtenheft der Technische Groupe :
https://docs.google.com/document/d/18CaVKTepT2XWb8BiFeTMDFnWVQ_wJlorqL6SS2O0KaA/edit?usp=sharing

### New Releases dates and schedule:

Wastewater Module (TWW): 
* [TWW Minor Release 2027.0 Detail planning](https://github.com/orgs/teksi/projects/7/views/1?filterQuery=milestone%3A%22TEKSI+Wastewater+2027.0%22) (new naming), 30. November 2026

<img width="1024" alt="Release 2027.0 Detail planning" src="https://github.com/user-attachments/assets/7d671d63-2029-42ea-afc4-c6274ad86f36" />

* and **Major Release 2027.1** (new naming) - see [updated Roadmap](https://github.com/teksi/Home/wiki/TEKSI-modules-releases-and-roadmap), 31.3.2027

Drinking Water Module (QWAT):
* [qwat 1.5.0](https://github.com/qwat/QWAT/milestone/17) - delayed to begin of October 2026
* [qwat 1.6.0](https://github.com/qwat/QWAT/milestone/19) - planned in parallel to TWW 2027.0, 30. November 2026
 
## 🗓️ Agenda
* October meeting will not take place due to the QGIS International User Conference in Laax.
* Next meeting [November 17th, 2026 13:30 - 15:00](https://github.com/teksi/Home/wiki/Meeting-2026-11-17-(Technical-Group))
* TEKSI User Day [27. November 2026 in Lausanne](https://www.teksi.ch/teksi-atelier-national-novembre-27-2026/) - save the date! Mini Workshops planned (SB) - workshop leaders wanted (SB)
* [TEKSI General Assembly 2027, March 5th, 2025 in Neuchâtel - save the date](https://www.teksi.ch/assemblee-generale-2027/)

## ✈️ Projects

### New TWW Length Profile
* Re-integrate the length profile functionality into TEKSI Wastewater based on new native QGIS length profile functionality ([#344](https://github.com/teksi/wastewater/issues/344))

`In QGEP the length profile is relying on several small python libraries to generate an illustration of a profile. It was one of the first, but very relevant functionalities of QGEP, and made it a unique selling argument for this module, as most other GIS Systems did not provide this tool.`

`It was a simple visual length profile that allowed visual inspection of the data to check on missing information such as input / output levels and width of the canalization.`
`But there were also many limitations as e.g. manholes were not displayed with their real diameter. Other major limitations were the lack of printing tools and export formats in order to exploit it further (for example with CAD tools).`

`However, in the meantime, QGIS developed its own [Elevation profile view](https://docs.qgis.org/3.44/en/docs/user_manual/map_views/elevation_profile.html) directly integrated in QGIS (since QGIS 3.40). It works in a very similar way as our current profile tool. The idea to is to base future developments on this QGIS functionality (in order to develop a separate tool), with the following advantages:`
`•	Common development for every QGIS users and TEKSI users `
`•	Strong community effort for maintenance`
`•	Availability on other modules (for example heating, drinking water, ...)`

* Discuss Requirements Document (SB)

## 🚧 Technical discussion

### GitHub / Testing and Pull requests

We added new functionnalities on the TEKSI Repositories (for now only on the wastewater repository)
* For Pull requests : https://github.com/teksi/wastewater/pull/1183
* For Testing : https://github.com/teksi/wastewater/issues/new?template=testbook.md

### Documentation

* Restructuring the documentation - simpler and clearer: https://github.com/teksi/wastewater/issues/1014
* Versionized Documentation: * https://github.com/teksi/wastewater/pull/1010
* [TMMT Documentation Installation](https://github.com/teksi/TMMT/issues/49) - how to adapt


### QGIS 4 Readiness
* New release of plugins: to test if they still work with TWW - [work needed for QGIS4 / qt6](https://github.com/teksi/wastewater/issues/429)
* Adaptions to QGIS Plugin Website: https://blog.qgis.org/2026/07/06/coming-soon-qgis-plugins-website-v4-0-0/

Linking relation editor:

<img width="600" alt="document_management_system_0 4 5_release" src="https://github.com/user-attachments/assets/6de7fa60-493e-4b9b-90a0-d49221600128" />

Document Management System:

<img width="600"  alt="linking_relation_editor_1 5 0_release" src="https://github.com/user-attachments/assets/1e67c3aa-ab1c-461f-8b0c-02a666dda175" />

* Who will launch the process to make the QGIS 4 ready?

* [other labeled Technical Group](https://github.com/teksi/wastewater/issues?q=state%3Aopen%20label%3A%22technical_group%22) - anything new?


## 🧙‍♂️ Demo
* New features TWW : See [Release 2026.1.0 notes](https://teksi.github.io/wastewater/latest/en/releases/2026.html) (MN, SB)
* New features TMMT: See [Release 1.6.5 and 1.6.4 notes](https://github.com/teksi/TMMT/releases) (AP)

New features QGIS 4.2

* [Feature: Move QGIS4 settings storage location with automated migration from QGIS3](https://qgis.org/project/visual-changelogs/visualchangelog42/#feature-move-qgis4-settings-storage-location-with-automated-migration-from-qgis3)
* [Feature: Geospatial PDF layer management enhancement](https://qgis.org/project/visual-changelogs/visualchangelog42/#feature-geospatial-pdf-layer-management-enhancement) - Background information see https://en.wikipedia.org/wiki/Geospatial_PDF
* [Video Creating Georeference pdf with QGIS](https://kaltura.uconn.edu/media/Creating+a+Georeferenced+PDF+with+QGIS/1_vgvm50wr/167917321)
* [Video / Demo of using Geospatial pdf ](https://kaltura.uconn.edu/media/Importing+a+Georeferenced+PDF+Map+into+Avenza+Maps/1_o3ogrjou/167917321?st=185)
* What do you like best? Features helpful for TEKSI?

## 📫 Diverse
* Add your topic
