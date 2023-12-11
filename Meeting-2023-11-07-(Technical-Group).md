Time: 13:30 - 14:30
Place: Online

Coordination:
Arnaud Poncet-Montanges (Technical Group Secretary) (APM)

Invited: Urs Kaufmann (Holinger Thun) (UK), Sandro Gassmann (geopoint lütolf AG) (SG), Stefan Burckhardt, Timothée Produit (Alpnetsystem SA (ig-group)) (TP), Jean-Pierre Dupuy (Morges) (JD), Saeid Rezvani (Sutter Ingenieur- und Planungsbüro AG)(SR)


**Agenda - please add your topics**

**Technical discussion**
 - [ ] Testing new datamodel and new project for TEKSI wastewater
 - [ ] How to contribute 
 - [ ] Distance heating code repository (APM) https://github.com/teksi/distance_heating

**Features review**
 - [ ] Update on VSA-DSS 2020 Adaption: A. Poncet explains why there is a new schema tww_app: Everything that is linked to work logic will be in that schema (triggers, functions), separated from tables for easier update management
 - [ ] Update on different PR in progress (APM)

**Sustainability review**
 - [ ] Developers guide: 
 - [ ] [PUM Postgers Update Manager](https://github.com/opengisch/pum): Originall developed for QGEP and qwat: [Current Documentation for QGEP](https://qgep.github.io/docs/fr/admin-guide/db-update-pum/index.html)
   + Great tool, but also great danger, especially when integrating multiple databases
   + Question raised, if own data model customization should be kept or not?
   + the defined rules should continued to be valid and applied for datamodel customizations: https://qgep.github.io/docs/en/admin-guide/db-customization/index.html
   + 4.4.1. Check first, if there is not already an attribute that could handle my need. If not make a request to the VSA and suggest and adaption there
   + 4.4.2. if still needed: add usr_ prefix to own attributes and regenerate views
   + 4.4.3. joining tables
   + 4.4.4. create custom views
   + Question raised? Do you use customizations?
   
 - [ ] update on project (AP) - Integration infrastructure github

**Diverse**
 - xxx

Next meetings:
[December 12th, 2023 13:30:00 - 15:00](https://github.com/teksi/Home/wiki/Meeting-2023-12-12-(Technical-Group))