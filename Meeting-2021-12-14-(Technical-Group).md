# Protocol Tuesday December 14th, 2021

Focus: Technical Group Meeting / Functionnality Improve INTERLIS Import / Export with SIA405 Waste water and VSA-DSS

Time: 13:30 - 15:00
Place: Online

Coordination:
Arnaud Poncet-Montanges (Technical Group Secretary)
Stefan Burckhardt (QGEP coordinator)

Present: 
Urs Kaufmann (Holinger Thun) (UK), Saeid Rezvani (Sutter Ingenieur- und Planungsbüro AG)(SR),  Timothée Produit (Alpnetsystem SA (ig-group)) (TP), Peter Zamudio (geopoint lütolf AG) (PZ), Kevin André (SIGE) (KA)

Excused:
 Noemi Romano (Lausanne) (NR), Jean-Pierre Dupuy (Morges) (JD)

# Organizational
* The newly formed TEKSI Technical group will meet every second Tuesday of the month in the afternoon (13:30-15:00) also in 2022 (starting in February)
* Bring up topics the month before so preparation can be done
* With the new TEKSI process it needs an organization (service provider) that takes the lead in getting the idea for a new feature and develop it to detailed feature request, presenting it here and then also do the tests when a feature has been developed and shipped out.
See https://www.teksi.ch/code-des-bonnes-pratiques/ -> Annexe Processus : demande de fonctionnalités (maintenance évolutive) / Anhang Prozess: Neue Funktionen implementieren


# Focus 1 - Feature request – extend INTERLIS Import/Export

SB has presented to the technical group their needs for extending INTERLIS Import/Export that has been developed during the NGDI project 20-18 this year.

The technical group has reviewed the user needs and agrees with the functionnality development proposal.

Important details to check during development are :

* VSA-DSS classes that will not be supported anymore in Release 2020 do not need to be configured (-> info in export log that class is not supported)

# Focus 2 - Feature request - delete data in QGIS
PZ has presented to the technical group their need for a better user information about what exactly is deleted in QGIS. Currently the user does not know how many objects will be deleted. Other GIS systems provide a detailed list (e.g. Geomedia). PZ has experienced that his staff has wrongly deleted a big bunch of objects because they were still selected.


* The idea will be compiled to detailed feature request by PZ (SB will send him a template for it) so that it can be proposed to the QGIS user group meeting for sponsoring. Hand in this year, so it can be taken into consideration. 

# Outlook on possible issues to discuss in 2022 (prioritized)
* Qwat datamodel – further development based on [NGDI 20-18 final report especially linked annexes](https://www.geo.admin.ch/content/geo-internet/de/about-swiss-geoportal/task-and-responsabilities/ngdi-funds/_jcr_content/contentPar/accordion/accordionItems/346_1589792279400/accordionPar/downloadlist_56499733/downloadItems/160_1637566620714.download/Schlussbericht%20NGDI%2020-18%20Echange%20de%20donn%C3%A9es%20sur%20les%20mod%C3%A8les%20standard.pdf). This [annex](https://docs.google.com/document/d/19Q5Yp1_waByTJYbt3FPtfgkYnVfdRRrfG1e21VDrMRM/edit) proposes specific adaptions to qwat and SIA405 Wasser and needs for clarification on the modelling of real world objects. Interest to discuss user needs by PZ, qwat members, Cyril Meder, SB. KA will cette a date for a special meeting
* Migration Release 2015 -> 2020 VSA-DSS – when, how, … - interest by UK, SB, SR
* [Open issues for QGEP](https://github.com/QGEP/QGEP/issues) (currently more than 155) – need of setting priorities and review
* Extension log_cards (Stammkarte)
* Extension measures (Massnahmen)
* Data model tool – ideas for improvement / bug reports
* SWMM import / export – bug reports / ideas for improvements
* ...


# Next dates: 
* [26.1.2022 Organizational & User Meeting Wednesday 9:15 - 16:30 Bern](https://github.com/QGEP/QGEP/wiki/Meeting-2022-01-26)
* [8.2.2022 13:30 - 15 Technical Group](https://github.com/QGEP/QGEP/wiki/Meeting-2022-02-08-(Technical-Group))

