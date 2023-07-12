Time: 13:30 - 14:30
Place: Online

Coordination:
Arnaud Poncet-Montanges (Technical Group Secretary)

Invited: Urs Kaufmann (Holinger Thun) (UK), Sandro Gassmann (geopoint lütolf AG) (PZ), Stefan Burckhardt, Timothée Produit (Alpnetsystem SA (ig-group)) (TP), Jean-Pierre Dupuy (Morges) (JD), Saeid Rezvani (Sutter Ingenieur- und Planungsbüro AG)(SR)


**Agenda - please add your topics**

**VSA-DSS 2020 adaption**

*TEKSI QGIS project file (UK)*

I want discuss some things about the new qgis-project for version 2020 next time, so that "my part" (configuring attributforms) will be ready:
 - [ ] Standard options for fields with valuelist
 - [ ] Numeric fields with range in vsa-dss: as range till now (problem qgis corrects without  warning to the limit)   OR as range with bigger limits and constraints
 - [ ] Obj_id is generally visible, but not editable
 - [ ] Reuse last value – option with most fields on the first tab of the form
 - [ ] Colors are not used now, is there a concept for colors?
 - [ ] (what are the correct constraints / defaults for identifier and obj_id-fields)

 - [ ] Translation-transifex: is there a way to reuse the actual translation-files
 - [ ] In transifex, we should not translate every value_en with value_de, because then also the fieldname in the value-list will translate and then you have two fields with value_de and in the attributeform there are English values… Don’t know if a solution on db-side is possible or in transifex (filter all fieldnames of vl_tables?)?

 - [ ] Hardcodierte Lösungen ersetzten durch User-Präferenzen:
z.B.: welche Ein- und Ausläufe werden beschriftet bei den _Labels Abwasserbauwerk (heute in FUNCTION: qgep_od.update_wastewater_structure_label definiert)
Weitere Beispiele kommen mir gerade nicht in den Sinn.

 - [ ] Noch eine Ergänzung für die Views: Der ganze Umgang mit SAA und PAA ist wegen der Kombination mit der Funktion_Hierarchisch ziemlich mühsam, man muss immer wieder diese Code-Werte für PAA in Filtern, Symbolisierungen etc. eingeben. Wenn in vw_qgep_reach ein berechnetes Feld _paa (resp. _pwwf) vorhanden wäre und dort einfach 0 und 1 oder true und false oder pwwf und swwf drinsteht, ob PAA oder SAA, dann würde das einiges an immer wiederkehrenden Aufwand in Symbolisierung, Abfragen etc vereinfachen.
Analog wäre ein gleiches Feld im vw_wastewater_node und im  vw_qgep_wasterwater_structure zu berechnen.


**Features review**
 - [x] xxx

**Sustainability review**

 - [ ] update on project

**Diverse**

Next meeting: [September 12th, 2023 13:30 - 14:30](https://github.com/teksi/Home/wiki/Meeting-2023-09-12-(Technical-Group))