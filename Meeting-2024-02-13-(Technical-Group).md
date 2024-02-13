Time: 13:30 - 15:00
Place: Online

Coordination:
Arnaud Poncet-Montanges (Technical Group Secretary) (APM)

Invited: Urs Kaufmann (Holinger Thun) (UK), Sandro Gassmann (geopoint lütolf AG) (SG), Stefan Burckhardt, Timothée Produit (Alpnetsystem SA (ig-group)) (TP), Jean-Pierre Dupuy (Morges) (JD), Saeid Rezvani (Sutter Ingenieur- und Planungsbüro AG)(SR)


**Agenda - please add your topics**

**Organisation**

* Goals for 2024
https://github.com/orgs/teksi/discussions/99

**Technical discussion**

*** Update on VSA-DSS 2020 Adaption: 

 - [ ] VSA 2020 Tests and dev progress: 
   * see  https://github.com/teksi/wastewater/issues
   * Define what is to be finished till when

 - [ ] Additional suggestions from @cymed: 
   * https://github.com/teksi/wastewater/pull/36 How do we warn the user that no cover is created (Logs? QMessageBar?)
   * https://github.com/teksi/wastewater/pull/42 How do we want to handle the 'minor' wastewater structures (1 or 2 views)
   * https://github.com/teksi/wastewater/pull/85 _label fields should be separated from od classes. Where do we want to handle them? 
        - separate table as in draft pull request?
        - using tww_od.text_txt? (see also Interlis Export)
   * https://github.com/teksi/wastewater/pull/142 Add tool to split reaches with node
        - When splitting a reach by a wastewater structure, two new channels are created. How do we want to proceed for easy KEK compatibility? 
        - When splitting a reach by a wastewater node, channel/ws attributes are kept. Do we create two new reaches or update one and keep one?
        - Which fields should be kept from the previous vw_tww_reach when splitting with wn/ws?
   * https://github.com/teksi/wastewater/pull/120 Add option for role management per database - clear functionality
 - [ ] export to mike+ for VSA 2020: timetable, who, how

*** Release 1.6.1 
- [ ] Define open steps to complete
- [ ] Points to backport from VSA-DSS 2020 adaption - eg. DEFERABLE (to avoid import errors such as https://github.com/QGEP/qgepqwat2ili/issues/125)
- [ ] Define timeline

**Sustainability review**
 - [ ] [Developers guide]
   * Discuss https://github.com/orgs/teksi/discussions/97
 - [ ] [Contributors Guide]
 - [ ] Providers guide: 

**Diverse**
 - New staff in Lausanne
 - [ ] Inputs at GA in March from Technical group - slot available in the afternoon.

Next meetings:
To decide if we make a meeting or we skip because of the General assembly the day after
[March 12th, 2024 13:30 - 15:00](https://github.com/teksi/Home/wiki/Meeting-2024-03-12-(Technical-Group))