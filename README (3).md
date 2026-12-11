# 🗺️ Analyse de proximité école / pharmacie à Zagora (ArcMap)

![ArcMap](https://img.shields.io/badge/ArcMap-10.x-blue)
![ModelBuilder](https://img.shields.io/badge/ModelBuilder-automatisation-orange)
![Données](https://img.shields.io/badge/Donn%C3%A9es-OpenStreetMap-green)
![Projection](https://img.shields.io/badge/CRS-WGS84%20UTM%2030N-lightgrey)
![Statut](https://img.shields.io/badge/Statut-termin%C3%A9-success)

> Travail pratique de SIG réalisé sous **ArcMap** : identifier, dans la ville de **Zagora (Maroc)**, les zones situées **à moins de 500 m d'une école ET à moins de 500 m d'une pharmacie**, avec les outils *Buffer*, *Union*, *Intersect* et *ModelBuilder*.

<p align="center">
  <img src="images/carte_finale.png" alt="Carte finale : zones à moins de 500 m d'une école et d'une pharmacie, Zagora" width="600">
</p>

---

## 📑 Sommaire

1. [Contexte et objectif](#-contexte-et-objectif)
2. [Données](#-données)
3. [Outils et notions utilisés](#-outils-et-notions-utilisés)
4. [Méthodologie pas à pas](#-méthodologie-pas-à-pas)
5. [Automatisation avec ModelBuilder](#-automatisation-avec-modelbuilder)
6. [Résultats et interprétation](#-résultats-et-interprétation)
7. [Limites et pistes d'amélioration](#-limites-et-pistes-damélioration)
8. [Structure du dépôt](#-structure-du-dépôt)
9. [Reproduire le projet](#-reproduire-le-projet)
10. [Auteur](#-auteur)

---

## 🎯 Contexte et objectif

Ce projet s'inscrit dans le module d'**analyse spatiale vectorielle** (Buffer, Intersect, Union, Spatial Join, ModelBuilder) du cursus *Ingénierie de Data Science appliquée en Agriculture* à l'**IAV Hassan II**.

**Question géographique posée :**

> Où, dans la ville de Zagora, se trouvent les secteurs qui sont à la fois proches d'une école **et** proches d'une pharmacie ?

Cette question relève de l'**analyse de contraintes / sélection de site** : en SIG, le mot « **et** » se traduit par une **intersection** de zones tampons.

**Objectifs :**

- Construire une chaîne de traitement complète, de la donnée brute à la carte finale.
- Comprendre la différence entre *Buffer*, *Union*, *Intersect* et *Spatial Join*.
- Automatiser une partie du traitement avec **ModelBuilder**.
- Produire une carte lisible (titre, légende, échelle, flèche du nord).

---

## 📦 Données

| Couche | Type | Source | Contenu |
|---|---|---|---|
| `gis_osm_roads_free_1` | Lignes | OpenStreetMap (Geofabrik, Maroc) | Réseau routier |
| `gis_osm_pois_free_1` | Points | OpenStreetMap (Geofabrik, Maroc) | Points d'intérêt (écoles, pharmacies, etc.) |
| `gis_osm_pois_a_free_1` | Polygones | OpenStreetMap (Geofabrik, Maroc) | Points d'intérêt dessinés en surface (nombreuses écoles) |

- Téléchargement : [download.geofabrik.de](https://download.geofabrik.de) → *Africa > Morocco* → fichier `.shp.zip`.
- Système de coordonnées d'origine : **WGS 84 (degrés)**.
- Licence des données : **ODbL** © contributeurs OpenStreetMap.

> ⚠️ Les shapefiles du Maroc entier sont volumineux : ils ne sont **pas** inclus dans ce dépôt. Seules les couches découpées sur Zagora peuvent y figurer (dossier `data/`).

---

## 🧰 Outils et notions utilisés

| Outil ArcMap | Rôle dans le projet |
|---|---|
| **Export Data** | Découper les couches du Maroc sur l'emprise de Zagora |
| **Project** | Passer de WGS 84 (degrés) à **WGS 84 UTM Zone 30N** (mètres) |
| **Select By Attributes** | Isoler les écoles (`fclass = 'school'`) et les pharmacies (`fclass = 'pharmacy'`) |
| **Buffer** | Créer les zones de 500 m, avec fusion (*Dissolve Type = ALL*) |
| **Union** | Réunir les tampons d'écoles (points + polygones) |
| **Dissolve** | Fusionner le résultat en une seule zone |
| **Intersect** | Garder uniquement la zone commune (opérateur **ET**) |
| **ModelBuilder** | Automatiser la chaîne pharmacies → tampon → intersection |
| **Layout View** | Mise en page de la carte finale |

**Rappel de logique booléenne en SIG :**

| Opérateur | Outil SIG équivalent | Résultat |
|---|---|---|
| **ET** | Intersect | Zone commune aux deux couches |
| **OU** | Union | Toutes les zones couvertes par l'une ou l'autre |
| **XOR** | Symmetrical Difference | Zones appartenant à une seule couche |
| **NON** | Erase | Retire d'une couche la zone de l'autre |

---

## 🔬 Méthodologie pas à pas

```mermaid
flowchart TD
    A[Données OSM Maroc] --> B[Découpage sur Zagora<br/>Export Data]
    B --> C[Projection<br/>WGS 84 UTM 30N]
    C --> D1[Sélection des écoles<br/>fclass = school]
    C --> D2[Sélection des pharmacies<br/>fclass = pharmacy]
    D1 --> E1[Buffer 500 m<br/>points + polygones]
    E1 --> F1[Union puis Dissolve<br/>zones_ecoles]
    D2 --> E2[Buffer 500 m<br/>zones_pharmacies]
    F1 --> G[Intersect]
    E2 --> G
    G --> H[ecole_ET_pharmacie]
    H --> I[Carte finale]
```

### 1. Préparation des données
- Chargement des trois couches OSM dans ArcMap.
- Recentrage sur Zagora (coordonnées `-5,838 ; 30,332`) et sélection d'un rectangle autour de la ville.
- Export des sélections en shapefiles : `routes_zagora`, `poi_zagora`, `poi_zones_zagora`.

### 2. Projection en mètres
Les distances de tampon doivent être exprimées en mètres. Les trois couches sont reprojetées en **WGS 1984 UTM Zone 30N** : `routes_utm`, `poi_utm`, `poi_zones_utm`.

### 3. Sélection des écoles
Requête `fclass = 'school'` sur les deux couches de lieux. Résultat : **4 écoles** (**1 en point** et **3 en polygones**). Les écoles sont réparties entre les deux couches, d'où la nécessité de traiter les deux.

### 4. Zones tampons autour des écoles
- *Buffer* de **500 m**, `Dissolve Type = ALL`, sur chacune des deux couches.
- *Union* des deux tampons, puis *Dissolve* → **`zones_ecoles`**.

### 5. Zones tampons autour des pharmacies
- Sélection `fclass = 'pharmacy'` sur `poi_utm`.
- *Buffer* de **500 m**, `Dissolve Type = ALL` → **`zones_pharmacies`**.

### 6. Intersection (opérateur ET)
*Intersect* de `zones_ecoles` et `zones_pharmacies` → **`ecole_ET_pharmacie`**, soit les secteurs qui respectent les deux critères.

---

## 🤖 Automatisation avec ModelBuilder

La partie « pharmacies → tampon → intersection » a été reconstruite dans un modèle pour pouvoir la relancer en un clic.

<p align="center">
  <img src="images/modele_modelbuilder.png" alt="Modèle ModelBuilder" width="600">
</p>

**Chaîne du modèle :**

`poi_utm` → **Select** (`"fclass" = 'pharmacy'`) → **Buffer** (500 m, ALL) → **Intersect** (avec `zones_ecoles`) → `resultat_modele.shp`

**Validation :** la couche `resultat_modele` est **identique** à `ecole_ET_pharmacie` obtenue manuellement. Le modèle reproduit donc fidèlement le traitement.

**Difficultés rencontrées et solutions :**

| Problème | Cause | Solution |
|---|---|---|
| « Can only connect a variable to a process » | Tentative de relier deux ovales entre eux | Relier chaque ovale à l'**outil** (Input Features), jamais ovale → ovale |
| « The table was not found » à l'exécution d'Intersect | Sortie saisie sans chemin complet | Choisir la sortie avec l'icône dossier pour obtenir un chemin complet |
| Carte blanche après *Go To XY* | Séparateur décimal (virgule sur un PC en français) | Saisir `-5,838` et `30,332` |
| Erreur à l'export | Type d'enregistrement sur *Geodatabase* | Choisir **Shapefile** |

---

## 📊 Résultats et interprétation

<p align="center">
  <img src="images/carte_finale.png" alt="Carte finale" width="600">
</p>

**Lecture de la carte :**

- 🟡 **Tampons d'écoles (jaune)** : les 4 écoles sont concentrées dans la partie **nord et centrale** de la ville.
- 🟦 **Tampons de pharmacies (bleu)** : les pharmacies s'étendent du **centre vers le sud**, le long de l'axe principal.
- 🔴 **Zone rouge (intersection)** : **trois secteurs** respectent les deux critères, tous situés dans la **partie centrale nord** de Zagora, là où les deux types de services se chevauchent.

**Interprétation :**

1. **Les secteurs rouges forment des lobes distincts**, centrés autour de chaque école. Un lobe correspond à une école ayant au moins une pharmacie à moins de 500 m.
2. **La moitié sud de la ville est couverte par les pharmacies mais pas par les écoles** (au sens de ces données) : aucune zone rouge n'y apparaît, malgré une forte densité de points.
3. **Les écoles sont donc mieux desservies en pharmacies au centre qu'en périphérie**, tandis que les quartiers du sud n'ont pas d'école à moins de 500 m dans les données OSM.
4. **Intérêt pratique** : ces zones constituent des secteurs d'accessibilité combinée (famille avec enfants, services de proximité), utiles pour l'aménagement ou l'implantation d'un nouveau service.

> 💡 La différence **Union (OU)** / **Intersect (ET)** est visible ici : l'union couvrirait toute l'étendue jaune et bleue, alors que l'intersection ne garde que les trois lobes rouges.

---

## ⚠️ Limites et pistes d'amélioration

| Limite | Conséquence | Amélioration possible |
|---|---|---|
| **Données OSM incomplètes** à Zagora | Écoles ou pharmacies manquantes, donc zones sous-estimées | Compléter par numérisation sur image satellite |
| **Seulement 4 écoles** détectées | Résultat sensible à chaque entité manquante | Vérifier avec les données de l'Éducation nationale |
| **Distance à vol d'oiseau** (500 m) | Ne tient pas compte du réseau routier réel | Utiliser **Network Analyst** (zone de desserte, 500 m de marche) |
| **Seuil unique de 500 m** | Choix arbitraire | Analyse de sensibilité (250 m, 500 m, 1000 m) |
| **Pas de pondération** | Toutes les écoles ont le même poids | Pondérer par effectifs ou type d'établissement |

---

## 📁 Structure du dépôt

```
tp-zagora-ecoles-pharmacies/
├── README.md
├── .gitignore
├── images/
│   ├── carte_finale.png          # Carte exportée depuis ArcMap
│   └── modele_modelbuilder.png   # Capture du modèle exécuté
├── data/                         # Couches découpées sur Zagora (optionnel)
│   ├── routes_utm.*
│   ├── poi_utm.*
│   └── poi_zones_utm.*
├── resultats/                    # Couches de sortie (optionnel)
│   ├── zones_ecoles.*
│   ├── zones_pharmacies.*
│   └── ecole_ET_pharmacie.*
└── modele/
    └── TP_Zagora.mxd             # Projet ArcMap (optionnel)
```

---

## 🔁 Reproduire le projet

1. Télécharger le `.shp.zip` du Maroc sur [Geofabrik](https://download.geofabrik.de).
2. Ouvrir ArcMap et ajouter les trois couches OSM.
3. Zoomer sur Zagora (`-5,838 ; 30,332`), sélectionner la ville et exporter en shapefiles.
4. Projeter en **WGS 1984 UTM Zone 30N**.
5. Sélectionner `school` puis faire les tampons de 500 m, *Union* et *Dissolve*.
6. Sélectionner `pharmacy` puis faire le tampon de 500 m.
7. Lancer *Intersect* ou le modèle ModelBuilder.
8. Mettre en page et exporter (*File > Export Map*).

**Logiciels :** ArcMap 10.x (licence Desktop) · Données : OpenStreetMap (Geofabrik).

---

## 👤 Auteur

**Abdelhamid Ellaoui**
Étudiant ingénieur en *Ingénierie de Data Science appliquée en Agriculture (IDSA)*
Institut Agronomique et Vétérinaire Hassan II (IAV Hassan II), Rabat, Maroc

🔗 GitHub : [abdelhamidellaoui-bot](https://github.com/abdelhamidellaoui-bot)

Autres projets : [ndvi-prediction-machine-learning](https://github.com/abdelhamidellaoui-bot/ndvi-prediction-machine-learning)

---

## 📜 Licence et crédits

- Données © **contributeurs OpenStreetMap**, licence [ODbL](https://opendatacommons.org/licenses/odbl/).
- Travail réalisé à titre pédagogique par **Abdelhamid Ellaoui** dans le cadre d'un module de SIG (IAV Hassan II, 2026).
