# General

It is possible to contribute to TEKSI modules translations :
* Documentation
* QGIS .qgs projects (Forms)
* Plugin (Interface)

## Join the TEKSI organisation on Transifex

https://explore.transifex.com/teksi/

![image](https://github.com/user-attachments/assets/33b3e01b-0133-4b18-a185-e9ff1ae03e2c)

Here you will be able to join any "project" you want to help to translate (just after your account is created and your joining request is accepted) :

![image](https://github.com/user-attachments/assets/09a7f9d7-8b1e-4f56-9399-3b70fe95596f)

Old organisations are still available for [QWAT](https://explore.transifex.com/qwat/) and [QGEP](https://explore.transifex.com/qgep/)

## Reference glossaries

To ease translation and improve quality, [glossaries](https://help.transifex.com/en/articles/6229127-understanding-glossaries) have been set to provide translation terms from official repositories (at least for switzerland)

https://docs.google.com/spreadsheets/d/1qeoCVwdOLyhdLHqVKsOzZ5zyle3iiQd1pVTFKU_rbGU/edit?usp=sharing

In Transifex, it can be seen like that :

![image](https://github.com/user-attachments/assets/095480b2-05ef-4dc0-b232-c59f358e363f)
![image](https://github.com/user-attachments/assets/c9e87f6e-1cef-4385-a24d-9e1ad76c0e48)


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
2. Click run workflow (you have to be member of TEKSI GitHub organisation to do it)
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
To achieve this, we 


