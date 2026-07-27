# General

It is possible to contribute to TEKSI modules translations :
* [Documentation](https://github.com/teksi/Home/wiki/TEKSI-Translation-Guide#translating-the-documentation)
* [QGIS .qgs projects (Forms)](https://github.com/teksi/Home/wiki/TEKSI-Translation-Guide#qgis-qgs-projects-forms)
* Plugin (Interface)
* [Data model](https://github.com/teksi/Home/wiki/TEKSI-Translation-Guide#translating-the-data-model)
* Project Italian Translation

## Join the TEKSI organisation on Transifex

https://explore.transifex.com/teksi/

![image](https://github.com/user-attachments/assets/33b3e01b-0133-4b18-a185-e9ff1ae03e2c)

Here you will be able to join any "project" you want to help to translate (just after your account is created and your joining request is accepted) :

![image](https://github.com/user-attachments/assets/09a7f9d7-8b1e-4f56-9399-3b70fe95596f)

Old organisations are still available for [QWAT](https://explore.transifex.com/qwat/) and [QGEP](https://explore.transifex.com/qgep/)

> [!WARNING]  
> It seems that once the joining request has been sent, the user is redirected to available translation ressources.
> So if you were already accepted in QGEP translation team, you may end on the QGEP translation page.
> Change to TEKSI if you want to translate there!


## Reference glossaries

To ease translation and improve quality, [glossaries](https://help.transifex.com/en/articles/6229127-understanding-glossaries) have been set to provide translation terms from official repositories (at least for switzerland)

https://docs.google.com/spreadsheets/d/1qeoCVwdOLyhdLHqVKsOzZ5zyle3iiQd1pVTFKU_rbGU/edit?usp=sharing

In Transifex, it can be seen like that :

![image](https://github.com/user-attachments/assets/095480b2-05ef-4dc0-b232-c59f358e363f)
![image](https://github.com/user-attachments/assets/c9e87f6e-1cef-4385-a24d-9e1ad76c0e48)


## Translations rules and good practices

Use official terms when possible as first rule. And take care about specific details of attention listed here under especially if you are working on the translation of the project file.

## Translating the Documentation
This is quite straight forward. Please refer to the suggested Glossary terms when referencing to terms from the datamodel and the layers.

* e.g. [TWW Documentation on Transifex](https://app.transifex.com/teksi/tww-docs/dashboard/)

Choose the language and click translate:
.

<img alt="tww_docs_transifex_translate" src="https://github.com/user-attachments/assets/fdb94b74-26ab-4267-b14a-786666cdc3fd" style="border: 20px solid black;" />

.

<img alt="tww_docs_transifex_copy_english" src="https://github.com/user-attachments/assets/450efdc6-40f5-4a2f-a1ed-eb882239e921" style="border: 2px solid grey;" />

You can copy the English text, paste it in www.deepl.com and copy back the translation.

<img alt="tww_docs_transifex_deepl" src="https://github.com/user-attachments/assets/936d741d-0677-41b3-a071-4869208036b2" style="border: 2px solid grey;" />

.

<img alt="tww_docs_transifex_save_de" src="https://github.com/user-attachments/assets/d4c69dd5-ee65-4b5b-9dea-9608cd7f5c23" style="border: 2px solid grey;" />

Don't forget to save! But you can do this also after adding several translations.


## QGIS .qgs projects (Forms)

With the project file you have to understand first what kind of different terms are to be translated or not:

### Relational value (value_en)

When translating it's important to know, where the word is coming from. In "more info" you find for every text the context. "`value_en`" has two contexts:
1. it can be a **value_relation value**: **then it has to be translated to** `value_de` or `value_fr` or `value_it`:

![image](https://github.com/user-attachments/assets/6760ef32-76e8-4c5f-ba28-1cdacac217d8)

green: table or view, field. blue: valuerelation value

![image](https://github.com/user-attachments/assets/ee765af0-a0e4-4162-ba51-bac638db9bef)

Outcome: In the translated project, there will stand `value_de` /` value_fr` /` value_it` instead of `value_en` - you have your language.

2. It can by a **field alias** (name of the attribute of a table or of a view). All other fieldaliases should be translated, but **not field-aliases of value lists (Wertetabellen)**. Because if you do this, there will be two fields with `value_de` after the translation. The value relation goes to the field with name `value_de`. QGIS will take the first field with `value_de`. This is the field with the english values, but has alias `value_de`. Your value lists in the attributes form will be in English!

![image](https://github.com/user-attachments/assets/4f9d2df0-6376-4e93-b920-960d4be9b9c5)
these blue `value_en` should keep his name.

![image](https://github.com/user-attachments/assets/04b0fb96-b2fe-44da-ba1a-6695a4e6fc3b)

Important:
**Do not translate field aliases of value list!.**

Value lists are tables with name "classname"_"fieldname". In the example: class `reach_point`, field `elevation_accuracy`

### Value-map field widgets

Database `type` items/attributes (like ws_type) can only be translated manually (translate Description and not Value!) 

![image](https://github.com/user-attachments/assets/a7e84627-5f7d-4180-b925-5cdc0594540b)

See https://github.com/teksi/wastewater/issues/60 for more information about that.

## Translation automation and update mechanisms

Translations assets (documentation, project, plugin) are provided and updated by the CI using Transifex API and GitHub actions.

In a general way :
* Documentation translation is updated every day
* Project translation is done every release or triggered manually
* Plugin translation is done every release

### How to trigger a translation update

1. Go to the corresponding workflow https://github.com/teksi/wastewater/actions/workflows/project-translation.yml
2. Click run workflow (you have to be member of TEKSI GitHub organisation to do this)
3. Refresh the page
4. Once the workflow is done (about 2m30s) click on it and click on summary
5. Here you will find the translated project file available to download

### How to import a glossary in Transifex

Many translations are already available in the dictionnaries in the txx_sys schema.

1. Classes
2. Attributes
3. Values

For efficiency and conformity, it is great if these data can be used to provide glossary terms to Transifex to encourage users to use same translation in a more systematic way. To import these data into a Transifex, there are some rules to be respected. Here is a way to import data :

1. Generate .csv conform with Transifex syntax
To achieve this we import data into Google Spreadsheets

2. Assign differentiated values to classes, attributes and values 
To achieve this we use **noun** for classes, **adjective** for attributes and **adverb** for values

3. Remove duplicated lines
Transifex does not allow two nouns, adjective or adverb to be defined twice at least at import.

> Une erreur est survenue en enregistrant le glossaire : duplicate terms detected: (name_number, adjective) at rows (12, 70, 97, 115), (geometry, adjective) at rows (13, 44, 74, 98, 116, 129, 131), (horizontal_positioning, adjective) at rows (14, 46, 76, 100, 117), (status, adjective) at rows (15, 77, 101), (installation_year, adjective) at rows (32, 72, 104), (owner, adjective) at rows (33, 50, 73, 107, 124), (documentation, adjective) at rows (35, 90, 111), (mandate, adjective) at rows (36, 91, 112), (remark, adjective) at rows (37, 51, 93, 113, 125), (geometry3d, adjective) at rows (38, 52, 75, 99, 130, 132), (elevation_determination, adjective) at rows (49, 123), (kind, adjective) at rows (53, 56, 78, 118), (construction_company, adjective) at rows (88, 109), (depth, adjective) at rows (96, 114, 127), (unknown, adverb) at rows (133, 139, 177, 187, 194, 195, 198, 242, 257, 263, 268, 279, 305, 314, 335, 338, 347), (inaccurate, adverb) at rows (134, 196, 199, 259, 306, 336, 348), (accurate, adverb) at rows (135, 197, 200, 258, 304, 337, 346), (inoperative.reserve, adverb) at rows (136, 260, 308), (operational.tentative, adverb) at rows (137, 261, 310), (dead, adverb) at rows (138, 262, 311), (other.planned, adverb) at rows (140, 264, 312), (other.project, adverb) at rows (141, 265, 313), (inoperative, adverb) at rows (142, 266, 307), (operational, adverb) at rows (143, 267, 309), (others, adverb) at rows (153, 249, 330), (chrome_steel, adverb) at rows (164, 174), (plastic, adverb) at rows (173, 192, 245), (walkable_channel, adverb) at rows (175, 317), (vault, adverb) at rows (176, 318), (protection_tube, adverb) at rows (178, 321), (overhead_line, adverb) at rows (179, 319), (insitu_concrete_channel, adverb) at rows (180, 316), (hydraulic_pressure_pipe, adverb) at rows (181, 320), (hooded_channel, adverb) at rows (182, 315), (buried.normal, adverb) at rows (183, 322), (buried.expansion_pads, adverb) at rows (184, 323), (control_chamber, adverb) at rows (269, 271), (none, adverb) at rows (282, 295, 298, 327), (no, adverb) at rows (297, 334) of csv.`

4. Once theses steps have been followed and the duplicated values filtred, the glossary can be assign to the dedicated ressources :

![image](https://github.com/user-attachments/assets/0dd2909b-6206-40d4-9d4b-cb76c97d87e1)


## Translating the data model

TEKSI Modules are (planned to be) based on an official data of the corresponding technical organisation

* TEKSI Wastewater & GEP: [VSA-DSS Release 2020.1](https://www.vsa.ch/models/2020_1) of the Association of Swiss Sewage and Water Protection Experts ( Verband Schweizer Abwasser- und Gewesserschutzfachleute) (VSA). Available translations: German, French, Italian (partly), English (by TEKSI)
* qwat: [SIA 405 water Release 2015](https://405.sia.ch/models/2015/) of the Swiss society of engineers and architects (SIA). Available translations: French (partly - qwat is close, but not totally based on SIA405 Water).
* TEKSI District Heating: [SIA 405 Heat Release 2015](https://405.sia.ch/models/2015/) of the Swiss society of engineers and architects (SIA). Available translations: German, French, English (by TEKSI, constructive part of data model)
* TEKSI District Heating: [SIA 405 Heat Release 2015](https://405.sia.ch/models/2015/) of the Swiss society of engineers and architects (SIA). Available translations: German, French, English (by TEKSI, constructive part of data model)
* TEKSI Protection tube: [SIA 405 Protection tube Release 2015](https://405.sia.ch/models/2015/) of the Swiss society of engineers and architects (SIA). Available translations: German, French, English (by TEKSI)
* TEKSI remote control cable: [SIA 405 remote control cable Release 2015](https://405.sia.ch/models/2015/) of the Swiss society of engineers and architects (SIA). Available translations: German, French, English (by TEKSI)

If a module needs to support a language, the class and attribute names, the value lists and all the descriptions of class, attribute and values have to be translated into that language.

The txx_sys schema will then include the language translations into the 3 following tables:
  - dictionary_od_field (attributes)
  - dictionary_od_table (classes)
  - dictionary_od_values (values)

<img width="392" height="124" alt="grafik" src="https://github.com/user-attachments/assets/3d48ce08-6f67-4044-8ff6-747af0dd2ced" />


This is also the basis for [a glossary import into Transifex](https://github.com/teksi/Home/wiki/TEKSI-Translation-Guide#how-to-import-a-glossary-in-transifex).

### Overview of translation progress

Percentage or translated / total 

| Module |                   | German | French  | Italian | Romanian | English | Remark                                               | 
|--------|-------------------|--------|---------|---------|----------|---------|------------------------------------------------------|
| TWW    | Classes           | 100 %  | 100 %   | 86/93   | 51/93    | 100 %   | some descriptions missing in English                 |
|        | Attributes        | 100 %  | 100 %   | 663/860 | 765/860  | 100 %   | some descriptions missing in English                 |
|        | Values            | 100 %  | 100 %   | 1462/1762   | 1278/1762    | 100 %   | some descriptions missing in English                 |
|        | Project           |  95 %  |  95 %   | 0 %     | 0 %      | 100 %   |                 |
|        | Plugin            |  95 %  |  95 %   | 0 %     | 0 %      | 100 %   |                 |
|        | Documentation     |  95 %  |  95 %   | 0 %     | 0 %      | 100 %   |                 |
| qwat   | Classes           | xx %   | 100 %   | xx %    | xx %     | 100 %   | qwat will not be translated in any languages - waiting for TDW (TEKSI Drinking water) |
|        | Attributes        | xx %   | 100 %   | xx %    | xx %     | 100 %   |                 |
|        | Values            | xx %   | 100 %   | xx %    | xx %     | 100 %   |                 |
|        | Project           | xx %   | 100 %   | 0 %     | xx %     | 100 %   |                 |
|        | no Plugin         | -      |-        | -       | -        |         |                 |
|        | Documentation     |  0 %  |  95 %   |         | 0 %      | 100 %   |                 |
| TDH    | Classes           | 100 %  | 100 %   | xx %    | xx %     | 100 %   | some descriptions missing in English                 |
|        | Attributes        | 100 %  | 100 %   | xx %    | xx %     | 100 %   | some descriptions missing in English                 |
|        | Values            | 100 %  | 100 %   | xx %    | xx %     | 100 %   | some descriptions missing in English                 |
|        | Project           |  10 %  | 100 %   | 0 %     | xx %     | 100 %   |                 |
|        | no Plugin         | -      | -       | -       | -        | -       |                 |
|        | Documentation     |  0 %   |  10 %   |         | xx %     | 100 %   |                 |
| Protection tube | Classes  | 100 %  | 100 %   | 0/1     | 0/1      | 100 %   |                 |
|        | Attributes        | 100 %  | 100 %   | 0/18    | 0/18     | 100 %   |                 |
|        | Values            | 100 %  | 100 %   |         | xx %     | 100 %   |                 |
|        | Project           |  10 %  | 100 %   | 0 %     | xx %     | 100 %   |                 |
|        | no Plugin         | -      | -       | -       | -        |-        |                 |
|        | Documentation     |  95 %  |  95 %   |         | 0 %      | 100 %   |                 |
| Remote control cable | Classes   | 100 %  | 100 %   | 0/2        | 0/2     | 100 %   |                 |
|        | Attributes        | 100 %  | 100 %   | 0/39    | 0/39     | 100 %   |                 |
|        | Values            | 100 %  | 100 %   |         | xx %     | 100 %   |                 |
|        | Project           |  10 %  | 100 %   | 0 %     | xx %     | 100 %   |                 |
|        | no Plugin         | -      | -       | -       | -        | -       |                 |
|        | Documentation     |  95 %  |  95 %   |         | xx %     | 100 %   |                 |
| TMMT   | Plugin            | 100 %  | 0 %     |         | 0 %      | 0 %     | Translations need discussion if really needed  |
|        | Documentation     | 100 %  | 0 %     |         | 0 %      | 0 %     | No translation to other languages planned yet |
| Module |                   | German | French  | Italian | Romanian | English | Remark                                               | 


### Efforts to translate modules into Italien
* Currently there is a [project developed to translate TWW into Italien](https://github.com/teksi/wastewater/discussions/1091#discussioncomment-17702576)

### Adding a new language into the data model

The following tables have to be adapted:

txx_sys schema:
  - dictionary_od_field (attributes)
  - dictionary_od_table (classes)
  - dictionary_od_values (values)

Adding extra attributes _newlanguage for all language specific attributes in these three tables

<img width="612" height="725" alt="grafik" src="https://github.com/user-attachments/assets/6cea5ca9-5f4b-409b-8d2c-e6804c878e65" />


txx_vl schema:
  - value_list_base (the base class that is inherited from all vl_* classes)

Adding extra attributes _newlanguage for all language specific attributes

<img width="502" height="789" alt="grafik" src="https://github.com/user-attachments/assets/a204f444-3538-4914-ba69-786e488326a6" />


There is an open discussion that suggest to eliminate duplicity of value_list translations (see https://github.com/teksi/wastewater/discussions/1086)
