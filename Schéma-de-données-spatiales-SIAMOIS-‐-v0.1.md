# Schéma de données spatiales SIAMOIS v0.1

**Auteur : Quentin Verriez**

## Sommaire

1. [Objectif et cahier des charges](#1-objectif-et-cahier-des-charges)
2. [Vue d'ensemble](#2-vue-densemble)
3. [Conventions communes](#3-conventions-communes)
4. [Documentation](#4-documentation) : Métadonnées, Concept, Raster, Opération
5. [Unités techniques](#5-unités-techniques) : UT Ouverture, UT Axe, UT Point
6. [Unités d'observation](#6-unités-dobservation) : UE poly, UE point, UE poly restitution, UE ligne détail, UE polygone détail

---

## 1. Objectif et cahier des charges

**Objectif** : construire un schéma de données interopérable pour la gestion des données spatiales dans SIAMOIS.

**Cahier des charges**

1. Interopérabilité entre les formats Shapefile et SQL (SpatiaLite et PostgreSQL/PostGIS), avec le GeoPackage comme format de fichier d'échange.
2. Enregistrer l'ensemble de la chaîne opératoire : implantation des opérations, levé des vestiges et interprétations.

**Principes**

- **Un format d'échange, pas un SIG** : les attributs listés sont essentiels, mais pas exclusifs. L'utilisateur peut ajouter ses propres champs.
- **Synthèse des pratiques** des participants du projet (Caviar/Inrap, Chartres Métropole, Archéologie Alsace…).
- **Compatibilité Shapefile** : une table par type de géométrie (polygones, lignes et points séparés).

---

## 2. Vue d'ensemble

| Famille | Table | Géométrie | Correspondance SIAMOIS | Rôle |
|---|---|---|---|---|
| Documentation | `metadonnees` | aucune | Document | Métadonnées documentaires et spatiales du jeu de données |
| Documentation | `concept` | aucune | Thésaurus (Opentheso) | Vocabulaire contrôlé |
| Documentation | `raster` | polygone | Document | Emprise des images matricielles géoréférencées |
| Documentation | `operation` | polygone | Projet / Opération | Emprise administrative de l'opération |
| Unités techniques | `ut_ouverture` | polygone | – | Ouvertures (tranchées, sondages, décapages…) |
| Unités techniques | `ut_axe` | ligne | – | Axes de coupe |
| Unités techniques | `ut_point` | point | – | Points techniques (cibles, altimétrie, logs…) |
| Unités d'observation | `ue_poly` | polygone | Unité d'enregistrement | Vestiges observés (US, Faits…) |
| Unités d'observation | `ue_point` | point | Mobilier | Isolats, prélèvements |
| Unités d'observation | `ue_poly_restit` | polygone | Unité d'enregistrement | Restitutions / interprétations de plan |
| Unités d'observation | `ue_ligne_detail` | ligne | – | Détails linéaires (pierre à pierre…) |
| Unités d'observation | `ue_poly_detail` | polygone | – | Détails surfaciques (pierre à pierre…) |

Abréviations de géométrie utilisées dans le schéma : **plg** = polygone, **pll** = polyligne, **pt** = point.

### Diagramme (Mermaid)

#### Modèle relationnel simplifié

```mermaid
erDiagram
	direction lr
    OPERATION }|--o{ UT_OUVERTURE : "comprend"
    OPERATION }|--o{ UT_AXE : "comprend"
    OPERATION }|--o{ UT_POINT : "comprend"
    OPERATION }|--o{ UE_POLY : "comprend"
    OPERATION }|--o{ UE_POINT : "comprend"
    OPERATION }|--o{ UE_POLY_RESTIT : "comprend"
    OPERATION ||--|| METADONNEES : "documente"
    RASTER }o--o{ UE_POLY : "illustre"
    RASTER }o--o{ UE_POINT : "illustre"
    UE_POLY }|--o{ UE_POLY_DETAIL : "détaille"
    UE_POLY_RESTIT }|--o{ UE_POLY_DETAIL : "détaille"
    UE_POLY }|--o{ UE_LIGNE_DETAIL : "détaille"
    UE_POLY_RESTIT }|--o{ UE_LIGNE_DETAIL : "détaille"
```

#### Modèle relationnel complet

```mermaid
erDiagram
    METADONNEES {
        integer idmeta PK
        varchar dc_title
        varchar dc_creator
        varchar dc_subject
        text dc_descri
        varchar dc_publish
        varchar dc_date
        varchar dc_type
        varchar dc_format
        varchar dc_id
        varchar dc_source
        varchar dc_lang
        varchar dc_relation
        varchar dc_coverage
        varchar dc_right
        integer epsg
        varchar geoid
        varchar autsaisie
        date datesaisie
        varchar com
    }
    CONCEPT {
        integer idconcept PK
        varchar nomconcept
        varchar typconcept
        text com
        varchar autsaisie
        date datesaisie
    }
    RASTER {
        integer iddoc PK
        varchar numdoc
        varchar typdoc
        varchar lien
        text com
        varchar autsaisie
        date datesaisie
        geometry geom "polygone"
    }
    OPERATION {
        integer idope PK
        varchar numoa
        varchar numope
        varchar typope
        varchar ro
        text com
        varchar autsaisie
        date datesaisie
        geometry geom "polygone"
    }
    UT_OUVERTURE {
        integer idutouv PK
        varchar numutouv
        varchar typutouv
        text com
        varchar autsaisie
        date datesaisie
        geometry geom "polygone"
        varchar metacquis
    }
    UT_AXE {
        integer idutaxe PK
        varchar numutaxe
        varchar typutaxe
        text com
        varchar autsaisie
        date datesaisie
        geometry geom "ligne"
        varchar metacquis
    }
    UT_POINT {
        integer idutpt PK
        varchar numutpt
        varchar typutpt
        text com
        varchar autsaisie
        date datesaisie
        geometry geom "point"
        varchar metacquis
    }
    UE_POLY {
        integer iduepoly PK
        varchar numuepoly
        varchar typuepoly
        varchar interpret
        integer datedebut
        integer datefin
        text com
        varchar autsaisie
        date datesaisie
        geometry geom "polygone"
        varchar metacquis
    }
    UE_POINT {
        integer iduept PK
        varchar numuept
        varchar typuept
        varchar interpret
        integer datedebut
        integer datefin
        text com
        varchar autsaisie
        date datesaisie
        geometry geom "point"
        varchar metacquis
    }
    UE_POLY_RESTIT {
        integer idrestit PK
        varchar numrestit
        varchar typrestit
        varchar interpret
        integer datedebut
        integer datefin
        text com
        varchar autsaisie
        date datesaisie
        geometry geom "polygone"
        varchar metacquis
        varchar lienuepoly
    }
    UE_LIGNE_DETAIL {
        integer iddetlgn PK
        varchar numdetlgn
        varchar typdetlgn
        text com
        varchar autsaisie
        date datesaisie
        geometry geom "ligne"
    }
    UE_POLY_DETAIL {
        integer iddetpoly PK
        varchar numdetpoly
        varchar typdetpoly
        text com
        varchar autsaisie
        date datesaisie
        geometry geom "polygone"
    }
```

---

## 3. Conventions communes

Le schéma repose sur des familles de champs qui se répètent d'une table à l'autre (code couleur du schéma drawio).

### 3.1 Triplet d'identification

Chaque table possède trois champs construits sur le même modèle, suffixés par l'abréviation de la table :

| Préfixe | Type | Rôle | Exemple (table `ut_ouverture`) |
|---|---|---|---|
| `id…` | integer | Clé primaire technique, générée automatiquement, sans signification métier | `idutouv` = `12` |
| `num…` | varchar | Numéro d'enregistrement « métier », tel qu'utilisé par l'équipe | `numutouv` = `TR03` |
| `typ…` | varchar | Type de l'entité, issu d'un vocabulaire contrôlé (cf. table `concept`) | `typutouv` = `tranchée` |

### 3.2 Champs de traçabilité

Présents dans toutes les tables :

| Champ | Type | Obligatoire | Description | Exemples |
|---|---|---|---|---|
| `com` | text | non | Commentaire libre | `Limite sud incertaine, perturbée par un réseau moderne` |
| `autsaisie` | varchar | oui | Auteur de la saisie (personne qui a créé l'enregistrement) | `Q. Verriez` ; `qvz` |
| `datesaisie` | date | oui | Date de la saisie, au format ISO 8601 (AAAA-MM-JJ) | `2026-10-07` |

### 3.3 Géométrie

| Champ | Type | Obligatoire | Description | Exemples |
|---|---|---|---|---|
| `geom` | geometry | non | Géométrie de l'entité. Le type (polygone, ligne, point) est fixé par la table. Le système de coordonnées est déclaré dans `metadonnees.epsg`. | Voir chaque table |

Le champ `geom` est facultatif : une entité peut être enregistrée avant d'être levée ou vectorisée.

### 3.4 Méthode d'acquisition

Présent dans les unités techniques et les unités d'observation (hors détails) :

| Champ | Type | Obligatoire | Description | Exemples |
|---|---|---|---|---|
| `metacquis` | varchar | non | Méthode d'acquisition de la donnée spatiale | `GNSS RTK` ; `GNSS post-traité` ; `tachéomètre` ; `vectorisation photogrammétrique` ; `système local (carroyage)` |

### 3.5 Chronologie

Présents dans les unités d'observation (hors détails) :

| Champ | Type | Obligatoire | Description | Exemples |
|---|---|---|---|---|
| `datedebut` | integer | non | Borne chronologique absolue inférieure (année ; négative avant notre ère) | `-50` ; `1150` |
| `datefin` | integer | non | Borne chronologique absolue supérieure (année ; négative avant notre ère) | `150` ; `1300` |

---

## 4. Documentation

### 4.1 Métadonnées

Métadonnées documentaires et spatiales des données du projet lié à une opération archéologique. Les 15 éléments du **Dublin Core** (préfixe `dc_`) sont complétés par les informations de référence spatiale (`epsg`, `geoid`).

**Géométrie attendue** : aucune (table attributaire)

| Champ | Type | Oblig. | Description | Exemples |
|---|---|---|---|---|
| `idmeta` | integer | oui | Clé primaire | `1` |
| `dc_title` | varchar | oui | Nom du jeu de données spatiales | `Données spatiales de la fouille de la rue des Écuyers, Chartres (2026)` |
| `dc_creator` | varchar | oui | Nom de la personne, de l'organisation ou du service responsable de la création du contenu du jeu de données | `Direction de l'Archéologie, Chartres Métropole` ; `Dupont, Marie` |
| `dc_subject` | varchar | oui | Thème du contenu du jeu de données (mots-clés, expressions, codes de classification) | `archéologie préventive ; habitat ; Antiquité` |
| `dc_descri` | text | oui | Présentation du contenu du jeu de données (contexte et objectifs de l'opération) | `Levés topographiques et vectorisation des vestiges de la fouille préventive menée en 2026 avant la construction d'un immeuble…` |
| `dc_publish` | varchar | oui | Nom de la personne, de l'organisation ou du service responsable de la mise à disposition ou de la diffusion du jeu de données | `Inrap` ; `Archéologie Alsace` |
| `dc_date` | varchar | oui | Date de création ou de mise à disposition du jeu de données (ISO 8601 conseillé) | `2026-10-07` ; `2026` |
| `dc_type` | varchar | oui | Type DCMI | `Dataset` ; `Collection` |
| `dc_format` | varchar | oui | Type MIME du jeu de données | `application/geopackage+sqlite3` ; `application/x-shapefile` |
| `dc_id` | varchar | non | Référence univoque au jeu de données (URI) | `https://doi.org/10.34847/nkl.xxxxxxxx` (DOI Nakala) |
| `dc_source` | varchar | non | Référence à une ressource dont le jeu de données est dérivé (URI) | URI du jeu de données brut, d'un levé topographique d'origine |
| `dc_lang` | varchar | oui | Langue du contenu intellectuel du jeu de données (code ISO 639) | `fr` ; `fra` |
| `dc_relation` | varchar | non | Référence à une ressource apparentée | URI du rapport d'opération |
| `dc_coverage` | varchar | oui | Couverture spatio-temporelle du jeu de données, sous forme de vocabulaire contrôlé (URI) | URI GeoNames de la commune ; URI PeriodO de la période |
| `dc_right` | varchar | oui | Informations sur les droits associés au jeu de données | `Licence Ouverte 2.0` ; `CC BY 4.0` |
| `epsg` | integer | oui | Code EPSG du système de coordonnées de référence du jeu de données | `2154` (RGF93 / Lambert-93) ; `3948` (RGF93 / CC48) ; `4326` (WGS 84) |
| `geoid` | varchar | oui | Nom de la surface de conversion altimétrique utilisée par le jeu de données | `RAF20` ; `RAF18b` ; `aucune` |
| `autsaisie` | varchar | oui | Auteur de la saisie | `qvz` |
| `datesaisie` | date | oui | Date de la saisie | `2026-10-07` |
| `com` | varchar | non | Commentaire libre | `Altitudes en NGF-IGN69` |

### 4.2 Concept

Gestion du vocabulaire contrôlé, géré à l'aide d'**Opentheso**. Chaque enregistrement est un terme utilisable dans un champ `typ…` ou `metacquis`.

**Géométrie attendue** : aucune (table attributaire)

| Champ | Type | Oblig. | Description | Exemples |
|---|---|---|---|---|
| `idconcept` | integer | oui | Clé primaire | `42` |
| `nomconcept` | varchar | oui | Nom « métier » du concept | `tranchée` ; `fouille préventive` ; `GNSS RTK` |
| `typconcept` | varchar | oui | Type de concept, c'est-à-dire la liste à laquelle il appartient | `typutouv` ; `typope` ; `metacquis` |
| `com` | text | non | Commentaire libre | `Définition reprise du thésaurus PACTOLS` |
| `autsaisie` | varchar | oui | Auteur de la saisie | `qvz` |
| `datesaisie` | date | oui | Date de la saisie | `2026-10-07` |

### 4.3 Raster

Emprise des images matricielles (rasters) géoréférencées, produites et exploitées dans le cadre d'une opération. La table stocke l'emprise et le lien vers l'image, pas l'image elle-même.

**Géométrie attendue** : polygone (plg)

| Champ | Type | Oblig. | Description | Exemples |
|---|---|---|---|---|
| `iddoc` | integer | oui | Clé primaire | `5` |
| `numdoc` | varchar | oui | Numéro d'enregistrement « métier » du projet ou de l'institution | `DOC-0012` ; `MIN-25` |
| `typdoc` | varchar | oui | Type de document géoréférencé | `minute` ; `orthophotographie` ; `MNT` ; `géophysique` |
| `lien` | varchar | non | Lien hypertexte vers le document | `https://nakala.fr/…` ; `\\serveur\sig\raster\ortho_2026.tif` |
| `com` | text | non | Commentaire libre | `Orthophoto drone, résolution 2 cm` |
| `autsaisie` | varchar | oui | Auteur de la saisie | `qvz` |
| `datesaisie` | date | oui | Date de la saisie | `2026-10-07` |
| `geom` | geometry (polygone) | non | Géométrie de l'emprise couverte par le raster | `POLYGON((587100 6814200, 587180 6814200, 587180 6814260, 587100 6814260, 587100 6814200))` |

### 4.4 Opération

Découpage administratif qui correspond à la surface maximale associée à une opération archéologique (emprise prescrite ou autorisée).

**Géométrie attendue** : polygone (plg)

| Champ | Type | Oblig. | Description | Exemples |
|---|---|---|---|---|
| `idope` | integer | oui | Clé primaire | `1` |
| `numoa` | varchar | oui | Numéro d'opération attribué par une autorité administrative (SRA) | n° d'opération Patriarche ; n° d'arrêté de prescription |
| `numope` | varchar | oui | Numéro d'opération « métier » du projet ou de l'institution | `CH-2026-014` ; `F12345` |
| `typope` | varchar | oui | Type de l'opération | `diagnostic` ; `fouille préventive` ; `évaluation` ; `prospection` ; `fouille bâti` ; `diagnostic bâti` ; `découverte fortuite` ; `fouille programmée` ; `sauvetage` ; `sondage` ; `gisement` ; `surveillance` ; `étude documentaire` ; `étude géophysique` |
| `ro` | varchar | oui | Responsable scientifique de l'opération | `Dupont, Marie` |
| `com` | text | non | Commentaire libre | `Emprise réduite après modification du projet d'aménagement` |
| `autsaisie` | varchar | oui | Auteur de la saisie | `Dupont, Marie` |
| `datesaisie` | date | oui | Date de la saisie | `2026-10-07` |
| `geom` | geometry (polygone) | non | Géométrie de l'opération | `POLYGON((587000 6814100, 587250 6814100, 587250 6814300, 587000 6814300, 587000 6814100))` |

---

## 5. Unités techniques

Les unités techniques (UT) décrivent les interventions réalisées par l'équipe sur le terrain, indépendamment des vestiges. Dans le schéma, le champ de type porte la mention `(typut)`, ce qui suggère qu'il pourrait être fusionné en un champ unique `typut` dans une version SQL regroupant les trois tables.

### 5.1 UT Ouverture

Unité technique de surface réalisée lors d'une opération.

**Géométrie attendue** : polygone (plg)

| Champ | Type | Oblig. | Description | Exemples |
|---|---|---|---|---|
| `idutouv` | integer | oui | Clé primaire | `12` |
| `numutouv` | varchar | oui | Numéro d'enregistrement « métier » du projet ou de l'institution | `TR03` ; `SD12` ; `SECT-B` |
| `typutouv` (typut) | varchar | oui | Type d'ouverture | `tranchée` ; `sondage` ; `sondage profond` ; `fenêtre` ; `décapage` ; `palier` ; `secteur` ; `carré` ; `passe` ; `rampe` ; `prospection` |
| `com` | text | non | Commentaire libre | `Tranchée élargie au niveau du fait F12` |
| `autsaisie` | varchar | oui | Auteur de la saisie | `qvz` |
| `datesaisie` | date | oui | Date de la saisie | `2026-10-07` |
| `geom` | geometry (polygone) | non | Géométrie de l'ouverture | `POLYGON((587010 6814120, 587060 6814120, 587060 6814122.5, 587010 6814122.5, 587010 6814120))` |
| `metacquis` | varchar | non | Méthode d'acquisition de la donnée | `GNSS RTK` ; `tachéomètre` |

### 5.2 UT Axe

Unité technique linéaire réalisée lors d'une opération.

**Géométrie attendue** : ligne (pll)

| Champ | Type | Oblig. | Description | Exemples |
|---|---|---|---|---|
| `idutaxe` | integer | oui | Clé primaire | `3` |
| `numutaxe` | varchar | oui | Numéro d'enregistrement « métier » du projet ou de l'institution | `C1` ; `AX-05` |
| `typutaxe` (typut) | varchar | oui | Type de l'axe | `coupe archéologique` ; `coupe géomorphologique` |
| `com` | text | non | Commentaire libre | `Coupe longitudinale du fossé F4` |
| `autsaisie` | varchar | oui | Auteur de la saisie | `qvz` |
| `datesaisie` | date | oui | Date de la saisie | `2026-10-07` |
| `geom` | geometry (ligne) | non | Géométrie de l'axe | `LINESTRING(587020 6814130, 587024 6814133)` |
| `metacquis` | varchar | non | Méthode d'acquisition de la donnée | `tachéomètre` |

### 5.3 UT Point

Unité technique ponctuelle réalisée lors d'une opération.

**Géométrie attendue** : point (pt)

| Champ | Type | Oblig. | Description | Exemples |
|---|---|---|---|---|
| `idutpt` | integer | oui | Clé primaire | `57` |
| `numutpt` | varchar | oui | Numéro d'enregistrement « métier » du projet ou de l'institution | `ST1` ; `ALT-102` ; `LOG4` |
| `typutpt` (typut) | varchar | oui | Type de point | `cible` ; `altimétrie` ; `log` ; `station` |
| `com` | text | non | Commentaire libre | `Cible photogrammétrique n° 4` |
| `autsaisie` | varchar | oui | Auteur de la saisie | `qvz` |
| `datesaisie` | date | oui | Date de la saisie | `2026-10-07` |
| `geom` | geometry (point) | non | Géométrie du point | `POINT(587031.25 6814140.80)` |
| `metacquis` | varchar | non | Méthode d'acquisition de la donnée | `GNSS RTK` |

---

## 6. Unités d'observation

Les unités d'observation décrivent les vestiges archéologiques observés et leurs interprétations.

### 6.1 UE poly

Unités d'observation archéologiques de surface. Correspond aux entités archéologiques, ou regroupements d'entités archéologiques, observées sur le terrain et pouvant être associées à une surface.

Correspondance SIAMOIS : Unités d'enregistrement.

**Géométrie attendue** : polygone (plg)

| Champ | Type | Oblig. | Description | Exemples |
|---|---|---|---|---|
| `iduepoly` | integer | oui | Clé primaire | `210` |
| `numuepoly` | varchar | oui | Numéro d'enregistrement « métier » du projet ou de l'institution | `US1024` ; `F12` |
| `typuepoly` | varchar | oui | Type de l'unité | `US` ; `UE` ; `UF` ; `Fait` ; `Englobante` |
| `interpret` | varchar | non | Interprétation fonctionnelle de l'unité | `fosse` ; `trou de poteau` ; `fossé` ; `mur` |
| `datedebut` | integer | non | Borne chronologique absolue inférieure | `-50` |
| `datefin` | integer | non | Borne chronologique absolue supérieure | `150` |
| `com` | text | non | Commentaire libre | `Comblement charbonneux` |
| `autsaisie` | varchar | oui | Auteur de la saisie | `qvz` |
| `datesaisie` | date | oui | Date de la saisie | `2026-10-07` |
| `geom` | geometry (polygone) | non | Géométrie de l'unité | `POLYGON((587040 6814150, 587041.2 6814150, 587041.2 6814151.1, 587040 6814151.1, 587040 6814150))` |
| `metacquis` | varchar | non | Méthode d'acquisition de la donnée | `vectorisation photogrammétrique` |

### 6.2 UE point

Unités d'observation archéologiques ponctuelles. Correspond aux entités archéologiques observées sur le terrain et pouvant être associées à un point.

Correspondance SIAMOIS : Mobilier.

**Géométrie attendue** : point (pt)

| Champ | Type | Oblig. | Description | Exemples |
|---|---|---|---|---|
| `iduept` | integer | oui | Clé primaire | `845` |
| `numuept` | varchar | oui | Numéro d'enregistrement « métier » du projet ou de l'institution | `ISO-0154` ; `PRL-012` |
| `typuept` | varchar | oui | Type de l'unité | `isolat` ; `prélèvement` |
| `interpret` | varchar | non | Interprétation fonctionnelle de l'unité | `monnaie` ; `fibule` ; `prélèvement carpologique` |
| `datedebut` | integer | non | Borne chronologique absolue inférieure | `270` |
| `datefin` | integer | non | Borne chronologique absolue supérieure | `275` |
| `com` | text | non | Commentaire libre | `Découvert au fond du fossé F4` |
| `autsaisie` | varchar | oui | Auteur de la saisie | `qvz` |
| `datesaisie` | date | oui | Date de la saisie | `2026-10-07` |
| `geom` | geometry (point) | non | Géométrie de l'unité | `POINT(587045.12 6814152.47)` |
| `metacquis` | varchar | non | Méthode d'acquisition de la donnée | `tachéomètre` |

### 6.3 UE poly restitution

Unités archéologiques de surface restituées : interprétation ou hypothèse de restitution, à partir d'une ou plusieurs UE observées (par exemple : restitution du tracé d'un bâtiment à partir de ses trous de poteau).

**Géométrie attendue** : polygone (plg)

| Champ | Type | Oblig. | Description | Exemples |
|---|---|---|---|---|
| `idrestit` | integer | oui | Clé primaire | `7` |
| `numrestit` | varchar | oui | Numéro d'enregistrement « métier » du projet ou de l'institution | `BAT2` ; `ENS-03` |
| `typrestit` | varchar | oui | Type de la restitution | `bâtiment` ; `enclos` ; `tracé restitué` |
| `interpret` | varchar | non | Interprétation fonctionnelle de l'unité | `grenier sur poteaux` ; `enclos funéraire` |
| `datedebut` | integer | non | Borne chronologique absolue inférieure | `-450` |
| `datefin` | integer | non | Borne chronologique absolue supérieure | `-250` |
| `com` | text | non | Commentaire libre | `Restitution hypothétique, angle nord-est non observé` |
| `autsaisie` | varchar | oui | Auteur de la saisie | `qvz` |
| `datesaisie` | date | oui | Date de la saisie | `2026-10-07` |
| `geom` | geometry (polygone) | non | Géométrie de l'unité | `POLYGON((587060 6814170, 587066 6814170, 587066 6814175, 587060 6814175, 587060 6814170))` |
| `metacquis` | varchar | non | Méthode d'acquisition de la donnée | `vectorisation (restitution)` |
| `lienuepoly` | varchar | non | Renseigne les UE associées (numéros de `ue_poly`) | `F12, F13, F14, F15` |

### 6.4 UE ligne détail

Détails d'unités d'observation archéologiques linéaires.

**Géométrie attendue** : ligne (pll)

| Champ | Type | Oblig. | Description | Exemples |
|---|---|---|---|---|
| `iddetlgn` | integer | oui | Clé primaire | `1530` |
| `numdetlgn` | varchar | oui | Numéro d'enregistrement de terrain | `D-F12-01` |
| `typdetlgn` | varchar | oui | Type de détail | `pierre à pierre` ; `détail objet` ; `limite de creusement` |
| `com` | text | non | Commentaire libre | `Limite de rubéfaction` |
| `autsaisie` | varchar | oui | Auteur de la saisie | `qvz` |
| `datesaisie` | date | oui | Date de la saisie | `2026-10-07` |
| `geom` | geometry (ligne) | non | Géométrie du détail | `LINESTRING(587040.2 6814150.3, 587040.9 6814150.8, 587041.0 6814151.0)` |

### 6.5 UE polygone détail

Détails d'unités d'observation archéologiques polygonales.

**Géométrie attendue** : polygone (plg)

| Champ | Type | Oblig. | Description | Exemples |
|---|---|---|---|---|
| `iddetpoly` | integer | oui | Clé primaire | `2210` |
| `numdetpoly` | varchar | oui | Numéro d'enregistrement de terrain | `D-M3-118` |
| `typdetpoly` | varchar | oui | Type de détail | `pierre à pierre` ; `détail objet` |
| `com` | text | non | Commentaire libre | `Bloc calcaire équarri` |
| `autsaisie` | varchar | oui | Auteur de la saisie | `qvz` |
| `datesaisie` | date | oui | Date de la saisie | `2026-10-07` |
| `geom` | geometry (polygone) | non | Géométrie du détail | `POLYGON((587050 6814160, 587050.4 6814160, 587050.4 6814160.3, 587050 6814160.3, 587050 6814160))` |

## 7. Questions à traiter

1. **Relations entre tables** : aucune clé étrangère n'est déclarée (par exemple, quelle opération pour une UT, quelle UE pour un détail, quel jeu de métadonnées pour une opération).
2. **Clarifier nom champs** : certains noms de champs sont trop peu intelligibles. Le première objectif était de respecter les limitations d'id courts des Shapefiles, mais SDA impose maintenant Geopackage plus permissif.
3. **Gestion vocabulaire** : Comment gérer l'import de vocabulaire depuis Opentheso ? Table à retravailler.