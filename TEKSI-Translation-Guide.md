# General

It is possible to contribute to TEKSI modules translations :
* Documentation
* QGIS .qgs projects (Forms)
* Plugin (Interface)

## Join the TEKSI organisation on Transifex

https://explore.transifex.com/teksi/

![image](https://github.com/user-attachments/assets/33b3e01b-0133-4b18-a185-e9ff1ae03e2c)

Here you will be able to join any "project" you want to help to translate (just after your account is created and your joining request is accepted) :

![image](https://github.com/user-attachments/assets/4ac4887a-0e6d-4487-b53f-eef095beff43)

Old organisations are still available for [QWAT](https://explore.transifex.com/qwat/) and [QGEP](https://explore.transifex.com/qgep/)

## Reference glossaries

To ease translation and improve quality, [glossaries](https://help.transifex.com/en/articles/6229127-understanding-glossaries) have been set to provide translation terms from official repositories (at least for switzerland)

https://docs.google.com/spreadsheets/d/1qeoCVwdOLyhdLHqVKsOzZ5zyle3iiQd1pVTFKU_rbGU/edit?usp=sharing

## Translations rules and good practices

Use official terms when possible as first rule. And take care about specific details of attention listed here under.

### Relationnal value (value_en)

When translating it's important to know, where the word is coming from. In "more info" you find for every text the context. "value_en" has two contexts:
1. it can be a **value_relation value**: then it has to be translated to value_de or value_fr:

![image](https://github.com/user-attachments/assets/6760ef32-76e8-4c5f-ba28-1cdacac217d8)

green: table or view, field. blue: valuerelation value

![image](https://github.com/user-attachments/assets/ee765af0-a0e4-4162-ba51-bac638db9bef)

effect: in the translated project, there will stand value_de / value_fr instead of value_en - you have your language.

2. it can by a **field alias** (name of the attribute of a table or of a view). All other fieldaliases should be translated, but **not field-aliases of value lists (Wertetabellen)**. Becaue if you do this, there will be two fields with value_de after the translation. The value relation goes to the field with name value_de. QGIS will take the first field with value_de. This is the field with the english values, but has alias value_de. Your valuelists in the attributes form will be in english!

![image](https://github.com/user-attachments/assets/4f9d2df0-6376-4e93-b920-960d4be9b9c5)
these blue value_en should keep his name.

![image](https://github.com/user-attachments/assets/04b0fb96-b2fe-44da-ba1a-6695a4e6fc3b)

**Do not translate field aliases of value list!.**

Value lists are tables with name "classname"_"fieldname". In the example: class reach_point, field elevation_accuracy
