Time: 13:30 - 15:00
Place: Online

Coordination:
Arnaud Poncet-Montanges (Technical Group Secretary)

Present:
Urs Kaufmann (Holinger Thun) (UK),  Timothée Produit (Alpnetsystem SA (ig-group)) (TP), Sandro (geopoint lütolf AG) (PZ),  Stefan Burckhardt,  Jean-Pierre Dupuy (Morges) (JD), 

Excused:
Saeid Rezvani (Sutter Ingenieur- und Planungsbüro AG)(SR), Kevin André (SIGE) (KA), Noemi Romano (Lausanne) (NR), Valentine Arrieta (VA)

**Topics:**
* Update about architectural review of TEKSI moduls
* How to scope technical meetings in future?

Feedbacks have been gathered and here's a list of what comes out of it :

| Comment | Feeling |
|--------------|-----------|
| Meetings are regular, short formated and online | Positive     |
| Going too deep on particular subject during the official meeting | Negative, better propose a specific time after the meeting to target these specific points |
| Content is interesting | Positive, but be careful to take care of the previous point |

Additionnal point to take care of :
 - [ ] Do not undermine the user group (less meetings-> less dynamic, somehow take care of our users too)
 - [ ] Coordination between group secretaries and coordinator (to be improved)

**Issues review**
 - [ ] [Sequence number not ok after export and import in new database #788](https://github.com/QGEP/QGEP/issues/788) UK / SB
The bug workaround should be documented as after import scripts procedure as an acceptable solution.

**Features review**

 - [ ] How to deal with NULL values in MANDATORY attributes - handling in INTERLIS Export - Usability question: https://github.com/QGEP/qgepqwat2ili/issues/90 and technical implementation https://github.com/QGEP/qgepqwat2ili/issues/64
Proposed solution :
* Implement with different styles and themes in QGIS
* [Implement identifier MANDATORY - if empty then use OBJ_ID -> Adapt forms in new project file](https://github.com/QGEP/QGEP/issues/772#issuecomment-1483835820)

 - [ ] [Textorientation when exporting to INTERLIS](https://github.com/QGEP/QGEP/issues/803) - Feature request to add variable to be able to adjust default value.

 - [ ] [Run additionnal scripts after INTERLIS import](https://github.com/QGEP/qgepqwat2ili/issues/75) - does it makes sense to run those sqls automatically or should this be only documented?
See SWMM coefficient for an example to add this in the functions.

**Sustainability review**
 - [ ] Next point on the Roadmap is the publication of the Release 1.6.0, please have a look at its release candidate (rc) as soon as possible to detect any bugs.

**Diverse**

Next meeting: [April 11th, 2023 13:30 - 15:00](https://github.com/teksi/Home/wiki/Meeting-2023-04-11-(Technical-Group))