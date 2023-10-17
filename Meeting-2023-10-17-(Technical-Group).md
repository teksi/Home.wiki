Time: 13:30 - 14:30
Place: Online

Present: Arnaud Poncet-Montanges (Technical Group Secretary) (APM), Urs Kaufmann (Holinger Thun) (UK), Sandro Gassmann (geopoint lütolf AG) (SG), Stefan Burckhardt, Jean-Pierre Dupuy (Morges) (JD), 

Excused: Timothée Produit (Alpnetsystem SA (ig-group)) (TP), Saeid Rezvani (Sutter Ingenieur- und Planungsbüro AG)(SR)


**Meeting notes**

**Features review**
 - [ ] Update on VSA-DSS 2020 Adaption (APM): Project hast started. Model part by Stefan is finished in a version so that opengis can take over. Project adaption was moved after part of opengis.
 - [ ] Update on different PR in progress (APM): Adaptions to Datamodel 2015 for release 1.6.1 has been pushed and can be downloaded in the datamodel tool in the Master selection. For the plugin part a review by opengis is planned.

**Sustainability review**
 - Developers guide: Define https://github.com/teksi/Home/wiki/TEKSI-Developer-Guide#custom-fields and suggestion for https://github.com/teksi/Home/wiki/TEKSI-Developer-Guide#value-list
 - [ ] update on project (AP) - Integration infrastructure github

**Diverse**
 - [[QGEP/QGEP] Relation Reference vs Value Relation and speed (Discussion #836)](https://github.com/QGEP/QGEP/discussions/836) (UK) - use value relation if it is possible instead of relation reference - this helps the performance. Exception when you reference a very big table. Or if you want to connect on the map (e.g. wastewater_node selection from catchment).
 - other possible optimization points: Take out e.g. wastewater_node.dataowner / provider - as they slow down view. Fill in automatically either on export or with a button to be the same as wastewater_structure.
 -> new issue about performance (to do link it here)

Next meetings:

November meeting conflicts with Journée romand de la géoinformation 14.11.2023 - move to [7.11.2023](https://github.com/teksi/Home/wiki/Meeting-2023-11-07-(Technical-Group)) instead.
[December 12th, 2023 13:30 - 14:30](https://github.com/teksi/Home/wiki/Meeting-2023-12-12-(Technical-Group))