## General

## Schema

flowchart TD


A[Utilisateur rencontre un problème] --> B[Il contacte son prestataire]

B --> C{Le prestataire peut-il résoudre le problème ?}
C -->|Oui| D[Problème résolu]
C -->|Non| E{Origine du problème ?}

E -->|Infrastructure| F[Ouvrir ticket chez prestataire informatique]
E -->|QGIS| G[Ouvrir ticket GitHub QGIS<br/>Transmettre au prestataire QGIS]
E -->|Module TEKSI| H[Ouvrir ticket GitHub TEKSI<br/>Assigner à prestataire certifié]

H --> I{Prestataire certifié peut-il traiter ?}
I -->|Oui| J[Résolution en cours]
I -->|Non| K[Escalade au groupe prestataire / responsable technique TEKSI]

K --> L{Bug générique ?}
L -->|Oui| M[Pris en charge par maintenance TEKSI]
L -->|Non| N[Évolution souhaitée<br/>Validation + recherche de financement]
