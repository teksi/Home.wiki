Time: 13:30 - 15:00
Place: Online

Coordination:
Arnaud Poncet-Montanges (Technical Group Secretary)

Invited:
Urs Kaufmann (Holinger Thun) (UK),  Timothée Produit (Alpnetsystem SA (ig-group)) (TP), Sandro (geopoint lütolf AG) (PZ),  Stefan Burckhardt,  Jean-Pierre Dupuy (Morges) (JD), Saeid Rezvani (Sutter Ingenieur- und Planungsbüro AG)(SR), Kevin André (SIGE) (KA), Noemi Romano (Lausanne) (NR), Valentine Arrieta (VA)

**Topics:**

* Bugfixing
* VSA 2020 Functionnality
* Starting durability


**Issues review**
 - [ ] [Sequence number not ok after export and import in new database #788](https://github.com/QGEP/QGEP/issues/788) UK / SB
The bug workaround should be documented as after import scripts procedure as an acceptable solution.

**Features review**

 - [ ] How to deal with NULL values in MANDATORY attributes - handling in INTERLIS Export - Usability question: https://github.com/QGEP/qgepqwat2ili/issues/90 and technical implementation https://github.com/QGEP/qgepqwat2ili/issues/64
Proposed solution :
   * Implement with different styles and themes in QGIS
   * [Implement identifier MANDATORY - if empty then use OBJ_ID -> Adapt forms in new project file](https://github.com/QGEP/QGEP/issues/772#issuecomment-1483835820)

    - [x] Implement integrity check on export: https://github.com/QGEP/qgepqwat2ili/issues/116#issuecomment-1492563557

 - [ ] [Textorientation when exporting to INTERLIS](https://github.com/QGEP/QGEP/issues/803) - Feature request to add variable to be able to adjust default value.
   - [x] Draft implementation see https://github.com/QGEP/qgepqwat2ili/pull/108

 - [ ] [Run additionnal scripts after INTERLIS import](https://github.com/QGEP/qgepqwat2ili/issues/75) - does it makes sense to run those sqls automatically or should this be only documented?
See SWMM coefficient for an example to add this in the functions.

**Sustainability review**
 - [ ] Next point on the Roadmap is the publication of the Release 1.6.0, please have a look at its release candidate (rc) as soon as possible to detect any bugs.

**Diverse**

Next meeting: [Mai 9th, 2023 13:30 - 15:00](https://github.com/teksi/Home/wiki/Meeting-2023-05-09-(Technical-Group))