Time: 14:00 - 15:30
Place: Online

Coordination:
Arnaud Poncet-Montanges (Technical Group Secretary) (APM)

Invited: Urs Kaufmann (Holinger Thun) (UK), Sandro Gassmann (geopoint lütolf AG) (SG), Stefan Burckhardt, Timothée Produit (Alpnetsystem SA (ig-group)) (TP), Jean-Pierre Dupuy (Morges) (JD), Saeid Rezvani (Sutter Ingenieur- und Planungsbüro AG)(SR)


**Meeting notes**

**Organisation**
 - [x] Planning of 2024 Meetings - keep on 2nd Tuesday of the month except when colliding with holidays
 - [x] Everyone participating in 2024 Meetings ? All participants like to continue - T. Produit should be back begin of 2024. S. Burckhardt contacts S. Rezvani about involvment.

**Technical discussion**
 - [x] VSA 2020 Tests and dev progress: A. Poncet has started a documentation on how to download database with datamodel and project file for individual testing - see https://github.com/teksi/wastewater/discussions/54
 - [x] Please reserve extra time from January 9th on for about 2 weeks for an intensive testing period so we can finish as planned by end of January 2024.

**Features review**
 - [x] Update on VSA-DSS 2020 Adaption: Work is progressing 
   + U. Kaufmann is working on project file and demonstrates the new features implemented (see also https://github.com/teksi/wastewater/discussions/22 for details)
   + Colors are defined with project variables - this allows easy individual adaptions per project / cantonal requirements
   + Questions raised: SVG symbols - can they be used? How to handle with project file? Integrate or have link? Add CI process to package with project file on release publication. - A. Poncet launches technical discussion with opengis on how to handle best.
   + QGIS issue surfaced with forms that have duplicated attributes on different tabs: [Range warnings are not working as expected](https://github.com/teksi/wastewater/issues/31) - A. Poncet opens QGIS issue so this can be fixed for QGIS LTR 2024!
   + Various smaller data model adaptions and improvements are in progress: 
     * [new length constraints](https://github.com/teksi/wastewater/issues/10)
     * [various typos](https://github.com/teksi/wastewater/pulls?q=is%3Apr+is%3Aclosed)
     * [missing fk in re_tables](https://github.com/teksi/wastewater/issues/47)
   + Opengis is working on the INTERLIS Import / Export - see https://github.com/teksi/wastewater/pull/23

 - [x] Release 1.6.1 : A. Poncet is working on the integration of the missing pull request for VSA-DSS 2015 import/export, as basis for migration to 2020. Planned hopefully before Christmas.

**Sustainability review**
 - [x] [Developers guide](https://github.com/teksi/Home/wiki/TEKSI-Developer-Guide): Continous addition of new knowledge. Please review and mark missing sections. Project defintions as new variables should be added (to do A. Poncet)
 - [x] Contributors guide: A. Poncet started a first version of a [Contributors Guide](https://github.com/teksi/Home/wiki/TEKSI-Contributor-Guide). If you have any additional ideas and topics please add.
 - [x] Providers guide: Planned to add also standards for setting up database connections from remote, configuration, pg_conf questions, SLL, security issues etc.

**Diverse**
 - Thank you to everyone who supported the TEKSI development in all various forms: Discussion, Review, Code contribution, Specifications, Testing, Using, ... - it was fun working with you! Hope to see you next year again.

Next meetings:
January 9th, 2024 conflicts with Jour fix of VSA-DSS 2020 Adaption - therefore one week later:

[January 16th, 2024 13:30 - 14:30](https://github.com/teksi/Home/wiki/Meeting-2024-01-16-(Technical-Group))