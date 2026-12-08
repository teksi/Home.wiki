Time: 13:30 - 15:00
Place: Online

**Coordination:**
* Arnaud Poncet-Montanges (Technical Group Secretary) (APM)

**Invited:**
* Urs Kaufmann (Holinger Thun) (UK),
* Stefan Burckhardt (SB), 
* Jean-Pierre Dupuy (Morges) (JD)
* Sandro Gassmann (geopoint lütolf AG) (SG),
* Timothée Produit (Alpnetsystem SA (ig-group)) (TP), 
* Marion Nappez (GeoConseils SA) (MN)
* Lukas Wiss (geowerkstatt) (LW), 

**Excused :**


## 🤝 Organisation

### Defining clearer Missons for TEKSI specialized groups :
* [Cahier des charge groupe technique](https://docs.google.com/document/d/12Tro7mROEk7PzWu7FzESJCXJyVmiwtJAtVIZNX-iCJA/edit?usp=sharing) / 
and [Pflichtenheft der Technische Groupe](https://docs.google.com/document/d/18CaVKTepT2XWb8BiFeTMDFnWVQ_wJlorqL6SS2O0KaA/edit?usp=sharing)
have been reviewed together with the board mid November.

### New Releases dates and schedule:
* E-Mails have been sent out to announce the new release management cycles, including an invitation to the new [Testing calendar](https://docs.google.com/spreadsheets/d/1yWuzJpkWZWSvfIP_5SLL3ro_GL8hYr3xcd6oRe_h-y4/edit?gid=0#gid=0)

Wastewater Module (TWW): 
* [TWW Tech preview Release 2027.0 Detail planning](https://github.com/orgs/teksi/projects/7/views/1?filterQuery=milestone%3A%22TEKSI+Wastewater+2027.0%22) (new naming), 30. November 2026

<img width="1024" alt="Release 2027.0 Detail planning" src="https://github.com/user-attachments/assets/7d671d63-2029-42ea-afc4-c6274ad86f36" />

Currently on Hard freeze - [Pre-release 2027.0.0rcX available for testing](https://github.com/teksi/wastewater/releases)

As QGIS 4 is not yet stable (see [QGIS blog post](https://blog.qgis.org/2026/11/04/where-is-qgis-4.4.0/)) - we rename 2027.0 back to 2026.2 and plan an additional small mini release in January 2027 once we QGIS 4.4. is out.

* and **Major Release 2027.1** (new naming) - see [updated Roadmap](https://github.com/teksi/Home/wiki/TEKSI-modules-releases-and-roadmap), 31.3.2027

Drinking Water Module (QWAT):
* [qwat 1.5.0](https://github.com/qwat/QWAT/milestone/17) - published
* [qwat 1.6.0](https://github.com/qwat/QWAT/milestone/19) - planned in parallel to TWW 2027.0, 30. November 2026

Currently on Feature Freeze - [two issues to follow up besides fixing the project file](https://github.com/qwat/QWAT/issues?q=is%3Aissue+state%3Aopen+milestone%3A%22TEKSI+Drinking+Water+-+QWAT+1.6.0%22)

* Which QGIS 4 version do we use for testing? For 2026.2 TWW and 1.6.0 qwat just use what you have, for 2027.0 / qwat 1.7 use QGIS 4.4. 
 
## 🗓️ Agenda
* Next meeting * [Technical Group Meeting December 8th, 13:30-15:00](https://github.com/teksi/Home/wiki/Meeting-2026-12-08-(Technical-Group))
* [TEKSI General Assembly 2027, March 5th, 2025 in Neuchâtel - save the date](https://www.teksi.ch/assemblee-generale-2027/)

## ✈️ Projects

### New TWW Length Profile
* The final requirement document has been handed in together with an offer from SJiB

## 🚧 Technical discussion

### QGIS 4 Readiness
* New release of plugins: to test if they still work with TWW - [work needed for QGIS4 / qt6](https://github.com/teksi/wastewater/issues/429)
* Adaptions to QGIS Plugin Website: https://blog.qgis.org/2026/07/06/coming-soon-qgis-plugins-website-v4.0.0/

[Linking relation editor](https://github.com/opengisch/qgis-linking-relation-editor):

<img width="600"  alt="linking_relation_editor_1 5 0_release" src="https://github.com/user-attachments/assets/1e67c3aa-ab1c-461f-8b0c-02a666dda175" />


[Document Management System](https://github.com/opengisch/qgis-document-management-system-plugin/):

<img width="600" alt="document_management_system_0 4 5_release" src="https://github.com/user-attachments/assets/6de7fa60-493e-4b9b-90a0-d49221600128" />

Critical errors for QGIS 4:

- [x] [Make plugin ready for QGIS 4](https://github.com/opengisch/qgis-document-management-system-plugin/issues/45)
- [x] [Deprecation Warning in QGIS 3.32](https://github.com/opengisch/qgis-document-management-system-plugin/issues/33)
- [ ] More?

Additional bugs - do we want to add this to the QGIS Förderprojekte 2027 ?
https://github.com/opengisch/qgis-linking-relation-editor/issues and https://github.com/opengisch/qgis-document-management-system-plugin/issues

* Who will launch the process to make the QGIS 4 ready?

* [other labeled Technical Group](https://github.com/teksi/wastewater/issues?q=state%3Aopen%20label%3A%22technical_group%22) - which ones will be ready for this release? Which ones have to be moved?


## 🧙‍♂️ Demo
* no Demo today - Demos during TEKSI User Day - Mini-Workshops


## 📫 Diverse
* Information about new QGIS Plugin Homepage with security checks added: https://blog.qgis.org/2026/07/06/coming-soon-qgis-plugins-website-v4.0.0/
* Postgres SQL Security information: https://www.postgresql.org/support/security/
* AP will create a TEKSI Gas repo so that discussion can be shared there: https://github.com/teksi/QGAS
