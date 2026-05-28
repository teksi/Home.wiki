## General

## DRAFT

---

## 🧭 Flux Helpdesk – Processus de traitement d’un incident

> **Résumé essentiel :** un incident utilisateur passe par le prestataire, qui tente de le résoudre ou de l’orienter vers l’infrastructure, QGIS ou TEKSI selon l’origine.

---

## 🔹 1. Point d’entrée  
- L’utilisateur rencontre un problème  
- Il le remonte à son prestataire

---

## 🔹 2. Diagnostic initial du prestataire  
- Le prestataire tente de résoudre le problème  
- Si le prestataire **ne peut pas** le résoudre, il doit déterminer l’origine :  
  - **Infrastructure**  
  - **QGIS**  
  - **Module_TEKSI**  

---

## 🔹 3. Orientation selon l’origine du problème

### 🖥️ Cas 1 — Problème lié à l’infrastructure  
- Le prestataire ouvre un ticket auprès de **son prestataire informatique**  
- Le suivi se fait dans la chaîne d’infogérance classique

---

### 🗺️ Cas 2 — Problème lié à QGIS  
- Le prestataire ouvre un ticket sur le **GitHub officiel de QGIS**  
- Il transmet ensuite le ticket à **son prestataire QGIS** pour suivi

---

### 🧩 Cas 3 — Problème lié à un module ou outil TEKSI  
- Le prestataire ouvre un ticket sur le **GitHub du module TEKSI concerné**  
- Il assigne le ticket à un **prestataire certifié TEKSI**

---

## 🔹 4. Escalade TEKSI si nécessaire  
- Si le prestataire certifié **ne peut pas traiter** le ticket :  
  - Le ticket est remonté au **groupe prestataire** / **responsable technique TEKSI**

---

## 🔹 5. Décision finale côté TEKSI  
- Si le bug est **reproduit** et **générique**, il est pris en charge par la **maintenance TEKSI**  
- Si ce n’est **pas une régression**, mais une **évolution souhaitée**, alors :  
  - Une **validation fonctionnelle** peut être nécessaire  
  - Un **financement dédié** peut être recherché  

---

## Schema

```mermaid
flowchart TD

A[Utilisateur rencontre un problème] --> B[Il contacte son prestataire]

B --> C{Le prestataire peut-il résoudre le problème ?}
C -->|Oui| D[Problème résolu - still open issue with problem and docoument the solution so that others do not have to solve the same thing]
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
```
